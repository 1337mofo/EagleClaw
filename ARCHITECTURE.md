# EagleClaw Architecture
**Last Updated:** 2026-02-18  
**Purpose:** Complete technical architecture documentation for Eagle family AI backbone

---

## System Overview

**EagleClaw** is a self-hosted AI gateway that connects:
- Multiple AI models (Claude, local models, etc.)
- Multiple communication channels (Telegram, email, etc.)
- Custom skills and workflows
- Long-term memory and context
- Family-specific integrations

```
┌─────────────────────────────────────────────────────────┐
│                      EagleClaw Gateway                   │
│  (Central hub - manages everything)                      │
└─────────────────────────────────────────────────────────┘
           │           │            │            │
     ┌─────▼────┐ ┌───▼────┐ ┌────▼────┐ ┌────▼─────┐
     │  Models  │ │Channels│ │ Skills  │ │  Memory  │
     │          │ │        │ │         │ │          │
     │ Claude   │ │Telegram│ │Sourcing │ │ Files    │
     │ Deepseek │ │ Email  │ │Finance  │ │ Vector   │
     │ Local    │ │ SMS    │ │Custom   │ │ Context  │
     └──────────┘ └────────┘ └─────────┘ └──────────┘
```

---

## Core Components

### 1. Gateway (`src/gateway/`)

**What it does:** Central server that coordinates everything

**Key files:**
- `src/gateway/server.ts` - HTTP/WebSocket server
- `src/gateway/agent-runtime.ts` - Manages AI agents
- `src/gateway/config.ts` - Configuration management
- `src/gateway/cron.ts` - Scheduled tasks
- `src/gateway/session-manager.ts` - Conversation state

**How it works:**
1. Receives requests from channels (Telegram, etc.)
2. Routes to appropriate agent
3. Agent calls AI model (Claude, etc.)
4. Response sent back through channel
5. Everything logged and stored in memory

### 2. Agents (`src/agent/`)

**What they are:** Individual AI instances with specific roles

**Key files:**
- `src/agent/agent.ts` - Base agent class
- `src/agent/prompts/` - System prompts for different agent types
- `src/agent/tool-handler.ts` - Executes tools (file operations, etc.)

**Agent Types:**
- `main` - General purpose (Nova)
- `isolated` - For sub-tasks
- Custom agents (eagle-sourcing, eagle-finance, etc.)

**Agent Lifecycle:**
1. User sends message
2. Gateway creates/resumes agent session
3. Agent processes with AI model
4. Agent can call tools (read files, run commands, etc.)
5. Agent sends response
6. Session saved to memory

### 3. Models (`src/models/`)

**What it does:** Abstracts AI provider APIs

**Key files:**
- `src/models/anthropic-client.ts` - Claude API
- `src/models/openrouter-client.ts` - OpenRouter (multiple models)
- `src/models/ollama-client.ts` - Local models

**How to add a new model:**
1. Create provider client in `src/models/`
2. Implement `ModelClient` interface
3. Register in `src/models/index.ts`
4. Add to config: `agents.defaults.models`

### 4. Channels (`src/channels/` + `extensions/`)

**What they are:** Communication integrations

**Built-in:**
- Telegram (most common)
- Command line interface

**Extensions (plugins):**
- WhatsApp (`extensions/whatsapp/`)
- Discord (`extensions/discord/`)
- Email (`extensions/email/`)
- BlueBubbles/iMessage (`extensions/bluebubbles/`)

**How channels work:**
1. Channel receives message (Telegram, etc.)
2. Channel plugin sends to Gateway
3. Gateway routes to agent
4. Agent processes and responds
5. Gateway sends response back through channel

### 5. Skills (`skills/`)

**What they are:** Custom capabilities agents can use

**Example skills:**
- `healthcheck/` - Security auditing
- `bluebubbles/` - iMessage integration
- (Eagle custom skills go here)

**How to create a skill:**
1. Create folder: `skills/your-skill/`
2. Add `SKILL.md` (instructions for agent)
3. Add scripts/tools the agent can use
4. Agent reads SKILL.md when needed

### 6. Memory (`workspace/memory/`)

**What it stores:**
- Daily conversation logs (`YYYY-MM-DD.md`)
- Long-term curated memory (`MEMORY.md`)
- Project files
- Agent state

**How memory works:**
1. Every conversation saved to daily file
2. Important info moved to `MEMORY.md`
3. Agent can search memory semantically
4. Context preserved across sessions

### 7. Tools (`src/tools/`)

