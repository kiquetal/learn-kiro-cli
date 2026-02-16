# Context Files for Kiro CLI

These are example files you can create in your project to guide Kiro's understanding and behavior.

## 1. spec.md - Technical Specification
**Purpose**: Define the technical implementation details

```markdown
# Specification

## Architecture
- **Discovery Service**: UDP broadcast on port 5000
- **File Transfer**: TCP server on port 5001
- **Data Format**: JSON for messages, binary for files

## Data Structures
```python
class Peer:
    peer_id: str  # UUID v4
    ip: str       # IPv4 address
    port: int     # TCP port
    last_seen: datetime
```

## Protocol
### Discovery (UDP)
```json
{"type": "announce", "peer_id": "uuid", "port": 5001}
```

### File Transfer (TCP)
```json
{"type": "list"}
{"type": "files", "data": [{"name": "file.txt", "size": 1024}]}
```

## Error Handling
- Network timeout: 5 seconds
- Retry attempts: 3
- Backoff: Exponential (1s, 2s, 4s)
```

---

## 2. tasks.md - Development Checklist
**Purpose**: Track what needs to be built

```markdown
# Tasks

## Core Features
- [ ] Implement Peer class with UUID generation
- [ ] Create UDP broadcaster for peer discovery
- [ ] Create UDP listener for peer announcements
- [ ] Implement peer registry with timeout cleanup
- [ ] Build file indexer for shared directory
- [ ] Create TCP server for file requests
- [ ] Implement file download handler
- [ ] Add CLI commands (start, list, download)

## Polish
- [ ] Add progress bars for downloads
- [ ] Add logging with levels (DEBUG, INFO, ERROR)
- [ ] Handle network errors gracefully
- [ ] Add configuration file support

## Testing
- [ ] Unit tests for Peer class
- [ ] Integration tests for discovery
- [ ] End-to-end file transfer test
```

**Usage with Kiro**:
```
You: "Complete the next unchecked task"
You: "Implement all core features from tasks.md"
You: "Mark task 3 as done and start task 4"
```

---

## 3. architecture.md - System Design
**Purpose**: Explain how components interact

```markdown
# Architecture

## Component Diagram
```
┌─────────────┐
│     CLI     │
└──────┬──────┘
       │
   ┌───┴────┐
   │  Peer  │
   └───┬────┘
       │
   ┌───┴────────────┐
   │                │
┌──▼──────┐  ┌─────▼──────┐
│Discovery│  │FileService │
└─────────┘  └────────────┘
```

## Data Flow

### Peer Discovery
1. Peer starts → Generate UUID
2. Start UDP broadcaster (every 10s)
3. Start UDP listener
4. Receive announcements → Update registry
5. Clean stale peers (>30s)

### File Download
1. User: `download <peer_id> <file>`
2. CLI → Connect to peer TCP
3. Send: `{"type": "get", "file": "name"}`
4. Receive: File size + binary data
5. Write to disk with progress bar

## Threading Model
- Main thread: CLI
- Thread 1: UDP broadcaster
- Thread 2: UDP listener
- Thread 3: TCP server
- Thread pool: File transfers
```

---

## 4. requirements.md - What to Build
**Purpose**: Define functional and non-functional requirements

```markdown
# Requirements

## Functional Requirements

### FR1: Peer Discovery
- System SHALL discover peers on local network
- Discovery SHALL complete within 5 seconds
- Peers SHALL announce presence every 10 seconds
- Stale peers (>30s) SHALL be removed

### FR2: File Sharing
- Users SHALL share files from a directory
- Users SHALL list files from all peers
- Users SHALL download files from any peer
- Downloads SHALL show progress

### FR3: CLI Interface
- Command: `start --share <dir>` - Start peer
- Command: `list` - Show available files
- Command: `download <peer> <file>` - Get file

## Non-Functional Requirements

### NFR1: Performance
- File transfer at network speed (no artificial limits)
- Support files up to 1GB
- Handle 10 concurrent downloads

### NFR2: Reliability
- Graceful handling of peer disconnections
- Retry failed transfers (3 attempts)
- Validate file integrity (checksums)

### NFR3: Usability
- Clear error messages
- Progress indicators for long operations
- Colorized output for readability
```

