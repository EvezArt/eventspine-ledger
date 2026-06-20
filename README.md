# EventSpine Ledger

Append-only cryptographic event sourcing ledger with SHA-256 hash chaining, ring buffer batching, and crash-proof state rehydration.

## How It Works

Every state transition emits a frozen, hash-chained event. State is reconstructed by replaying the ledger from genesis. No mutations. No deletions. No database required.

## Features

- **Cryptographic hash chaining** — SHA-256 linked list, tamper-evident
- **Ring buffer batching** — Non-blocking I/O, no stalls under load
- **File rotation** — Auto-rotates at 50MB per file
- **State rehydration** — Replay the entire ledger to recover from crash
- **Integrity verification** — Detect chain breaks instantly
- **Time-range queries** — Filter by domain, kind, timestamp

## Quick Start

```typescript
import { EventSpine } from "./index";

const spine = new EventSpine({ dataDir: "/tmp/spine-data" });
await spine.open();

spine.append("routing", "SIGNAL_UPDATE", { model: "deepseek-v4", latency: 42 });
await spine.close();
```

## License

MIT
