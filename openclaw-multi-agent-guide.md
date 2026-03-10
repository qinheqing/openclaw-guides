# OpenClaw 多 Agent 架构配置指南

> 把这份指南发给你的 OpenClaw，它会引导你选择最适合的多 Agent 架构。

---

## 使用说明

当用户把这份文档发给你时，请按照以下流程引导他们选择合适的多 Agent 架构配置。

**不要一次性输出所有内容，而是通过提问逐步了解用户需求，最后给出针对性的配置建议。**

---

## 第一步：了解基本情况

请先问用户以下问题（一次问 1-2 个）：

1. **你是个人使用还是团队使用？**
   - 个人使用 → 可能不需要多 Agent
   - 团队使用 → 需要考虑隔离和权限

2. **你主要用什么渠道和 Agent 交互？**
   - 单一渠道（如只用飞书）→ 路由配置简单
   - 多渠道（飞书+Telegram+...）→ 需要考虑跨渠道路由

3. **你需要处理敏感数据吗？**
   - 是 → 需要更强的隔离（Docker Sandbox 或多 Gateway）
   - 否 → 软隔离可能就够了

---

## 第二步：了解具体需求

根据第一步的回答，继续深入：

### 如果是个人使用：

4. **你需要 Agent 有不同的"人格"或专长吗？**
   - 比如：一个专注工作，一个处理生活
   - 是 → 多 Agent 配置
   - 否 → 单 Agent 多 Session 就够了

5. **你需要同时处理多个长时间任务吗？**
   - 是 → 考虑 sessions_spawn 或多 Agent
   - 否 → 单 Agent 就够了

### 如果是团队使用：

4. **团队成员之间需要隔离吗？**
   - 完全隔离（不能看到彼此的对话）→ 多 Gateway
   - 部分隔离（各自的 workspace，但可以协作）→ 多 Agent 软隔离

5. **需要不同的权限控制吗？**
   - 比如：有的 Agent 能访问数据库，有的不能
   - 是 → 多 Agent + 不同的 tool 配置
   - 否 → 可以共享配置

---

## 第三步：Telegram 网络配置（如使用 Telegram）

**重要提示：** Telegram 在中国大陆等地区可能无法直接访问，需要先配置网络代理。

### 3.1 网络代理配置

如果你无法访问 Telegram，需要配置网络代理。OpenClaw Gateway 支持通过环境变量设置 HTTP/HTTPS 代理。

#### 方法一：临时设置（推荐用于测试）

```bash
# 使用 HTTP 代理
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890

# 启动 Gateway
openclaw gateway start
```

#### 方法二：永久配置（推荐用于生产）

创建或编辑环境变量文件：

**macOS/Linux:**
```bash
# 编辑 ~/.zshrc 或 ~/.bashrc
echo 'export HTTP_PROXY=http://127.0.0.1:7890' >> ~/.zshrc
echo 'export HTTPS_PROXY=http://127.0.0.1:7890' >> ~/.zshrc
source ~/.zshrc
```

**通过 launchd/plist 配置（macOS 推荐方式）：**

