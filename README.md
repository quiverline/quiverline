<div align="center">

<img src="banner.png" alt="Quiverline" width="100%" />

### Aim before you sign.

**The MCP control layer for Base + Clanker.**

Your agent prepares and explains. You set the limits. You sign.

[![Website](https://img.shields.io/badge/website-quiverline.xyz-111827?style=flat-square)](https://quiverline.xyz)
[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-a78bfa?style=flat-square)](https://quiverline.xyz/mcp)
![Tools](https://img.shields.io/badge/tools-12_read--only-5eeabe?style=flat-square)
![Chain](https://img.shields.io/badge/Base-8453-00c805?style=flat-square)
![Keys](https://img.shields.io/badge/keys-never_held-f5c542?style=flat-square)

**[Website](https://quiverline.xyz)** · **[MCP server](https://github.com/quiverline/quiverline-mcp)** · **[Website repo](https://github.com/quiverline/quiverline-site)**

</div>

---

Quiverline gives any MCP client live Clanker market data, token risk checks, exact creator-fee math, and plain-words transaction verdicts on **Base (8453)** — and holds **no keys**. Every signature stays in your own wallet.

```
https://quiverline.xyz/mcp
```

No account. No API key. Nothing to install.

## Highlights

- **Guard before you buy** — paste a Clanker contract, get a transparent 0–100 score with per-factor reasons: canonical match, liquidity, holders, tax, copycat detection.
- **Live Clanker board** — most-traded pools, fresh launches, radar, and leaderboard from public indexers, chain-verified against the Base RPC.
- **Safety tools** — Permit/Permit2 check, injection shield, approval checker, decode + simulate. Dangerous approvals explained in plain words, with a **PASS / WARN / BLOCK** verdict.
- **Exact fee math** — Clanker v5: creator tax 1–10%, Clanker share is min(1%, max(10% of tax, 0.5%)). $10,000 volume at 2% tax → creator $150, Clanker $50.
- **Zero custody** — read-only by design. No private keys, no seed phrases, nothing signed, nothing sent.

## Quick start

**Claude Code**

```bash
claude mcp add --transport http quiverline https://quiverline.xyz/mcp
```

**Cursor** — `.cursor/mcp.json`

```json
{ "mcpServers": { "quiverline": { "url": "https://quiverline.xyz/mcp" } } }
```

**VS Code** — `.vscode/mcp.json`

```json
{ "servers": { "quiverline": { "type": "http", "url": "https://quiverline.xyz/mcp" } } }
```

Then just ask your agent:

> *Is this Clanker contract safe?* · *What is most-traded on Clanker right now?* · *How much has this creator earned in fees?* · *Is this approval dangerous?*

## See it work

An agent asks to approve a spender with an **unlimited** allowance. Quiverline simulates it, explains it in plain words, and answers **BLOCKED**. The same flow with a limited allowance returns **PASS**. Watch the walkthrough in the *See it work* section at [quiverline.xyz](https://quiverline.xyz) — the verdicts come from the same `risk_check` tool your agent calls.

## Tools

Twelve read-only tools, grouped by job:

**Market**

| Tool | What it does |
| --- | --- |
| `most_traded` | Live ranking of Clanker pools by 24h volume |
| `launches_feed` | Fresh Clanker launches, newest first |
| `token_search` | Find Clanker tokens by name or symbol |
| `token_intel` | Price, liquidity, volume, holders, tax, and pool data |

**Safety**

| Tool | What it does |
| --- | --- |
| `guard_check` | Transparent 0–100 risk score with per-factor reasons |
| `copycat_check` | Canonical contract, or a same-symbol copycat? |
| `risk_check` | PASS / WARN / BLOCK for an approval or transaction intent |
| `quote_simulate` | Estimated quote with price impact — labelled estimate |

**Creator & wallet**

| Tool | What it does |
| --- | --- |
| `creator_fees` | Creator tax, total volume, accrued fees, payout state |
| `fee_calculator` | Exact Clanker fee math for any volume and tax |
| `wallet_profile` | Read-only balances and activity on chain 8453 |
| `chain_status` | Base block, gas, and RPC health |

## Repositories

| Repo | What lives there |
| --- | --- |
| [quiverline-mcp](https://github.com/quiverline/quiverline-mcp) | The hosted read-only MCP server (12 tools) |
| [quiverline-site](https://github.com/quiverline/quiverline-site) | The website: live board, Guard, safety tools, policy builder |

## Networks

| Network | Chain ID | Gas | Focus |
| --- | --- | --- | --- |
| Base | 8453 | ETH | Clanker launches, Guard, live board, creator fees |

One chain, done properly.

## Honest status

| Status | What |
| --- | --- |
| ✅ Live | Hosted read-only MCP (12 tools), Guard, live board, safety tools, fee calculator |
| 🧪 Preview | Policy builder and agent templates (local only — enforcement is not live yet) |
| 🗺️ Planned | Agent-wallet enforcement, autopilot, privacy relay, Safe execution, inheritance switch, tag-to-buy |
| 🪙 $QUIVERLINE | Moving to Base + Clanker — no official Base contract yet; verify by contract, never by symbol |

## Security

Quiverline never holds keys and cannot send transactions. Scores and simulations are snapshots with visible factors — always verify in your wallet before signing. Never paste a private key or seed phrase into any tool, including this one.

## Contributing

Issues and pull requests are welcome. One hard rule: keep the read-only boundary. No tool may sign, send, or ask for secrets.

## Community

- Website: [quiverline.xyz](https://quiverline.xyz)
- GitHub: [@quiverline](https://github.com/quiverline)
- X: [@usequiverline](https://x.com/usequiverline)
- MCP endpoint: `https://quiverline.xyz/mcp`
- $QUIVERLINE: CA `(no official Base contract yet)` — verify by contract, never by symbol

## License

MIT © 2026 Quiverline
