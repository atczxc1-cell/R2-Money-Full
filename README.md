# 🪂 R2 Money – Final Testnet Tool  

This tool automates claiming **R2 Season 0** tokens, swapping, staking, adding LP, and supports the **Pharos** & **Monad** networks.  

## 📌 Features  
- ✅ Auto-claim **R2 Season 0** tokens  
- ✅ Auto-swap, stake, and add liquidity (LP)  
- ✅ Support for **Pharos** & **Monad** networks  

---

## ⚡ Requirements Before Running  
1. **Install Node.js** (latest version recommended):  
   [https://nodejs.org](https://nodejs.org)  
2. **Get ETH testnet faucet** for gas fees:  
   - [Google Cloud Web3 Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)  
   - Or find other faucet sources on Google  
3. **Get testnet tokens**:  
   - Join Discord: [R2 Money Discord](https://discord.com/channels/1308368864505106442/1339883019556749395)  
   - In the testnet channel, send the command:  
     ```bash
     /faucet <wallet_address>
     ```
4. **Referral code** (edit in code): `FTJJY`  

---

## 🔧 Installation  
Clone the repository and install required modules:  
```bash
npm install
```  

---

## 📄 Prepare Configuration Files  
Create two files: **proxy.txt** and **wallet.txt** (make sure your OS does not automatically add hidden file extensions).  

- **proxy.txt** — Each line in the format:  
  ```
  http://user:pass@ip:port
  ```  

- **wallet.txt** — Each line is a private key:  
  ```
  0xabc123...
  0xdef456...
  ```  

---

## 👤 Generate User Agent  
Run:  
```bash
node taoagent.js
```  

---

## 🚀 Run the Tool  
Run using:  
```bash
npm start
```  
or:  
```bash
node r2v2.js
```  

---

## 🔗 Useful Links  
- Website: [https://r2.money/](https://r2.money/)  
- ETH Testnet Faucet: [Google Cloud Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)  
- Token Testnet Faucet: [R2 Money Discord](https://discord.com/channels/1308368864505106442/1339883019556749395)  

---

⚠ **Note**: This tool is for testnet use only. Make sure you have enough ETH testnet and testnet tokens before running it.  
