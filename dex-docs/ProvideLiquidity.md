# Provide Liquidity

This guide explains how to add liquidity to Surge pools and manage liquidity positions.

## **Overview**

Liquidity providers (LPs) in Surge allocate capital within custom price ranges to earn trading fees. Each liquidity position is represented as an NFT (ERC-721 token).

## **Prerequisites**

- ERC-20 tokens to deposit as liquidity
- ETH to cover gas fees

## **Adding Liquidity Example**

1. **Approve Position Manager to spend tokens**

```solidity
IERC20(tokenA).approve(positionManagerAddress, amountA);
IERC20(tokenB).approve(positionManagerAddress, amountB);
```

---

1. **Mint a new liquidity position**

```solidity
positionManager.mint({
    token0: tokenA,
    token1: tokenB,
    fee: 3000, // 0.3%
    tickLower: lowerTick,
    tickUpper: upperTick,
    amount0Desired: amountA,
    amount1Desired: amountB,
    amount0Min: 0,
    amount1Min: 0,
    recipient: msg.sender,
    deadline: block.timestamp + 300
});
```

---

## **Choosing a Price Range (for providing liquidity)**

In Surge, liquidity is concentrated inside **custom price ranges**, defined by **ticks**.

### **Key Concepts**

| **Term**          | **Description**                                |
| ----------------- | ---------------------------------------------- |
| **Tick**          | Discrete step in price (pool has tick spacing) |
| **TickLower**     | Lower boundary of your active liquidity range  |
| **TickUpper**     | Upper boundary of your active liquidity range  |
| **Current Price** | Midpoint price of the pool                     |

- Liquidity is **active** and earns fees **only** when price is inside [tickLower, tickUpper]
- Tighter ranges = higher fee earnings (but more risk of being out of range)

### **Step 1: Get Pool Tick Spacing**

Each fee tier has a **tick spacing** — determines valid ticks (multiple of spacing)

```solidity
uint24 tickSpacing = pool.tickSpacing();
```

---

### **Step 2: Select Range**

Choose **tickLower** and **tickUpper** based on your strategy:

| **Strategy** | **Range**                                                   |
| ------------ | ----------------------------------------------------------- |
| Passive      | Wide range (e.g., -∞ to +∞)                                 |
| Concentrated | Narrow around current price                                 |
| One-sided    | Above or below current price (if betting on price movement) |

### **Step 3: Align Ticks**

Ticks must be aligned to spacing.

```solidity
tickLower = floorToSpacing(desiredLower, tickSpacing);
tickUpper = floorToSpacing(desiredUpper, tickSpacing);

function floorToSpacing(int24 tick, uint24 spacing) public pure returns (int24) {
    return tick - (tick % int24(spacing));
}
```

---

### **Step 4: Mint Liquidity**

Pass **tickLower** and **tickUpper** into mint():

```solidity
positionManager.mint({
    token0: tokenA,
    token1: tokenB,
    fee: fee,
    tickLower: tickLower,
    tickUpper: tickUpper,
    amount0Desired: amtA,
    amount1Desired: amtB,
    ...
});
```

---

Your liquidity is now active inside the specified range. The minted ERC-721 token represents ownership of the liquidity position.

---

## **Managing Liquidity**

You can adjust or remove liquidity from an existing position using:

- increaseLiquidity(uint256 tokenId, ...)
- decreaseLiquidity(uint256 tokenId, ...)
- collect(uint256 tokenId, ...) (to claim fees)

## **Removing Liquidity Example**

```solidity
positionManager.decreaseLiquidity({
    tokenId: positionNFT,
    liquidity: liquidityToRemove,
    amount0Min: 0,
    amount1Min: 0,
    deadline: block.timestamp + 300
});
```

---

## **Increasing Liquidity Example**

You can add more tokens to an existing position (NFT) to increase its liquidity:

```solidity
positionManager.increaseLiquidity({
    tokenId: positionNFT,
    amount0Desired: additionalAmount0,
    amount1Desired: additionalAmount1,
    amount0Min: 0, // Set >0 for slippage protection
    amount1Min: 0, // Set >0 for slippage protection
    deadline: block.timestamp + 300
});
```

- `tokenId`: The NFT representing your position.
- `amount0Desired`/`amount1Desired`: Amounts of each token to add.
- `amount0Min`/`amount1Min`: Minimum amounts to add (for slippage protection).

---

## **Collecting Fees Example**

You can claim any fees earned by your position using the `collect` function:

```solidity
positionManager.collect({
    tokenId: positionNFT,
    recipient: msg.sender,
    amount0Max: type(uint128).max,
    amount1Max: type(uint128).max
});
```

- `tokenId`: The NFT representing your position.
- `recipient`: Address to receive the collected fees.
- `amount0Max`/`amount1Max`: Maximum amounts to collect (usually set to max value to collect all available fees).

---

## **Burning a Position NFT**

Once you have removed all liquidity from a position and collected all fees, you can burn the NFT representing the position. Burning destroys the NFT and removes it from your wallet, which can help keep your wallet organized and reduce clutter.

```solidity
positionManager.burn(positionNFT);
```

- `positionNFT`: The ID of the NFT to burn. Only possible if the position has zero liquidity and no uncollected fees.

---

## **Visual Example**

| **Price Range** | **TickLower** | **TickUpper** | **Outcome**                   |
| --------------- | ------------- | ------------- | ----------------------------- |
| **Wide**        | 0.5           | 2.0           | Lower fees, active longer     |
| **Narrow**      | 0.9           | 1.1           | Higher fees, riskier          |
| **One-sided**   | 1.5           | ∞             | Provide only token0 or token1 |

---

## **Resources**

- [Nonfungible Position Manager Reference](https://github.com/syv-labs/surge-periphery/blob/master/contracts/NonfungiblePositionManager.sol)