---

## 5. api.md - Interface Definitions
**Purpose**: Document APIs and interfaces

```markdown
# API Documentation

## Peer Class

### Constructor
```python
Peer(share_dir: str, port: int = 5001)
```

### Methods
```python
def start() -> None:
    """Start peer services (discovery + file server)"""

def stop() -> None:
    """Gracefully shutdown all services"""

def get_peers() -> List[PeerInfo]:
    """Return list of discovered peers"""
```

## Discovery Service

### Methods
```python
def broadcast_presence(peer_id: str, port: int) -> None:
    """Send UDP announcement to 255.255.255.255:5000"""

def listen_for_peers(callback: Callable) -> None:
    """Listen for announcements, call callback on new peer"""
```

## File Service

### Methods
```python
def index_files(directory: str) -> List[FileInfo]:
    """Scan directory and return file metadata"""

def serve_file(filename: str) -> bytes:
    """Read and return file contents"""

def download_file(peer: PeerInfo, filename: str, dest: str) -> None:
    """Download file from peer to destination"""
```

## CLI Commands

### start
```bash
p2p start --share <directory> [--port <port>]
```

### list
```bash
p2p list [--peer <peer_id>]
```

### download
```bash
p2p download <peer_id> <filename> [--output <path>]
```
```

---

## 6. decisions.md - Architecture Decision Records
**Purpose**: Document why you made certain choices

```markdown
# Architecture Decisions

## ADR-001: Use UDP for Discovery
**Date**: 2026-02-16
**Status**: Accepted

### Context
Need to discover peers on local network without central server.

### Decision
Use UDP broadcast on port 5000 for peer announcements.

### Alternatives Considered
- mDNS/Bonjour: Too complex, platform-specific
- Central registry: Defeats P2P purpose
- TCP scanning: Too slow, intrusive

### Consequences
- Simple implementation
- Works on local network only
- May not work across VLANs
- No encryption (acceptable for LAN)

---

## ADR-002: JSON for Protocol
**Date**: 2026-02-16
**Status**: Accepted

### Context
Need message format for peer communication.

### Decision
Use JSON for all control messages.

### Alternatives Considered
- Protocol Buffers: Overkill for simple messages
- MessagePack: Less human-readable
- Plain text: Hard to extend

### Consequences
- Easy to debug (human-readable)
- Widely supported
- Slightly larger than binary formats
- Good enough for control messages
```

---

## 7. constraints.md - Limitations and Boundaries
**Purpose**: Define what's in/out of scope

```markdown
# Constraints

## Technical Constraints
- Python 3.9+ only
- Local network only (no NAT traversal)
- Files under 1GB
- No encryption in v1.0
- Single-threaded file transfers

## Business Constraints
- Must work without internet
- No external dependencies except stdlib
- CLI only (no GUI)
- Development time: 2 weeks

## Security Constraints
- No authentication in v1.0
- Trust all peers on network
- No file validation
- Accept risk of malicious peers

## Out of Scope
- NAT traversal / internet transfers
- File encryption
- User authentication
- Resume interrupted downloads
- Bandwidth throttling
```

---

## 8. glossary.md - Terms and Definitions
**Purpose**: Define domain-specific terminology

```markdown
# Glossary

## Peer
A node in the P2P network that can share and download files.

## Discovery
The process of finding other peers on the network using UDP broadcast.

## Announcement
A UDP message broadcast by peers to advertise their presence.

## Peer Registry
In-memory list of known peers with their metadata and last-seen time.

## File Index
List of files available in a peer's shared directory.

## Stale Peer
A peer that hasn't announced in >30 seconds, considered offline.

## Transfer Session
A TCP connection between two peers for file transfer.
```

