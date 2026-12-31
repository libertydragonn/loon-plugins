# Loon Plugins & Config

個人自用的 [Loon](https://nsloon.app/) 去敏分流設定模板與插件集合，透過 GitHub Raw 連結直接訂閱、備份與跨裝置更新。

---

## 總覽

| 檔案 | 類型 | 說明 | 一鍵安裝（iOS） | 訂閱連結（Raw） |
| :--- | :--- | :--- | :--- | :--- |
| [Loon_HK_ZeroLeak.conf](./Loon_HK_ZeroLeak.conf) | 設定模板 | 去敏完整分流設定（香港／海外零大陸 DNS 洩漏 + 內地直連 + AI／TikTok 獨立分組） | [一鍵導入 Loon](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FLoon_HK_ZeroLeak.conf) | [Raw 直鏈](https://raw.githubusercontent.com/libertydragonn/loon-plugins/main/Loon_HK_ZeroLeak.conf) |
| [Mainland_DNS.lpx](./Mainland_DNS.lpx) | 插件 | 赴陸專用阿里／騰訊加密 DNS 與國內域名分流（平時在港關閉） | [一鍵導入 Loon](https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FMainland_DNS.lpx) | [Raw 直鏈](https://raw.githubusercontent.com/libertydragonn/loon-plugins/main/Mainland_DNS.lpx) |

---

## `Loon_HK_ZeroLeak.conf` — 去敏分流設定模板

### 核心特色
- **完全去敏、安全公開**：不含任何個人節點、WireGuard 私鑰、機場訂閱連結或 MITM CA 憑證（`[Proxy]`、`[Remote Proxy]`、`ca-p12`、`ca-passphrase` 均留空）。
- **香港／海外零大陸 DNS 與零洩漏**：
  - 主設定 `[General]` 僅使用純海外無過濾加密 DNS：**AdGuard Unfiltered（無過濾版）DoQ／DoH + Cloudflare DoH／DoH3**（`unfiltered.adguard-dns.com`／`94.140.14.140`，且移除 `system` 以防路由器過濾 DNS 干擾），並將 `[Host]` 留空，確保在香港連 `.cn`、淘寶、微信都不接觸阿里／騰訊 DNS。改用無過濾版可避免 DNS 層誤殺 TikTok 的 `tnc0-normal-alisg.tiktokv.com`／`log.byteoversea.com`（特別在 Tailscale／WireGuard 等 Layer-3 節點上會導致連線失敗），去廣告統一交由規則層 `AdBlock` 控制。
  - `GEOIP,cn,Domestic,no-resolve` 加上 `no-resolve`，且 9 組遠端規則集皆已確認不含會強制觸發本地 DNS 解析的 IP／GEOIP 條目，避免代理域名在命中 `FINAL` 前洩漏本地 DNS。
- **內地直連、海外代理、AI 與 TikTok 避開香港鎖區**：
  - 國內域名與純中國 IP 走 `Domestic`（預設 `DIRECT`），`Apple` 與區網預設 `DIRECT`，廣告規則走 `AdBlock`（預設 `REJECT`）。
  - 獨立 `AI` 策略組預設排除 `HK`，並於本機 `[Rule]` 補充 16 條常用 AI 域名規則（ChatGPT、Claude、Perplexity、Grok、Gemini、Cursor、Copilot 等）。
  - 獨立 `TikTok` 策略組同樣排除 `HK`，並於本機 `[Rule]` 補充 **29 條純海外 TikTok 規則**（Loon 本機 `[Rule]` 優先權高於 `[Remote Rule]`，可防止 `Ads_AWAvenue` 誤攔及海外 CDN 掉入 `ChinaDomain.list` 直連）；刻意不含 `bytedance.com`／`snssdk.com`／`pstatp.com`，確保抖音維持 `Domestic` 直連互不干擾。
- **內建赴陸切換與 Tailscale 支援**：
  - 已預先關聯 `Mainland_DNS.lpx` 插件（預設 `enabled=false`）。
  - `bypass-tun` 刻意保留 `100.64.0.0/10`，方便搭配 Loon 原生 Tailscale 節點使用；並保留 `controlplane.tailscale.com` 直連防迴圈規則。

### 架構摘要

#### 1. 節點篩選器（`[Remote Filter]` 共 7 組）
- `ALL_Filter`：匹配所有節點（`.*`）
- `HK_Filter`、`TW_Filter`、`SG_Filter`、`KR_Filter`、`US_Filter`
- `JP_Filter`：已涵蓋英文城市名 `Tokyo|Osaka`（`(?i)(日本|川日|东京|大阪|泉日|埼玉|沪日|深日|JP|Japan|Tokyo|Osaka)`）

#### 2. 策略組（`[Proxy Group]` 共 17 組）

| 類別 | 策略組 | 類型 | 預設行為／說明 |
| :--- | :--- | :--- | :--- |
| **主出口／自動** | `Available` | `select` | 手動主出口（含 `Auto`、地區分組、`DIRECT`、`ALL_Filter`） |
| **主出口／自動** | `Auto` | `url-test` | 自動對 `ALL_Filter` 測速擇優（間隔 600s、容差 100ms） |
| **功能分組** | `AI` | `select` | 獨立 AI 出口（排除 `HK`，含 `Available`、`US`、`JP`、`SG`、`TW`、`KR`、`ALL_Filter`） |
| **功能分組** | `TikTok` | `select` | 獨立 TikTok 出口（排除 `HK`，含 `Available`、`TW`、`JP`、`SG`、`US`、`KR`、`ALL_Filter`，搭配本機 29 條純海外規則且不影響抖音直連） |
| **功能分組** | `Streaming` | `select` | 海外串流媒體（`ProxyMedia`） |
| **功能分組** | `YouTube` | `select` | YouTube 專屬分流 |
| **功能分組** | `Telegram` | `select` | Telegram 專屬分流（優先 `SG`） |
| **功能分組** | `Apple` | `select` | 預設 `DIRECT`（可切換代理） |
| **功能分組** | `Domestic` | `select` | 國內流量，預設 `DIRECT` |
| **功能分組** | `AdBlock` | `select` | 廣告攔截，預設 `REJECT` |
| **功能分組** | `Final` | `select` | 兜底流量，預設 `Available`（可切 `DIRECT`） |
| **地區分組** | `HK` | `fallback` | 香港節點故障轉移（`HK_Filter`） |
| **地區分組** | `TW` / `SG` / `JP` / `KR` / `US` | `select` | 各對應地區篩選器 |

#### 3. 遠端規則訂閱（`[Remote Rule]` 共 9 組）

| 順序 | 標籤 | 策略組 | 來源 |
| :---: | :--- | :--- | :--- |
| 1 | `Lan` | `DIRECT` | `blackmatrix7/ios_rule_script`（`Lan.list`） |
| 2 | `Ads_AWAvenue` | `AdBlock` | `Repcz/Tool`（`Ads_AWAvenue.list`） |
| 3 | `AI` | `AI` | `Repcz/Tool`（`AI.list`） |
| 4 | `YouTube` | `YouTube` | `Loon0x00/LoonLiteRules`（`proxy/YouTube.list`） |
| 5 | `Telegram` | `Telegram` | `Loon0x00/LoonLiteRules`（`proxy/Telegram.list`） |
| 6 | `ProxyMedia` | `Streaming` | `Repcz/Tool`（`ProxyMedia.list`） |
| 7 | `Apple` | `Apple` | `Repcz/Tool`（`Apple.list`） |
| 8 | `Global` | `Available` | `Repcz/Tool`（`ProxyGFW.list`） |
| 9 | `ChinaDomain` | `Domestic` | `Repcz/Tool`（`ChinaDomain.list`） |

### 安裝方式

#### 方法一：iPhone 一鍵導入（推薦）
在 iPhone 上直接點擊下方連結，即可喚起 Loon 並匯入設定模板：

- 👉 **[一鍵導入 `Loon_HK_ZeroLeak.conf` 至 Loon](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FLoon_HK_ZeroLeak.conf)**

#### 方法二：手動複製連結導入
1. 開啟 **Loon → 配置 → 右上角 `+` → 從 URL 匯入**。
2. 貼上以下 Raw 連結並儲存：
   ```text
   https://raw.githubusercontent.com/libertydragonn/loon-plugins/main/Loon_HK_ZeroLeak.conf
   ```
3. （可選）若使用 iOS「捷徑」或瀏覽器網址列喚起，也可使用 URL Scheme：
   ```text
   loon://import?sub=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FLoon_HK_ZeroLeak.conf
   ```

### 匯入後必做檢查清單
1. **新增自己的節點或訂閱**：前往 `[Proxy]` 或 `[Remote Proxy]` 加入你的 WireGuard、VPS 或訂閱連結（切勿將含 Token／私鑰的內容提交到公開倉庫）。
2. **避免 AI 與 TikTok 命中香港節點鎖區**：若 `Available` 選用香港節點，請記得將 **`AI`** 與 **`TikTok`** 策略組手動切換至非港地區（`AI`：`US`／`JP`／`SG`／`TW`／`KR`；`TikTok`：`TW`／`JP`／`SG`／`US`／`KR`）。
3. **（可選）啟用 Tailscale 內網分流**：若已在 `[Proxy]` 新增名為 `Tailscale` 的節點，請取消 `[Rule]` 區塊內以下兩行的註解：
   ```ini
   IP-CIDR,100.64.0.0/10,Tailscale,no-resolve
   DOMAIN-SUFFIX,ts.net,Tailscale
   ```
4. **（可選）生成個人 MITM 憑證**：若需搭配需解密 HTTPS 的插件（如去廣告或字幕增強），請於 **Loon → 配置 → MITM → 憑證管理** 自行生成、安裝並前往 iOS「設定 → 一般 → 關於本機 → 憑證信任設定」開啟完全信任。

---

## `Mainland_DNS.lpx` — 大陸加密 DNS（赴陸時開啟）

### 設計理念與適用情境
專為**常駐香港／海外、偶爾往返中國大陸**的使用者設計，兼顧隱私與兩地連通性：

- **在香港／海外（插件保持關閉）**：主設定僅保留海外無過濾加密 DNS（例如 AdGuard Unfiltered（無過濾版）DoQ／DoH + Cloudflare DoH／DoH3），所有查詢（包含 `.cn`、淘寶、微信等）均不接觸大陸 DNS。
- **在中國大陸（一鍵開啟插件）**：由於境內網路環境常阻斷或限速海外 DoQ／DoH，開啟本插件後會自動追加阿里與騰訊加密 DNS，並針對常見國內域名精準指定上游，確保直連服務流暢不卡頓。

> **運作機制**：Loon 插件內的 `[General]` DNS 設定採用**追加合併**模式，不會覆蓋主設定；關閉插件後追加的 DNS 與 `[Host]` 規則即自動撤銷。

### 開啟後生效的內容

#### 1. 全域追加加密 DNS（`[General]`）
- **DoH（TCP 443）**：
  - 阿里 DNS：`https://223.5.5.5/dns-query`
  - 騰訊 DNSPod：`https://1.12.12.12/dns-query`
- **DoQ（UDP 853）**：
  - 阿里 DoQ：`quic://dns.alidns.com`

#### 2. 國內核心域名專屬分流（`[Host]` 共 24 條）
- **騰訊／微信系 → 騰訊 DNSPod DoH（`https://1.12.12.12/dns-query`）**（5 條）：
  - `*.qq.com`、`*.wechat.com`、`*.weixin.com`、`*.tencent.com`、`*.gtimg.com`
- **`.cn` 與主流國內服務 → 阿里 DoH（`https://223.5.5.5/dns-query`）**（19 條）：
  - `*.cn`、`*.taobao.com`、`*.tmall.com`、`*.alipay.com`、`*.alicdn.com`、`*.aliyun.com`、`*.baidu.com`、`*.bdstatic.com`、`*.bilibili.com`、`*.hdslb.com`、`*.douyin.com`、`*.bytedance.com`、`*.jd.com`、`*.meituan.com`、`*.dianping.com`、`*.xiaohongshu.com`、`*.weibo.com`、`*.163.com`、`*.amap.com`

---

### 安裝方式

#### 方法一：iPhone 一鍵導入（推薦）
在 iPhone 上直接點擊下方連結，即可喚起 Loon 並匯入插件：

- 👉 **[一鍵導入 `Mainland_DNS.lpx` 至 Loon](https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FMainland_DNS.lpx)**

#### 方法二：手動複製連結導入
1. 開啟 **Loon → 插件 → 右上角 `+`**。
2. 貼上以下 Raw 連結並儲存：
   ```text
   https://raw.githubusercontent.com/libertydragonn/loon-plugins/main/Mainland_DNS.lpx
   ```
3. （可選）若使用 iOS「捷徑」或瀏覽器網址列喚起，也可使用 URL Scheme：
   ```text
   loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FMainland_DNS.lpx
   ```

---

### 日常使用與防洩漏建議

1. **切換習慣**：
   - 在香港／海外：於 Loon 插件清單將 **`大陸加密DNS（赴陸時開啟）`** 保持**關閉**。
   - 前往中國大陸：將開關切為**開啟**；回到香港後再**關閉**（如欲立即套用，可順手清除一次 Loon DNS 快取）。
2. **防本地 DNS 洩漏搭配**：
   - 建議主設定搭配國內域名規則集（如 `ChinaDomain`）直連，並將 `GEOIP,cn` 規則加上 **`no-resolve`**（`GEOIP,cn,Domestic,no-resolve`），避免代理域名在命中 `FINAL` 前觸發本地 DNS 解析。
3. **同步更新**：
   - 本插件透過 GitHub 遠端訂閱管理，日後在倉庫更新 `Mainland_DNS.lpx` 後，直接於 Loon 插件頁面更新即可同步至所有裝置。
