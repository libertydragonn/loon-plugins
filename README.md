# Loon Plugins

個人自用的 [Loon](https://nsloon.app/) 插件集合，透過 GitHub Raw 連結直接訂閱與更新，無需手動同步本地檔案。

---

## 插件列表

| 插件 | 說明 | 一鍵安裝（iOS） | 訂閱連結（Raw） |
| :--- | :--- | :--- | :--- |
| [Mainland_DNS.lpx](./Mainland_DNS.lpx) | 赴陸專用阿里／騰訊加密 DNS 與國內域名分流（平時在港關閉） | [一鍵導入 Loon](https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Flibertydragonn%2Floon-plugins%2Fmain%2FMainland_DNS.lpx) | [Raw 直鏈](https://raw.githubusercontent.com/libertydragonn/loon-plugins/main/Mainland_DNS.lpx) |

---

## `Mainland_DNS.lpx` — 大陸加密 DNS（赴陸時開啟）

### 設計理念與適用情境
專為**常駐香港／海外、偶爾往返中國大陸**的使用者設計，兼顧隱私與兩地連通性：

- **在香港／海外（插件保持關閉）**：主設定僅保留海外加密 DNS（例如 AdGuard DoQ／DoH + Cloudflare DoH／DoH3），所有查詢（包含 `.cn`、淘寶、微信等）均不接觸大陸 DNS。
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
