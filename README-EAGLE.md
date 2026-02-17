# EagleClaw 🦅
## Sovereign AI Gateway for the Eagle Family

**EagleClaw** is a private fork of [OpenClaw](https://github.com/openclaw/openclaw), customized for the Eagle family office infrastructure.

---

## What Is This?

EagleClaw provides **complete sovereignty** over AI infrastructure:
- ✅ **Self-hosted** - No dependencies on external services
- ✅ **Private** - Your data never leaves your control
- ✅ **Customized** - Eagle-specific features and integrations
- ✅ **Multi-generational** - Designed to run for decades

---

## Why Fork OpenClaw?

OpenClaw is excellent open-source infrastructure (MIT license). By forking:
1. **Sovereignty** - No dependency on upstream maintainer
2. **Control** - Full access to modify/extend
3. **Privacy** - Custom features remain private
4. **Legacy** - System that serves family across generations

---

## Differences from OpenClaw

### Custom Features:
- Eagle-specific AI agents and workflows
- Integration with Eagle family systems (SIBYSI, Agent Directory)
- Custom skills for family office operations
- Multi-user family configurations
- Enhanced security and privacy controls

### Infrastructure:
- Self-hosted on Eagle infrastructure
- Custom domain: eagleclaw.theaerie.ai (planned)
- Private GitHub repository
- Independent deployment and updates

---

## Installation

```bash
# Clone this repository
git clone https://github.com/1337mofo/EagleClaw.git
cd EagleClaw

# Install dependencies
pnpm install

# Build
pnpm build

# Start gateway
node openclaw.mjs gateway
```

---

## Configuration

Configuration files in `.openclaw/` directory:
- `config.yaml` - Main configuration
- `workspace/` - Agent workspace files
- `memory/` - Long-term memory storage

---

## Architecture

Same core architecture as OpenClaw:
- **Gateway** - Core server managing all operations
- **Agents** - AI instances with different models/roles
- **Channels** - Communication integrations (Telegram, etc.)
- **Skills** - Custom capabilities and workflows
- **Canvas** - Visual UI rendering system

---

## Upstream Sync

To merge updates from OpenClaw:

```bash
# Add upstream remote (one-time)
git remote add upstream https://github.com/openclaw/openclaw.git

# Fetch upstream changes
git fetch upstream

# Merge (resolve conflicts as needed)
git merge upstream/main
```

**Note:** Only merge upstream updates after review. Custom Eagle features may conflict.

---

## Support

This is **private Eagle family infrastructure**. 

**For OpenClaw documentation:** See [OpenClaw docs](https://github.com/openclaw/openclaw/tree/main/docs)

**For Eagle-specific features:** Internal family documentation

---

## License

MIT License (inherited from OpenClaw)

Copyright (c) 2025 Peter Steinberger (OpenClaw original)
Copyright (c) 2026 Steve Eagle (EagleClaw fork)

---

## Version History

**2026.2.16-eagle.1** - Initial Eagle fork
- Forked from OpenClaw 2026.2.16
- Rebranded to EagleClaw
- Prepared for Eagle-specific customizations

---

**🦅 Built for the Eagle Family - Multi-Generational AI Infrastructure**
