# Bridge XRP from XRPL to XRPL EVM using Squid

Follow these steps to transfer XRP from the XRP Ledger to the XRPL EVM sidechain using Squid’s Bridge App.

## 1. Add XRPL EVM Mainnet to MetaMask

```text
Network Name:    XRPL EVM  
RPC URL:         https://rpc.xrplevm.org/  
Chain ID:        1440000  
Currency Symbol: XRP  
Block Explorer:  https://explorer.xrplevm.org  
```

Save and switch to **XRPL EVM** in MetaMask.

## 2. Open Squid’s Bridge App

Navigate to:

[https://stagenet-surge.onrender.com/#/bridge](https://stagenet-surge.onrender.com/#/bridge)

Ensure you use the live Mainnet URL.

## 3. Select Source Chain & Token

* Under **Pay**, click the chain dropdown and select **XRPL**.
* In the token list, select **XRP** (it appears only if your wallet has sufficient balance).

## 4. Connect Your XRPL Wallet

* Click **Connect Wallet** next to **Pay**.
* Choose your XRPL wallet (e.g., Xaman, Crossmark, or the XRPL MetaMask Snap).
* Approve connection to allow Squid to read your XRP balance.

## 5. Select Destination Chain & Token

* Under **Receive**, select **XRPL EVM**.
* Choose **XRP** as the token (setting up “XRPL → XRPL EVM”).

## 6. Connect Your EVM Wallet

* Click **Select Recipient**.
* Choose MetaMask (set to XRPL EVM) or paste any EVM-compatible address.
* Approve connection; your EVM address will now appear under **Receive**.

## 7. Enter Amount & Bridge

* Type the amount of XRP to send (e.g., 50).
* Review estimated fees and minimums.
* Click **Swap** (or **Bridge**) to initiate the transfer.

## 8. Confirm on Both Wallets

* In your XRPL wallet, sign the outgoing XRP transaction.
* In MetaMask, approve any “Approve Squid” or bridging call if prompted.

## 9. Verify Receipt on XRPL EVM

* Switch MetaMask to **XRPL EVM**.
* Check your XRP balance (e.g., \~47 XRP after fees) once the bridge completes.


**Note:** Always verify you are on the correct networks and using Mainnet endpoints before sending funds.
