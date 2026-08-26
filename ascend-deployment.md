# DeepSeek Harness 昇腾部署实录

> 部署目标：在华为昇腾 910B2 服务器上部署 Oh-DSH Web，接入本地 vLLM Qwen3.6-27B
> 部署时间：2026-08-26 ~ 2026-08-27
> 硬件环境：华为昇腾 910B2 NPU × 8

## 一、环境约束

- **SSH 端口转发被禁用**：`AllowTcpForwarding no`，`-L` 隧道报 `administratively prohibited`
- **目录限定**：仅使用指定工作目录，不碰其他文件夹
- **NPU 卡分配**：只用 2-7 号卡；0-1 号卡被其他模型占用
- **磁盘空间**：`/data` 仅剩 39GB，`/server` 有 2.4TB → 部署在 `/server` 目录

## 二、关键踩坑与解决方案

| # | 问题 | 根因 | 修复 |
|---|---|---|---|
| 1 | DSH Web 启动崩溃 | `.env` 文件中写 `DEEPSEEK_BASE_URL` 被 DSH 拒绝——它是"启动环境专属变量"（BOOTSTRAP_NAMES 列表，控制网络可达性） | 从 `.env` 移除，改为启动命令 `export DEEPSEEK_BASE_URL=...` |
| 2 | vLLM 返回 400 `"auto" tool choice requires --enable-auto-tool-choice` | DSH 请求体含 `tool_choice: "auto"`，vLLM 未启用工具调用 | vLLM 启动参数加 `--enable-auto-tool-choice --tool-call-parser hermes` |
| 3 | vLLM 返回 404 `The model 'deepseek-v4-flash' does not exist` | DSH 默认模型是官方 `deepseek-v4-flash`，vLLM 上没有 | settings.yaml 加 `agent-default-model` 命名空间，默认指向本地模型 |
| 4 | vLLM 返回 400 输入超长（4097 input + 4096 output > 8192） | DSH 的 system prompt + tools 定义约 8000 tokens，8K 上下文几乎占满 | vLLM `--max-model-len` 8192→16384，DSH `defaultContextWindow` 同步调大 |

## 三、最终运行状态

| 服务 | 状态 | 地址 |
|---|---|---|
| vLLM Qwen3.6-27B | 运行中（NPU 4-7 卡 TP=4） | 127.0.0.1:[PORT] |
| DSH Web (Oh-DSH Web 0.1.4) | 运行中（supervisor + dsh-runtime 两进程） | 127.0.0.1:[PORT] |

端到端测试通过：DSH 发消息 → vLLM 返回流式响应 → turn 正常 completed。

## 四、关键配置文件

### vLLM 启动参数

```bash
docker run --name [CONTAINER_NAME] \
  --device /dev/davinci2 --device /dev/davinci3 \
  --device /dev/davinci4 --device /dev/davinci5 \
  --device /dev/davinci6 --device /dev/davinci7 \
  -v /path/to/model:/model \
  -p [PORT]:8000 \
  vllm/vllm-ascend:latest \
  --model /model/Qwen3.6-27B \
  --tensor-parallel-size 4 \
  --max-model-len 16384 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

### DSH 环境变量

**`~/.oh-dsh-web/dsh/.env`**
```bash
DEEPSEEK_API_KEY=[YOUR_API_KEY]
```

### DSH 模型配置

**`~/.oh-dsh-web/dsh/settings.yaml`**
```yaml
llm-deepseek:
  baseURL: http://127.0.0.1:[PORT]/v1
  thinking: disabled
  reasoningEffort: "off"
  defaultContextWindow: 16384
  maxTokens: 4096
  models:
    - id: Qwen3.6-27B
      name: Qwen3.6-27B (vLLM local)
      description: Local vLLM Qwen3.6-27B on NPU, 16K context
      contextWindow: 16384
      maxTokens: 4096

agent-default-model:
  provider: deepseek-official
  model: Qwen3.6-27B
  reasoningEffort: "off"
```

## 五、运维命令

```bash
# 检查 DSH Web 状态
ps aux | grep -E 'ohdsh|bin.js.*profile' | grep -v grep
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:[PORT]/

# 停止 DSH Web（注意要 kill 两个进程）
kill $(ps aux | grep -E 'ohdsh.js|bin.js.*--profile web' | grep -v grep | awk '{print $2}')

# 启动 DSH Web（关键：DEEPSEEK_BASE_URL 必须 export，不能写 .env）
cd [WORK_DIR]/oh-dsh-main
export PATH="[WORK_DIR]/node24/bin:$PATH"
export DSH_SOURCE="[WORK_DIR]/.cache/dsh-source/[COMMIT_HASH]"
export DEEPSEEK_BASE_URL="http://127.0.0.1:[PORT]/v1"
nohup node dist/ohdsh.js web --host 127.0.0.1 --port [PORT] --no-open > oh-dsh-web.log 2>&1 &

# vLLM 重启（改启动参数后需重启容器，加载约 4-5 分钟）
docker restart [CONTAINER_NAME]

# DSH API 验证
curl -s -X POST http://127.0.0.1:[PORT]/api/llm.models \
  -H "Content-Type: application/json" \
  -d '{"type":"client-request","rpcId":"1","method":"llm.models","payload":{}}'
```

## 六、遗留问题与注意事项

1. **SSH 端口转发限制**：如果服务器禁用 SSH 转发，需要另想办法访问 UI（如 cloudflared、ngrok 等）

2. **上下文窗口限制**：模型 system+tools 前缀约占 8000 tokens，16K 上下文下输入余量约 8K，长对话注意上下文消耗

3. **NPU 卡分配**：确保 vLLM 使用的 NPU 卡没有被其他服务占用

4. **工具调用支持**：vLLM 必须启用 `--enable-auto-tool-choice` 和 `--tool-call-parser hermes`，否则 DSH 的工具调用功能无法使用

## 七、性能数据

| 指标 | 数值 |
|---|---|
| vLLM 模型加载时间 | 4-5 分钟 |
| 首次推理延迟 | ~2s |
| 流式响应速度 | ~50 tokens/s |
| 内存占用 | ~60GB（4 卡 TP=4） |

## 八、参考资源

- [DeepSeek Harness 官方文档](https://github.com/deepseek-ai/deepseek-harness)
- [vLLM Ascend 适配](https://github.com/vllm-project/vllm-ascend)
- [Qwen3.6 模型](https://huggingface.co/Qwen/Qwen3.6-27B)

---

**作者**：CALM  
**日期**：2026-08-27  
**许可证**：MIT  
**硬件**：华为昇腾 910B2 × 8  
**软件**：vLLM Ascend + DeepSeek Harness 0.1.4 + Qwen3.6-27B
