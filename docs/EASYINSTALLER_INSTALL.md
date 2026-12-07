# StreetPilot EasyInstaller RC.3 installation guide

**[English](#english) · [繁體中文](#繁體中文)**

## English

> [!IMPORTANT]
> StreetPilot 2.37 requires Android support for 32-bit ARM applications. Devices with 64-bit processors may still be compatible if their Android operating system retains 32-bit ARM application support. Devices running a 64-bit-only Android system are incompatible with this release. Please verify this requirement before downloading or preparing the installation card.

### Requirements and limits

- **Windows PC:** Windows 10 or 11 x64. Allow space for the extracted program and temporary files.
- **ApplePie:** The head unit must run 32-bit ARM (ARM32) apps, install APKs through File Manager and expose its SD card to the Android folder picker. Installation and map updates were tested on ApplePie hardware. Other models, firmware and Android devices require separate validation. A 64-bit-only Android system cannot run this build.
- **SD card:** Use FAT32 or exFAT if your ApplePie supports it. A file of 4 GiB or more requires exFAT. Leave enough free space on the SD card for the Garmin dataset and both APKs, and on ApplePie for a staged copy of the dataset alongside any existing data.
- **Your files:** Supply your own lawfully obtained APK and Garmin data, with the rights to modify and use them. These files are not supplied by the project.

### Optional ARM32 check with ADB

If you already have ADB access to the device, run these read-only commands. Installation from an SD card still works without ADB on validated ApplePie hardware.

```bash
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.product.cpu.abilist32
```

The first command lists the ABIs Android supports. The second lists the 32-bit subset. Look for `armeabi-v7a` or `armeabi`. If Android lists only `arm64-v8a`, this release cannot run. A 64-bit processor can run an Android build with both 64-bit and 32-bit ARM application support. ARM32 support is required, and overall compatibility still depends on the device and firmware.

### 1. Verify the download and choose your files

Download **StreetPilot-EasyInstaller-1.0.0-rc.3-Windows-x64.zip** from **Assets** and compare its SHA-256 with the accompanying `.zip.sha256` file using a trusted checksum tool. Extract the entire ZIP. The OpenJDK and Temurin source archives are provided alongside the binary for licensing compliance.

EasyInstaller automatically checks the input APK when you choose **Prepare installation card**. If it reports an unsupported APK, compare the selected file’s SHA-256 with this exact supported value. A filename alone is insufficient, and the hash establishes technical compatibility. Licensing authorization is separate. [RC.3 release](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3)

```text
b71ca8080ae11eceb37034d2aa0d15547b5e556958bff45f4c3533915d7e5105
```

Select the Garmin directory that directly contains the hidden `.System` subdirectory. In File Explorer, enable **Hidden items** if necessary. Keep the complete directory and its original structure. The validator requires a valid `.System/gmapbmap.img` basemap and at least one supported detail map in `.System` or `Map`, such as `.System/gmapprom.img` or `.System/gmapsupp.img`. Optional folders such as `ExtData`, `Text`, `Voice` and `Vehicle` can vary by dataset. Retain them when present.

```text
Garmin/              ← Select this folder
├── .System/
│   ├── gmapbmap.img
│   └── gmapprom.img  (example detail map)
├── ExtData/          (if present)
├── Text/             (if present)
└── Voice/            (if present)
```

### 2. Prepare the SD card in Windows

1. Run **StreetPilot EasyInstaller.exe**. If setup opens, review the Google Android SDK license. Accept it if you agree, then choose **Continue setup**. If Microsoft Setup appears, follow its prompts and restart if requested.
2. The launcher verifies and caches missing tools locally. Subsequent preparation under the same Windows account can run offline while that cache and the required runtime remain available.
3. Select **Original StreetPilot APK**, **Garmin data directory** and **Destination SD card**. Use a writable SD card separate from the source folder. Back up any existing card contents before preparing it.
4. Choose **Prepare installation card**. Wait for verification to finish and safely eject the SD card. The card’s `StreetPilot` folder contains the two signed APKs, their SHA-256 files and the copied Garmin data.

### 3. Install both apps and import Garmin data

1. With the vehicle parked, insert the prepared SD card. In ApplePie File Manager, open `StreetPilot/StreetPilot.apk` and follow the installation prompts. The tested File Manager flow handed the APK to APKPure. Then install `StreetPilot/StreetPilot-MapInstaller.apk` the same way.
2. If Android requests permission to install from that source, follow its prompt for the installer app used by File Manager. Settings labels may vary by firmware. [Android installation permissions](https://support.google.com/pixelphone/answer/7391672?hl=en#zippy=%2Cdownload-apps-from-other-sources)
3. Open **StreetPilot Map Installer**. Choose **Select source folder on SD card**, select the SD card’s **StreetPilot** folder in the Android picker and grant access. Select the outer **StreetPilot** folder that contains the two APKs and `Garmin`. The app copies the Garmin data to the head unit’s internal storage automatically.
4. Wait for confirmation that Garmin data is ready. Then select **Launch StreetPilot**. You can safely remove the SD card after the import completes.

### 4. Update maps or APKs

**Map data only.** Prepare an SD card with the updated Garmin dataset and open **StreetPilot Map Installer**. If it detects existing data, choose **Update Garmin data**. Select the SD card’s **StreetPilot** folder and grant access. If asked to close StreetPilot, save your route or settings first. Wait for verification, then choose **Launch StreetPilot**. Leave both apps installed. The updater preserves supported personal files where possible. Back them up before updating.

**APK update.** Back up existing data and use the same signing identity for an in-place update. Install the main APK first. Leave StreetPilot installed if Android rejects an update or Map Installer reports a signer mismatch. Restore the original signing identity before trying again. If only the companion has a conflicting signature, you can replace that companion while keeping StreetPilot and its data.

### 5. Back up your signing identity

EasyInstaller keeps the signing identity in the Windows account that created it. After preparing your first card, choose **Export signing key** to create a password-protected `.spkey` file. Use at least 12 characters and store the password separately. On another PC or account, choose **Import signing key** before preparing an APK update. Export any existing identity before replacing it.

A different signer cannot update the installed APK in place. If the original identity is lost, a fresh installation may be necessary and can remove local app data.

### Troubleshooting and reporting

- **Input rejected:** Recheck the APK checksum, the Garmin folder structure and both required maps. For a space or format error, check free space, use a writable SD card and confirm the format is readable by your ApplePie.
- **Setup or import stopped:** Retry setup online if tools are missing. On ApplePie, confirm that the picker is showing the SD card and that you selected its **StreetPilot** folder. If the update cannot close StreetPilot, exit navigation or restart the head unit before retrying. Keep your existing backup.
- **Reporting:** Share the EasyInstaller version, ApplePie model and firmware, Windows version, failed step and error text. If a diagnostic file was saved, remove names, local paths, serials, network details and location history. Keep APKs, maps, `.spkey` files and passwords private.

---

## 繁體中文

> [!IMPORTANT]
> StreetPilot 2.37 必須在支援 32 位元 ARM 應用程式的 Android 系統上執行。採用 64 位元處理器的裝置，只要其 Android 系統仍支援 32 位元 ARM 應用程式，仍有可能相容。僅支援 64 位元應用程式的 Android 系統則不相容於本版本。請於下載或製作安裝記憶卡前，先確認車機符合此項要求。

### 需求與限制

- **Windows 電腦：** Windows 10 或 11 x64，請預留程式解壓縮及暫存檔所需的空間。
- **ApplePie 車機：** 須能執行 32 位元 ARM（ARM32）應用程式、透過檔案管理員安裝 APK，並能透過 Android 資料夾選擇器讀取 SD 卡。安裝及地圖更新已通過 ApplePie 實機測試。其他型號、韌體及 Android 裝置仍需個別驗證。僅支援 64 位元應用程式的 Android 系統無法執行此版本。
- **SD 記憶卡：** 請使用車機支援的 FAT32 或 exFAT 格式。若單一檔案達 4 GiB，須使用 exFAT。SD 卡須有足夠空間存放 Garmin 資料及兩個 APK。車機也須預留空間，讓新資料能在現有資料仍保留時完成複製及驗證。
- **自行準備檔案：** 請自備合法取得的 APK 及 Garmin 資料，並具備修改及使用的權利。本專案不提供這些檔案。

### 選用的 ADB 相容性檢查

若您已可透過 ADB 連線至裝置，可執行下列只讀指令。在已驗證的 ApplePie 車機上，仍可透過 SD 卡安裝，無須使用 ADB。

```bash
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.product.cpu.abilist32
```

第一行列出 Android 支援的 ABI，第二行只列出 32 位元 ABI。請確認清單包含 `armeabi-v7a` 或 `armeabi`。若 Android 只列出 `arm64-v8a`，則無法執行本版本。採用 64 位元處理器的裝置，仍可使用同時支援 64 位元及 32 位元 ARM 應用程式的 Android 系統。支援 ARM32 是必要條件，整體相容性仍取決於裝置及韌體。

### 1. 核對下載內容並準備檔案

從 **Assets** 下載 **StreetPilot-EasyInstaller-1.0.0-rc.3-Windows-x64.zip**，使用可信賴的校驗工具比對隨附 `.zip.sha256` 檔所列的 SHA-256，然後完整解壓縮。發行頁另提供 OpenJDK 及 Temurin 對應原始碼，以符合第三方授權規定。

點選 **製作安裝記憶卡** 時，EasyInstaller 會自動驗證輸入的 APK。若程式回報不支援，請核對所選檔案的 SHA-256 是否與下列數值完全相同。檔名不足以確認版本。雜湊值用於判斷技術相容性，相關授權須另行確認。 [RC.3 發行頁](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3)

```text
b71ca8080ae11eceb37034d2aa0d15547b5e556958bff45f4c3533915d7e5105
```

請選擇直接包含隱藏子資料夾 `.System` 的 Garmin 資料夾。若看不到 `.System`，請在 Windows 檔案總管啟用 **隱藏的項目**。請保留完整資料及原有結構。程式需要有效的 `.System/gmapbmap.img` 底圖，以及位於 `.System` 或 `Map` 的至少一份受支援詳細地圖，例如 `.System/gmapprom.img` 或 `.System/gmapsupp.img`。`ExtData`、`Text`、`Voice`、`Vehicle` 等選用資料夾依資料版本而異，如有請保留。

```text
Garmin/              ← 選擇這個資料夾
├── .System/
│   ├── gmapbmap.img
│   └── gmapprom.img  （詳細地圖範例）
├── ExtData/          （如有）
├── Text/             （如有）
└── Voice/            （如有）
```

### 2. 在 Windows 製作 SD 安裝卡

1. 執行 **StreetPilot EasyInstaller.exe**。若出現設定視窗，請閱讀 Google Android SDK 授權合約。同意後點選 **繼續設定**。若開啟 Microsoft 安裝程式，請依提示操作，並在要求時重新啟動 Windows。
2. 程式會驗證並在本機快取所需工具。同一 Windows 帳號只要仍有有效快取及必要執行環境，之後即可離線製作安裝卡。
3. 選取 **原始 StreetPilot APK**、**Garmin 地圖及資料目錄** 及 **安裝用記憶卡**。請選擇可寫入、且與來源資料夾分開的 SD 卡。製作前請先備份卡上原有資料。
4. 點選 **製作安裝記憶卡**。等待驗證完成後安全退出 SD 卡。卡上的 `StreetPilot` 資料夾包含兩個已簽署的 APK、各自的 SHA-256 校驗檔及複製完成的 Garmin 資料。

### 3. 安裝應用程式並匯入 Garmin 資料

1. 車輛停妥後插入準備好的 SD 卡。在 ApplePie 的檔案管理員中開啟 `StreetPilot/StreetPilot.apk`，依提示完成安裝。已驗證的車機會交由 APKPure 安裝。然後以相同方式安裝 `StreetPilot/StreetPilot-MapInstaller.apk`。
2. 若 Android 要求授予安裝權限，請依提示允許檔案管理員使用的安裝程式從該來源安裝。實際選項名稱依韌體而異。 [Android 安裝權限說明](https://support.google.com/pixelphone/answer/7391672?hl=zh-Hant)
3. 開啟 **StreetPilot 地圖安裝工具（StreetPilot Map Installer）**，點選 **選擇記憶卡上的安裝資料夾**。在 Android 資料夾選擇器中，選取 SD 卡上包含兩個 APK 和 `Garmin` 子資料夾的外層 **StreetPilot** 資料夾，並授予存取權。Garmin 資料會自動複製到車機內部儲存空間。
4. 等待畫面確認 Garmin 資料已準備完成，再點選 **啟動 StreetPilot**。匯入完成後即可安全移除 SD 卡。

### 4. 更新地圖或 APK

**只更新地圖。** 使用新版 Garmin 資料製作 SD 卡，並開啟 **StreetPilot 地圖安裝工具**。若畫面顯示已有資料，請點選 **更新 Garmin 資料**。選取 SD 卡上的 **StreetPilot** 資料夾並授予存取權。如果程式要求關閉 StreetPilot，請先儲存路線或設定。驗證完成後點選 **啟動 StreetPilot**。兩個應用程式可保留原有安裝。更新工具會盡可能保留受支援的個人檔案，請仍先備份。

**更新 APK。** 請先備份既有資料，並沿用相同的簽章身分就地更新。先安裝主程式 APK。若 Android 拒絕更新或地圖安裝工具回報簽章不符，請保留 StreetPilot，還原原有簽章身分後重試。若只有地圖安裝工具簽章不符，可只更換該工具，保留 StreetPilot 及資料。

### 5. 備份簽章身分

EasyInstaller 會在建立金鑰的 Windows 帳號保留簽章身分。製作第一張卡後，可使用 **匯出簽章金鑰** 建立受密碼保護的 `.spkey`。請使用至少 12 個字元的密碼並分開保管。在其他電腦或帳號製作 APK 更新前，先使用 **匯入簽章金鑰**。取代現有簽章身分前請先匯出備份。

不同簽章的 APK 無法就地更新原有安裝。若遺失原金鑰，可能需要重新安裝，並可能遺失本機應用程式資料。

### 疑難排解與回報

- **輸入檔案遭拒：** 核對 APK 的 SHA-256、Garmin 資料夾結構及底圖與詳細地圖。若空間不足或格式不符，請確認 SD 卡可寫入、有足夠空間，且車機能讀取該格式。
- **設定或匯入中斷：** 若缺少工具，請連線後重試。在 ApplePie 上確認資料夾選擇器顯示的是 SD 卡，且選取的是卡上的 **StreetPilot** 資料夾。若地圖更新無法關閉 StreetPilot，請先結束導航或重啟車機再試，並保留原有備份。
- **回報問題：** 請提供 EasyInstaller 版本、車機型號及韌體版本、Windows 版本、失敗步驟及錯誤訊息。若程式儲存了診斷檔，分享前請移除姓名、本機路徑、序號、網路資訊及位置紀錄。請勿公開 APK、地圖、`.spkey` 檔或密碼。
