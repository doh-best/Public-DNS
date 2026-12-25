# doh.best — 台灣在地的加密 DNS

官方網站：[doh.best](https://doh.best)

**快、乾淨、保護隱私。** doh.best 是免費的公開 DNS 服務，主伺服器位於台灣，備援位於新加坡，支援 DoH、DoT 兩種加密傳輸，讓你的每一次查詢都加密傳輸、不被竊聽。

## 為什麼選擇 doh.best？

### ⚡ 台灣在地，速度優先
主伺服器就在台灣，查詢延遲遠低於境外公共 DNS。系統會主動預熱熱門網域快取，約九成查詢直接由快取回應，開啟網頁幾乎無感等待。

### 🛡️ 廣告、追蹤、詐騙一次擋
內建 7 份過濾清單，每小時自動更新：

- **HaGeZi Pro** — 廣告與追蹤器
  https://raw.githubusercontent.com/hagezi/dns-blocklists/refs/heads/main/adblock/pro.txt
- **HaGeZi 威脅情報（mini）** — 惡意與釣魚網站
  https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/tif.mini.txt
- **Rosti 威脅情報** — 惡意與釣魚網站
  https://rosti.dev/feeds/adblock
- **Phishing URL Blocklist** — 最新釣魚網站
  https://curbengh.github.io/malware-filter/phishing-filter-agh.txt
- **LowTechFilter** — 台灣在地清單
  https://filter.futa.gg/hosts_abp.txt
- **LowTechFilter TW165** — 專擋 165 反詐騙通報的詐騙網站
  https://filter.futa.gg/TW165_abp.txt
- **doh.best 自維護清單** — 依實際使用回報即時調整
  https://github.com/doh-best/Public-DNS/raw/main/hosts.txt

### 🔒 隱私設計，不轉手他人
- 查詢由自建解析器直接向權威伺服器解析，**不轉發給 Google、Cloudflare 等第三方**，你的查詢不會進入大型業者的資料庫
- **不記錄完整 IP**：使用者 IP 經匿名化處理後才寫入紀錄
- **查詢紀錄僅保留 12 小時**，且僅供維護與故障排除，之後自動刪除
- **關閉 ECS**：不把你的 IP 網段洩漏給權威伺服器

### ✅ 安全驗證與雙機備援
- **DNSSEC 驗證**：確認解析結果真實，防止 DNS 劫持與投毒
- **台灣＋新加坡雙機備援＋自動切換**：台灣主機故障時，doh.best 會自動切換至新加坡備援（約 1–2 分鐘），使用者無需更改設定；亦可同時設定備援端點
- **速率限制**：防止濫用與放大攻擊，保障所有使用者

## 透明與信任

- 服務狀態：[status.doh.best](https://status.doh.best)（即時可用率，公開查詢）
- 隱私說明：[doh.best/privacy](https://doh.best/privacy)
- 安全回報：[security.txt](https://doh.best/.well-known/security.txt)（RFC 9116），或直接開 GitHub Issue


## 開始使用

| 協定 | 主伺服器（台灣） | 備援（新加坡） |
|---|---|---|
| DoH | `https://doh.best/dns-query` | `https://dns.doh.best/dns-query` |
| DoT | `tls://doh.best` | `tls://dns.doh.best` |

iOS 使用者可直接安裝描述檔：[DoH 描述檔（台灣）](https://file.doh.best/doh.mobileconfig)／[DoH 描述檔（新加坡）](https://file.doh.best/dns.doh.best.mobileconfig)

安裝方式：
- 直接點上方連結，用 Safari 下載並允許
- 到「設定」頂部點「已下載描述檔」→ 安裝（8 分鐘內完成，逾時重新下載）
- 設定裡沒出現：到「設定 → 一般 → VPN 與裝置管理」找，或到「檔案」App 下載項目點描述檔再回設定
- 未簽署提示屬正常
- 移除：設定 → 一般 → VPN 與裝置管理 → 移除描述檔

Android 使用者：
- 設定 → 網路與網際網路 → 私人 DNS → 選擇「私人 DNS 供應商主機名稱」
- 填入 `doh.best`（台灣）或 `dns.doh.best`（新加坡）

---

# doh.best — Encrypted DNS based in Taiwan

Website: [doh.best](https://doh.best)

**Fast, clean, and private.** doh.best is a free public DNS service with its primary server in Taiwan and a backup in Singapore, supporting DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT). Every query is encrypted in transit.

## Why doh.best?

### ⚡ Taiwan-based, built for speed
The primary server is located in Taiwan, so latency for Taiwan users is far lower than overseas public DNS. Popular domains are proactively prefetched into cache, and around 90% of queries are answered directly from cache.

### 🛡️ Ads, trackers, and scams blocked
Seven filter lists, checked for updates every hour: HaGeZi Pro, HaGeZi Threat Intelligence Feeds (mini), Rosti Threat Intelligence, Phishing URL Blocklist, LowTechFilter, LowTechFilter TW165 (Taiwan's 165 anti-fraud scam list), and our own doh.best list.

### 🔒 Privacy by design
- Queries are resolved by our own recursive resolver directly against authoritative servers — **never forwarded to Google, Cloudflare, or any third party**
- **No full IP addresses logged**: client IPs are anonymized before being written to logs
- **Query logs kept for 12 hours only**, for maintenance and troubleshooting, then automatically deleted
- **ECS disabled**: your IP subnet is not leaked to authoritative servers

### ✅ DNSSEC and dual-server redundancy
- **DNSSEC validation** protects against DNS hijacking and cache poisoning
- **Taiwan + Singapore redundancy with automatic failover**: if the Taiwan server fails, doh.best automatically switches to the Singapore backup (about 1–2 minutes) with no change needed on your device; configuring both endpoints is also an option
- **Rate limiting** prevents abuse and amplification attacks

## Transparency

- Service status: [status.doh.best](https://status.doh.best) (live availability, publicly viewable)
- Privacy: [doh.best/privacy](https://doh.best/privacy)
- Security contact: [security.txt](https://doh.best/.well-known/security.txt) (RFC 9116), or open a GitHub Issue

## Get started

| Protocol | Primary (Taiwan) | Backup (Singapore) |
|---|---|---|
| DoH | `https://doh.best/dns-query` | `https://dns.doh.best/dns-query` |
| DoT | `tls://doh.best` | `tls://dns.doh.best` |

iOS: install the [DoH profile (Taiwan)](https://file.doh.best/doh.mobileconfig) or [DoH profile (Singapore)](https://file.doh.best/dns.doh.best.mobileconfig).

How to install:
- Tap the link above and allow the download in Safari
- Go to Settings and tap "Profile Downloaded" at the top to install (within 8 minutes, otherwise download again)
- If it does not appear: check Settings → General → VPN & Device Management, or tap the profile in the Files app downloads and return to Settings
- The unsigned warning is normal
- To remove: Settings → General → VPN & Device Management → Remove Profile
Android:
- Settings → Network & internet → Private DNS → Private DNS provider hostname
- Enter `doh.best` (Taiwan) or `dns.doh.best` (Singapore)
