# Kiro CLI - Essential Files Guide

This guide shows you what files to create for Kiro CLI using a P2P file sharing project as an example.

## What is Kiro CLI?

An AI development assistant that reads your project files to understand what to build and how to build it.

## The .kiro/steering/ Directory

Steering files are **automatically loaded** in every chat. Put your project conventions here so you never have to repeat them.

**Location**:
- `.kiro/steering/` - This project only
- `~/.kiro/steering/` - All your projects

**Priority**: Project files override global files.

---

## Required Steering Files

These 3 files are automatically loaded in every chat:

### 1. `.kiro/steering/product.md`
What you're building and why:
```markdown
# Product
P2P file sharing for developers on local networks.

## Users
Developers who need quick file transfers without cloud services.

## Features
- Auto-discover peers on LAN
- Direct peer-to-peer transfers
- No central server
```

### 2. `.kiro/steering/tech.md`
Your technology choices:
```markdown
# Tech Stack
- Python 3.9+
- socket (networking)
- json (messages)
- click (CLI)

## Constraints
- Stdlib preferred
- Local network only
```

### 3. `.kiro/steering/structure.md`
File organization and naming:
```markdown
# Structure
```
src/
├── peer.py        # Peer class
├── discovery.py   # UDP discovery
├── fileservice.py # File transfers
└── cli.py         # Commands
```

## Naming
- Files: snake_case.py
- Classes: PascalCase
- Functions: snake_case
```

---

## Optional Steering Files

Add these for specific needs:

### `.kiro/steering/code-style.md`
```markdown
# Code Style
- Always use type hints
- Use descriptive error messages
- Log with context: logger.info("event", key=value)
```

### `.kiro/steering/testing.md`
```markdown
# Testing
- One test file per module: test_peer.py
- Use pytest fixtures
- Mock network calls
```

### `.kiro/steering/security.md`
```markdown
# Security
- Validate all JSON messages
- Limit file paths to shared directory
- Max file size: 1GB
```

---

## Other Important Files

### `spec.md` (Project Root)
Technical specification - what to build:
```markdown
# Specification

## Architecture
- Discovery: UDP broadcast on port 5000
- Transfer: TCP on port 5001

## Data Structures
class Peer:
    peer_id: str  # UUID
    ip: str
    port: int

## Protocol
{"type": "announce", "peer_id": "uuid", "port": 5001}
{"type": "list"}
{"type": "get", "file": "name.txt"}
```

### `tasks.md` (Optional)
Development checklist:
```markdown
# Tasks
- [ ] Implement Peer class
- [ ] Create UDP discovery
- [ ] Add file transfer
- [ ] Build CLI commands
```

## More Examples

See `AGENTS.md` for a complete guide on using custom agents with recommended workflows.

---

## References

[1] Steering - Kiro CLI Documentation - https://kiro.dev/docs/cli/steering/

---

## How to Use These Files

### 1. Setup
```bash
cd /your/project
mkdir -p .kiro/steering
# Create the 3 required files
touch .kiro/steering/product.md
touch .kiro/steering/tech.md
touch .kiro/steering/structure.md
# Create spec.md
touch spec.md
```

### 2. Start Kiro
```bash
kiro-cli chat
```

### 3. Build Your Project
```
You: "Implement the Peer class from spec.md"
Kiro: [Reads steering files + spec.md, creates src/peer.py]

You: "Add the discovery service"
Kiro: [Creates src/discovery.py following your conventions]

You: "Create CLI commands"
Kiro: [Creates src/cli.py with Click, following structure.md]
```

### 4. No Repetition Needed
```
❌ "Create a Peer class using Python 3.9+, with type hints, 
    in src/peer.py, following PascalCase..."

✅ "Create the Peer class"
   [Kiro already knows everything from steering files]
```

---

## Example Project Structure

```
p2p-share/
├── .kiro/
│   └── steering/
│       ├── product.md      # What you're building
│       ├── tech.md         # Technology choices
│       ├── structure.md    # File organization
│       ├── code-style.md   # Optional
│       └── testing.md      # Optional
├── spec.md                 # Technical specification
├── tasks.md                # Optional checklist
├── src/
│   ├── peer.py
│   ├── discovery.py
│   ├── fileservice.py
│   └── cli.py
└── tests/
```

---

## Quick Reference

**Start chat**: `kiro-cli chat`

**Initialize LSP**: `/code init` (in chat)

**Commands**:
- "Implement X from spec.md"
- "Complete the next task in tasks.md"
- "Add error handling to discovery.py"
- "Run the tests"

---
