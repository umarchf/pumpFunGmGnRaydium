# PumpDev CLI — Command Reference

## Setup

```bash
cd project/backend
npm install
```

Create `backend/.env`:
```env
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/pumpfun_devnet_db?retryWrites=true&w=majority
MONGODB_DB=pumpfun_devnet_db
PORT=3001
```

Make sure `wallets/private_keys.json` exists:
```json
{
  "authority": "<bs58_key>",
  "creator":   "<bs58_key>",
  "snipers":   ["<bs58>", "<bs58>", "<bs58>", "<bs58>"],
  "whales":    ["<bs58>", ...],
  "minis":     ["<bs58>", ...]
}
```

---

## Wallet Management

**Generate all wallets (authority + creator + 4 snipers + 40 whales + 100 minis):**
```bash
node cli/generate-wallets.js
```

**Fund all wallets from a single funder key:**
```bash
node cli/fund_wallets.js <FUNDER_BS58_KEY> <sniper_sol> <whale_sol> <mini_sol>

# Example: snipers get 1 SOL, whales 0.5 SOL, minis 0.02 SOL
node cli/fund_wallets.js 5KJhR...abc 1 0.5 0.02
```

---

## Token Lifecycle

### Phase 1 — Create Token
```bash
node cli/create-token.js
```
Creates a new token interactively, runs same-block sniper buys, and saves the token UID.

### Full Auto Strategy (Phases 2–5)
```bash
node cli/strategy.js --uid TOKEN_UID
```

### Resume from a Specific Phase
```bash
node cli/resume-strategy.js --uid TOKEN_UID
node cli/resume-strategy.js --uid TOKEN_UID --phase 2
node cli/resume-strategy.js --uid TOKEN_UID --phase 3
node cli/resume-strategy.js --uid TOKEN_UID --phase 4
node cli/resume-strategy.js --uid TOKEN_UID --phase 5
```

| Phase | What it does |
|-------|-------------|
| 2 | Snipers sell → 4 batches of 10 whales buy |
| 3 | 100 mini-whales loop-buy until bonding curve fills |
| 4 | Migrate bonding curve → create Raydium CPMM pool |
| 5 | Volume maker — continuous buy/sell on Raydium |

---

## Utilities

**Check program global state (withdraw_authority, fees, etc.):**
```bash
node cli/check-program.js
```

**Fix withdraw_authority if it doesn't match your creator wallet:**
```bash
node cli/check-program.js --fix
```

**Find real Raydium pool ID from creation transaction:**
```bash
node cli/find-pool.js <POOL_TX_SIGNATURE> --uid TOKEN_UID
```

**Rebuild candle history from on-chain transactions:**
```bash
node cli/rebuild-candles.js --uid TOKEN_UID
```

**Show fee stats and claimable creator fees:**
```bash
node cli/collect-fees.js
node cli/collect-fees.js --uid TOKEN_UID
```

---

## Emergency Exit

**Sell all positions across all wallets:**
```bash
node cli/stop_and_sell.js --uid TOKEN_UID
```

**Sell only specific wallet group:**
```bash
node cli/stop_and_sell.js --uid TOKEN_UID --wallets snipers
node cli/stop_and_sell.js --uid TOKEN_UID --wallets whales
node cli/stop_and_sell.js --uid TOKEN_UID --wallets minis
node cli/stop_and_sell.js --uid TOKEN_UID --wallets creator
node cli/stop_and_sell.js --uid TOKEN_UID --wallets all
```

---

## Backend Server

**Start the backend (monitor + REST API + WebSocket):**
```bash
node server.js
```

**Start with PM2 (production):**
```bash
pm2 start ecosystem.config.cjs
pm2 logs pumpdev-backend
pm2 restart pumpdev-backend
pm2 stop pumpdev-backend
```

---

## Full New Token Walkthrough

```bash
# 1. Generate wallets (first time only)
node cli/generate-wallets.js

# 2. Fund wallets
node cli/fund_wallets.js <YOUR_FUNDER_KEY> 1 0.5 0.02

# 3. Create token (Phase 1 — interactive)
node cli/create-token.js
# → Note the UID printed at the end e.g. DEVSOLANA_A1B2C3D4

# 4. Run strategy automatically (Phases 2 → 5)
node cli/strategy.js --uid DEVSOLANA_A1B2C3D4

# --- OR run phases individually ---

# Phase 2: Whale buys
node cli/resume-strategy.js --uid DEVSOLANA_A1B2C3D4 --phase 2

# Phase 3: Fill bonding curve
node cli/resume-strategy.js --uid DEVSOLANA_A1B2C3D4 --phase 3

# Phase 4: Migrate + create Raydium pool
node cli/resume-strategy.js --uid DEVSOLANA_A1B2C3D4 --phase 4

# Phase 5: Volume maker (runs forever, Ctrl+C to stop)
node cli/resume-strategy.js --uid DEVSOLANA_A1B2C3D4 --phase 5

# Emergency: sell everything
node cli/stop_and_sell.js --uid DEVSOLANA_A1B2C3D4
```

---

## Token State File

Each token stores state in `MyTokens/<UID>/state.json`. Key fields:

| Field | Description |
|-------|-------------|
| `status` | `created` → `sniped` → `whaled` → `complete` → `migrated` → `poolCreated` |
| `mint` | Token mint address |
| `bondingCurve` | Bonding curve PDA |
| `poolId` | Raydium pool address (set after Phase 4) |
| `migrateTx` | Migration transaction signature |
| `poolTx` | Pool creation transaction signature |
| `price` | Latest price in SOL |
| `bondingProgress` | 0–100% curve fill |

---

## Notes

- Private keys (`wallets/private_keys.json`) and `.env` are in `.gitignore` — never commit them
- The `authority` key in `wallets/private_keys.json` is the program's `withdraw_authority` — required for Phase 4 migration
- CLI scripts write directly to MongoDB Atlas — no backend server needed for running strategies
- The backend server only needs to be running for the frontend to show live data