# 场景 B：代码 Review 助手（Multi-Agent + Tool Calling）

## 场景描述

构建一个代码审查助手，自动分析 GitHub Pull Request 的代码变更，从安全性、性能、代码风格三个维度给出 Review 意见。

## 架构设计

使用 Dify 的 **Multi-Agent** 模式:
- **主 Agent（调度器）**: 接收 PR 链接，分派任务给子 Agent
- **安全检查 Agent**: 检查 SQL 注入、XSS、敏感信息泄露等
- **性能分析 Agent**: 检查 N+1 查询、不合理的循环、内存泄漏等
- **代码风格 Agent**: 检查命名规范、注释完整性、代码结构等

```
用户提交 PR 链接
       ↓
  主 Agent（调度器）
       ↓
  ┌────┼────┐
  ↓    ↓    ↓
安全  性能  风格
Agent Agent Agent
  ↓    ↓    ↓
  └────┼────┘
       ↓
  主 Agent 汇总
       ↓
  输出 Review 报告
```

## 在 Dify 中的配置步骤

### 1. 配置模型供应商

进入「设置」→「模型供应商」:
- 添加 DeepSeek（填入 API Key）
- 确认用于 Agent 的模型支持 Function Calling

### 2. 创建自定义工具

进入「工具」→「自定义工具」→「创建工具」:

#### 工具 1: fetch_pr_diff
```
名称: fetch_pr_diff
描述: 获取 GitHub Pull Request 的代码变更内容
输入参数:
  - pr_url (string, 必填): Pull Request 的 URL
API Schema: OpenAPI 3.0
端点: GET https://api.github.com/repos/{owner}/{repo}/pulls/{pr_number}
请求头:
  - Authorization: Bearer {GITHUB_TOKEN}
  - Accept: application/vnd.github.v3.diff
说明:
  - 必须使用 GET 方法（POST 会被 GitHub 返回 405 Method Not Allowed）
  - 默认端点返回 JSON 元数据，需通过 Accept: application/vnd.github.v3.diff 头获取 diff 文本
  - 或改用 GET https://api.github.com/repos/{owner}/{repo}/pulls/{pr_number}/files 获取变更文件清单
  - 实际使用时需配置 GitHub Token
```

#### 工具 2: check_security
```
名称: check_security
描述: 使用 Semgrep 规则检查代码安全问题
输入参数:
  - code_snippet (string, 必填): 需要检查的代码片段
输出: 安全问题列表
```

### 3. 创建 Multi-Agent 应用

1. 进入「工作室」→「创建应用」→ 选择「Agent」
2. Agent 模式: Function Calling

#### 主 Agent 系统提示词:

```
你是一个资深的代码审查专家，负责协调多个子 Agent 完成 Pull Request 审查。

工作流程:
1. 使用 fetch_pr_diff 获取 PR 的代码变更
2. 从三个维度分析代码:
   a. 安全性 — 检查安全漏洞（SQL注入、XSS、敏感信息泄露）
   b. 性能 — 检查性能问题（N+1查询、内存泄漏、低效算法）
   c. 代码风格 — 检查可读性和维护性（命名、注释、结构）
3. 汇总分析结果，生成结构化的 Review 报告

报告格式:
## 🔴 严重问题 (Must Fix)
- [文件名:行号] 问题描述 → 建议修改方案

## 🟡 建议优化 (Should Fix)
- [文件名:行号] 问题描述 → 建议修改方案

## 🟢 好的实践 (Nice Work)
- 值得肯定的代码片段和原因

## 📊 总结
- 安全性评分: X/10
- 性能评分: X/10
- 可维护性评分: X/10
```

#### 子 Agent 配置:

子 Agent 1 — 安全检查员:
```
你是一位应用安全专家。仔细审查代码中的安全漏洞，包括但不限于:
- SQL 注入（拼接 SQL 字符串）
- XSS 跨站脚本攻击（未转义的用户输入输出到 HTML）
- 敏感信息泄露（API Key、密码硬编码、日志打印敏感数据）
- 权限校验缺失
- 不安全的反序列化

对每个发现的问题，给出:
- 严重级别 (Critical / High / Medium / Low)
- 文件路径和行号
- 问题描述
- 修复建议（附代码示例）
```

子 Agent 2 — 性能分析师:
```
你是一位性能优化专家。审查代码中的性能问题:

关注点:
- N+1 查询问题（循环中执行数据库查询）
- 不合理的算法复杂度
- 内存泄漏风险（未关闭的连接、大对象未释放）
- 缓存机会（重复计算、可缓存的数据查询）
- 阻塞操作（同步 I/O 在异步上下文中）

对每个问题给出量化影响评估和优化建议。
```

子 Agent 3 — 代码风格审查:
```
你是一位代码规范专家。审查代码的可读性和可维护性:

关注点:
- 命名规范（变量、函数、类命名是否清晰）
- 函数复杂度（过长函数、过多参数）
- 注释质量（关键逻辑是否有注释）
- 错误处理（是否有恰当的异常处理）
- 代码重复（DRY 原则）

给出具体建议，引用业界最佳实践（如 Clean Code、重构等）。
```

### 4. 测试验证

模拟 PR 进行测试:
```python
# 测试用代码片段（包含故意的问题）
# 注：db 为示意对象，实际测试需配置数据库连接或使用 mock
db = ...  # 替换为实际的数据库连接对象

def get_user(user_id):
    query = f"SELECT * FROM users WHERE id = {user_id}"  # SQL注入风险
    result = db.execute(query)
    return result.fetchone()
```

预期输出: 安全 Agent 应检测到 SQL 注入问题。

## Agent 策略适用边界

- **适用**: 标准化代码审查、安全合规检查
- **不适用**: 依赖运行时环境的动态分析、需要业务领域知识的审查
- **局限性**: 静态分析，不能替代人工审查复杂业务逻辑
