# Kiro CLI Tutorial - Complete Guide

Learn how to effectively use Kiro CLI for software development through a P2P file sharing project example.

## What is Kiro CLI?

Kiro CLI is an AI-powered development assistant that:
- Reads and writes files in your project
- Executes commands
- Understands your codebase through LSP (Language Server Protocol)
- Maintains context across conversations
- Delegates complex tasks to specialized subagents

## The .kiro/steering/ Directory

**Steering** is Kiro's persistent knowledge system. Files in `.kiro/steering/` are automatically loaded in every chat session, so you never have to repeat your project conventions.

### Two Scopes:

**Workspace Steering** - `.kiro/steering/` in your project root
- Applies only to this project
- Project-specific patterns and standards

**Global Steering** - `~/.kiro/steering/` in your home directory  
- Applies to ALL your projects
- Personal conventions and preferences
- Team-wide standards (via MDM or shared repos)

**Priority**: Workspace steering overrides global steering when there's a conflict.

---

## Essential Steering Files

### Foundational Files (Auto-loaded)

### 1. **product.md** - Product Overview
Defines your product's purpose and goals:
```markdown
# Product Overview

## Purpose
P2P file sharing for developers who need quick transfers without cloud services.

## Target Users
- Developers working on local networks
- Teams sharing large files internally
- Users who prioritize privacy

## Key Features
- Auto-discovery on LAN
- Direct peer-to-peer transfers
- No central server required

## Business Goals
- Zero infrastructure costs
- Maximum privacy
- Simple user experience
```

### 2. **tech.md** - Technology Stack
Documents your chosen technologies:
```markdown
# Technology Stack

## Language
- Python 3.9+

## Core Libraries
- socket (stdlib) - Networking
- json (stdlib) - Serialization
- click - CLI framework
- threading (stdlib) - Concurrency

## Development Tools
- pytest - Testing
- black - Code formatting
- mypy - Type checking

## Constraints
- Stdlib preferred over external deps
- No GUI frameworks
- Local network only (no NAT traversal)
```

### 3. **structure.md** - Project Structure
Outlines file organization and conventions:
```markdown
# Project Structure

## Directory Layout
```
p2p-share/
├── .kiro/steering/     # Kiro context files
├── src/
│   ├── peer.py        # Peer class
│   ├── discovery.py   # Discovery service
│   ├── fileservice.py # File operations
│   └── cli.py         # CLI commands
├── tests/             # Unit tests
└── spec.md            # Technical spec
```

## Naming Conventions
- Files: lowercase_with_underscores.py
- Classes: PascalCase
- Functions: snake_case
- Constants: UPPER_CASE

## Import Order
1. Standard library
2. Third-party packages
3. Local modules
```

---

### Custom Steering Files

Create specialized files for specific domains:

### 4. **api-standards.md** - API Conventions
```markdown
# API Standards

## Protocol Messages
All messages use JSON format:
```json
{"type": "command", "data": {...}}
```

## Error Handling
- Network errors: Retry 3 times with exponential backoff
- Timeouts: 5 seconds for control, 30 seconds for transfers
- Always log errors with context
```

### 5. **testing-standards.md** - Testing Approach
```markdown
# Testing Standards

## Unit Tests
- One test file per module: test_peer.py
- Use pytest fixtures for setup
- Mock network calls
- Aim for 80% coverage

## Integration Tests
- Test peer discovery end-to-end
- Test file transfers between real peers
- Use temporary directories for test files
```

### 6. **code-conventions.md** - Code Style
```markdown
# Code Conventions

## Type Hints
Always use type hints:
```python
def download_file(peer: Peer, filename: str) -> bool:
    pass
```

## Error Messages
Be specific and actionable:
❌ "Error occurred"
✅ "Failed to connect to peer 192.168.1.100:5001 - connection refused"

## Logging
Use structured logging:
```python
logger.info("peer_discovered", peer_id=peer.id, ip=peer.ip)
```
```

### 7. **security-policies.md** - Security Guidelines
```markdown
# Security Policies

## Network Security
- Validate all incoming JSON messages
- Limit file paths to shared directory only
- Reject absolute paths in file requests
- Set max file size: 1GB

## Input Validation
- Sanitize all user inputs
- Validate peer IDs are valid UUIDs
- Check file names for path traversal attempts
```

---

## Additional Reference Files (Not Auto-loaded)

### **spec.md** - Technical Specification ⭐ MOST IMPORTANT
The single most important file. Defines:
- Architecture and components
- Data structures and APIs
- Protocols and formats
- Technical decisions

**Why it matters**: Kiro reads this to understand what to build and how.

