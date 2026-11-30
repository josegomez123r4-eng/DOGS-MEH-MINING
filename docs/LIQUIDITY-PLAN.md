# DOGS MEH — Initial Liquidity Plan

## Approved starting budget

- Target total pool value: **USD $50**.
- Intended initial split: **USD $25 worth of DOGS MEH** and **USD $25 worth of the network's native TON asset**.
- This is a planning target only. No wallet has been connected, no tokens have been created or transferred, and no liquidity has been added.

## Before creating the pool

1. Confirm the DOGS MEH token contract / Jetton master address and total supply.
2. Confirm the exact DEX and supported pool format (for example, verify current STON.fi support and requirements).
3. Confirm the native asset ticker and decimals used by the selected network/DEX. Do not assume that “GRAM” is the current on-chain ticker; verify the actual asset identifier.
4. Calculate the token quantity corresponding to the USD $25 allocation using a deliberately chosen initial price.
5. Show the user the final pair, token amounts, estimated pool price, fees, price impact, and risks before any transaction.
6. Obtain explicit approval before signing, transferring tokens, or creating/funding a pool.

## Important constraints

- The $50 target is the total initial pool value, not $50 on each side.
- Actual quantities will vary with the selected initial price and the native asset's market price.
- A small pool can have high slippage and substantial price volatility. It does not guarantee buyers, trading volume, or a stable price.
- DOGS MEH must remain completely separate from ARNOLD: do not reuse ARNOLD wallets, treasury, token contracts, Supabase project, secrets, or backend services.
- Do not deploy or execute financial transactions as part of this planning document.
