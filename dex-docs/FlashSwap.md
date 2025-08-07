# Flash Swaps

This guide explains how to use **flash swaps** with the Surge protocol.

Flash swaps enable users to withdraw tokens from a Surge pool and execute arbitrary logic, as long as the borrowed tokens (plus fee) are returned within the same transaction.

## **Overview**

Flash swaps (also called **Flash**) allow you to withdraw **one or both tokens** from a Surge pool without upfront collateral.

You can use the withdrawn tokens for any on-chain operation, such as:

- Arbitrage
- Collateral swaps
- Liquidations

At the end of the transaction, you must either:

- Repay the withdrawn amount **plus a small fee**, or
- Return equivalent value in the other token (via a swap)

## **How It Works**

The Pool contract exposes the flash() function:

```solidity
function flash(
    address recipient,
    uint256 amount0,
    uint256 amount1,
    bytes calldata data
) external;
```

---

When flash() is called:

1. The pool sends **amount0** and/or **amount1** to the recipient.
2. The pool invokes IFlashCallback.flashCallback() on msg.sender, passing the amounts and data.
3. Your contract (caller) must return the borrowed tokens **plus fee** before flashCallback finishes.

## **Example Usage**

### **1. Call flash() on the Pool contract**

```solidity
pool.flash(
    address(this),  // Recipient of tokens
    amount0,        // Amount of token0 to withdraw
    amount1,        // Amount of token1 to withdraw
    abi.encode(myCustomData)
);
```

---

### **2. Implement the callback**

Your contract must implement the IFlashCallback interface:

```solidity
interface IFlashCallback {
    function flashCallback(
        address recipient,
        uint256 fee0,
        uint256 fee1,
        bytes calldata data
    ) external;
}
```

Example callback:

```solidity
function flashCallback(
    address recipient,
    uint256 fee0,
    uint256 fee1,
    bytes calldata data
) external override {
    // Use withdrawn tokens (arbitrage, liquidation, etc.)

    // Repay the amounts + fees to the pool
    IERC20(token0).transfer(poolAddress, amount0 + fee0);
    IERC20(token1).transfer(poolAddress, amount1 + fee1);
}
```

---

## **Flash Swap Fees**

| **Token Borrowed** | **Fee (in basis points, same as pool fee tier)** |
| --- | --- |
| token0 | **Pool’s swap fee tier (e.g., 0.05%, 0.3%, 1%)** |
| token1 | **Pool’s swap fee tier** |

The flash fee is **the same as the pool’s swap fee tier**.

## Resources

- [Pool Contract Reference](https://github.com/syv-labs/surge-core/blob/master/contracts/Pool.sol)
- [IFlashCallback Interface](https://github.com/syv-labs/surge-core/blob/master/contracts/interfaces/callback/IFlashCallback.sol)
- [Example contract](https://github.com/syv-labs/surge-periphery/blob/master/contracts/examples/PairFlash.sol)