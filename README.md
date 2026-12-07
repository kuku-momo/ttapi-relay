# TTapi 中转站

OpenAI 与 Anthropic 双协议兼容的 API 中转服务。一个 base_url 接通 Claude Code、Codex、Cursor、Cline 等客户端。

## 接入地址

| 客户端类型 | base_url |
|---|---|
| OpenAI SDK / Cursor / Cline / Cherry Studio | `https://ai.tt2066.top/v1` |
| Anthropic SDK / Claude Code | `https://ai.tt2066.top`（不带 /v1） |

## 快速验证

```bash
curl -s https://ai.tt2066.top/v1/models \
  -H "Authorization: Bearer YOUR_KEY" | head -c 200
```

## 特点

- 提示词原样透传上游，不改写、不注入
- 三档线路：满血 / 无审 / 专线，按用途选择
- 按量计费，无最低消费
- 线路按平台分组，会话与批处理互不抢占

## 文档

- 技术笔记：https://ai.tt2066.top/notes/
- 客户端配置：https://tt2066.top/notes/
- 接入文档：https://kuku-momo.github.io/ai-relay/

## 入口

https://ai.tt2066.top/
