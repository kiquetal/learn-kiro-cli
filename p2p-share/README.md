# Kiro CLI Tutorial - Complete Guide

Learn how to effectively use Kiro CLI for software development through a P2P file sharing project example.

## What is Kiro CLI?

Kiro CLI is an AI-powered development assistant that:
- Reads and writes files in your project
- Executes commands
- Understands your codebase through LSP (Language Server Protocol)
- Maintains context across conversations
- Delegates complex tasks to specialized subagents

## Essential Files for Kiro CLI Projects

### 1. **spec.md** - Technical Specification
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

### 3. **.kiro/settings/lsp.json** - Code Intelligence (Optional)
Enable semantic code understanding:
```bash
cd /your/project
kiro-cli chat
# In chat: /code init
```

This creates LSP configuration for:
- Symbol search (find functions/classes)
- Go to definition
- Find references
- Rename refactoring
- Diagnostics

**Supported languages**: TypeScript, Python, Rust, Go, Java, Ruby, C/C++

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
