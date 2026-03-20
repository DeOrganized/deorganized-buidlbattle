# DeOrganized — System Architecture

This document provides a high-level overview of the DeOrganized platform architecture.

---

## Service Map

DeOrganized runs as a set of coordinated services on Railway, connected through a Django API proxy layer that keeps all service credentials server-side.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        deorganized.com                               │
│                     (Next.js 16 Frontend)                            │
│                                                                      │
│   Creator Dashboard          Admin Dashboard                         │
│   ├─ Studio                  ├─ Platform Stats                       │
│   ├─ Content Engine ←──┐     ├─ Agent Controller                     │
│   ├─ Playout Engine    │     ├─ News Production Studio               │
│   └─ Community         │     └─ User Management                      │
└────────────────────────┼─────────────────────────────────────────────┘
                         │
                    Django API
                   (Proxy Layer)
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
   ┌───────────┐  ┌────────────┐  ┌─────────────┐
   │ DAP Credit │  │   Agent    │  │   Social    │
   │  Service   │  │  Service   │  │   Agent     │
   │            │  │ (Long Elio)│  │  (Gabby)    │
   │ PostgreSQL │  │            │  │             │
   │ Hiro API   │  │ Claude AI  │  │ X API       │
   │ watcher    │  │ DALL-E 3   │  │ STX wallet  │
   └───────────┘  │ News pipe  │  │ sBTC/USDCx  │
                  └────────────┘  │ DAP client   │
                                  │ x402 client  │
         ┌────────────────┐       └─────────────┘
         │  Agent         │
         │  Controller    │
         │  (Next.js)     │
         │  DAP gateway   │
         └────────────────┘

         ┌────────────────┐
         │  DCPE Playout  │
         │  Engine        │
         │  Flask + ffmpeg│
         │  RTMP → Restream│
         └────────────────┘
```

---

## The DAP Credit Flow

The DAP economy is the payment rail connecting all platform services.

```
User deposits STX ──→ Hiro API detects transfer ──→ DAP service mints credits
                                                            │
                     ┌──────────────────────────────────────┘
                     │
                     ▼
              ┌─────────────┐
              │ DAP Balance  │
              │  (credits)   │
              └──────┬──────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
   Content Gen   DCPE Stream   Agent Ops
   (100 or 50    (per upload)  (auto-deposit
    credits)                    when low)
```

**Credit lifecycle:**
1. **Mint:** STX deposit detected → credits added to user's ledger
2. **Check:** Service verifies sufficient balance before execution
3. **Deduct:** Credits subtracted on service consumption
4. **Reward:** Platform actions (signup, follows) mint bonus credits

---

## Content Generation Pipeline

```
RSS feeds ──→ Claude Haiku ──→ Story ranking ──→ Narrative thesis
                                                       │
                                                       ▼
                                              Claude Haiku generates:
                                              ├─ Full article
                                              ├─ 7-tweet X thread
                                              └─ DALL-E 3 thumbnail
                                                       │
                                                       ▼
                                              Stored as content package
                                              (date-keyed, versioned)
                                                       │
                                          ┌────────────┼────────────┐
                                          │            │            │
                                          ▼            ▼            ▼
                                     Creator UI    Admin review   Social agent
                                     (view/copy)   (approve/     (auto-post
                                                    reject)       to X)
```

**Operator guidance** flows as an editorial constraint into the thesis generation step, giving human editorial control over AI-generated content without requiring manual writing.

---

## Autonomous Agent Architecture

Each agent follows a consistent specification:

| Component | Purpose |
|-----------|---------|
| Identity | Stable agent ID, wallet addresses, role definition |
| Mission | Defined scope of what the agent does and refuses to do |
| Skills | Domain-specific behavioral context loaded into prompts |
| Memory | Persistent conversation logs and structured knowledge |
| Heartbeat | Liveness reporting for monitoring |
| API | HTTP control surface for status, triggers, and interaction |
| Wallet | Stacks + Bitcoin wallets for on-chain identity and payments |
| Permissions | Scoped access — spending caps, rate limits, approval gates |

### Long Elio
- **Role:** Infrastructure agent, AIBTC network participant
- **Capabilities:** Chat, memory, network relationship building, content pipeline management
- **Wallets:** BTC (SegWit) + STX on mainnet

### Gabby (Social Agent)
- **Role:** Autonomous content distribution, community engagement
- **Capabilities:** Scheduled content cycles, X posting, STX auto-deposits, sBTC/USDCx tipping via x402
- **Wallets:** STX with sBTC and USDCx balances
- **Autonomy:** Fully autonomous — no human in the loop for routine content cycles

---

## Authentication Architecture

```
User clicks Connect Wallet
    → @stacks/connect v8: await connect()
    → Leather wallet selector appears
    → User approves
    → Frontend requests stx_signMessage
    → Message: "DeOrganized login:<address>:<nonce>"
    → User signs in wallet
    → POST /api/users/wallet-login-or-check/
        → Backend: parse signature (RSV/VRS)
        → Backend: hash message (Stacks prefix + varint + message)
        → Backend: recover signing address from signature
        → Returning user: verify against stored signing_address
        → New user: store signing_address, begin setup
    → JWT tokens issued
    → User is authenticated
```

**Key design decision:** The signing address (app-derived key) is stored separately from the Stacks address (spending key). They derive from different BIP32 paths for the same seed phrase. This is correct behavior for stacks.js message signing.

---

## DCPE Streaming Architecture

```
Google Drive (source) ──→ rclone sync ──→ /inbox/<folders>/
                                                │
                                          ffmpeg normalize
                                          (CBR 4500k, 1080p30,
                                           AAC 48kHz, MPEG-TS)
                                                │
                                          /norm_staging/ ──→ atomic swap ──→ /norm/
                                                                              │
                                                                    playlist.ffconcat
                                                                              │
                                                                    ffmpeg -stream_loop -1
                                                                              │
                                                                         RTMP push
                                                                              │
                                                                    Restream ingest
                                                                              │
                                                              Multi-platform output
                                                              (YouTube, Twitch, X, etc.)
```

**Multi-tenant model:** Each creator gets their own Railway service instance with its own volume and RTMP key. The DCPE is infrastructure, not a shared resource.

---

## Django Proxy Layer

The Django backend serves as the API gateway. All browser-to-service communication routes through Django, which injects service API keys server-side. No service credentials are ever exposed to the frontend.

This single proxy pattern connects: the DAP credit service, the agent API (Long Elio), the agent controller (DAP gateway), the social agent (Gabby), and the DCPE streaming engine — all behind authenticated Django endpoints with role-based access (creator vs admin).

---

## Infrastructure

| Service | Hosting | Persistence |
|---------|---------|-------------|
| Frontend | Railway | — |
| Django API | Railway | PostgreSQL |
| DAP Credit Service | Railway | PostgreSQL |
| Agent Service (Elio) | Railway | /data volume (memory, conversations, content) |
| Agent Controller | Railway | — |
| Social Agent (Gabby) | Railway | /data volume |
| DCPE Playout Engine | Railway | /app volume (media, playlists, manifests) |
| Media Backup | Google Drive Shared Drive | — |

All services deploy from the `main` branch. Production domain: `deorganized.com`.
