# 🎥 WebRTC 學習範例集

這是一系列 WebRTC 最小可跑範例，幫助你從零開始理解 WebRTC 的核心概念。

## 📋 目錄

| 檔案 | 說明 | 難度 |
|------|------|------|
| [index.html](#1-手動-sdp-交換) | 手動 SDP 交換（視訊） | ⭐ 入門 |
| [auto-exchange.html](#2-自動-sdp-交換) | 自動 SDP 交換（視訊） | ⭐ 入門 |
| [datachannel-chat.html](#3-datachannel-聊天同頁面) | DataChannel 聊天（同頁面） | ⭐⭐ 進階 |
| [cross-tab-chat.html](#4-跨分頁聊天) | 跨分頁 P2P 聊天 | ⭐⭐ 進階 |

---

## 🚀 快速開始

### 1. 啟動本地伺服器

```bash
# 使用 Python
cd webrtc
python -m http.server 8080

# 或使用 Node.js
npx serve .
```

### 2. 開啟瀏覽器

訪問 http://localhost:8080

---

## 📚 範例說明

### 1. 手動 SDP 交換
**檔案：** `index.html`  
**網址：** http://localhost:8080

這是最基礎的範例，讓你**手動複製貼上** SDP 和 ICE Candidate，完整體驗 WebRTC 連線流程。

**使用方式：**
1. 開啟兩個瀏覽器分頁
2. 兩邊都點擊「啟動攝影機」
3. 分頁 A：建立 Offer → 複製 SDP
4. 分頁 B：貼上 Offer → 建立 Answer → 複製 SDP
5. 分頁 A：貼上 Answer
6. 兩邊交換 ICE Candidates
7. 連線建立！

**學習重點：**
- SDP 何時產生（`createOffer()` / `createAnswer()`）
- SDP 何時被設定（`setLocalDescription()` / `setRemoteDescription()`）
- ICE Candidate 的作用

---

### 2. 自動 SDP 交換
**檔案：** `auto-exchange.html`  
**網址：** http://localhost:8080/auto-exchange.html

在同一個頁面建立兩個 Peer，自動完成 SDP 交換。適合觀察完整流程。

**使用方式：**
- 點擊「🚀 一鍵啟動連線」：自動完成所有步驟
- 點擊「👣 逐步執行」：一步一步觀察

**學習重點：**
- 視覺化的連線時間軸
- Peer A（發起方）與 Peer B（接收方）的角色差異
- ICE Candidate 的 Trickle 機制

---

### 3. DataChannel 聊天（同頁面）
**檔案：** `datachannel-chat.html`  
**網址：** http://localhost:8080/datachannel-chat.html

展示如何使用 `RTCDataChannel` 傳送文字訊息。

**使用方式：**
1. 點擊「建立連線」
2. 在 Peer A 或 Peer B 輸入訊息並發送

**學習重點：**
- `createDataChannel()` 建立通道
- `ondatachannel` 事件接收通道
- `send()` 發送資料
- `onmessage` 接收資料

---

### 4. 跨分頁聊天
**檔案：** `cross-tab-chat.html`  
**網址：** http://localhost:8080/cross-tab-chat.html

真正的跨分頁 P2P 聊天，使用 `BroadcastChannel` 模擬 Signaling Server。

**使用方式：**
1. 開啟兩個瀏覽器分頁
2. 第一個分頁選擇「🔵 Peer A」
3. 第二個分頁選擇「🔴 Peer B」
4. 等待連線建立後即可聊天

**學習重點：**
- 理解 Signaling Server 的作用
- BroadcastChannel API 的使用
- 真實的跨環境 P2P 通訊

---

## 🧠 WebRTC 核心概念

### 連線流程

```
┌─────────────────────────────────────────────────────────────┐
│                      WebRTC 連線流程                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Peer A (發起方)              Peer B (接收方)                │
│       │                            │                        │
│       │  1. getUserMedia()         │  1. getUserMedia()     │
│       │                            │                        │
│       │  2. createOffer()          │                        │
│       │  3. setLocalDescription()  │                        │
│       │                            │                        │
│       │ ──── Offer SDP ──────────► │                        │
│       │                            │  4. setRemoteDescription()
│       │                            │  5. createAnswer()     │
│       │                            │  6. setLocalDescription()
│       │ ◄──── Answer SDP ───────── │                        │
│       │                            │                        │
│       │  7. setRemoteDescription() │                        │
│       │                            │                        │
│       │ ◄─── ICE Candidates ─────► │  (雙向交換)            │
│       │                            │                        │
│       │ ═══════ P2P 連線建立 ═══════ │                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 關鍵術語

| 術語 | 說明 |
|------|------|
| **SDP** | Session Description Protocol，描述媒體能力（編碼格式、解析度等） |
| **Offer** | 發起方產生的 SDP，表示「我支援這些格式」 |
| **Answer** | 接收方產生的 SDP，表示「我選擇這些格式」 |
| **ICE** | Interactive Connectivity Establishment，用於 NAT 穿透 |
| **ICE Candidate** | 網路路徑資訊（IP、Port、協議） |
| **STUN** | 用於發現自己的公網 IP |
| **TURN** | 當 P2P 無法直連時的中繼伺服器 |
| **Signaling** | 交換 SDP 和 ICE 的機制（WebRTC 不規定，自己實作） |
| **DataChannel** | 用於傳送任意資料（文字、檔案等） |

### 核心 API

```javascript
// 1. 取得媒體
const stream = await navigator.mediaDevices.getUserMedia({
    video: true,
    audio: true
});

// 2. 建立連線
const pc = new RTCPeerConnection({
    iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
});

// 3. 加入媒體軌道
stream.getTracks().forEach(track => pc.addTrack(track, stream));

// 4. 建立 DataChannel（發起方）
const channel = pc.createDataChannel('chat');

// 5. 接收 DataChannel（接收方）
pc.ondatachannel = (event) => {
    const channel = event.channel;
};

// 6. 建立 Offer
const offer = await pc.createOffer();
await pc.setLocalDescription(offer);

// 7. 接收 Offer 並建立 Answer
await pc.setRemoteDescription(offer);
const answer = await pc.createAnswer();
await pc.setLocalDescription(answer);

// 8. 設定 Answer
await pc.setRemoteDescription(answer);

// 9. 交換 ICE Candidate
pc.onicecandidate = (event) => {
    if (event.candidate) {
        // 傳送給對方
    }
};
await pc.addIceCandidate(candidate);
```

---

## 🔧 進階主題

完成這些範例後，你可以繼續學習：

1. **實作真正的 Signaling Server**
   - 使用 WebSocket
   - 使用 Socket.io

2. **多人視訊會議**
   - Mesh 架構（每個人連接所有人）
   - SFU 架構（Selective Forwarding Unit）

3. **螢幕分享**
   - `getDisplayMedia()` API

4. **錄製**
   - `MediaRecorder` API

5. **NAT 穿透**
   - 設定 TURN Server
   - 理解 ICE 候選類型（host, srflx, relay）

---

## 📖 參考資源

- [MDN WebRTC API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)
- [WebRTC 官方網站](https://webrtc.org/)
- [WebRTC samples](https://webrtc.github.io/samples/)

---

## 📝 License

MIT License - 自由使用於學習和專案中。