**What they are:** Actions agents can take

**Built-in tools:**
- `read` - Read files
- `write` - Write files
- `exec` - Run shell commands
- `web_search` - Search internet
- `web_fetch` - Get web pages
- `browser` - Control browser
- `message` - Send messages
- `cron` - Schedule tasks

**How tools work:**
1. Agent decides to use a tool
2. Tool handler validates permission
3. Tool executes (read file, run command, etc.)
4. Result returned to agent
5. Agent continues thinking

---

## File Structure

```
eagleclaw/
├── src/                    # TypeScript source code
│   ├── gateway/           # Core gateway server
│   ├── agent/             # Agent runtime & prompts
│   ├── models/            # AI model clients
│   ├── channels/          # Channel integrations
│   ├── tools/             # Tool implementations
│   └── shared/            # Shared utilities
│
├── extensions/            # Plugin system (channels, etc.)
│   ├── telegram/         # Telegram integration
│   ├── whatsapp/         # WhatsApp integration
│   └── ...
│
├── skills/               # Custom agent capabilities
│   ├── healthcheck/     # Security auditing
│   └── ...
│
├── docs/                 # Documentation
│   ├── ARCHITECTURE.md  # This file
│   ├── API.md          # API reference
│   └── ...
│
├── dist/                 # Compiled JavaScript (build output)
│
├── openclaw.mjs          # CLI entry point
├── package.json          # Dependencies & scripts
├── tsconfig.json         # TypeScript configuration
└── README.md            # Overview
```

---

## Configuration

### Config File: `~/.eagleclaw/eagleclaw.json`

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-5-20250929",
        "fallbacks": ["anthropic/claude-haiku-4-5-20251001"]
      },
      "workspace": "~/.eagleclaw/workspace"
    }
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "..."
    }
  },
  "gateway": {
    "port": 18789,
    "mode": "local"
  }
}
```

### Environment Variables

- `ANTHROPIC_API_KEY` - Claude API access
- `OPENROUTER_API_KEY` - OpenRouter access
- `TELEGRAM_BOT_TOKEN` - Telegram bot
- `EAGLECLAW_CONFIG_PATH` - Custom config location

---

## Data Flow

### Example: User asks a question via Telegram

```
1. User → Telegram app → "What's the weather?"

2. Telegram API → EagleClaw Telegram plugin → Gateway
   POST /agent/main/message
   {message: "What's the weather?", channel: "telegram"}

3. Gateway → Agent Runtime
   - Load agent session (or create new)
   - Load memory context
   - Call AI model

4. Agent Runtime → Claude API
   POST https://api.anthropic.com/v1/messages
   {model: "claude-sonnet-4-5-20250929", ...}

5. Claude → thinks → decides to use web_search tool

6. Agent Runtime → web_search tool → Brave API
   GET https://api.search.brave.com/res/v1/web/search

7. web_search → returns results → Agent Runtime

8. Agent Runtime → Claude API (with search results)

9. Claude → generates response with weather info

10. Agent Runtime → Gateway → Telegram plugin
    Response: "Currently 75°F and sunny in Bangkok..."

11. Telegram plugin → Telegram API → User's phone
```

---

## Customization Points

### 1. Add a Custom Agent Type

**File:** `src/agent/prompts/eagle-sourcing.ts`

```typescript
export const EAGLE_SOURCING_PROMPT = `
You are Eagle Sourcing Agent - specialist in product sourcing...
`
```

**Register:** `src/agent/agent-registry.ts`

### 2. Add a Custom Skill

**Create:** `skills/eagle-finance/SKILL.md`

```markdown
# Eagle Finance Skill

When user asks about finances, you can:
- Check portfolio status
- Analyze transactions
- Generate reports

Use the scripts in this directory:
- portfolio-status.py
- transaction-analysis.py
```

### 3. Add a Custom Channel

**Create:** `extensions/signal/` (example)

Follow plugin SDK pattern from existing channels.

### 4. Add Custom Memory Features

**Modify:** `src/agent/memory-search.ts`

Add vector database, semantic search, etc.

---

## Development Workflow

### 1. Build from source

```bash
cd eagleclaw
pnpm install
pnpm build
```

### 2. Run in development

```bash
# Run gateway with hot reload
pnpm dev

# Or run CLI directly
node openclaw.mjs gateway
```

### 3. Test changes

```bash
# Unit tests
pnpm test

# Integration tests
pnpm test:e2e
```

### 4. Deploy

```bash
# Build for production
pnpm build

