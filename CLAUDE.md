# CLAUDE.md - Solana Whale Alert

**Actor**: Solana Whale Alert (Slot 5)
**Score**: 7/10
**Revenue Target**: $1,600-$2,400/month
**Build Timeline**: 9-11 days (Week 9-10)

---

## Actor Overview

Real-time monitoring of large Solana wallet movements (whale transactions) with Discord/Telegram alerts. Replaces expensive Cielo ($199/month) with $2/user pricing.

**Key Differentiation**:
- **Massive cost savings** - $2 vs $199/month (Cielo)
- **Multi-channel alerts** - Discord, Telegram, webhooks
- **Customizable filters** - Set your own whale threshold
- **Real-time** - Sub-second transaction detection

**Challenge Context**: Part of Apify $1M Challenge
- Main repo: `/Users/rz/local-dev/apify-1m-challenge/`
- Build plan: `/Users/rz/local-dev/apify-1m-challenge/docs/guides/BUILD-PLAN.md`

---

## Technical Architecture

### Core Technology Stack
- **Language**: Python
- **Blockchain**: solana-py (Solana Python SDK)
- **RPC**: Helius or QuickNode (Solana RPC provider)
- **Alerts**: Discord webhooks, Telegram Bot API
- **Framework**: Apify SDK (Python)

### Repository Structure
```
~/local-dev/actors/solana-whale-alert/
├── src/
│   ├── main.py
│   ├── solana_monitor.py    # Wallet tracking
│   ├── whale_detector.py    # Transaction filtering
│   ├── alerts/
│   │   ├── discord.py
│   │   └── telegram.py
│   └── utils/
│       └── wallet_labels.py # Known whale addresses
├── .actor/
│   └── actor.json
├── INPUT_SCHEMA.json
├── OUTPUT_SCHEMA.json
├── README.md
├── requirements.txt
└── CLAUDE.md
```

### Core Workflow
1. Subscribe to Solana transaction stream (WebSocket)
2. Filter large transactions (>$100K, >$500K, >$1M)
3. Parse transaction data (sender, receiver, amount, token)
4. Check against known whale wallets
5. Send alerts (Discord/Telegram)
6. Store in Apify dataset

---

## Development Workflow

### Phase 1: Setup (Day 1-2)
1. **Install dependencies**:
   ```bash
   cd ~/local-dev/actors/solana-whale-alert
   pip install apify solana requests
   ```

2. **Get Helius RPC account**:
   - Sign up: https://helius.dev (free tier)
   - Get API key
   - Test WebSocket connection

3. **Research whale wallets**:
   - Top 100 SOL holders
   - Known exchange wallets
   - DeFi protocol addresses

### Phase 2: Core Monitoring (Day 3-5)
1. **Implement `solana_monitor.py`**:
   - Connect to Solana WebSocket
   - Subscribe to transaction events
   - Handle reconnections

2. **Implement `whale_detector.py`**:
   - Filter transactions by size (>$100K)
   - Identify sender/receiver
   - Extract token type (SOL, USDC, etc.)

3. **Data storage**:
   - Store whale activity in Apify dataset
   - Track historical patterns

### Phase 3: Alert System (Day 6-7)
1. **Discord webhooks**:
   - Rich embeds with transaction details
   - Color-coded by size (yellow >$100K, red >$1M)
   - Include links to Solscan/Solana Explorer

2. **Telegram alerts**:
   - Bot messages with transaction summary
   - Inline buttons (view on explorer)

3. **Filtering**:
   - User-configurable minimum transaction size
   - Rate limiting (avoid spam)

### Phase 4: Testing (Day 8-9)
**Test scenarios**:
- Live Solana mainnet transactions
- Large DEX swaps (Jupiter, Raydium)
- Whale wallet movements
- Alert delivery (Discord, Telegram)

**Edge cases**:
- Failed transactions (handle gracefully)
- Multi-signature wallets
- WebSocket disconnections

### Phase 5: Documentation & Deployment (Day 10-11)
**README sections**:
1. **Setup guide** (Discord webhook, Telegram bot)
2. **Use cases** (DeFi trading, whale watching)
3. **Customization** (filter settings)
4. **Pricing** ($2/user vs $199 Cielo)

**Deployment**:
- Deploy to Apify
- Publish to Store
- Promote in Solana communities (Reddit, Twitter, Discord)

---

## Quality Score Requirements

**Target**: 70+ (minimum 65)

**Checklist**:
- [ ] Setup guides for Discord + Telegram
- [ ] Demo screenshots of alerts
- [ ] Cost comparison (vs Cielo)
- [ ] Customization options documented
- [ ] Known whale wallet list

---

## Success Metrics

**Week 10**: 200-400 MAU
**Month 5**: 800-1,200 MAU ($1,600-$2,400/month)

---

## Key Challenges & Solutions

### Challenge 1: WebSocket stability
**Solution**: Reconnection logic, health checks, fallback to polling

### Challenge 2: False positives (non-whale transactions)
**Solution**: Refine wallet labeling, user feedback loop

### Challenge 3: Helius free tier limits
**Solution**: Optimize WebSocket subscriptions, upgrade if needed

---

## Related Resources

- Solana Web3.py: https://michaelhly.github.io/solana-py/
- Helius RPC: https://docs.helius.dev
- Discord Webhooks: https://discord.com/developers/docs/resources/webhook
- Telegram Bot API: https://core.telegram.org/bots/api
- Main Build Plan: `/Users/rz/local-dev/apify-1m-challenge/docs/guides/BUILD-PLAN.md`

---

**Current Phase**: Ready (Week 9-10)
**Last Updated**: November 15, 2025
