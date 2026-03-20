# Stacks Integration Map

This document details every integration point between DeOrganized and the Stacks ecosystem.

---

## 1. STX Deposit On-Ramp (DAP Credit Economy)

**Purpose:** STX is the sole on-ramp currency for the DAP credit economy. Users deposit STX to fund their platform account.

**How it works:**
- User registers their Stacks address with the DAP service and receives a unique memo code (e.g., `DAP-4291`)
- User sends STX to the platform deposit address with their memo code
- The DAP deposit watcher polls the Hiro API every 30 seconds for incoming STX transfers
- On detection, the system matches the memo code to the registered user and mints DAP credits at 100 credits per STX
- Credits are immediately available across all platform services

**Stacks tech used:**
- Hiro API (`/extended/v1/address/{addr}/transactions`) for deposit detection
- Memo field parsing for user attribution
- STX balance queries via Hiro API (`/extended/v1/address/{addr}/stx`)

---

## 2. Wallet Authentication (stacks.js Signature Verification)

**Purpose:** Users authenticate by signing a message with their Stacks wallet (Leather). The backend verifies the signature cryptographically — no passwords, no email.

**How it works:**
- Frontend calls `request('stx_signMessage', { message })` via `@stacks/connect` v8
- Message format: `DeOrganized login:<stacks_address>:<timestamp_nonce>`
- Backend verifies using the full stacks.js `hashMessage` specification:
  - `SHA256('\x17Stacks Signed Message:\n' + varint(len(message)) + message)`
  - Bitcoin-style compact-size integer encoding for the varint
- Signature parsing handles both RSV format (Leather: r+s in bytes 0-63, recovery_id as last byte) and classic VRS format (recovery byte first, values 31/32)
- The recovered address is stored as `signing_address` (app-derived key), separate from `stacks_address` (spending key) — these are derived from different BIP32 paths for the same seed

**Stacks tech used:**
- `@stacks/connect` v8 — wallet connection and message signing
- stacks.js `hashMessage` spec — message hashing with Stacks-specific prefix and varint encoding
- secp256k1 key recovery from signatures
- BIP32 derivation path awareness (app key vs spending key)

---

## 3. Autonomous Agent STX Transactions

**Purpose:** The social agent (Gabby) autonomously deposits STX to the DAP service when her credit balance is low.

**How it works:**
- Agent checks DAP credit balance on each cycle
- If credits fall below threshold, agent constructs and broadcasts an STX transfer to the platform deposit address with her memo code
- Uses `@stacks/wallet-sdk` `generateWallet()` for key derivation — matches Leather/Xverse address derivation
- Explicit fee of 500 microSTX on transfers to avoid auto-estimation failures
- `@stacks/network` v7 `STACKS_MAINNET` constant for network configuration
- Balance queries subtract locked STX from total to return spendable balance only

**Stacks tech used:**
- `@stacks/wallet-sdk` — HD wallet key derivation from mnemonic
- `@stacks/transactions` — STX transfer transaction construction and signing
- `@stacks/network` v7 — `STACKS_MAINNET` network constant
- Hiro API — balance queries, transaction broadcasting

---

## 4. sBTC Transfers (Autonomous Agent Tipping)

**Purpose:** After posting content to X, the social agent autonomously tips platform creators in sBTC using SIP-010 contract calls.

**How it works:**
- Agent constructs a `makeContractCall` transaction targeting the sBTC SIP-010 contract
- Contract: `SM3VDXK3WZZSA84XXFKAFAF15NNZX32CTSG82JFQ4.sbtc-token`
- Function: `transfer` with arguments `[uintCV(sats), standardPrincipalCV(sender), standardPrincipalCV(recipient), noneCV()]`
- Post-conditions required: `Pc.principal(sender).willSendLte(amount).ft(contract, 'sbtc-token')` — Stacks enforces post-condition checks on token movements; without explicit declaration, the transaction is rolled back
- Transaction signed with agent's derived private key and broadcast to mainnet
- Tips are non-fatal — failures are logged but never interrupt the content cycle

