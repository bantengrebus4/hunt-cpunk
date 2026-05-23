<p align="center">
  <img height="300" height="auto" src="https://github.com/sipalingnode/sipalingnode/blob/main/logo.png">
</p>

<h2 align="center"><b>Follow Community Team</b></h2>
<p align="center">
  <a href="https://www.airdropasc.com" target="_blank"><img src="https://github.com/sipalingnode/sipalingnode/blob/main/logo.png" width="50"/></a>&nbsp;&nbsp;&nbsp;
  <a href="https://t.me/airdropasc" target="_blank"><img src="https://github.com/user-attachments/assets/56e7f6ee-18b7-4b36-becc-ec6e4de7bff9" width="50"/></a>&nbsp;&nbsp;&nbsp;
  <a href="https://x.com/Autosultan_team" target="_blank"><img src="https://github.com/user-attachments/assets/fbb43aa4-9652-4a49-b984-5cf032b6b1ac" width="50"/></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.youtube.com/@ZamzaSalim" target="_blank"><img src="https://github.com/user-attachments/assets/c15509f9-acb7-49ce-989a-5bac62e7e549" width="50"/></a>
</p>

---

# HUNT CPUNK
- Max Supply 10K
- Mint Price: 0.001111 ETH L1
- Link Mint: https://unixpunks.xyz/#hunt
- Market: https://opensea.io/collection/cpunks-654212589
## Install Node.js
```
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
apt install -y nodejs
```
## Clone Repository
```
git clone https://github.com/sipalingnode/hunt-cpunk.git
cd hunt-cpunk
```
## Install Depency
```
npm init -y
npm install axios
```
## Submit address evm
```
nano data.txt
```
**Save gunakan `CTRL+X+Y lalu Enter`**
## Try Hunting
```
node bot.js
```

---

# JAY MINING (mining.thejaynetwork.com)
- Pool   : `wss://api-pool.winnode.xyz` (winnode)
- Chain  : Jay Network mainnet (`thejaynetwork`)
- Token  : JAY (`ujay`, prefix `yjay`)
- Reward : PPLNS, 50 JAY / block (fee pool 1.5%)

## Install
```
npm install axios ws
```

## Submit address Jay Network
```
nano wallets.txt
```
Isi address Keplr wallet `yjay1...` per baris (maks 20 wallet, lebih = 403 ban IP).

**Save gunakan `CTRL+X+Y lalu Enter`**

## Run Mining
```
node mine.js
```
atau via npm:
```
npm run mine
```

## Catatan
- Skrip ambil `ws-token` dari `https://mining.thejaynetwork.com/api/ws-token` lalu konek ke pool via WebSocket.
- Stop dengan `CTRL+C`, skrip kirim `stop_mining` & cetak ringkasan reward.
- Kalau IP kena Vercel checkpoint / pool 403, ganti VPS / pakai proxy.
