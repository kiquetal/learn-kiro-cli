# Kiro CLI Agents - Workflow Guide

This guide shows how to use custom agents with Kiro CLI using the P2P file sharing project as an example.

## What are Agents?

Agents are specialized AI assistants with specific roles and capabilities. Instead of using one general-purpose assistant, you can create agents optimized for different tasks.

## Example Agents for P2P Project

### Agent 1: Backend Developer
**Role**: Implements core networking and file transfer logic

**Configuration**: `.kiro/agents/backend-dev.json`
```json
{
  "name": "backend-dev",
  "description": "Backend developer specializing in networking and file operations",
  "instructions": "You are a backend developer expert in Python networking, socket programming, and file I/O. Focus on performance, error handling, and reliability.",
  "resources": [
    "file://.kiro/steering/**/*.md",
    "file://spec.md"
  ],
  "tools": ["code", "fs_read", "fs_write", "execute_bash"]
}
```

**Use cases**:
- Implement Peer class
- Create UDP discovery service
- Build TCP file transfer
- Handle network errors

### Agent 2: CLI Developer
**Role**: Builds user interface and commands

**Configuration**: `.kiro/agents/cli-dev.json`
```json
{
  "name": "cli-dev",
  "description": "CLI developer specializing in user experience and command design",
  "instructions": "You are a CLI developer expert in Click framework, user experience, and command-line interfaces. Focus on clear help text, input validation, and user-friendly error messages.",
  "resources": [
    "file://.kiro/steering/**/*.md",
    "file://spec.md"
  ],
  "tools": ["code", "fs_read", "fs_write", "execute_bash"]
}
```

**Use cases**:
- Create CLI commands
- Add progress bars
- Format output
- Handle user input

---

## Recommended Workflow

### Phase 1: Project Setup
```bash
# 1. Create project structure
mkdir -p p2p-share/{src,tests,.kiro/{steering,agents}}
cd p2p-share

# 2. Create steering files
touch .kiro/steering/{product.md,tech.md,structure.md}

# 3. Create spec.md
touch spec.md

# 4. Create agent configurations
touch .kiro/agents/{backend-dev.json,cli-dev.json}
```

### Phase 2: Define Context
**Fill in steering files** (see README.md for examples)
- product.md - What you're building
- tech.md - Technology choices
- structure.md - File organization

**Write spec.md** with technical details:
- Architecture
- Data structures
- Protocol definitions

### Phase 3: Development with Agents

#### Using Backend Developer Agent
```bash
kiro-cli chat --agent backend-dev
```

**Session example**:
```
You: "Implement the Peer class from spec.md"
Backend-Dev: [Creates src/peer.py with UUID, networking logic]

You: "Create the UDP discovery service"
Backend-Dev: [Creates src/discovery.py with broadcast/listen]

You: "Add the TCP file transfer service"
Backend-Dev: [Creates src/fileservice.py with transfer logic]

You: "Add error handling for network timeouts"
Backend-Dev: [Updates code with retry logic and timeouts]
```

#### Using CLI Developer Agent
```bash
kiro-cli chat --agent cli-dev
```

**Session example**:
```
You: "Create the CLI commands from spec.md"
CLI-Dev: [Creates src/cli.py with Click commands]

You: "Add a progress bar for file downloads"
CLI-Dev: [Adds progress bar with percentage and speed]

You: "Improve the help text for the download command"
CLI-Dev: [Updates help text with examples and descriptions]

You: "Add color to the output"
CLI-Dev: [Adds colorized output for success/error/info]
```

### Phase 4: Integration
**Switch back to default agent** for integration work:
```bash
kiro-cli chat
```

```
You: "Integrate the CLI with the backend services"
Kiro: [Connects cli.py to peer.py, discovery.py, fileservice.py]

You: "Run the application and test peer discovery"
Kiro: [Executes and shows results]
```

---

## Workflow Patterns

### Pattern 1: Sequential Development
Use different agents for different phases:

```
1. Backend-Dev → Core logic (peer, discovery, file transfer)
2. CLI-Dev → User interface (commands, output, help)
3. Default → Integration and testing
```

### Pattern 2: Parallel Development with Subagents
Use subagents to work on multiple components simultaneously:

```bash
kiro-cli chat
```

```
You: "Spawn backend-dev agent to implement the file transfer service 
     while cli-dev agent creates the CLI commands"

Kiro: [Spawns two subagents working in parallel]
      [Backend-dev creates fileservice.py]
      [CLI-dev creates cli.py]
```

### Pattern 3: Specialized Reviews
Use agents to review each other's work:

```
# Backend-dev creates code
kiro-cli chat --agent backend-dev
You: "Implement the discovery service"

# CLI-dev reviews for usability
kiro-cli chat --agent cli-dev
You: "Review src/discovery.py and suggest UX improvements"
```

---

## Agent Best Practices

### 1. Keep Agents Focused
✅ Good: "backend-dev" for networking, "cli-dev" for UI
❌ Bad: "full-stack-dev" that does everything

### 2. Share Context via Steering
All agents should reference steering files:
```json
"resources": ["file://.kiro/steering/**/*.md"]
```

