# StreetPilot EasyInstaller 1.0.0 RC.3

**[English](#english) · [繁體中文](#繁體中文)**

**[Download the Windows ZIP](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3) · [下載 Windows ZIP](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3)**

[Quick Start](#quick-start) · [快速安裝](#快速安裝) · [Screenshots · 畫面預覽](#screenshots-畫面預覽) · [Detailed installation guide · 詳細安裝指南](docs/EASYINSTALLER_INSTALL.md)

## English

Prepare a StreetPilot installation card with a graphical Windows app. On validated ApplePie hardware, install from the SD card in File Manager without ADB or command-line steps.

> [!IMPORTANT]
> StreetPilot 2.37 requires Android support for 32-bit ARM applications. Devices with 64-bit processors may still be compatible if their Android operating system retains 32-bit ARM application support. Devices running a 64-bit-only Android system are incompatible with this release. Please verify this requirement before downloading or preparing the installation card.

### Quick Start

1. Download **StreetPilot-EasyInstaller-1.0.0-rc.3-Windows-x64.zip** from **Assets**, extract it and run **StreetPilot EasyInstaller.exe**. First-run setup may need internet access to get missing tools.
2. Select the supported StreetPilot 2.37 APK, the Garmin folder and your SD card. Click **Prepare installation card**. Use FAT32 or exFAT as supported by your ApplePie and required by the dataset.
3. Insert the SD card into ApplePie. In File Manager, install `StreetPilot.apk` first, then `StreetPilot-MapInstaller.apk`.
4. Open **StreetPilot Map Installer**, select the card’s **StreetPilot** folder and grant access when prompted. Finish importing and verifying the Garmin data, then select **Launch StreetPilot**.

On Windows, select the folder directly containing `.System`. Keep its complete contents and turn on **Hidden items** in File Explorer if needed. The tree is illustrative.

```text
Garmin/              ← Select this folder
├── .System/
│   ├── gmapbmap.img
│   └── gmapprom.img  (example detail map)
├── ExtData/          (if present)
├── Text/             (if present)
└── Voice/            (if present)
```

For **map updates**, prepare a new SD card with the updated Garmin data and run **StreetPilot Map Installer** again. Keep both apps installed. For **APK updates**, keep the original signing identity. Use **Export signing key** for a password-protected backup and **Import signing key** to restore it. [Installation and signing help](docs/EASYINSTALLER_INSTALL.md#english)

### Screenshots 畫面預覽

| Windows EasyInstaller · Windows 安裝工具 | StreetPilot Map Installer · 地圖安裝工具 |
| --- | --- |
| <a href="docs/images/easyinstaller-rc3-windows.png"><img src="docs/images/easyinstaller-rc3-windows.png" width="360" alt="EasyInstaller RC.3 with fields for the original APK, Garmin folder, and destination SD card · 顯示原始 APK、Garmin 資料夾及目標 SD 卡欄位的 RC.3 安裝工具"></a> | <a href="docs/images/streetpilot-map-installer-rc3-emulator.png"><img src="docs/images/streetpilot-map-installer-rc3-emulator.png" width="360" alt="StreetPilot Map Installer prompting to update Garmin data or keep the existing data · StreetPilot 地圖安裝工具顯示更新或保留 Garmin 資料的選項"></a> |
| Released RC.3 Windows app running under Wine.<br>發行版 RC.3 Windows 程式於 Wine 環境中的畫面。 | RC.3 Map Installer in an Android emulator with test data.<br>RC.3 地圖安裝工具於 Android 模擬器中使用測試資料的畫面。 |

### Compatibility and downloads

Use Windows 10 or 11 x64 and an ApplePie head unit with ARM32 app support and a working File Manager installation flow. Installation and independent map updates were successfully tested on ApplePie hardware. Other ApplePie configurations and Android devices require separate validation.

The release **Assets** include the Windows ZIP, its checksum and the corresponding OpenJDK and Temurin source archives. The Windows ZIP is the installer download. GitHub’s automatic **Source code** archives contain the public documentation and license files.

### Community history and licensing

The [Mobile01 discussion started by k-gg](https://www.mobile01.com/topicdetail.php?f=228&t=6715746) provides historical background. NavRevival-Lab does not host, verify or control software or maps mentioned there. Supply your own lawfully obtained APK and Garmin data, with the rights to modify and use them. The APK checksum verifies technical compatibility. Licensing authorization is separate.

This independent project supplies no original or patched Garmin APKs or maps. Garmin and StreetPilot are trademarks of their respective owner. Garmin does not sponsor or endorse this project. Third-party components retain their own licenses. [RC.3 binary license](LICENSE)

The earlier ADB-based v0.9.0 Tech Preview remains available as historical material. [Tech Preview release](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v0.9.0-tech-preview) · [Historical ADB guide](docs/TECH_PREVIEW_INSTALL.md)

---

## 繁體中文

透過 Windows 圖形介面製作 StreetPilot 安裝記憶卡。在已驗證的 ApplePie 車機上，可使用檔案管理員從 SD 卡安裝，無須使用 ADB 或輸入指令。

> [!IMPORTANT]
> StreetPilot 2.37 必須在支援 32 位元 ARM 應用程式的 Android 系統上執行。採用 64 位元處理器的裝置，只要其 Android 系統仍支援 32 位元 ARM 應用程式，仍有可能相容。僅支援 64 位元應用程式的 Android 系統則不相容於本版本。請於下載或製作安裝記憶卡前，先確認車機符合此項要求。

### 快速安裝

1. 從 **Assets** 下載 **StreetPilot-EasyInstaller-1.0.0-rc.3-Windows-x64.zip**，完整解壓縮後執行 **StreetPilot EasyInstaller.exe**，再選擇 **繁體中文**。首次設定可能需要連線下載所需工具。
2. 選取支援的 StreetPilot 2.37 APK、Garmin 資料夾及 SD 卡，點選 **製作安裝記憶卡**。請依車機支援的格式及資料大小選用 FAT32 或 exFAT。
3. 將 SD 卡插入 ApplePie。在檔案管理員中先安裝 `StreetPilot.apk`，再安裝 `StreetPilot-MapInstaller.apk`。
4. 開啟 **StreetPilot 地圖安裝工具**，選取卡上的 **StreetPilot** 資料夾，並依提示授予存取權。等待 Garmin 資料完成匯入及驗證後，再點選 **啟動 StreetPilot**。

在 Windows 上，請選擇直接包含 `.System` 的資料夾並保留完整內容。必要時請在檔案總管啟用 **隱藏的項目**。下方為結構範例。

```text
Garmin/              ← 選擇這個資料夾
├── .System/
│   ├── gmapbmap.img
│   └── gmapprom.img  （詳細地圖範例）
├── ExtData/          （如有）
├── Text/             （如有）
└── Voice/            （如有）
```

**更新地圖**時，請使用新版 Garmin 資料製作 SD 卡，再開啟 **StreetPilot 地圖安裝工具**。兩個應用程式可保留原有安裝。**更新 APK**時，請沿用原有簽章身分。可透過 **匯出簽章金鑰** 建立受密碼保護的備份，再透過 **匯入簽章金鑰** 還原。 [安裝及簽章說明](docs/EASYINSTALLER_INSTALL.md#繁體中文)

### 相容性與下載

請使用 Windows 10 或 11 x64，以及可執行 ARM32 應用程式並能透過檔案管理員安裝的 ApplePie 車機。安裝及獨立地圖更新已通過 ApplePie 實機測試。其他 ApplePie 配置及 Android 裝置仍需個別驗證。

發行頁的 **Assets** 提供 Windows ZIP、校驗檔及相符的 OpenJDK 與 Temurin 原始碼封存檔。安裝程式位於 Windows ZIP。GitHub 自動產生的 **Source code** 封存檔包含公開文件及授權檔。

### 社群歷史與授權

[Mobile01 網友 k-gg 所發起的討論串](https://www.mobile01.com/topicdetail.php?f=228&t=6715746)提供歷史背景。NavRevival-Lab 並未提供、驗證或管理外部討論提及的軟體或地圖。請自行準備合法取得的 APK 及 Garmin 資料，並確認具備修改及使用所需的權利。APK 雜湊值用於驗證技術相容性，相關授權須另行確認。

本專案為獨立相容性改善計畫，不提供 Garmin 原始或修改後的 APK，亦不提供 Garmin 地圖。Garmin 及 StreetPilot 為其權利人的商標，本專案未獲 Garmin 贊助或背書。第三方元件仍依各自條款授權。 [RC.3 二進位授權](LICENSE)

先前需要 ADB 的 v0.9.0 技術預覽版仍保留供歷史參考。 [技術預覽版](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v0.9.0-tech-preview) · [歷史 ADB 安裝指南](docs/TECH_PREVIEW_INSTALL.md)
