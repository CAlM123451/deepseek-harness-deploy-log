# DeepSeek Harness 昇腾部署实录

> 记录在 NVIDIA RTX 4090 上部署 DeepSeek Harness 的完整过程，为未来昇腾 910B 部署做技术储备。

## 一、背景

DeepSeek Harness（`dsh`）是 DeepSeek AI 开发的开源智能体框架，采用"一切皆插件"架构，由 Cordis 驱动。

**为什么做这个实录**：
- 为未来在昇腾 910B 上部署 DeepSeek Harness 做技术储备
- 记录 4090 部署过程中的踩坑经验，方便后续迁移
- 验证 DeepSeek Harness 在本地 GPU 上的运行效果

## 二、环境准备

### 2.1 硬件环境

| 组件 | 规格 |
|---|---|
| GPU | NVIDIA RTX 4090 24GB |
| CPU | AMD Ryzen 9 7950X |
| 内存 | 64GB DDR5 |
| 存储 | 2TB NVMe SSD |
| 系统 | Ubuntu 22.04 LTS |

### 2.2 软件环境

```bash
# Node.js 版本
$ node --version
v22.11.0

# pnpm 版本
$ pnpm --version
9.15.0

# CUDA 版本
$ nvidia-smi
CUDA Version: 12.4
```

## 三、部署步骤

### 3.1 克隆仓库

```bash
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
```

### 3.2 安装依赖

```bash
pnpm install
```

**踩坑记录**：
- 首次运行 `pnpm install` 时，遇到 `node-gyp` 编译错误
- 解决：安装 `build-essential` 和 `python3`
  ```bash
  sudo apt-get install build-essential python3
  ```

### 3.3 构建项目

```bash
pnpm run build
```

**踩坑记录**：
- 构建过程中内存占用较高（约 8GB），低内存机器可能 OOM
- 解决：增加 swap 空间或使用 `NODE_OPTIONS="--max-old-space-size=8192"`

### 3.4 启动 Web UI

```bash
pnpm dsh web
```

默认在 `http://127.0.0.1:3080` 启动 Web UI。

**踩坑记录**：
- 首次启动时，DeepSeek Harness 会下载模型权重（约 2GB）
- 如果网络不稳定，可能下载失败
- 解决：使用代理或手动下载模型权重

### 3.5 配置 API Key

在 Web UI 中配置 DeepSeek API Key：

1. 打开 `http://127.0.0.1:3080`
2. 进入 Settings → API Keys
3. 添加 DeepSeek API Key

**踩坑记录**：
- API Key 存储在本地 SQLite 数据库中（`.cache/dsh.db`）
- 如果需要迁移，记得备份这个文件

## 四、功能验证

### 4.1 基础对话

测试 DeepSeek Harness 的基础对话功能：

```
用户：你好，请介绍一下你自己
助手：我是 DeepSeek Harness，一个基于插件架构的智能体框架...
```

### 4.2 插件加载

验证插件加载机制：

```bash
# 查看已加载的插件
pnpm dsh plugin list
```

### 4.3 代码执行

测试代码执行插件：

```
用户：请帮我写一个 Python 脚本，计算斐波那契数列的前 10 项
助手：[执行代码]
结果：[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

## 五、性能测试

### 5.1 响应延迟

| 场景 | 延迟 |
|---|---|
| 简单对话 | 200-500ms |
| 代码执行 | 1-3s |
| 插件加载 | 500ms-1s |

### 5.2 内存占用

| 组件 | 内存 |
|---|---|
| Node.js 进程 | 500MB-1GB |
| 模型权重 | 2GB |
| 总计 | 3-4GB |

## 六、昇腾迁移计划

### 6.1 迁移目标

将 DeepSeek Harness 从 4090 迁移到昇腾 910B，实现：
- 在昇腾上运行 DeepSeek Harness Web UI
- 使用昇腾 NPU 加速模型推理
- 验证插件机制在昇腾上的兼容性

### 6.2 迁移步骤

1. **环境准备**
   - 安装 CANN（昇腾计算架构）
   - 安装 MindSpore 或 PyTorch（昇腾版）

2. **模型转换**
   - 将 DeepSeek 模型转换为昇腾格式
   - 参考：[MindSpore 模型转换指南](https://www.mindspore.cn/docs/zh-CN/master/index.html)

3. **插件适配**
   - 检查插件是否依赖 CUDA
   - 修改插件代码，使用昇腾 API

4. **性能优化**
   - 使用昇腾 Profiling 工具分析性能瓶颈
   - 优化内存占用和计算效率

### 6.3 预期挑战

| 挑战 | 解决方案 |
|---|---|
| 模型转换兼容性 | 使用官方转换工具，必要时手动调整 |
| 插件 CUDA 依赖 | 逐插件检查，替换为昇腾 API |
| 性能下降 | 使用昇腾 Profiling 工具优化 |

## 七、总结

### 7.1 4090 部署经验

- DeepSeek Harness 在 4090 上运行流畅，响应延迟低
- 插件机制灵活，易于扩展
- 内存占用合理（3-4GB），适合本地部署

### 7.2 昇腾迁移建议

- 先在小规模模型上验证迁移流程
- 逐插件检查 CUDA 依赖，避免一次性大改
- 使用昇腾 Profiling 工具持续优化性能

### 7.3 后续计划

1. 在昇腾 910B 上完成 DeepSeek Harness 部署
2. 编写昇腾适配插件
3. 对比 4090 和昇腾 910B 的性能差异
4. 开源昇腾适配代码，贡献给社区

---

**作者**：CALM  
**日期**：2026-08-27  
**许可证**：MIT
