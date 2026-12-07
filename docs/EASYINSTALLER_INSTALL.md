# StreetPilot EasyInstaller RC.3 installation guide

[English](#english) · [繁體中文](#繁體中文)

## English

### Requirements and limits

- **PC:** Windows 10 or 11 x64, with enough temporary space for the extracted program and installation files. A first run on a PC missing prerequisites needs internet access. Keep a separate backup of the data on the destination drive.
- **Device:** An ApplePie head unit with Android ARM32 application support, a working File Manager installation workflow and access to the removable drive through the Android folder picker. An ARM64 processor does not by itself establish that the firmware supports ARM32 apps. The owner confirmed RC.3 installation and independent map updates on their physical ApplePie setup. The older Tech Preview specifically reported an Exploter ApplePie AI-996B. Its model record applies to that preview. Other ApplePie variants, firmware revisions, 64-bit-only systems and unrelated Android devices have no RC.3 acceptance record.
- **Your files:** A lawfully obtained supported StreetPilot 2.37 APK and compatible Garmin data that you have the right to modify and use. The ZIP provides neither of these inputs. EasyInstaller accepts the exact APK SHA-256 below. The hash establishes technical input identity. Obtain authorization separately.

```text
b71ca8080ae11eceb37034d2aa0d15547b5e556958bff45f4c3533915d7e5105
```

Keep the entire extracted `Garmin` directory with its original folder structure, including hidden `.System`, the basemap and compatible detail maps. Keep any applicable language or voice files in their original subfolders. In Windows Explorer, turn on **Hidden items** to check the folder. Use FAT32 or exFAT on a drive your head unit can read. A file of 4 GiB or larger requires exFAT.

### 1. Prepare the installation card

1. Download **StreetPilot-EasyInstaller-1.0.0-rc.3-Windows-x64.zip** and its `.zip.sha256` receipt from the release's **Assets** section. Verify the ZIP SHA-256, then extract the entire ZIP and open **StreetPilot EasyInstaller.exe**. [RC.3 release](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3)
2. If guided setup opens, review Google's SDK terms and select **Continue setup** after acceptance. If Microsoft Setup opens, approve its prompts and restart Windows if requested. EasyInstaller obtains, verifies and caches missing tools. Once cached, subsequent card preparation on the same Windows account can run offline.
3. Select the supported **APK**, the complete **Garmin folder**, and the **destination SD card or USB drive**. Choose **Prepare installation card**. Wait for verification to finish and safely eject the drive. Its `StreetPilot` folder contains the two locally generated and signed APKs, their SHA-256 receipts and the copied Garmin data.

### 2. Install the two apps and import the data

1. With the vehicle parked, insert the drive into the head unit. In **File Manager**, open `StreetPilot/StreetPilot.apk` and follow the installer prompts. The supported workflow delegates to APKPure on the tested setup. Open `StreetPilot/StreetPilot-MapInstaller.apk` the same way. The tested installation workflow uses the file manager without ADB.
2. Open **StreetPilot**. If prompted for initial data, choose the drive's **StreetPilot** folder in the Android folder picker and grant access. Wait for verification, then select **Launch StreetPilot**. Safely eject the drive after the import completes.
3. To update an existing EasyInstaller install, use the same signing identity and follow the file manager prompts for an in-place update. Back up your data first.

### 3. Update maps without reinstalling

Prepare a fresh card using the same Windows workflow and your updated, compatible Garmin data. Insert it, open **StreetPilot Map Installer** on the head unit, and select the new card's **StreetPilot** folder. Save your route or settings before confirming a navigation shutdown prompt. Wait for verification and reopen StreetPilot. Both apps can stay installed throughout routine map updates.

### Signing identity

EasyInstaller automatically retains the local signing identity under the Windows account that creates it. Use that account for later builds, or use **Export signing key** to save a password-protected `.spkey` and **Import signing key** on the replacement PC or account. Use a password of at least 12 characters, store it separately and check the restored certificate fingerprint. Export an existing identity before replacing it.

Android requires a matching signer for an in-place app update. A different identity can cause an installation conflict and force a fresh installation, with possible loss of app data. If a signer mismatch occurs, stop and recover the original signing identity or back up the data before deciding how to proceed.

### Troubleshooting and reporting

- **Unsupported input:** Recheck that your APK matches the exact SHA-256. Use the complete Garmin folder including `.System`. Check free space, the volume format and that the Windows account can write to the destination.
- **First-run setup fails:** Retry online and complete any Google or Microsoft prompts. After installation and caching, reuse the same account for offline use.
- **Installation or map update rejected:** Check that both APKs came from the same card and signing identity. Resolve an installation conflict before removing StreetPilot. If the map updater cannot close StreetPilot, exit navigation or restart the head unit and try again.
- **Diagnostics:** Include the EasyInstaller version, head-unit model and firmware, Windows version, step and error in your report. If EasyInstaller offers a diagnostic file, inspect it and remove usernames, local paths, serials, network details, route history and locations before sharing. Keep APKs, Garmin data, `.spkey` files, passwords and signing keys private.

## 繁體中文

### 需求與限制

- **電腦：** Windows 10 或 11 x64，並有足夠的暫存空間供解壓縮及製作安裝檔。電腦缺少必要元件時，首次執行需要連線。請另外備份目標裝置原有的資料。
- **車機：** 可執行 ARM32 應用程式的 ApplePie 車機，並能透過檔案管理員安裝 APK、透過 Android 資料夾選擇器存取卸除式儲存裝置。具備 ARM64 處理器不代表韌體可執行 ARM32 應用程式。專案維護者已在其 ApplePie 實機驗證 RC.3 安裝及獨立地圖更新。先前技術預覽版曾記錄 Exploter ApplePie AI-996B，該型號紀錄適用於該預覽版。其他 ApplePie 型號、其他韌體版本、僅支援 64 位元應用程式的系統及其他 Android 裝置均無 RC.3 驗收紀錄。
- **自行準備檔案：** 合法取得的支援版本 StreetPilot 2.37 APK 及相容的 Garmin 資料，並具備修改及使用的權利。ZIP 不提供這兩項資料。EasyInstaller 僅接受符合下列 SHA-256 的 APK。雜湊值用於確認輸入檔案，相關授權須另行確認。

```text
b71ca8080ae11eceb37034d2aa0d15547b5e556958bff45f4c3533915d7e5105
```

請保留完整解壓後的 `Garmin` 資料夾及原有目錄結構，包括隱藏的 `.System`、底圖及相容的詳細地圖。語言及語音檔亦應保留於原有子目錄。可在 Windows 檔案總管啟用 **隱藏的項目** 檢查內容。請使用車機能讀取的 FAT32 或 exFAT 裝置。若單一檔案達 4 GiB，請使用 exFAT。

### 1. 製作安裝記憶卡

1. 從發行頁的 **Assets** 區下載 **StreetPilot-EasyInstaller-1.0.0-rc.3-Windows-x64.zip** 及 `.zip.sha256` 校驗檔。核對 ZIP 的 SHA-256 後，完整解壓縮並執行 **StreetPilot EasyInstaller.exe**。 [RC.3 發行頁](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3)
2. 若程式顯示設定視窗，請閱讀並接受 Google SDK 條款，再選擇 **繼續設定**。若開啟 Microsoft 安裝程式，請依提示操作，並依指示重新啟動 Windows。EasyInstaller 會自動下載、驗證及快取必要工具。完成後，同一 Windows 帳號可以離線製作安裝記憶卡。
3. 選取支援的 **APK**、完整的 **Garmin 資料夾**，以及 **目標 SD 卡或 USB 隨身碟**。選擇 **製作安裝記憶卡**，待驗證完成後安全退出。磁碟上的 `StreetPilot` 資料夾包含在本機產生及簽署的兩個 APK、各自的 SHA-256 校驗檔及已複製的 Garmin 資料。

### 2. 安裝兩個應用程式並匯入資料

1. 車輛停妥後，將儲存裝置插入車機。從 **檔案管理員** 開啟 `StreetPilot/StreetPilot.apk`，依提示完成安裝。已驗證的車機會交由 APKPure 安裝。接著以相同方式開啟 `StreetPilot/StreetPilot-MapInstaller.apk`。此安裝流程透過檔案管理員完成，無須使用 ADB。
2. 開啟 **StreetPilot**。若首次啟動提示匯入資料，請在 Android 資料夾選擇器中選取儲存裝置上的 **StreetPilot** 資料夾並授予存取權。等待驗證完成，再選擇 **啟動 StreetPilot**。匯入完成後再安全移除儲存裝置。
3. 若要更新已安裝的 EasyInstaller 版本，請沿用同一個簽章身分，依檔案管理員提示就地更新。更新前請先備份資料。

### 3. 不重新安裝即可更新地圖

以相同的 Windows 流程和新版相容 Garmin 資料製作新卡。插入車機後，開啟 **StreetPilot 地圖安裝工具**，並選取新卡的 **StreetPilot** 資料夾。若畫面提示關閉導航，先儲存路線或設定再確認。等待驗證完成後重新開啟 StreetPilot。例行地圖更新時可保留兩個應用程式。

### 簽章身分

EasyInstaller 會在建立金鑰的 Windows 帳號下自動保留本機簽章身分。日後請沿用該帳號。若要更換電腦或帳號，請使用 **匯出簽章金鑰** 建立受密碼保護的 `.spkey`，再使用 **匯入簽章金鑰** 還原。請使用至少 12 個字元的密碼並分開保存，還原後請核對憑證指紋。取代現有簽章身分前，請先匯出備份。

Android 就地更新要求簽章相同。更換簽章身分可能造成安裝衝突，需要重新安裝並可能遺失應用程式資料。若出現簽章不符，請先還原原有簽章身分或備份資料，再決定後續處理方式。

### 疑難排解與回報

- **輸入檔案不支援：** 重新核對 APK 的 SHA-256，確認 Garmin 資料夾完整且包含 `.System`，並確認剩餘空間、磁碟格式及 Windows 帳號的寫入權限。
- **初次設定失敗：** 請在可連線的環境重試，並依 Google 或 Microsoft 的提示完成設定。元件安裝並快取後，可沿用同一帳號離線使用。
- **安裝或地圖更新遭拒：** 確認兩個 APK 來自同一張卡且使用相同簽章身分。請先處理安裝衝突，再考慮移除 StreetPilot。若地圖工具無法關閉導航，請先結束導航或重新啟動車機再試。
- **診斷：** 回報時請提供 EasyInstaller 版本、車機型號及韌體、Windows 版本、失敗步驟及錯誤訊息。若程式提供診斷檔，分享前請檢查並移除使用者名稱、本機路徑、序號、網路資訊、路線紀錄及位置資訊。請勿公開 APK、Garmin 資料、`.spkey` 檔、密碼或簽章金鑰。