**Example structure**:
```markdown
# Specification

## Architecture
- Component A: Does X
- Component B: Does Y

## Data Structures
class Peer:
    peer_id: str
    ip: str

## Protocol
{"type": "message", "data": "..."}
```

### 2. **README.md** - Project Overview
High-level description for humans and AI:
- What the project does
- How to use it
- Key features
- Setup instructions

### 3. **tasks.md** - Development Checklist
Track what needs to be built:
```markdown
# Tasks
- [ ] Implement Peer class
- [ ] Create discovery service
- [ ] Add CLI commands
```

**Usage**: "Complete the next task" or "Implement all core features from tasks.md"

### 4. **architecture.md** - System Design
Explain how components interact with diagrams and data flows.

### 5. **requirements.md** - Functional Requirements
Define what the system should do (FR) and quality attributes (NFR).

### 6. **decisions.md** - Architecture Decision Records (ADR)
Document why you made certain technical choices.

### 7. **api.md** - Interface Definitions
Document classes, methods, and CLI commands.

### 8. **constraints.md** - Limitations and Boundaries
Define what's in/out of scope, technical and business constraints.

### 9. **examples.md** - Usage Examples
Show how to use the software with real commands and outputs.

### 10. **testing.md** - Test Strategy
Define unit tests, integration tests, and test scenarios.

---

## Setting Up Steering

### For This Project (Workspace)
```bash
cd /your/project
mkdir -p .kiro/steering
# Create your steering files
touch .kiro/steering/product.md
touch .kiro/steering/tech.md
touch .kiro/steering/structure.md
```

### For All Projects (Global)
```bash
mkdir -p ~/.kiro/steering
# Create global conventions
touch ~/.kiro/steering/code-style.md
touch ~/.kiro/steering/security.md
```