### 3. Use Clear Instructions
Be specific about the agent's expertise:
```json
"instructions": "Expert in Python socket programming, UDP/TCP protocols, 
                 and concurrent networking. Focus on reliability and 
                 error handling."
```

### 4. Limit Tools
Only include tools the agent needs:
```json
// Backend dev doesn't need web_search
"tools": ["code", "fs_read", "fs_write", "execute_bash"]
```

### 5. Name Agents Clearly
Use role-based names:
- `backend-dev` not `agent1`
- `cli-dev` not `ui-guy`
- `test-engineer` not `tester`

---

## Complete Example: Building P2P File Share

### Step 1: Setup (5 minutes)
```bash
mkdir p2p-share && cd p2p-share
mkdir -p .kiro/{steering,agents} src tests

# Create steering files
cat > .kiro/steering/product.md << 'EOF'
# Product
P2P file sharing for developers on local networks.
EOF

cat > .kiro/steering/tech.md << 'EOF'
# Tech Stack
- Python 3.9+
- socket, json (stdlib)
- click (CLI)
EOF

cat > .kiro/steering/structure.md << 'EOF'
# Structure
src/
├── peer.py
├── discovery.py
├── fileservice.py
└── cli.py
EOF

# Create spec.md
cat > spec.md << 'EOF'
# Specification
## Architecture
- Discovery: UDP port 5000
- Transfer: TCP port 5001
## Protocol
{"type": "announce", "peer_id": "uuid", "port": 5001}
EOF
```

### Step 2: Create Agents (2 minutes)
```bash
# Backend developer agent
cat > .kiro/agents/backend-dev.json << 'EOF'
{
  "name": "backend-dev",
  "description": "Backend networking specialist",
  "instructions": "Expert in Python networking and file I/O",
  "resources": ["file://.kiro/steering/**/*.md", "file://spec.md"],
  "tools": ["code", "fs_read", "fs_write", "execute_bash"]
}
EOF

# CLI developer agent
cat > .kiro/agents/cli-dev.json << 'EOF'
{
  "name": "cli-dev",
  "description": "CLI and UX specialist",
  "instructions": "Expert in Click framework and user experience",
  "resources": ["file://.kiro/steering/**/*.md", "file://spec.md"],
  "tools": ["code", "fs_read", "fs_write", "execute_bash"]
}
EOF
```

### Step 3: Build Backend (15 minutes)
```bash
kiro-cli chat --agent backend-dev
```

```
You: Implement the Peer class
You: Create the UDP discovery service
You: Add the TCP file transfer service
You: Add error handling and logging
```

### Step 4: Build CLI (10 minutes)
```bash
kiro-cli chat --agent cli-dev
```

```
You: Create CLI commands (start, list, download)
You: Add progress bars for downloads
You: Add colorized output
You: Improve help text
```

### Step 5: Integration (5 minutes)
```bash
kiro-cli chat
```

```
You: Integrate CLI with backend services
You: Run the application and test
You: Fix any integration issues
```

**Total time**: ~40 minutes for a working P2P file sharing app!

---

## Managing Agents

### List Available Agents
```bash
kiro-cli agent list
```

### Start Chat with Specific Agent
```bash
kiro-cli chat --agent backend-dev
kiro-cli chat --agent cli-dev
```

### Switch Agents Mid-Session
```
You: "/agent backend-dev"
```

### Use Default Agent
```bash
kiro-cli chat
# No --agent flag = default agent
```

---

## When to Use Agents vs Default

### Use Custom Agents When:
- You need specialized expertise (networking, UI, testing)
- Working on a specific component
- Want consistent patterns for a domain
- Team members have different roles

### Use Default Agent When:
- Starting a new project
- Doing integration work
- General questions
- Quick prototypes
- Learning Kiro CLI

---

## Advanced: Agent Specializations

### Test Engineer Agent
```json
{
  "name": "test-engineer",
  "description": "Testing and quality assurance specialist",
  "instructions": "Expert in pytest, mocking, and test-driven development. Write comprehensive unit and integration tests.",
  "resources": ["file://.kiro/steering/**/*.md"],
  "tools": ["code", "fs_read", "fs_write", "execute_bash"]
}
```

### DevOps Agent
```json
{
  "name": "devops",
  "description": "Deployment and infrastructure specialist",
  "instructions": "Expert in Docker, CI/CD, and deployment automation. Focus on reliability and monitoring.",
  "resources": ["file://.kiro/steering/**/*.md"],
  "tools": ["code", "fs_read", "fs_write", "execute_bash"]
}
```

### Documentation Agent
```json
{
  "name": "tech-writer",
  "description": "Technical documentation specialist",
  "instructions": "Expert in clear technical writing, API documentation, and user guides. Focus on clarity and examples.",
  "resources": ["file://.kiro/steering/**/*.md", "file://src/**/*.py"],
  "tools": ["code", "fs_read", "fs_write"]
}
```

---

## Summary

**Agents = Specialized AI assistants for different roles**

**Workflow**:
1. Setup project structure
2. Create steering files (context)
3. Define agents (roles)
4. Use agents for specialized work
5. Integrate with default agent

**Benefits**:
- Faster development
- Consistent patterns
- Better code quality
- Clear separation of concerns
- Team-like collaboration

**Start simple**: Use default agent first, add custom agents as needed.