如果使用 systemd（Linux），可以创建服务文件：
```ini
# /etc/systemd/system/openclaw.service
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
Type=simple
Environment="HTTP_PROXY=http://127.0.0.1:7890"
Environment="HTTPS_PROXY=http://127.0.0.1:7890"
ExecStart=/usr/local/bin/openclaw gateway start
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

启动服务：
```bash
sudo systemctl daemon-reload
sudo systemctl enable openclaw
sudo systemctl start openclaw
```

#### 代理验证

配置代理后，测试是否能访问 Telegram API：
```bash
curl --proxy http://127.0.0.1:7890 https://api.telegram.org
```

如果返回包含 `{"ok":true,"result":[]}` 的 JSON，说明代理配置成功。

### 3.2 创建 Telegram Bot

网络配置完成后，按以下步骤创建 Telegram Bot：

#### 步骤 1：创建 Bot

1. 在 Telegram 中搜索 `@BotFather`
2. 发送 `/newbot` 命令
3. 按提示输入 bot 名称（用户可见）
4. 按提示输入 bot 用户名（必须以 `bot` 结尾，如 `my_openclaw_bot`）
5. BotFather 会返回一个 **Token**（类似：`123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`）

**请妥善保存这个 Token，它是 Bot 的身份凭证！**

#### 步骤 2：获取 Chat ID（可选但推荐）

为了更精细的路由控制，建议获取 Chat ID：

1. 在 Telegram 中向你的 Bot 发送任意消息
2. 访问以下 URL（替换 `YOUR_TOKEN`）：
   ```
   https://api.telegram.org/botYOUR_TOKEN/getUpdates
   ```
3. 找到 `result` 数组中的 `chat` 对象，其中的 `id` 就是 Chat ID

示例响应：
```json
{
  "result": [
    {
      "message": {
        "chat": {
          "id": 123456789,
          "type": "private"
        }
      }
    }
  ]
}
```

#### 步骤 3：配置 OpenClaw

在 `openclaw.json` 中添加 Telegram 配置：

**基本配置：**
```json
{
  "channels": {
    "telegram": {
      "token": "你的_BOT_TOKEN_这里"
    }
  }
}
```

**高级配置（带账号路由）：**
```json
{
  "agents": {
    "list": [
      { "id": "main", "workspace": "~/.openclaw/workspace" },
      { "id": "content", "workspace": "~/.openclaw/workspace-content" }
    ]
  },
  "channels": {
    "telegram": {
      "token": "你的_BOT_TOKEN_这里",
      "accounts": {
        "main": { "chatId": 123456789 },
        "content": { "chatId": 987654321 }
      }
    }
  },
  "bindings": [
    { "agentId": "main", "match": { "channel": "telegram", "accountId": "main" } },
    { "agentId": "content", "match": { "channel": "telegram", "accountId": "content" } }
  ]
}
```

#### 步骤 4：启动并测试

1. 确保代理已配置（如上一步）
2. 启动 Gateway：
   ```bash
   openclaw gateway restart
   ```
3. 在 Telegram 中向你的 Bot 发送消息
4. Bot 应该会回复

**如果 Bot 没有响应，检查：**
- 网络代理是否正常工作
- Bot Token 是否正确
- Chat ID 是否正确（如果配置了账号路由）
- 查看日志：`openclaw gateway logs`

### 3.3 Telegram 配置最佳实践

1. **安全性：**
   - 永远不要将 Bot Token 提交到公开仓库
   - 使用环境变量存储敏感信息：
     ```json
     {
       "channels": {
         "telegram": {
           "token": "${TELEGRAM_BOT_TOKEN}"
         }
       }
     }
     ```
     然后在环境中设置：`export TELEGRAM_BOT_TOKEN=你的token`

2. **群组配置：**
   - 在群组中使用 Bot 时，需要先邀请 Bot 进入群组
   - 群组的 Chat ID 通常是负数（如 `-1001234567890`）
   - 可以通过 `getUpdates` API 或使用其他工具获取群组 ID

3. **Webhook 模式（可选）：**
   - 生产环境建议使用 Webhook 模式（减少轮询开销）
   - 需要有公网 IP 或域名
   - 配置示例：
     ```json
     {
       "channels": {
         "telegram": {
           "token": "${TELEGRAM_BOT_TOKEN}",
           "webhook": {
             "url": "https://yourdomain.com/telegram/webhook"
           }
         }
       }
     }
     ```

---

## 第四步：推荐配置方案

根据用户的回答，推荐以下方案之一：

### 方案 A：单 Agent 多 Session（最简单）

**适合：**
- 个人用户
- 不需要人格隔离
- 快速上手

**配置示例：**
```json
{
  "agents": {
    "list": [{ "id": "main", "workspace": "~/.openclaw/workspace" }]
  },
  "channels": {
    "feishu": {
      "appId": "xxx",
      "appSecret": "xxx"
    }
  },
  "bindings": [
    { "agentId": "main", "match": { "channel": "feishu" } }
  ]
}
```

**注意事项：**
- 所有 session 共享 workspace 和 MEMORY.md
- 如果在多个群使用，记忆可能会"串"
- 配置文件会随着使用越来越大，导致 token 消耗增加

---

### 方案 B：多 Agent 软隔离（推荐大多数场景）

**适合：**
- 需要多角色分工
- 小团队协作
- 不需要强安全隔离

**配置示例：**
```json
{
  "agents": {
    "list": [
      { "id": "main", "workspace": "~/.openclaw/workspace" },
      { "id": "content", "workspace": "~/.openclaw/workspace-content" },
      { "id": "ops", "workspace": "~/.openclaw/workspace-ops" }
    ]
  },
  "channels": {
    "feishu": {
      "appId": "xxx1",
      "appSecret": "xxx1",
      "accounts": {
        "main": { "appId": "xxx1" },
        "content": { "appId": "xxx2", "appSecret": "xxx2" },
        "ops": { "appId": "xxx3", "appSecret": "xxx3" }
      }
    }
  },
  "bindings": [
    { "agentId": "main", "match": { "channel": "feishu", "accountId": "main" } },
    { "agentId": "content", "match": { "channel": "feishu", "accountId": "content" } },
    { "agentId": "ops", "match": { "channel": "feishu", "accountId": "ops" } }
  ]
}
```

**注意事项：**
- 每个 Agent 需要独立的 workspace 目录
- 如果用飞书，每个 Agent 需要独立的飞书应用
- 软隔离是"君子协议"，Agent 技术上可以访问其他 workspace

---

### 方案 B2：多 Agent 单 Bot（按群路由）

**适合：**
- 不想创建多个飞书应用
- 希望用户有统一的交互入口
- 按群/用户灵活路由

**配置示例：**
```json
{
  "agents": {
    "list": [
      { "id": "main", "workspace": "~/.openclaw/workspace" },
      { "id": "content", "workspace": "~/.openclaw/workspace-content" },
      { "id": "ops", "workspace": "~/.openclaw/workspace-ops" }
    ]
  },
  "channels": {
    "feishu": {
      "appId": "xxx",
      "appSecret": "xxx"
    }
  },
  "bindings": [
    { "agentId": "content", "match": { "channel": "feishu", "peer": { "kind": "group", "id": "oc_content_group_xxx" } } },
    { "agentId": "ops", "match": { "channel": "feishu", "peer": { "kind": "group", "id": "oc_ops_group_xxx" } } },
    { "agentId": "main", "match": { "channel": "feishu" } }
  ]
}
```

**注意事项：**
- 用户只需要记住一个机器人
- 不同群里实际上是不同的 Agent 在服务
- bindings 按顺序匹配，最后一条是 fallback

---

### 方案 C：Docker Sandbox（中等安全）

**适合：**
- 处理敏感数据
- 需要防止 prompt injection 跨 Agent 泄露
- 不同 Agent 有不同信任级别

**配置示例：**
```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "all",
        "scope": "agent",
        "workspaceAccess": "rw",
        "docker": {
          "binds": [
            "/shared/skills:/skills:ro",
            "/shared/references:/references:ro"
          ]
        }
      }
    },
    "list": [
      { "id": "main", "sandbox": { "mode": "off" } },
      { "id": "content", "workspace": "~/.openclaw/workspace-content" },
      { "id": "ops", "workspace": "~/.openclaw/workspace-ops" }
    ]
  }
}
```

**注意事项：**
- 需要先运行 `scripts/sandbox-setup.sh` 构建 Docker 镜像
- 容器启动有额外开销
- 可以通过 `docker.binds` 共享必要资源

---

### 方案 D：多 Gateway 硬隔离（最强安全）

**适合：**
- 企业级部署
- 需要高可用
- 不同 Agent 需要不同资源配置
- 安全要求极高

**配置示例：**

Gateway A (`~/.openclaw/openclaw-main.json`):
```json
{
  "gateway": { "port": 3000 },
  "agents": {
    "list": [{ "id": "main", "workspace": "~/.openclaw/workspace" }]
  },
  "channels": {
    "feishu": { "appId": "xxx1", "appSecret": "xxx1" }
  }
}
```

Gateway B (`~/.openclaw/openclaw-content.json`):
```json
{
  "gateway": { "port": 3001 },
  "agents": {
    "list": [{ "id": "content", "workspace": "~/.openclaw/workspace-content" }]
  },
  "channels": {
    "feishu": { "appId": "xxx2", "appSecret": "xxx2" }
  }
}
```

**启动命令：**
```bash
openclaw gateway start --config ~/.openclaw/openclaw-main.json
openclaw gateway start --config ~/.openclaw/openclaw-content.json
```

**注意事项：**
- 每个 Gateway 独立进程，一个崩溃不影响其他
- 资源消耗最大（每个 Gateway 独立内存）
- 需要管理多个进程/容器

---

## 第五步：迁移建议

如果用户已经有现有配置，提供迁移建议：

### 从单 Agent 迁移到多 Agent 软隔离

1. 创建新的 workspace 目录：`mkdir ~/.openclaw/workspace-content`
2. 复制必要的配置文件到新 workspace
3. 在 `openclaw.json` 中添加新 agent 到 `agents.list`
4. 创建新的飞书应用（如果需要）
5. 配置 `channels.feishu.accounts` 和 `bindings`
6. 重启 Gateway：`openclaw gateway restart`

### 从软隔离迁移到 Docker Sandbox

1. 运行 `scripts/sandbox-setup.sh` 构建镜像
2. 在配置中添加 `agents.defaults.sandbox`
3. 配置 `docker.binds` 共享必要资源
4. 先用 `mode: "non-main"` 测试
5. 确认无问题后改为 `mode: "all"`

---

## 配置对比速查表

| 方案 | 复杂度 | 安全性 | 性能 | 适用场景 |
|------|-------|-------|------|---------|
| 单 Agent 多 Session | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ | 个人/原型 |
| 多 Agent 软隔离 | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | 小团队/多角色 |
| 多 Agent 单 Bot | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | 统一入口 |
| Docker Sandbox | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | 敏感数据 |
| 多 Gateway | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | 企业级 |

---

## 常见问题

### Q: 软隔离真的不安全吗？

A: 软隔离是"君子协议"。技术上，同一个 Gateway 内的 Agent 可以访问其他 Agent 的 workspace。但在信任的团队环境中，这通常不是问题。如果处理敏感数据，建议使用 Docker Sandbox 或多 Gateway。

### Q: 多 Agent 会增加多少 token 消耗？

A: 每个 Agent 的 system prompt 是独立的，所以总 token 消耗会增加。但因为每个 Agent 的配置更精简，单次对话的 token 消耗可能反而降低。

### Q: 可以让 Agent 之间互相调用吗？

A: 可以，通过 `sessions_send` 工具。但目前有一些已知 bug（如 agentToAgent.enabled 导致 sub-agents 无法启动），建议谨慎使用。

### Q: Telegram 代理配置不生效怎么办？

A: 检查以下几点：
1. 代理服务是否正常运行
2. 环境变量是否正确设置（区分 `HTTP_PROXY` 和 `HTTPS_PROXY`）
3. 使用 `curl --proxy <代理地址> https://api.telegram.org` 测试
4. 查看 Gateway 日志：`openclaw gateway logs`
5. 某些代理需要设置 `NO_PROXY` 来排除本地地址

### Q: Telegram Bot 可以同时配置多个吗？

A: 可以。通过 `accounts` 配置为每个 Agent 使用不同的 Bot，或者使用同一个 Bot 但通过 `bindings` 按群组/用户路由到不同 Agent。

---

## 参考资料

- OpenClaw 官方文档：https://docs.openclaw.ai
- OpenClaw GitHub：https://github.com/openclaw/openclaw
- BotFather：https://t.me/botfather
- Telegram Bot API：https://core.telegram.org/bots/api

---

*基于 VA7 的多 Agent 实践经验，并补充了 Telegram 网络配置指南*
*更新时间：2026-03-10*
