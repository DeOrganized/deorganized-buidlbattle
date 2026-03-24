# DeOrganized

**Community Infrastructure for the Narrative Economy**

Built on Bitcoin. Powered by AI. Settled through Stacks.

---

## What is DeOrganized?

DeOrganized is a live, production creator infrastructure platform built on Stacks. It connects an AI-powered content generation pipeline, autonomous on-chain agents, and a 24/7 streaming engine through a unified credit economy — the **DAP (DeOrganized Action Points)** system — funded entirely by STX deposits on mainnet.

Creators connect their Stacks wallet, deposit STX, and receive DAP credits. Those credits unlock AI-powered services: crypto news articles, X threads, and thumbnails generated in minutes. Autonomous agents run content cycles on schedule, post to social media, and tip creators using on-chain sBTC and USDCx transfers — all without human intervention.

**Everything described here is live on mainnet. Real STX deposits. Real content production. Real on-chain agent transactions.**

🌐 **Live at:** [deorganized.com](https://deorganized.com)

---

## Platform Components

### DAP Credit Economy
Off-chain credit ledger backed by on-chain STX deposits. Creators deposit STX to a platform address with a unique memo code; the Hiro API deposit watcher detects the transaction within 30 seconds and mints credits at 100 DAP per STX. Credits power all platform services — content generation, streaming, and agent operations. Full transaction history, balance checks, and credit deduction middleware.

### Content Engine (Creator-Facing)
DAP-gated content generation marketplace. Creators choose between News Package (50 credits) or Stacks Package (50 credits), hit Generate, and receive a complete content package: a full article, a 7-tweet X thread, and an AI-generated landscape thumbnail. The pipeline uses Claude Haiku for editorial ranking and narrative thesis generation, DALL-E 3 for thumbnails, and operator-configurable editorial guidance.

### Autonomous Social Agent (Gabby)
A fully autonomous agent running on Railway with her own Stacks wallet, DAP credits, and X account (@DeOrganizedBTC). Runs on dual cron schedules (news + Stacks ecosystem content). When credits are low, she auto-deposits STX from her wallet. After content generation, she posts 7-tweet threads with thumbnails to X and tips platform creators in sBTC and USDCx using x402 payment challenges — real on-chain SIP-010 contract calls with post-condition enforcement, verified on the Hiro explorer. Runtime configuration toggles allow operators to enable/disable individual cycle steps (content generation, X posting, tipping) without redeployment.

### Long Elio (AIBTC Network Agent)
Infrastructure agent operating on the AIBTC network on Bitcoin mainnet. Has his own BTC and STX wallets, persistent memory system, conversation logging, and skill framework. Manages network relationships and builds knowledge autonomously through every interaction.

### News Production Studio (Admin)
Internal editorial dashboard for triggering content generation with operator prompts, reviewing output across Article/Thread/Sources/Thumbnail tabs, and approving or rejecting content before distribution. Admin-only access, no credit cost.

### Agent Controller (Admin)
Tabbed monitoring dashboard for all platform agents. Elio tab shows wallet balances (BTC + STX), live chat, AIBTC network conversation log, and memory panels (People, Learnings, Market Signals). Gabby tab shows wallet balances (STX, sBTC, USDCx), DAP credit balance, runtime configuration toggles, Run News / Run Stacks trigger buttons, live streaming logs with color-coded output, and latest generated content with article/thread/thumbnail tabs.

### DCPE — Continuous Playout Engine
24/7 automated RTMP streaming infrastructure. Creators upload video clips; the engine normalizes them via ffmpeg (CBR encoding, consistent spec), builds playlists, and streams continuously to Restream for multi-platform output. Flask API with playlist management, stream start/stop controls, and a drag-and-drop control panel. Multi-tenant architecture — one Railway instance per creator.

### Wallet Authentication
Stacks wallet login using stacks.js signature verification. Full implementation of the stacks.js `hashMessage` spec including varint-encoded message lengths. Handles the app key / spending key separation (signing_address vs stacks_address). Rate-limited auth endpoints, CORS lockdown, PII-stripped public serializers.

### Wallet & Credits (User Dashboard)
Every user's dashboard shows their Stacks wallet address, live STX/sBTC/USDCx balances fetched from the Hiro API, and their DAP credit balance. Integrated Buy Credits flow lets users send STX directly from the dashboard via wallet-signed transactions. Copyable addresses, real-time balance updates.

### DAP Rewards System
Configurable reward triggers that mint DAP credits for platform actions: welcome bonus on signup, credits on creator upgrade, credits for following featured creators. One-time enforcement via event tracking. Fully non-fatal — DAP service unavailability never blocks user actions.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React (Vite), TypeScript, Tailwind CSS |
| Backend API | Django REST Framework |
| Agent Services | Node.js, Express |
| Streaming Engine | Flask, ffmpeg, rclone |
| AI | Claude Haiku (editorial), DALL-E 3 (thumbnails) |
| Blockchain | Stacks mainnet, Bitcoin mainnet |
| Stacks Libraries | stacks.js, @stacks/wallet-sdk, @stacks/transactions, @stacks/network v7 |
| APIs | Hiro API (STX deposits, balances), mempool.space (BTC data) |
| Hosting | Railway (all services) |
| Streaming | Restream (RTMP multi-platform output) |
| Database | PostgreSQL (DAP ledger) |
| Storage | Google Drive Shared Drive, Railway persistent volumes |

---

## Stacks Integration

DeOrganized uses Stacks technology throughout the platform. See [STACKS_INTEGRATION.md](./STACKS_INTEGRATION.md) for the complete integration map.

Key touchpoints: STX deposit detection via Hiro API, wallet authentication via stacks.js signature verification, sBTC transfers for autonomous agent tipping (SIP-010 contract calls), USDCx transfers for creator payments, @stacks/wallet-sdk for agent key derivation, and @stacks/network v7 for mainnet transaction broadcasting.

---

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system architecture overview.

---

## Team

**Steve (PeaceLoveMusic)** — Founder. Architecture, agent systems, infrastructure, streaming engine, AI pipelines.

**Nos** — Django integration, frontend platform development.

---

## Links

- 🌐 Platform: [deorganized.com](https://deorganized.com)
- 🐦 Social Agent: [@DeOrganizedBTC](https://x.com/DeOrganizedBTC)
- 🎥 Demo Video: https://www.youtube.com/watch?v=h-X8Coe5ZUc

---

*DeOrganized — Community Infrastructure for the Narrative Economy*
