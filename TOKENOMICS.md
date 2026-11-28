# $OTTR Tokenomics

$OTTR launches on **Pons V2** (Robinhood Chain). The structure below is the Pons V2 standard — it is fixed by the launchpad's contracts at launch and cannot be changed afterwards by anyone, including the creator.

## Supply

- **Total supply:** 1,000,000,000 $OTTR, minted to the bonding curve at launch. No mint function afterwards.

| Portion | Share | What happens to it |
|---|---|---|
| Sold on the bonding curve | 71.4% | Bought by the public, first come first served |
| Seeds the graduation pool | 20.4% (204,081,632.65 tokens) | Moves into the Uniswap v4 pool when the curve fills |
| Locked forever | 8.2% | Locked by the Pons contracts; never circulates |

## Graduation

- The curve graduates when it has raised **4.2 ETH**.
- At graduation the pool opens on Uniswap v4 and the liquidity is **locked permanently** — there is no unlock function for anyone.

## Fees

- **Trading fee:** 1% on buys and sells (curve and pool), split **70% creator / 30% Pons protocol**. The creator share equals 0.70% of trading volume.
- **Creator tax:** **0%** — no additional tax, ever. (On Pons a creator tax, if set, is fixed forever; OTTO sets it to zero.)
- **Snipe tax (Pons standard):** a decaying tax in the first seconds after launch protects the opening from bots. Exempt wallets: **only the launcher and the fee wallet** — nobody else, and this will be stated publicly at launch.

## How creator fees are used

The exact split will be **announced in writing before launch** and added here — and every use of creator fees is **reported in public** on X with transaction links (buyback amount, treasury movements, everything). If the split ever changes, the change is announced before it takes effect — never silently.

## What does not exist

- No presale, no private round, no team allocation outside the structure above.
- No staking yield, no dividends, no promised returns of any kind.
