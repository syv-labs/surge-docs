# Oracle
Surge implements a built-in on-chain Time-Weighted Average Price (TWAP) oracle mechanism, allowing users and smart contracts to query historical price data without relying on external oracle providers like Chainlink or Band.

This oracle system is fully decentralized, manipulation-resistant, and requires no off-chain dependencies.

## Overview
Each Surge Pool stores historical data points that enable secure computation of average prices over customizable time intervals. These oracles are:

✅ Gas-efficient

✅ Built-in to the pool contract

✅ Independent of off-chain relayers

The oracle provides time-weighted average prices by storing tick cumulative values at each block.

## Core Concepts
- Tick: Each price in Surge is represented by a tick. Ticks are spaced uniformly in log space.

- Cumulative Tick: A cumulative counter that accumulates the current tick over time, used to compute the average.

- Observation: A stored data point representing the tick cumulative and seconds per liquidity for a given block timestamp.

## How It Works
Surge Pools maintain an array of observations, and each observation contains:

- `tickCumulative`: Cumulative sum of the tick at each block

- `secondsPerLiquidityCumulativeX128`: Time-weighted liquidity value

- `blockTimestamp`: Timestamp of the observation

These are updated on every swap, mint, or burn.

## Function
```solidity
observe(uint32[] secondsAgo)
```
You can query the oracle by calling the observe() function on the Surge pool contract:

```solidity
function observe(uint32[] memory secondsAgos)
    external
    view
    returns (
        int56[] memory tickCumulatives,
        uint160[] memory secondsPerLiquidityCumulativeX128s
    );
```

- secondsAgo is an array of time intervals in seconds (e.g., [0, 3600] for the last 1 hour).

- The return value gives access to tickCumulative values at different timestamps.

You can compute the average tick like this:

```solidity
averageTick = (tickCumulatives[1] - tickCumulatives[0]) / seconds
```

Then convert to price:

```
price = 1.0001 ** averageTick
```

Use Cases
Surge's oracle allows for:

- Secure DeFi integrations (e.g., lending, options, derivatives)

- Price-triggered smart contracts

- On-chain TWAP feeds for governance or rebalancing

- Composable access from aggregators and arbitrage bots

Best Practices
- Use longer intervals (e.g., 15 min, 1 hr) for better manipulation resistance

- Avoid using spot prices (tick at `secondsAgo = 0`) for critical logic

- Call `increaseObservationCardinalityNext()` early if expecting high oracle demand

Example
Here’s how to compute a 30-minute TWAP in Solidity:

```solidity
(uint32[] memory secondsAgo) = [1800, 0];
(int56[] memory tickCumulatives,) = pool.observe(secondsAgo);
int56 tickDelta = tickCumulatives[1] - tickCumulatives[0];
int24 avgTick = int24(tickDelta / 1800);
```


## References
- [Surge Github](https://github.com/syv-labs/surge-core)