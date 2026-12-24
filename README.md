# All Holo 相框端安裝程式

適用於 **Rockchip RV1126B · ARM64 · 原廠 Damon Linux** 相框。

[下載 Windows 64 位元安裝工具（99.1 MiB）](https://github.com/SLuke115/all-holo-frame/raw/refs/heads/main/All-Holo-Frame-Care-1.0.0-Windows-x64.zip) · [檔案校驗值](SHA256SUMS.txt)

## 下載與安裝

1. 點擊上方的下載連結即可取得安裝包，無需登入 GitHub。也可在檔案清單選擇 [All-Holo-Frame-Care-1.0.0-Windows-x64.zip](All-Holo-Frame-Care-1.0.0-Windows-x64.zip)，再點 **Download raw file**。
2. 完整解壓縮，保留所有子目錄。工具已附 ADB 和 Windows 執行環境。電腦仍需安裝主板 USB 驅動，相框需支援 root ADB 和 Python 3.10 以上。
3. 保持相框供電穩定，用 USB 資料線連接電腦，雙擊 `AllHoloFrameCare.exe`。若找不到設備，確認 USB 連線後按 **F5**。
4. 按主板序列號選取目標相框。新板選「安装程序」，已有相容舊版則選「更新程序」。核對變更預覽後再執行，完成前請勿斷電。
5. 點「检查程序」核對安裝結果。首次配網時，用手機 All Holo 的「Wi-Fi 配網」掃描相框上的二維碼，再選擇現場網路。

## 如何選擇相框版本

| 版本 | 適用情況 |
| --- | --- |
| **0.3.44-white-r1** 純白等待版（預設） | 日常相片與影片播放、數字人對話。數字人啟動和輪播等待期間顯示純白畫面。 |
| **0.3.44-live-r1** 即時顯示版 | 配合電腦同步助手展示即時畫面。這一版不含本機數字人，同步助手需另外準備。 |

兩版均含記憶體保護。**1.0.0** 是 Windows 維護工具的版本，**0.3.44** 是相框端的版本。工具適用於已裝有原廠系統的新板，不負責刷寫韌體。維護前請先完成上傳並停止語音對話。

## 程式語言說明

| 語言或技術 | 用途 |
| --- | --- |
| Python 3 | 相框主服務、素材播放控制、藍牙與 Wi-Fi 配網、數字人語音、記憶體保護，以及 Windows 安裝工具 |
| JavaScript | 相框內建網頁控制台的按鈕操作、素材管理和播放狀態更新 |
| HTML、CSS | 網頁的內容結構、排版與樣式 |
| QML（Qt Quick） | 在相框螢幕顯示配網二維碼 |
| POSIX Shell | Linux 開機時啟動相框服務 |

安裝包包含執行所需的腳本、模型及程式庫。此處不提供開發工程、測試程式或獨立源碼包。配網時在手機輸入 Wi-Fi 密碼，語音服務金鑰則在連線後設定。請勿將憑證上傳至倉庫。

## 檔案校驗

在下載目錄使用 PowerShell 執行以下指令，將結果與 [SHA256SUMS.txt](SHA256SUMS.txt) 核對。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\All-Holo-Frame-Care-1.0.0-Windows-x64.zip
```
