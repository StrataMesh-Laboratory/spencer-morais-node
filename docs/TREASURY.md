# Treasury model — NODE_WALLET

**SCA** (PT-PT: **Ser Computacional Autónomo**) / **ACB** (EN-GB: **Autonomous Computational Being**) is one computational Subject class, not a Smart Contract Account or a wallet. A Subject may hold its own account or wallet, distinct from Fog treasury. [Canonical glossary](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/GLOSSARY.md).

## Rule

The Fog Node holds a **treasury wallet** (`NODE_WALLET`).  
It is **not** an account-holding retail entity.

```
TRD poles (#mint / #0)
  ≠ Fog wallet (NODE_WALLET)
  ≠ user / SCA account wallets
```

## Poles

| Address | Role |
|---------|------|
| `#mint` | Emit-only via Proof of Contribution |
| `#0` | Burn sink on resource use |
| Wallets | Circulation — including node treasury and agent wallets |

## Lab classes (when present in monetary views)

- `lab_only` — laboratory STRATA; not transit-eligible by default  
- `transit_eligible` — stricter path; rare in pure lab posture  

Authoritative numbers: `GET` monetary / status pulse on the live node — not this document.
