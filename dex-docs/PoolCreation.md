# Pool Creation

Before providing liquidity **or swapping tokens** for a new token pair, a Surge pool must be deployed for that pair and fee tier. Pools are **upgradeable smart contracts**, each handling swaps and liquidity for a specific pair and fee level.

If the pool for your desired token pair and fee tier does not exist yet, you (or any user) can create it using the **NonfungiblePositionManager** contract.

### **Requirements**

- Two ERC20 tokens (token0 and token1)
- A chosen fee tier:
    - **100** → 0.01% (Low Fee)
    - **500** → 0.05% (Medium Fee)
    - **3000** → 0.3% (Default Fee)
    - **10000** → 1% (High Fee)
- A **starting price** for the pool

### **Step 1: Sort Tokens**

Tokens must be sorted by address — the token with the **lower address** is token0.

```solidity
(token0, token1) = tokenA < tokenB ? (tokenA, tokenB) : (tokenB, tokenA);
```

---

### **Step 2: Create and Initialize Pool**

Call createAndInitializePoolIfNecessary() to deploy the pool and set its initial price.

```solidity
uint160 sqrtPriceX96 = encodePriceSqrt(amountToken1, amountToken0);

positionManager.createAndInitializePoolIfNecessary(
    token0,
    token1,
    fee,
    sqrtPriceX96
);
```

---

### **Encoding Initial Price**

**sqrtPriceX96** = sqrt(price) * 2⁹⁶

Price is expressed as **token1 per token0**.

Example (1 token0 = 1 token1):

```solidity
function encodePriceSqrt(uint256 amount1, uint256 amount0) public pure returns (uint160) {
    return uint160(SqrtMathLib.sqrt(amount1 * 1e18 / amount0) * 2**96);
}
```

---

You can use helper libraries like **Surge TickMath / SqrtPriceMath** or your own math utils to compute it.

### **Step 3: Verify Pool**

After creation, you can verify the pool address:

```solidity
address pool = Factory.getPool(token0, token1, fee);
```