**Stacks tech used:**
- `@stacks/transactions` — `makeContractCall`, `uintCV`, `standardPrincipalCV`, `noneCV`, `Pc` (post-conditions)
- SIP-010 token standard (fungible token transfer interface)
- Stacks post-condition system (token movement safety checks)
- sBTC contract on Stacks mainnet

---

## 5. USDCx Transfers (Autonomous Agent Tipping)

**Purpose:** The social agent also tips creators in USDCx, demonstrating multi-token payment capability.

**How it works:**
- Same pattern as sBTC — `makeContractCall` targeting the USDCx SIP-010 contract
- Contract: `SP120SBRBQJ00MCWS7TM5R8WJNTTKD5K0HFRC2CNE.usdcx`
- Same SIP-010 `transfer` function signature
- Post-conditions required: `Pc.principal(sender).willSendLte(amount).ft(contract, 'usdcx-token')`

**Stacks tech used:**
- `@stacks/transactions` — contract call construction with post-conditions
- SIP-010 token standard
- USDCx on Stacks mainnet

---

## 6. x402 Payment Protocol

**Purpose:** The social agent uses x402 machine-to-machine payment challenges to interact with DAP-gated platform endpoints.

**How it works:**
- Agent makes a request to a protected endpoint
- Endpoint returns HTTP 402 with a `payment-required` header (base64 JSON)
- Agent decodes the challenge: `{ payTo, amountSTX, amountSBTC, amountUSDCx, tokenTypes, nonce, expiresAt }`
- Agent selects preferred token type, broadcasts the payment transaction
- Agent retries the original request with a `payment-signature` header containing `{ txId, tokenType, senderAddress }`
- Supports STX, sBTC, and USDCx as payment tokens

**Stacks tech used:**
- x402 payment protocol (402 challenge/response flow)
- On-chain STX/sBTC/USDCx transfers as payment settlement
- `@stacks/transactions` for all payment broadcasts

---

## 7. Agent Wallet Infrastructure

**Purpose:** Every agent in the system has its own Stacks wallet for identity and transactions.

**Agents with Stacks wallets:**
- Long Elio (AIBTC network agent): STX + BTC wallets on mainnet
- Gabby (social agent): STX wallet with sBTC and USDCx balances

**Stacks tech used:**
- `@stacks/wallet-sdk` `generateWallet()` — deterministic HD wallet derivation from mnemonic
- Hiro API — real-time balance queries for STX, sBTC, USDCx
- mempool.space API — BTC balance queries

---

## 8. DAP Rewards (Stacks Address Gated)

**Purpose:** Platform rewards (welcome bonus, creator upgrade bonus, follow rewards) are issued as DAP credits to users' registered Stacks addresses.

**How it works:**
- Reward issuance requires a valid `stacks_address` on the user record
- DAP service registration is idempotent (409 = already registered = OK)
- Credits minted to the Stacks address in the off-chain ledger
- One-time enforcement via event tracking prevents duplicate rewards

**Stacks tech used:**
- Stacks address as the universal user identifier across the DAP economy

---

## Summary of Stacks Libraries Used

| Library | Version | Usage |
|---------|---------|-------|
| `@stacks/connect` | v8.2.6 | Wallet connection, message signing |
| `@stacks/wallet-sdk` | v7 | HD wallet key derivation |
| `@stacks/transactions` | v7 | STX transfers, SIP-010 contract calls, CV constructors |
| `@stacks/network` | v7 | `STACKS_MAINNET` network constant |

## Summary of Stacks Ecosystem Protocols Used

| Protocol | Usage |
|----------|-------|
| STX | On-ramp currency for DAP economy, agent auto-deposits |
| sBTC | Autonomous agent tipping (SIP-010 transfers) |
| USDCx | Autonomous agent tipping (SIP-010 transfers) |
| Hiro API | Deposit detection, balance queries, transaction broadcasting |
| x402 | Machine-to-machine payment challenges |
| SIP-010 | Fungible token transfer standard for sBTC and USDCx |
| stacks.js hashMessage | Wallet signature verification with Stacks-specific prefix |