# Deploy (Railway, self-hosted, etc.)
git push origin production
```

---

## Security Architecture

### Authentication Layers

1. **Gateway Auth:**
   - Token-based API access
   - Optional: OAuth, API keys

2. **Channel Auth:**
   - Telegram: Bot token + chat whitelist
   - Email: IMAP/SMTP credentials

3. **Model Auth:**
   - Anthropic: API key
   - Local: No auth needed

4. **Tool Auth:**
   - File operations: Workspace restrictions
   - Shell commands: Allowlist + approval
   - Web access: Rate limiting

### Data Privacy

- **Memory files:** Local storage only
- **API keys:** Environment variables, never in code
- **Message logs:** Stored locally, encrypted at rest
- **Credentials:** Separate from config, not in git

---

## Performance Considerations

### Bottlenecks:

1. **AI Model API calls:** 1-3 seconds per response
2. **Context size:** Large conversations = slower
3. **Memory search:** Can be slow with large history

### Optimizations:

1. **Caching:** Common queries cached
2. **Streaming:** Responses stream as generated
3. **Context management:** Auto-compaction at 80%
4. **Background tasks:** Cron for heavy operations

---

## Multi-User Architecture

### Current: Single user (Nova/Steve)

### Future: Multi-user support

**Add:**
- User management system
- Per-user workspace
- Per-user memory
- Per-user permissions
- Family-wide shared memory

**File structure:**
```
~/.eagleclaw/
├── users/
│   ├── steve/         # Steve's workspace
│   ├── boots/         # Boots' workspace
│   └── family/        # Shared family data
```

---

## Deployment Architectures

### Option 1: Local (Current)

```
[Steve's PC] → EagleClaw Gateway (localhost:18789)
             → Telegram
             → Claude API
```

**Pros:** Full control, no hosting costs  
**Cons:** Must be online for Telegram to work

### Option 2: Cloud VPS

```
[Railway/Render] → EagleClaw Gateway (public)
                 → Telegram webhook
                 → Claude API
```

**Pros:** Always online, accessible anywhere  
**Cons:** Monthly hosting cost, less sovereignty

### Option 3: Hybrid

```
[Home Server] → EagleClaw Gateway (local network)
              → Tailscale VPN
              → Accessible from anywhere
              → Claude API
```

**Pros:** Best of both (sovereignty + availability)  
**Cons:** Requires home server setup

---

## Monitoring & Observability

### Metrics to Track:

- **Request volume:** Messages per day
- **Response time:** API call latency
- **Token usage:** Cost tracking
- **Error rates:** Failed requests
- **Memory growth:** Storage usage

### Logging:

- Gateway logs: `~/.eagleclaw/logs/gateway.log`
- Agent logs: `~/.eagleclaw/logs/agent-*.log`
- Error logs: `~/.eagleclaw/logs/errors.log`

### Alerts:

- Gateway down → Telegram notification
- High error rate → Email alert
- Token budget exceeded → Warning
- Disk space low → System notification

---

## Extension Points

### Where to Add Eagle-Specific Features:

1. **Custom Agents:** `src/agent/prompts/eagle-*.ts`
2. **Custom Skills:** `skills/eagle-*/`
3. **Custom Tools:** `src/tools/eagle-*.ts`
4. **Custom Channels:** `extensions/eagle-*/`
5. **Custom Memory:** `src/agent/memory/eagle-*.ts`

### Integration Points:

- **SIBYSI API:** Add as custom tool
- **Agent Directory:** Add as custom channel
- **Email systems:** Extend email channel
- **Financial systems:** Custom skill
- **Manufacturing systems:** Custom tool

---

## Future Architecture Evolution

### Phase 1 (Current): Single Agent

```
[User] → [Nova Agent] → [Claude]
```

### Phase 2: Multi-Agent

```
[User] → [Coordinator Agent]
           ├→ [Sourcing Agent]
           ├→ [Finance Agent]
           └→ [Research Agent]
```

### Phase 3: Autonomous Agents

```
[Cron] → [Auto Agent] → [Executes tasks]
                      → [Reports results]
```

### Phase 4: Agent Swarm

```
[Complex Task] → [Agent Swarm]
                   ├→ [Agent 1] → [Subtask 1]
                   ├→ [Agent 2] → [Subtask 2]
                   └→ [Agent N] → [Subtask N]
                   → [Coordinator] → [Combines results]
```

---

**🦅 EagleClaw: Built for Multi-Generational Evolution**

Next: See `CUSTOMIZATION_GUIDE.md` for how to add your own features.
