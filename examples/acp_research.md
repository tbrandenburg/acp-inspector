# Agent Client Protocol (ACP) — Deep Messaging & Handshake Analysis

This document provides a deep, protocol-level analysis of the **Agent Client Protocol (ACP)** with validated JSON-RPC messaging examples and explicit handshake schemes.

---

## 1. Transport & Framing

ACP is transport-agnostic but requires a reliable, ordered, bidirectional stream.

### stdio Transport (Canonical)

- UTF-8 JSON
- One JSON-RPC object per line
- `stderr` reserved for logs

Example:
```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{...}}
```

---

## 2. Initialization Handshake

### Client → Agent: initialize

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "0.4",
    "clientInfo": {
      "name": "example-editor",
      "version": "1.2.3"
    },
    "capabilities": {
      "sessions": { "load": true, "list": false },
      "prompts": { "streaming": true },
      "tools": { "filesystem": true }
    }
  }
}
```

### Agent → Client: response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "0.4",
    "agentInfo": {
      "name": "acp-agent",
      "version": "0.9.0"
    },
    "capabilities": {
      "sessions": { "load": true, "list": true },
      "prompts": { "streaming": true }
    }
  }
}
```

---

## 3. Session Lifecycle

### session/new

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/new",
  "params": {
    "cwd": "/home/user/project"
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "sessionId": "sess-7f3c9a"
  }
}
```

---

## 4. Prompt Turn

### session/prompt

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/prompt",
  "params": {
    "sessionId": "sess-7f3c9a",
    "input": {
      "type": "text",
      "content": "Add rate limiting"
    }
  }
}
```

### Streaming update

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess-7f3c9a",
    "type": "progress",
    "message": "Editing login.ts"
  }
}
```

---

## 5. Tool Invocation

### Agent → Client

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tool/request",
  "params": {
    "sessionId": "sess-7f3c9a",
    "tool": "filesystem.read",
    "arguments": {
      "path": "src/login.ts"
    }
  }
}
```

### Client → Agent

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": "file contents"
  }
}
```

---

## 6. Cancellation

```json
{
  "jsonrpc": "2.0",
  "method": "$/cancel",
  "params": {
    "id": 3,
    "sessionId": "sess-7f3c9a"
  }
}
```

---

## 7. Key Invariants

1. One initialize per connection
2. All session calls require `sessionId`
3. Streaming via notifications only
4. Client owns side effects
5. Agent is decision-only

---

*Generated as a deep protocol reference for ACP.*