---

## 9. examples.md - Usage Examples
**Purpose**: Show how to use the software

```markdown
# Usage Examples

## Basic Usage

### Start sharing files
```bash
$ p2p start --share ~/Documents
Starting peer on port 5001...
Sharing directory: /home/user/Documents
Discovered 2 peers
```

### List available files
```bash
$ p2p list
Peer: alice-laptop (192.168.1.100)
  - presentation.pdf (2.5 MB)
  - notes.txt (15 KB)

Peer: bob-desktop (192.168.1.101)
  - video.mp4 (150 MB)
  - image.png (500 KB)
```

### Download a file
```bash
$ p2p download alice-laptop presentation.pdf
Downloading from 192.168.1.100...
[████████████████████] 100% - 2.5 MB/s
Saved to: ./presentation.pdf
```

## Advanced Usage

### Custom port
```bash
$ p2p start --share ~/Files --port 6000
```

### Filter by peer
```bash
$ p2p list --peer alice-laptop
```

### Custom output location
```bash
$ p2p download bob-desktop video.mp4 --output ~/Downloads/
```
```

---

## 10. testing.md - Test Strategy
**Purpose**: Define how to test the system

```markdown
# Testing Strategy

## Unit Tests

### Peer Class
```python
def test_peer_initialization():
    peer = Peer("./shared")
    assert peer.peer_id is not None
    assert len(peer.peer_id) == 36  # UUID format

def test_peer_id_uniqueness():
    peer1 = Peer("./shared")
    peer2 = Peer("./shared")
    assert peer1.peer_id != peer2.peer_id
```

### Discovery Service
```python
def test_broadcast_message_format():
    msg = create_announcement("test-id", 5001)
    assert msg["type"] == "announce"
    assert msg["peer_id"] == "test-id"
    assert msg["port"] == 5001
```

## Integration Tests

### End-to-End Discovery
```python
def test_peer_discovery():
    peer1 = Peer("./share1")
    peer2 = Peer("./share2")
    
    peer1.start()
    peer2.start()
    
    time.sleep(2)  # Wait for discovery
    
    assert len(peer1.get_peers()) == 1
    assert len(peer2.get_peers()) == 1
```

### File Transfer
```python
def test_file_download():
    # Setup
    create_file("./share1/test.txt", "Hello World")
    peer1 = Peer("./share1")
    peer2 = Peer("./share2")
    
    peer1.start()
    peer2.start()
    time.sleep(2)
    
    # Download
    peer2.download_file(peer1.peer_id, "test.txt")
    
    # Verify
    assert os.path.exists("./share2/test.txt")
    assert read_file("./share2/test.txt") == "Hello World"
```

## Manual Tests
1. Start 3 peers on different machines
2. Verify all peers discover each other
3. Share different files from each peer
4. Download files between all peers
5. Kill one peer, verify others detect it
6. Restart peer, verify rediscovery
```

---

## How to Use These Files with Kiro

### Reference them directly:
```
You: "Implement the Peer class according to spec.md"
You: "Complete the next task in tasks.md"
You: "Follow the architecture in architecture.md"
```

### Ask Kiro to read them:
```
You: "Read spec.md and create the initial project structure"
You: "Check tasks.md and tell me what's left to do"
```

### Update them as you go:
```
You: "We decided to use TCP for discovery. Update decisions.md with ADR-003"
You: "Add a new task to tasks.md: implement file checksums"
```

### Generate them:
```
You: "Create a decisions.md file documenting why we chose Python"
You: "Generate examples.md with 5 usage scenarios"
```

## Tips

1. **Start with spec.md** - Most important file
2. **Keep files updated** - Ask Kiro to update them as the project evolves
3. **Be specific** - More detail = better results
4. **Use markdown** - Easy for both humans and AI to read
5. **Reference files** - "According to spec.md..." helps Kiro understand context
