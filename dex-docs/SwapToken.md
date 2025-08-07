# Swap Tokens

This guide explains how to perform token swaps using the Surge smart contracts.

## **Overview**

Token swaps in Surge occur within individual liquidity pools between two ERC-20 tokens. Swaps can be executed:

- **Single-hop** — Direct swap between two tokens in a single pool.
- **Multi-hop** — Swap routed through multiple pools using intermediate tokens.

For most users and integrators, swaps are facilitated via the **Router** contract for ease of use.

## **Prerequisites**

- ERC-20 tokens in your wallet (e.g., MetaMask)
- ETH to cover gas fees

## **Single-hop Swap Example**

This example demonstrates swapping token A for token B in a single pool using the Router contract.

1. **Approve Router to spend token A**

```solidity
IERC20(tokenA).approve(routerAddress, amountIn);
```

---

1. **Call exactInputSingle on Router**

```solidity
router.exactInputSingle({
	tokenIn: tokenA,
	tokenOut: tokenB,
	fee: 3000, // 0.3%
	recipient: msg.sender,
	deadline: block.timestamp + 300,
	amountIn: amountIn,
	amountOutMinimum: 0,
	sqrtPriceLimitX96: 0
});
```

---

## **Multi-hop Swap Example**

Swap token A → token B → token C in one transaction.

1. **Approve Router to spend token A**

```solidity
IERC20(tokenA).approve(routerAddress, amountIn);
```

---

1. **Call exactInput on Router**

```solidity
router.exactInput({
	path: abi.encodePacked(tokenA, feeAB, tokenB, feeBC, tokenC),
	recipient: msg.sender,
	deadline: block.timestamp + 300,
	amountIn: amountIn,
	amountOutMinimum: 0
});
```

---

## **Exact Output Swaps**

In some cases, you may want to receive an exact amount of output tokens, spending up to a maximum amount of input tokens. Surge supports this via `exactOutputSingle` and `exactOutput` functions on the Router contract.

### **Single-hop Exact Output Example**

1. **Approve Router to spend token A**

```solidity
IERC20(tokenA).approve(routerAddress, amountInMaximum);
```

2. **Call exactOutputSingle on Router**

```solidity
router.exactOutputSingle({
    tokenIn: tokenA,
    tokenOut: tokenB,
    fee: 3000, // 0.3%
    recipient: msg.sender,
    deadline: block.timestamp + 300,
    amountOut: desiredAmountOut, // Exact amount of tokenB to receive
    amountInMaximum: amountInMaximum, // Max tokenA to spend
    sqrtPriceLimitX96: 0
});
```

### **Multi-hop Exact Output Example**

1. **Approve Router to spend token A**

```solidity
IERC20(tokenA).approve(routerAddress, amountInMaximum);
```

2. **Call exactOutput on Router**

```solidity
router.exactOutput({
    path: abi.encodePacked(tokenC, feeBC, tokenB, feeAB, tokenA), // Note: path is reversed for exactOutput
    recipient: msg.sender,
    deadline: block.timestamp + 300,
    amountOut: desiredAmountOut, // Exact amount of tokenC to receive
    amountInMaximum: amountInMaximum // Max tokenA to spend
});
```

## **Resources**

- [Router Contract](https://github.com/syv-labs/surge-periphery/blob/master/contracts/SwapRouter.sol)