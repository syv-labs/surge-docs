# Bridge WETH from Ethereum Mainnet to XRPL EVM Mainnet using Axelar

Follow these steps to transfer WETH from Ethereum Mainnet into the XRPL EVM sidechain using Axelar’s Interchain Token Service.

## 1. Add XRPL EVM Mainnet to MetaMask

*(Skip if already configured)*

```text
Network Name:    XRPL EVM  
RPC URL:         https://rpc.xrplevm.org/  
Chain ID:        1440000  
Currency Symbol: XRP  
Block Explorer:  https://explorer.xrplevm.org  
```

Save and switch to **XRPL EVM** in MetaMask.

## 2. Open Axelar’s Interchain Token Service

Navigate to:

[https://interchain.axelar.dev](https://interchain.axelar.dev)

Ensure MetaMask is set to **Ethereum Mainnet**, then click **Connect Wallet**.

## 3. Enter WETH Contract Address

* WETH on Ethereum Mainnet:

  ```text
  0xC02aaA39b223FE8d0A0e5c4F27eAD9083C756Cc2
  ```

* Paste this into the **Token Address** field.

## 4. Select Source & Destination Chains

* **Source Chain:** Ethereum Mainnet
* **Destination Chain:** XRPL EVM Mainnet

The UI will confirm that WETH is deployed on both chains.

## 5. Specify Amount & Recipient

* Enter the amount of WETH to bridge (e.g., 1).
* For **Recipient**, paste your XRPL EVM MetaMask address (same across EVM networks).

## 6. Approve & Submit the Bridge

1. Click **Approve** and confirm the ERC‑20 approval in MetaMask.
2. Once approved, click **Transfer** (or **Begin Transaction**).
3. Confirm the bridge transaction in MetaMask.

## 7. Monitor the Transfer

* View Etherscan links for approval and transfer steps.
* Wait for cross‑chain finality (may take a few minutes).
* Switch MetaMask to **XRPL EVM** and verify your bridged WETH balance.

---

**Note:**
Always double‑check contract addresses and network settings before moving real funds. This Mainnet flow mirrors Axelar’s testnet demo; only the WETH address and endpoints differ.
