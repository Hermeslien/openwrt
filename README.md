# openwrt

用 GitHub Actions 編譯 NanoPi R4S 的 OpenWrt 韌體，內建 LuCI 繁體中文介面。

## 編譯韌體

1. Fork 這個 repo，到 **Actions** 頁面啟用 workflow
2. 選 **Build OpenWrt for NanoPi R4S** → **Run workflow**
3. 填寫選項：
   - `tag`：OpenWrt 版本，例如 `v25.12.7`
   - `packages`：額外套件，用空格分開（可留空）
4. 編譯完成後，在該次執行頁面下方的 **Artifacts** 下載韌體（保留 14 天）

刷機前，請用 `sha256sums.txt` 核對韌體檔案。

## Bark 手機通知（選用）

編譯結束後可以發通知到你的 iPhone。不設定也能正常編譯，只是不會收到通知。

1. 在 iPhone 安裝 Bark，打開 App，複製你的 device key
   （`https://api.day.app/xxxxxx/` 中 `xxxxxx` 的部分）
2. 到你 fork 的 repo：**Settings → Secrets and variables → Actions**
3. 按 **New repository secret**
   - Name：`BARK_KEY`
   - Secret：貼上你的 device key
4. 手動執行一次 workflow，確認手機收到通知

請勿把 key 直接寫進 workflow 檔案。Fork 不會帶走原 repo 的 secret，所以每個人都要設定自己的 key。
