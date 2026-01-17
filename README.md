# ModelFuse (Go)

一个 OpenAI 兼容的本地网关：把 OpenAI 协议请求转发给本地 CLI 模型（Codex CLI、Gemini CLI 或其他可执行命令），支持 SSE 流式输出，适配 AnythingLLM/Cherry Studio 等客户端。

## 特性
- OpenAI 兼容接口：`/v1/chat/completions`、`/v1/responses`、`/v1/embeddings`、`/v1/models`
- SSE 流式输出（Chat Completions 与 Responses）
- CLI 模型适配（可模板化参数、stdout 流式转发）
- API Key 鉴权（`Authorization: Bearer ...` 或 `X-API-Key`）
- 可选会话记忆与摘要（需要 `session_id`）
- 全量请求日志（request start/done）
- 支持 `stop`/`max_tokens`/`max_output_tokens`（基于粗略 token 估算）

## 快速开始

### 运行
```bash
go mod tidy
go run cmd/server/main.go -config modelfuse.config.json
```

### 编译
```bash
go build -o modelfuse cmd/server/main.go
```

### 配置
默认读取当前目录的 `modelfuse.config.json`。示例：

```json
{
  "host": "127.0.0.1",
  "port": 12434,
  "logLevel": "info",
  "apiKeys": ["sk-local-test"],
  "defaultModel": "codex-cli",
  "embeddingSize": 256,
  "models": [
    {
      "name": "codex-cli",
      "provider": "codex",
      "command": "C:\\\\Users\\\\you\\\\AppData\\\\Roaming\\\\npm\\\\codex.cmd",
      "shell": true,
      "codexModel": "gpt-5.2-codex",
      "sandbox": "workspace-write",
      "skipGitRepoCheck": true,
      "chatTemplate": "{{prompt}}",
      "streamChunkSize": 160,
      "interactive": false,
      "memoryEnabled": false
    },
    {
      "name": "gemini-cli",
      "provider": "gemini",
      "command": "gemini",
      "geminiOutputFormat": "text",
      "stripAnsi": true
    }
  ]
}
```

## OpenAI 接口

Base URL 注意事项：
- 有些客户端会自动拼 `/v1`，Base URL 填 `http://127.0.0.1:12434`
- 不会自动拼的客户端，请填 `http://127.0.0.1:12434/v1`

### Chat Completions
```bash
curl -H "Authorization: Bearer sk-local-test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"codex-cli\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}]}" \
  http://127.0.0.1:12434/v1/chat/completions
```

流式：
```bash
curl -N -H "Authorization: Bearer sk-local-test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"codex-cli\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}],\"stream\":true}" \
  http://127.0.0.1:12434/v1/chat/completions
```

### Responses
```bash
curl -H "Authorization: Bearer sk-local-test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"codex-cli\",\"input\":\"hi\"}" \
  http://127.0.0.1:12434/v1/responses
```

流式（SSE event: `response.created`/`response.output_text.delta`/`response.output_text.done`/`response.completed`）：
```bash
curl -N -H "Authorization: Bearer sk-local-test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"codex-cli\",\"input\":\"hi\",\"stream\":true}" \
  http://127.0.0.1:12434/v1/responses
```

### Embeddings
```bash
curl -H "Authorization: Bearer sk-local-test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"codex-cli\",\"input\":\"hello\"}" \
  http://127.0.0.1:12434/v1/embeddings
```

### Models
```bash
curl -H "Authorization: Bearer sk-local-test" \
  http://127.0.0.1:12434/v1/models
```

## 配置字段说明

### 顶层配置
- `host`/`port`：监听地址与端口（默认 `0.0.0.0:11434`）
- `apiKeys`：允许的 API Key 列表；或使用 `apiKey` 单个 key
- `defaultModel`：请求未指定模型时的默认模型
- `embeddingSize`：Mock embedding 的默认向量维度

### 模型配置（`models`）
- `name`：模型名（客户端使用）
- `command`/`args`：CLI 命令与参数，支持模板 `{{prompt}}`、`{{system}}`、`{{json_messages}}`
- `stdin`：`auto`/`prompt`/`json`/`none`（决定 stdin 写入内容）
- `stripAnsi`：去除 ANSI 色彩码
- `responseRegex`：正则提取输出（仅取第一个匹配）
- `streamChunkSize`：流式分块大小（按 rune）
- `timeoutMs`：执行超时
- `env`/`cwd`：环境变量与工作目录
- `shell`：是否通过系统 shell 启动
- `provider=codex` 时可用：`codexModel`、`sandbox`、`skipGitRepoCheck`
- `provider=gemini` 时可用：`geminiModel`、`geminiOutputFormat`
- 记忆相关：`memoryEnabled`、`memoryMaxMessages`、`memoryMaxTokens`、`memorySummaryKeepLast`、`memorySummaryMaxTokens`、`memoryTTLSeconds`

## 客户端设置建议
- AnythingLLM/Cherry Studio 选择 **OpenAI-compatible** 提供方
- Base URL 需要包含 `/v1`（如果客户端不自动拼）
- API Key 必填（与 `modelfuse.config.json` 一致）

## 常见问题
- `401 unauthorized`：API Key 未配置或不匹配
- 连接失败：Base URL 错误、端口不对、服务未启动
- Docker/WSL 访问不到宿主机：用 `host.docker.internal` 或宿主机局域网 IP，并把 `host` 改为 `0.0.0.0`
- 流式不吐字：底层 CLI 不换行导致，建议改为非流式或让 CLI 及时 flush

## License
MIT
