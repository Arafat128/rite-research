# Rite

**Research, data agents, price watches, and bounties on [Ritual Testnet](https://explorer.ritualfoundation.org)** (chain id `1979`).

| | |
|--|--|
| **Live app** | [rite-woad.vercel.app](https://rite-woad.vercel.app) |
| **Repository** | [Arafat128/rite-research](https://github.com/Arafat128/rite-research) |
| **Contact** | [@its_perseus_1](https://x.com/its_perseus_1) |

Rite is a wallet-native app for Ritual: pay in testnet **RITUAL**, get Surf research and scheduled data, optional **Telegram** DMs, and a shared **bounty pool** funded by fees.

---

## Products

| Product | What it does | Typical cost (testnet RIT) |
|---------|----------------|----------------------------|
| **Research** | Prompt → Surf report → seal on-chain → unlock | **0.005** / prompt |
| **Data agents** | Deploy a Radar agent, lock one data stream, tick on a schedule | Deploy **0.1** Persistent / **0.01** Sovereign + **0.005** / tick |
| **Oracast Markets** | Prepaid price alerts (BTC, ETH, …) via Oracast Markets | Deposit prepaid RIT; charged per successful alert |
| **Records** | Your on-chain research history | Free to browse |
| **Bounty** | 50% of fees fund a pool; claim when eligible | Funded by fees |
| **Telegram** | DMs for research unlocks, agent ticks, Oracast prices | Free to link |

Fees split **50% treasury / 50% BountyPool** where the contracts apply.

---

## Quick start

1. Open **[rite-woad.vercel.app](https://rite-woad.vercel.app)**.
2. Connect **MetaMask** (or another injected wallet) on **Ritual Testnet (1979)**.
3. Get testnet **RITUAL** for fees and gas.
4. Try **Research** (pay → seal → read report) or **Deploy** a data agent.
5. Optional: **Connect Telegram** for DMs.
6. Optional: **Oracast Markets** — deposit RIT, pick a token, get scheduled price alerts; **Cancel & withdraw** refunds remaining prepaid balance.

If something fails, use **Copy error report** in the app and reach out on [X](https://x.com/its_perseus_1).

---

## App surfaces

| Tab / area | Purpose |
|------------|---------|
| **Research** | Pay-per-prompt Surf research + on-chain settle |
| **Records** | On-chain research ledger for your wallet |
| **Deploy** | Create **data agents** (Persistent / Sovereign) and lock one stream |
| **My Agents** | Activate, fund, schedule, wake, kill/close, auto-wake, Telegram |
| **Oracast Markets** | Price watches, top-up, pause/resume, cancel & withdraw |
| **Bounty** | Pool status and claims |
| **Telegram** | Link wallet → chat for DMs |

### Data agent classes

| Class | Deploy fee | Life |
|-------|------------|------|
| **Persistent** | **0.1** RIT | Does not die from tick count (best for schedules / closed-tab) |
| **Sovereign** | **0.01** RIT | Dies after **3** sealed ticks |

These are **Rite Radar data agents** (off-chain data → on-chain `runTick` digest). They are separate from Ritual chain TEE agents.

### Example data streams

Token price · Fear & Greed · Crypto news · Stablecoin peg · Gas (ETH / L2s / Ritual) · Whale / market stress · Ritual network pulse  

---

## How the main flows work

### Research

1. Pay **0.005** RIT with `payForResearch(promptHash)`.
2. Server runs Surf and prepares an encrypted report.
3. You `settleResearch` on-chain, then unlock the markdown in-app.
4. Optional Telegram DM after unlock.

### Data agents

1. **Deploy** → choose class, stream, schedule → fund if needed.
2. **My Agents** → **Activate** (LIVE) → keep balance for tick fees.
3. **Wake** or **auto-wake** fetches data off-chain, seals a digest with `runTick`, shows the table.
4. With the tab closed, ticks continue via **server keeper chain** + **GitHub Action** heartbeat (see [UNATTENDED_KEEPER.md](./UNATTENDED_KEEPER.md)).

| Who pays what | |
|---------------|--|
| Your wallet | Deploy, fund, manual status txs, gas for your txs |
| Agent balance | **0.005** RIT per sealed tick |
| Keeper wallet | Gas only for auto / unattended ticks |

### Oracast Markets

1. Deposit prepaid RIT to the configured fee recipient (on-chain transfer).
2. Server registers a watch and schedules price checks.
3. Prices come from **Oracast Markets** (primary); the quote may show an upstream source label (e.g. market source metadata).
4. Successful Telegram alerts consume prepaid balance on the server ledger.
5. **Cancel & withdraw** stops the alert and refunds remaining prepaid RIT from the treasury key.

No LLM is required for Oracast price watches—the path is prepaid deposit + price quote + Telegram.

### Telegram

Link once in the app (wallet-bound). DMs can include:

- Research reports after unlock  
- Data agent tick summaries  
- Oracast price alerts  

See [TELEGRAM.md](./TELEGRAM.md).

### Bounty

Half of applicable fees go to **BountyPool**. When eligible, claim from the Bounty UI.

---

## Live contracts (Ritual Testnet)

| Contract | Address |
|----------|---------|
| **ResearchDesk** | [`0xd3469a23b2a08b237bc6c0522845eb1b508e5352`](https://explorer.ritualfoundation.org/address/0xd3469a23b2a08b237bc6c0522845eb1b508e5352) |
| **RadarAgent** | [`0x50a3fb54aa1289546a0be2d6b29d689bb2dd5f6f`](https://explorer.ritualfoundation.org/address/0x50a3fb54aa1289546a0be2d6b29d689bb2dd5f6f) |
| **BountyPool** | [`0xbc4bc83298950cbda52837cd806d41ad7c3c36bf`](https://explorer.ritualfoundation.org/address/0xbc4bc83298950cbda52837cd806d41ad7c3c36bf) |
| **Treasury** | `0xd3309Bf2E2D1F451132dbC34Dc5908C442903458` |

Explorer: [explorer.ritualfoundation.org](https://explorer.ritualfoundation.org)

---

## Ritual Radar

Rite links into **[Ritual Radar](https://ritual-radar.vercel.app)** for address graphs:

- Connected wallet / agents / research addresses  
- Deep link: `https://ritual-radar.vercel.app/?address=0x…`  
- Override: `NEXT_PUBLIC_RITUAL_RADAR_URL`

---

## Stack

| Layer | Tech |
|-------|------|
| App | Next.js 14, React, Tailwind |
| Wallet | wagmi / viem, MetaMask |
| Chain | Ritual Testnet `1979` |
| Data / AI | Surf API · Oracast Markets |
| Contracts | Foundry (ResearchDesk, RadarAgent, BountyPool) |
| Hosting | Vercel |
| Optional | Upstash (Telegram + watches), GitHub Actions / QStash (unattended ticks) |

```
Browser (wallet on Ritual 1979)
  ├─ Research     → ResearchDesk + /api/research
  ├─ Data agents  → RadarAgent + /api/agent/*
  ├─ Oracast      → deposit + /api/oracast/*
  ├─ Bounty       → BountyPool
  └─ Telegram     → /api/notify/telegram*

Server (Vercel)
  ├─ Surf / Oracast quotes
  ├─ Keeper (auto-wake + cron chain) → runTick / alerts
  └─ Encrypted research until settle + reveal
```

---

## Operator setup

| Doc | Contents |
|-----|----------|
| [DEPLOY.md](./DEPLOY.md) | Contracts, env vars, Vercel |
| [TELEGRAM.md](./TELEGRAM.md) | Bot, webhook, Upstash |
| [UNATTENDED_KEEPER.md](./UNATTENDED_KEEPER.md) | Keeper key, cron, closed-tab ticks |

**Core (research + agents):** `SURF_API_KEY`, public contract addresses, RPC/chain vars.  
**Auto / unattended ticks:** `KEEPER_PRIVATE_KEY`, `CRON_SECRET`, optional `APP_URL`.  
**Telegram:** bot token + webhook secret; Upstash recommended on multi-instance Vercel.  
**Oracast refunds:** `ORACAST_REFUND_PRIVATE_KEY` (fee-recipient key) for Cancel & withdraw.

```bash
npm install
npm run dev
```

```bash
# contracts (Foundry)
cd contracts && forge test
```

---

## Support

- In-app **Copy error report** (safe detail for debugging)  
- [@its_perseus_1](https://x.com/its_perseus_1) on X  

---

## Disclaimer

Ritual **testnet** software. Fees, addresses, and behavior may change. Use at your own risk. Not financial advice.
