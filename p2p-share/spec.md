# Specification

## Architecture
- **Discovery**: UDP broadcast on port 5000
- **Transfer**: TCP on port 5001
- **Protocol**: JSON messages

## Components
1. `Peer` - Node identity (UUID, IP, port)
2. `Discovery` - Broadcast/listen for peers
3. `FileService` - Index and serve files
4. `CLI` - User commands

## Protocol
```json
// Announce
{"type": "announce", "peer_id": "uuid", "port": 5001}

// List files
{"type": "list"}
{"type": "files", "data": [{"name": "file.txt", "size": 1024}]}

// Download
{"type": "get", "file": "file.txt"}
{"type": "data", "size": 1024}
<binary>
```
