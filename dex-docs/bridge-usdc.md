# Bridge USDC from Ethereum Mainnet to XRPL EVM Mainnet using Axelar

Follow these steps to transfer USDC from Ethereum Mainnet into the XRPL EVM sidechain using Axelar’s Interchain Token Service.

## 1. Add XRPL EVM Mainnet to MetaMask

1. Open MetaMask and click the network dropdown.

2. Choose **Add Network → Add a network manually**.

3. Enter the following settings:

```text
Network Name:    XRPL EVM  
RPC URL:         https://rpc.xrplevm.org/  
Chain ID:        1440000  
Currency Symbol: XRP  
Block Explorer:  https://explorer.xrplevm.org  
```

4. Click **Save** and switch your active network to **XRPL EVM**.

## 2. Open Axelar’s Interchain Token Service

Navigate to:

[https://interchain.axelar.dev](https://interchain.axelar.dev)

Ensure MetaMask is set to **Ethereum Mainnet** before connecting.

## 3. Connect Your MetaMask Wallet

* Click **Connect Wallet**.
* Approve the MetaMask prompt.
* Verify your Ethereum account is displayed.

## 4. Enter the USDC Contract Address

* USDC on Ethereum Mainnet:

  ```text
  0xA0b86991c6218B36c1d19D4a2e9Eb0cE3606eB48
  ```

* Paste this address into the **Token Address** field.

## 5. Select Source & Destination Chains

* **Source Chain:** Ethereum Mainnet
* **Destination Chain:** XRPL EVM Mainnet

The interface will confirm that USDC is available on both chains.

## 6. Specify Amount & Recipient

* Enter the amount of USDC to bridge (e.g., 50).
* For **Recipient**, paste your XRPL EVM MetaMask address or any EVM-compatible address on XRPL EVM.

## 7. Approve & Submit the Transfer

1. Click **Approve** to grant Axelar permission to transfer your USDC.
2. Confirm the ERC‑20 approval transaction in MetaMask.
3. Once approved, click **Transfer** (or **Begin Transaction**).
4. Confirm the bridge transaction in MetaMask.

## 8. Monitor & Finalize

* After submission, view transaction details on Etherscan via the provided link.
* Axelar will route your USDC cross-chain; this may take a few minutes.
* Once completed, switch MetaMask to **XRPL EVM** and verify your USDC balance.

---

**Note:**

* This flow matches Axelar’s testnet demo but uses mainnet endpoints and contract addresses.
* Always double‑check network settings and contract addresses before sending any funds.