### Using AGENTS.md Standard
Kiro also supports the [AGENTS.md](https://agents.md/) standard:
- Place `AGENTS.md` in project root or `~/.kiro/steering/`
- Always included automatically
- Compatible with other AI tools

---

## Code Intelligence with LSP

Enable semantic code understanding:
```bash
cd /your/project
kiro-cli chat
# In chat: /code init
```

Creates `.kiro/settings/lsp.json` for:
- Symbol search (find functions/classes)
- Go to definition
- Find references
- Rename refactoring
- Diagnostics

**Supported**: TypeScript, Python, Rust, Go, Java, Ruby, C/C++

---

## How Steering Works

### Automatic Loading
Steering files in `.kiro/steering/` are loaded in every chat:
```
You: "Create the Peer class"
Kiro: [Reads tech.md, structure.md, code-conventions.md]
      [Creates src/peer.py following your standards]
```

### No Repetition Needed
```
❌ Before: "Create a Peer class using Python 3.9+, with type hints, 
           in src/peer.py, following PascalCase naming..."

✅ With Steering: "Create the Peer class"
   [Kiro already knows all your conventions]
```

### Consistent Results
Every developer on your team gets the same code style and patterns.

---

## Best Practices

### Keep Files Focused
One domain per file:
- ✅ `api-rest-conventions.md`
- ✅ `testing-unit-patterns.md`  
- ❌ `everything.md`

### Include Context
Explain WHY, not just WHAT:
```markdown
## Use Click for CLI
We chose Click over argparse because:
- Better help text formatting
- Automatic type conversion
- Cleaner command grouping
```

### Provide Examples
Show code snippets:
```markdown
## Error Handling Pattern
```python
try:
    result = risky_operation()
except NetworkError as e:
    logger.error("network_failure", error=str(e))
    return None
```
```

### Security First
❌ Never include:
- API keys
- Passwords
- Tokens
- Sensitive data

### Maintain Regularly
- Review during sprint planning
- Update when architecture changes
- Treat like code (require reviews)

---

📁 **See `examples/context-files.md` for detailed examples of each file type with real content.**

---

## References

Content was rephrased for compliance with licensing restrictions.

[1] Steering - Kiro CLI Documentation - https://kiro.dev/docs/cli/steering/

## How to Work with Kiro CLI

### Starting a Session
```bash
cd /your/project
kiro-cli chat
```

### Basic Workflow

**1. Define your spec first**
```
You: "Create a spec.md for a P2P file sharing app"
Kiro: [Creates spec.md with architecture]
```

**2. Implement incrementally**
```
You: "Implement the Peer class from spec.md"
Kiro: [Creates peer.py with the class]

You: "Add the discovery service"
Kiro: [Creates discovery.py]
```

**3. Iterate and refine**
```
You: "The discovery timeout should be 30 seconds, not 10"
Kiro: [Updates the code]

You: "Add error handling for network failures"
Kiro: [Adds try/catch blocks]
```

### Advanced Features

#### Code Intelligence with LSP
```
You: "/code init"
Kiro: [Initializes language servers]

You: "Find all references to the send_message function"
Kiro: [Uses LSP to show all usages]

You: "Rename Peer to PeerNode everywhere"
Kiro: [Safe refactoring across files]
```

#### Using Subagents for Parallel Work
```
You: "Create unit tests for all modules while I continue development"
Kiro: [Spawns subagent to write tests in parallel]
```

#### Context Management
Kiro automatically reads:
- Files you mention by name
- Files it creates or modifies
- Command outputs
- spec.md and README.md when relevant

You can explicitly provide context:
```
You: "Read src/peer.py and refactor it to use async/await"
```

## Project Structure Best Practices

```
your-project/
├── spec.md              # Technical specification (REQUIRED)
├── README.md            # Project overview
├── .kiro/
│   └── settings/
│       └── lsp.json     # LSP config (auto-generated)
├── src/                 # Source code
├── tests/               # Tests
└── docs/                # Additional documentation
```

## Key Commands

### In Chat
- `/code init` - Initialize LSP for code intelligence
- `/model` - Check current AI model
- `/quit` - Exit chat

### CLI Commands
```bash
kiro-cli chat                    # Start chat session
kiro-cli chat --agent planner    # Use planner agent
kiro-cli agent list              # List available agents
kiro-cli settings                # Configure Kiro
kiro-cli doctor                  # Diagnose issues
```

## Tips for Effective Use

### 1. Be Specific
❌ "Make it better"
✅ "Add retry logic with 3 attempts and exponential backoff"

### 2. Reference Your Spec
❌ "Create a peer class"
✅ "Implement the Peer class as defined in spec.md"

### 3. Work Incrementally
Build one component at a time, test, then move to the next.

### 4. Use Natural Language
```
You: "The download is too slow. Can we add a progress bar?"
Kiro: [Adds progress bar with percentage and speed]
```

### 5. Leverage Code Intelligence
For large codebases, initialize LSP:
```
/code init
"Find all places where we handle network errors"
"Show me the definition of FileService"
```

## Common Workflows

### Starting a New Project
1. Create project directory
2. Write spec.md with architecture
3. Start Kiro: `kiro-cli chat`
4. Ask: "Implement the core components from spec.md"
5. Iterate on each component

### Working on Existing Code
1. Navigate to project: `cd /project`
2. Initialize LSP: `kiro-cli chat` → `/code init`
3. Ask: "Analyze the codebase and suggest improvements"
4. Make targeted changes

### Debugging
```
You: "Run the tests and fix any failures"
Kiro: [Runs tests, reads errors, fixes code]

You: "Why is the peer discovery not working?"
Kiro: [Analyzes code, identifies issue, proposes fix]
```

### Refactoring
```
You: "Extract the file transfer logic into a separate class"
Kiro: [Creates new class, updates references]

You: "Convert all callbacks to async/await"
Kiro: [Refactors code systematically]
```

## Example Session

```
$ cd p2p-share
$ kiro-cli chat

You: Create a spec.md for a simple P2P file sharing system

Kiro: [Creates spec.md with architecture, protocol, components]

You: Implement the Peer class with UUID generation

Kiro: [Creates src/peer.py with Peer class]

You: Add the UDP discovery service that broadcasts every 10 seconds

Kiro: [Creates src/discovery.py with broadcaster and listener]

You: Create a CLI with Click that has start, list, and download commands

Kiro: [Creates src/cli.py with Click commands]

You: Run the start command and show me the output

Kiro: [Executes: python src/cli.py start --share ./test]
      [Shows output and any errors]

You: The port is hardcoded. Move it to a config file

Kiro: [Creates config.json, updates code to read from it]
```

## When to Use Subagents

Subagents run in parallel with isolated context. Use them for:
- Writing tests while you develop features
- Generating documentation
- Analyzing performance in background
- Creating example code

```
You: "Spawn a subagent to write comprehensive tests for all modules"
Kiro: [Delegates to test-writing subagent]
      [You continue working on main features]
```

## Limitations to Know

- Kiro doesn't have persistent memory between sessions
- Each session starts fresh (no history from previous days)
- Large files may need to be processed in chunks
- LSP requires initialization per project

## Getting Help

```bash
kiro-cli --help           # General help
kiro-cli doctor           # Diagnose issues
kiro-cli settings         # Configure behavior
```

In chat:
```
You: "How do I enable code intelligence?"
You: "What models are available?"
You: "Show me LSP capabilities"
```

---

## This Tutorial Project

This P2P file sharing example demonstrates:
- How to structure a spec.md
- Incremental development with Kiro
- Working with multiple files
- Testing and debugging
- Refactoring and iteration

The spec.md in this directory shows a complete technical specification that Kiro can use to build the entire application.
