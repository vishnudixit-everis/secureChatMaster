# SecureChat — Raspberry Pi communication project

A Python client/server messaging project exploring authentication, peer lookup and direct peer-to-peer communication between Raspberry Pi terminals.

## Engineering focus

- JSON-formatted authentication and lookup messages
- Peer-to-peer TCP connection setup
- Raspberry Pi keypad interaction and passcode entry
- Privacy and encryption concepts; this is a demonstration, not a security-audited messaging system.

```mermaid
flowchart LR
    A[Terminal A] <--> S[Authentication and lookup server]
    B[Terminal B] <--> S
    A <--> B
```

## Source and demonstration

- [Original project documentation and example terminal session](./secureChatMaster/README.md)
- [Client](./secureChatMaster/client.py) · [Server](./secureChatMaster/server.py)
- [Project presentation](./secureChatMaster/Secure%20Communications%20System.pptx)
- [Dependencies](./secureChatMaster/requirement.txt)

The original documentation describes the required hardware, setup and staged requirements. It is preserved as imported; no live demo or security audit has been verified.
