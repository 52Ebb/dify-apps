# Dify 多场景 AI 应用实践

基于 Dify 平台构建 3 个 AI 应用场景，深入理解生产级 AI 应用架构。

## 目录结构

```
dify-apps/
├── docker-compose.override.yml  # Dify 定制端口配置
├── scenarios/                   # 3 个场景的配置文档
│   ├── smart-customer-service.md  # 智能客服
│   ├── code-review-agent.md       # 代码 Review 助手
│   └── paper-translation.md       # 论文翻译
├── blog/
│   └── dify-architecture.md     # 技术博客
└── README.md
```

## 3 个应用场景

| 场景 | 类型 | Agent 策略 | 核心能力 |
|------|------|-----------|---------|
| 智能客服 | Chatflow + RAG | 固定工作流 | 知识库检索 + Human-in-the-Loop |
| 代码 Review | Multi-Agent | 多 Agent 协作 | Tool Calling + 分维度审查 |
| 论文翻译 | Chatflow + RAG | 固定工作流 | 术语表 RAG + 一致性检查 |

## 部署 Dify

### 1. 克隆 Dify 仓库

```bash
git clone https://github.com/langgenius/dify.git
cd dify/docker
```

### 2. 配置环境变量

在 `dify/docker/` 目录下创建 `.env` 文件：

```bash
# 用编辑器直接创建 .env，写入以下内容（按需修改密码）：
DB_PASSWORD=你的数据库密码
REDIS_PASSWORD=你的Redis密码
SECRET_KEY=你的密钥

# 模型供应商 API Key 请在 Dify 控制台 → 设置 → 模型供应商 中配置
# （Dify 不会从 .env 读取自定义的 *_API_KEY 变量，写在此处无效）

# 控制台地址（与 docker-compose.override.yml 暴露的端口一致）
CONSOLE_WEB_URL=http://localhost:3001
APP_WEB_URL=http://localhost:3001
SERVICE_API_URL=http://localhost:5001

# 文件存储（Dify 当前版本默认使用 opendal，local/STORAGE_LOCAL_PATH 已废弃）
STORAGE_TYPE=opendal
OPENDAL_SCHEME=fs
OPENDAL_FS_ROOT=storage
```

复制本项目定制的端口配置：

```bash
# 假设 dify-apps 与 dify 仓库同级；若不同级，请按实际相对路径调整
cp ../../dify-apps/docker-compose.override.yml .
```

> **安全警告**: `.env` 包含数据库密码和 API Key，**严禁提交到 Git**。Dify 官方仓库的 `.gitignore` 已忽略 `.env`，但复制的 override 文件不会覆盖此规则。每次提交前请 `git status` 确认。

### 3. 启动服务

```bash
docker compose up -d
```

### 4. 访问

- Dify 控制台: http://localhost:3001
- API 服务: http://localhost:5001

### 5. 配置模型供应商

在 Dify 控制台 → 设置 → 模型供应商:
1. 添加 DeepSeek: 填入 API Key
2. 添加 Ollama: 填入 http://host.docker.internal:11434

## 提交前安全检查

```bash
# 检查是否有敏感文件被意外跟踪
git status

# 确保 .env 在 .gitignore 中
git check-ignore .env   # 应输出 ".env"
```

## 安装 Ollama 本地模型（可选）

```bash
# Windows 需要先安装 Ollama
# 下载: https://ollama.com/download/windows

# 拉取模型
ollama pull qwen2.5:7b
```

## 对比三种 Agent 策略

通过 3 个场景的实践，对比了不同 Agent 策略的适用边界:

| 策略 | 控制力 | 灵活性 | 适用场景 | 复杂度 |
|------|--------|--------|---------|--------|
| Chatflow | 高 | 低 | 流程固定（翻译、客服） | 低 |
| Single Agent | 中 | 中 | 需要工具调用 | 中 |
| Multi-Agent | 低 | 高 | 多维度分析（代码审查） | 高 |

## 模型接入总结

本项目接入的 3 种模型:

| 模型 | 接入方式 | 用途 |
|------|---------|------|
| DeepSeek Chat | API（OpenAI 兼容） | 主力推理模型 |
| Ollama Qwen2.5 | 本地部署 | 隐私场景 / 离线使用 |
| DeepSeek Embedding | API | 知识库向量化 |
