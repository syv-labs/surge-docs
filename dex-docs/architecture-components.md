# Architecture Components

### **Core Contracts**

- **Factory.sol:** Deploys and manages pools.
- **Pool.sol:** Core contract managing swaps, liquidity, and fees.
- **TickMath.sol:** Handles price-tick mapping.
- **SwapRouter.sol (Periphery):** Facilitates multi-hop swaps.
- **NonfungiblePositionManager.sol:** Manages NFT LP positions.

### **Key Modules within Pool.sol**

- **Swap()** — Executes token swaps.
- **Mint() / Burn()** — Adjusts liquidity within a price range.
- **Collect()** — Withdraws accrued fees.
- **Observation Oracle** — TWAP calculation.

### **Key Data Structures**

- **Ticks:** Discrete price points where liquidity changes.
- **Positions:** Mappings of owner + tick ranges.

**Observations:**

Historical data for oracle computations

![alt text](Untitled-2025-05-06-1821.png)