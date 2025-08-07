# Core concepts

Surge is a decentralized exchange (DEX) protocol that uses **concentrated liquidity** and **customizable price ranges** to enable capital-efficient token swaps and liquidity provisioning.

---

## **Concentrated Liquidity**

Unlike traditional AMMs where liquidity is distributed uniformly across all prices, Surge allows LPs to provide liquidity **only within specific price ranges**.

- LPs choose the **min and max price** (via ticks) where their liquidity is active.
- This enables **greater capital efficiency** and **higher fee earnings** for LPs.
- Outside of this range, their liquidity is inactive and not used in swaps.

---

## **Ticks and Price Ranges**

Prices in Surge pools are segmented into discrete steps called **ticks**.

When adding liquidity, LPs must specify a **tickLower** and **tickUpper** value that defines their position's price range.

- Ticks must align with the pool's **tick spacing**.
- Narrow ranges concentrate liquidity and maximize fee earnings.
- Wide ranges reduce fees but ensure constant market making.

---

## **Liquidity Positions as NFTs**

Each liquidity position in Surge is a unique **ERC-721 NFT**, meaning:

- It is **non-fungible**, tied to specific parameters (tokens, range, liquidity).
- It can be **transferred**, **increased**, **decreased**, or **burned**.
- Fees earned are associated with each NFT and can be collected separately.

This model supports **flexible liquidity management** and position tracking.

---

## **Multiple Fee Tiers**

Surge supports multiple pools per token pair, differentiated by **fee tiers**.

This enables different use cases based on the volatility of the token pair.

| Fee Tier | Use Case |
| --- | --- |
| 0.01% (100) | Best for ultra stable pairs (e.g., USDC/DAI) |
| 0.05% (500) | Best for very stable pairs |
| 0.1% (1000) | Best for stable pairs |
| 0.30% (3000) | Default for most pairs |
| 1.00% (10000) | Exotic or high-volatility pairs |

Users select the most appropriate tier when providing liquidity or swapping.

---

## **Permissionless Deployment**

Anyone can interact with Surge:

- Create pools
- Provide or withdraw liquidity
- Execute token swaps
- Build custom integrations or UIs

No admin keys, whitelists, or centralized controls exist.

---

## **Flash Swaps**

Surge supports **flash swaps**, which allow users to borrow tokens from a pool and execute arbitrary logic, provided the borrowed amount (plus fee) is returned by the end of the transaction.

This is useful for:

- Arbitrage
- Liquidations
- Collateral-free transactions

---

## **Pool Initialisation**

A pool must be **created and initialized** before swaps or liquidity can be provided.

- Use `createAndInitializePoolIfNecessary()` from `NonfungiblePositionManager`
- Initial price must be provided during pool creation

Without a pool, swaps and liquidity operations will revert.

---

## **Swap Routing and Fees**

Surge uses a **constant product formula with square root pricing** under the hood.

Trades move along a **price curve**, consuming liquidity from LPs in the active tick range.

- The protocol charges a fixed fee (based on selected tier) per trade.
- Fees are distributed proportionally to active LPs in the tick range where the trade occurs.

![alt text](flow.png)