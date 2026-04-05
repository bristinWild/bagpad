# Bagpad

> The AI-powered social launchpad built on Bags.fm — turn your top engagers into on-chain collaborators with a single prompt.

---

## What is Bagpad?

Bagpad lets creators launch Solana tokens on Bags.fm by simply describing what they want in plain English. The platform analyses the creator's X (Twitter) social graph, identifies their most loyal engagers, invites them as on-chain fee-sharing collaborators, and handles the entire token launch automatically — no blockchain knowledge required.

Built for the [Bags Hackathon](https://bags.fm/hackathon) — $4M developer fund.

**Hackathon tracks:** AI Agents · Claude Skills · Bags API · Social Finance

---

## The Problem

Bags.fm introduced a groundbreaking mechanic — creators earn 1% of every trade on their token, forever. But launching with collaborators is painful:

- You have to manually find collaborators and their wallet addresses
- Fee-split configuration requires understanding basis points and on-chain transactions
- There is no way to know who your most loyal community members actually are
- Collaborators are added silently — no formal invite or acceptance
- There is no ongoing tracking or dynamic rebalancing based on real performance

Most creators launch alone and leave community value on the table.

---

## The Solution

One prompt. The agent handles the rest.

```
"Launch BRIS token, pick my top 20 X engagers,
give them 70% of my creator fees, auto-launch in 24hrs."
```

Bagpad:
1. Analyses the creator's X social graph using their own OAuth credentials
2. Scores engagers by likes, replies, and retweets across recent posts
3. Presents a ranked collaborator shortlist for the creator to review
4. Sends tweet invitations from the creator's X profile
5. Collaborators sign in with X to formally accept
6. Token launches automatically when all accept or the deadline passes
7. Tracks collaborator engagement post-launch and rebalances fee splits over time

---

## How It Works

### Step 1 — Sign in with X
Creator signs in via X OAuth 2.0 PKCE. Bagpad requests `tweet.read`, `tweet.write`, `users.read`, and `dm.write` scopes. All data access is fully authorised.

### Step 2 — Onboarding check
Bagpad detects whether the creator has a Bags.fm wallet linked to their X handle. If not, a guided flow walks them through setup so their social profile appears on the token page.

### Step 3 — The prompt
Creator types a natural language description of their token. Claude parses it using tool calling — extracting name, symbol, description, collaborator count, fee split, and launch deadline. A confirmation card is shown before anything is executed.

### Step 4 — Engager analysis
Using the creator's OAuth token, Bagpad fetches recent tweets and scores every user who interacted. Scoring weights: reply (3pts) · retweet (2pts) · like (1pt). Bot accounts are filtered before ranking.

### Step 5 — Collaborator selection
Top N engagers are shown as a selectable list with X handle, avatar, and score. Creator reviews, deselects anyone they don't want, and confirms.

### Step 6 — Invitations
A tweet is posted from the creator's profile tagging all selected collaborators with an invite link. Collaborators click the link, sign in with X to verify their identity, and accept.

```
"I'm launching $BRIS and shortlisted @a @b @c as collaborators.
Accept your invite and start earning from every trade: [link] — 24 hours."
```

### Step 7 — Token launch
When all collaborators accept or the deadline passes, BullMQ fires the Bags SDK launch flow — metadata upload, fee-share config with BPS allocation per wallet, and the on-chain launch transaction. Collaborators who didn't accept have their BPS redistributed to the creator.

### Step 8 — Ongoing tracking
Post-launch, Bagpad polls each collaborator's X activity weekly. Performance scores are shown on the creator's dashboard. The creator can approve BPS rebalancing — or configure the agent to do it automatically on a schedule.

---

## Key Features

| Feature | Description |
|---|---|
| Conversational launch | Natural language prompt — no forms or blockchain UI |
| X social analysis | OAuth-authorised engager analysis using creator's own credentials |
| AI engager ranking | Scored by engagement frequency, depth, and cross-post activity |
| Formal invite flow | Collaborators sign in with X to accept — not silently added |
| Auto-launch | BullMQ deadline job fires launch automatically on timer expiry |
| Fee configuration | Bags SDK BPS allocation across up to 100 collaborator wallets |
| Performance dashboard | Weekly engagement scores per collaborator |
| BPS rebalancing | Agent proposes or auto-executes fee split updates via Bags admin API |
| Wallet onboarding | Detects and guides creators who are new to Bags.fm |
| Public profile page | Each creator gets a public page showing tokens, collaborators, and earnings |

---

## Agent Edge Cases

| Situation | Behaviour |
|---|---|
| No token image provided | Asks for one, or offers to use creator's X avatar |
| Symbol not specified | Auto-suggests from name, creator confirms |
| BPS doesn't add to 10,000 | Agent recalculates and shows the math |
| Account has few engagers | Warns and suggests reducing collaborator count |
| No timeframe mentioned | Defaults to 24 hours, states this in confirmation card |
| Collaborator has no Bags wallet | Bags auto-generates wallet from X handle, fees accumulate until claimed |
| Collaborator doesn't accept in time | Their BPS redistributed to remaining collaborators |
| Creator has no Bags.fm wallet | Onboarding flow triggered before chat proceeds |

---

## Tech Stack

### Frontend
- **Next.js 15** — App router, React Server Components, streaming UI
- **shadcn/ui + Tailwind CSS** — Component library and styling
- **Zustand** — UI and agent conversation state
- **React Query** — Server state and dashboard data sync

### Backend
- **NestJS** — Modular REST API hosted on Railway
- **BullMQ** — 24hr deadline jobs and background workers
- **WebSocket gateway** — Live invite status updates
- **Swagger** — Auto-generated API documentation

### Auth
- **X OAuth 2.0 PKCE** — Creator and collaborator sign-in
- **NextAuth.js** — Session management and token storage

### AI
- **Claude API** — Prompt parsing via tool calling
- **Vercel AI SDK** — Streaming responses to the frontend
- **X API v2** — Engager data feed using user OAuth tokens

### Data
- **PostgreSQL** (Supabase) — Users, tokens, invites, scores
- **Redis** (Upstash) — Job queue and session cache
- **Prisma ORM** — Type-safe database access

### Blockchain
- **Bags SDK** (`@bagsfm/bags-sdk`) — Token launch and fee-share config
- **@solana/web3.js** — Transaction signing and broadcasting
- **Helius RPC** — Reliable Solana node provider

### Infra
- **Vercel** — Next.js frontend deployment
- **Railway** — NestJS backend and BullMQ workers
- **Resend** — Email fallback for notifications
- **Sentry** — Error tracking and alerting

---

## NestJS Module Structure

```
src/
├── auth/          # X OAuth 2.0 PKCE, session handling, token refresh
├── agent/         # Claude tool-calling orchestration, prompt parsing
├── token/         # Bags SDK integration, launch transaction
├── invite/        # Collaborator pool, X tweet/DM dispatch, acceptance
├── dashboard/     # Analytics, token performance, fee earnings
├── bps/           # Engagement scoring, rebalancing, Bags admin update
├── profile/       # Public creator page data
├── wallet/        # Bags.fm wallet detection and onboarding
└── workers/       # BullMQ deadline jobs, X polling cron, BPS scheduler
```

---

## Pages

| Route | Purpose |
|---|---|
| `/` | Landing page — platform overview, sign in with X |
| `/onboarding` | Bags wallet setup for new creators |
| `/chat` | Main agent interface — prompt, confirmation card, collaborator selection |
| `/dashboard` | Creator dashboard — tokens, earnings, collaborator scores, BPS controls |
| `/profile/[handle]` | Public creator profile — token portfolio and on-chain stats |
| `/invite/[token]` | Collaborator invite landing — X sign-in and acceptance |
| `/collaborator` | Collaborator dashboard — accepted pools, earnings, performance score |

---

## Bags API Endpoints Used

| Endpoint | Used For |
|---|---|
| `POST /token-launch/info` | Create token metadata and upload image |
| `POST /fee-share/config` | Configure BPS splits across collaborator wallets |
| `POST /token-launch/transaction` | Get on-chain launch transaction to sign |
| `GET /token-launch/fee-share/wallet/v2` | Resolve X handle to Bags wallet address |
| `POST /fee-share/admin/update-config` | Rebalance BPS splits post-launch |
| `GET /token-launch/lifetime-fees` | Fetch total fees earned for dashboard |
| `GET /token-launch/creators` | Get creator info for a given token mint |
| `GET /fee-share/admin/list` | List all fee claimers for a token |

---

## Fee Distribution Model

Bags.fm charges 2% on every trade by default:

```
Trade volume:     $1,000
Total fee (2%):   $20.00
→ Bags protocol:  $10.00  (1%)
→ Creator pool:   $10.00  (1%)
   ├── 20 collaborators at 70%:  $0.35 each
   └── Creator keeps 30%:        $3.00
```

- Total BPS across all recipients must equal exactly **10,000**
- Creator must be listed explicitly in the fee claimer array
- Maximum **100 fee claimers** per token including the creator
- More than 15 claimers requires Address Lookup Tables — handled automatically by the SDK
- Trading fee percentage is **locked at launch** — BPS splits can be updated post-launch

---

## X API Requirements

| Feature | Tier | Cost |
|---|---|---|
| Sign in with X | Free | $0/month |
| Read creator's own tweets | Free | $0/month |
| Post tweets on behalf of user | Free | $0/month |
| Get liking users per tweet | Basic | $200/month |
| Get retweeted by users | Basic | $200/month |
| Send DMs on behalf of user | Basic | $200/month |

> The Basic tier ($200/month) is required for the core engager analysis feature in production.

---

## Competitive Landscape

| Platform | Launch | Creator earnings | Social graph |
|---|---|---|---|
| Pump.fun | Bonding curve | None | None |
| LetsBonk | Bonding curve | None | None |
| Bags.fm | Bonding curve | 1% of all trades | Manual handles only |
| Real Launch | Tweet command | None | Twitter trigger only |
| **Bagpad** | **AI conversational** | **1% via Bags — auto-split** | **Full OAuth analysis** |

**What makes Bagpad different:**
- Only platform that uses the creator's own social graph to build the collaborator pool
- Formal invitation and acceptance flow — collaborators opt in, not silently added
- Dynamic post-launch BPS rebalancing based on real engagement performance
- Fully conversational — no blockchain knowledge required from anyone
- Built specifically for Bags.fm — not a generic launchpad
- Claude Skills track integration — AI agent is the core product

---

## Roadmap

### Phase 1 — Hackathon MVP
- [x] Project specification
- [ ] X OAuth sign-in for creators
- [ ] Claude agent with tool calling — prompt parser and confirmation card
- [ ] X engager analysis using creator's OAuth token
- [ ] Collaborator selection UI with engagement scores
- [ ] Tweet invitation dispatch from creator's profile
- [ ] Collaborator X sign-in and acceptance flow
- [ ] Bags SDK token launch on deadline
- [ ] Basic dashboard — token launched, collaborators, fee earnings

### Phase 2 — Post-Hackathon
- [ ] BPS rebalancing — weekly scoring and agent-proposed updates
- [ ] Collaborator performance dashboard
- [ ] Public creator profile page
- [ ] Wallet onboarding for creators new to Bags.fm
- [ ] DM notifications via X API
- [ ] Multi-token support per creator
- [ ] Fee compounding mode selection at launch

### Phase 3 — Growth
- [ ] Multi-social support — GitHub, TikTok, Instagram
- [ ] Partner key integration for platform-level fee sharing
- [ ] Mobile-responsive creator workflows
- [ ] Analytics API for third-party integrations
- [ ] DexScreener listing integration
- [ ] Incorporation flow for token projects
- [ ] Agent memory across multiple launches

---

## Environment Variables

```env
# X API
X_CLIENT_ID=
X_CLIENT_SECRET=
X_CALLBACK_URL=

# Claude
ANTHROPIC_API_KEY=

# Bags
BAGS_API_KEY=

# Solana
SOLANA_RPC_URL=
WALLET_PRIVATE_KEY=

# Database
DATABASE_URL=
REDIS_URL=

# Auth
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# Monitoring
SENTRY_DSN=
```

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/yourusername/bagpad
cd bagpad

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Run database migrations
npx prisma migrate dev

# Start the frontend
npm run dev

# Start the NestJS backend (separate terminal)
cd apps/api && npm run start:dev
```

---

## Built With

- [Bags.fm](https://bags.fm) — Token launchpad and fee-sharing infrastructure
- [Claude API](https://docs.anthropic.com) — AI agent brain
- [Solana](https://solana.com) — Blockchain
- [X API v2](https://developer.twitter.com) — Social graph analysis

---

## License

MIT

---

*Bagpad — Built on Bags.fm · Powered by Claude · Running on Solana*