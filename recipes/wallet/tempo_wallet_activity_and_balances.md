# Wallet Activity + Token Balances (Last N Days)

**What this does:** SQL snippets to (1) fetch a wallet’s recent transaction activity for the last N days, and (2) fetch current token balances for that wallet.

**Use cases:** wallet dashboards, portfolio trackers, monitoring, analytics.

---

## Parameters
Replace:
- `{{WALLET_ADDRESS}}` with the wallet (0x…)
- `{{DAYS}}` with the number of days (e.g. 7, 30, 90)

---

## 1) Recent wallet transactions (last N days)

```sql
SELECT
  tx.block_timestamp,
  tx.tx_hash,
  tx.from_address,
  tx.to_address,
  tx.value,
  tx.token_address,
  tx.token_symbol,
  tx.token_amount,
  tx.usd_value
FROM tempo.core.fact_transactions tx
WHERE (
  tx.from_address = LOWER('{{WALLET_ADDRESS}}')
  OR tx.to_address = LOWER('{{WALLET_ADDRESS}}')
)
AND tx.block_timestamp >= NOW() - INTERVAL '{{DAYS}} days'
ORDER BY tx.block_timestamp DESC;
SELECT
  b.wallet_address,
  b.token_address,
  b.token_symbol,
  b.balance,
  b.usd_value
FROM tempo.core.fact_token_balances b
WHERE b.wallet_address = LOWER('{{WALLET_ADDRESS}}')
ORDER BY b.usd_value DESC;
Notes

Schema/table names may vary by network; verify against the latest Allium schema docs.

If your environment expects different timestamp functions, adjust NOW() / INTERVAL accordingly.
