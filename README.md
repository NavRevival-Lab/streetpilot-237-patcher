# StreetPilot EasyInstaller

[English](#english) · [繁體中文](#繁體中文)

## English

**StreetPilot EasyInstaller 1.0.0 RC.3** is the recommended download for preparing an installation card for the validated ApplePie workflow. Extract the Windows x64 ZIP and run **StreetPilot EasyInstaller.exe**. Select your supported StreetPilot 2.37 APK, the complete Garmin folder and the destination card. EasyInstaller guides first-run dependency setup, then generates and signs both APKs on your PC. The validated device installation uses File Manager and the separate Map Installer handles later map updates. [RC.3 Windows download](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3) · [English installation guide](docs/EASYINSTALLER_INSTALL.md#english)

Use Windows 10 or 11 x64 and an ApplePie head unit that can run ARM32 applications and install the APKs through File Manager. Physical RC.3 installation and independent map updates were confirmed on the project owner's ApplePie setup. Other hardware and firmware require separate validation. [Hardware and limitations](docs/EASYINSTALLER_INSTALL.md#requirements-and-limits)

The only supported input APK has SHA-256 `b71ca8080ae11eceb37034d2aa0d15547b5e556958bff45f4c3533915d7e5105`. Supply your own lawfully obtained APK and Garmin data, with the necessary rights to modify and use them. Preserve the full Garmin directory, including the hidden `.System` folder.

### Historical Tech Preview

The earlier v0.9.0 Tech Preview used ADB and manual file transfer. Its release asset and ADB instructions remain available for historical reference. [Tech Preview release](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v0.9.0-tech-preview) · [Historical ADB guide](docs/TECH_PREVIEW_INSTALL.md)

### Historical community references

The [Mobile01 discussion started by user **k-gg**](https://www.mobile01.com/topicdetail.php?f=228&t=6715746) provides historical background on StreetPilot 2.37 and its use on Android devices.

NavRevival-Lab does not host, maintain, verify, or control third-party software or data referenced in external discussions. Users must independently ensure they have the rights to obtain, modify, and use their application and map data. A matching SHA-256 identifies the APK bytes supported by EasyInstaller. Licensing authorization is separate.

### Distribution and license

The **Assets** section contains the Windows ZIP, its checksum and the matching Temurin source archives. GitHub's automatically generated **Source code** ZIP and tarball contain this public repository's documentation and license files. The private EasyInstaller application source is outside this repository.

This independent compatibility project supplies no original or patched StreetPilot APKs or Garmin maps. It is not affiliated with, sponsored by, approved by, or endorsed by Garmin. Garmin and StreetPilot are trademarks of their respective owner. The project-owned RC.3 binary and recipe have a separate license. Bundled third-party components retain their own terms. [RC.3 binary license](LICENSE) · [Historical Tech Preview license](licenses/TECH-PREVIEW-v0.9.0.txt)

## 繁體中文

**StreetPilot EasyInstaller 1.0.0 RC.3** 是在已驗證的 ApplePie 安裝流程中，製作安裝記憶卡的建議版本。完整解壓縮 Windows x64 ZIP 後，執行 **StreetPilot EasyInstaller.exe**。選取支援的 StreetPilot 2.37 APK、完整的 Garmin 資料夾及目標記憶卡。程式會引導首次設定，並在電腦本機產生及簽署兩個 APK。已驗證的車機安裝流程使用檔案管理員，日後可透過獨立的地圖安裝工具更新地圖。 [RC.3 Windows 下載](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v1.0.0-rc.3) · [繁體中文安裝指南](docs/EASYINSTALLER_INSTALL.md#繁體中文)

請使用 Windows 10 或 11 x64，以及可執行 ARM32 應用程式並能透過檔案管理員安裝 APK 的 ApplePie 車機。專案維護者已在其 ApplePie 實機確認 RC.3 安裝及獨立地圖更新。其他硬體及韌體版本仍需個別驗證。 [硬體需求與限制](docs/EASYINSTALLER_INSTALL.md#需求與限制)

唯一支援的輸入 APK，其 SHA-256 為 `b71ca8080ae11eceb37034d2aa0d15547b5e556958bff45f4c3533915d7e5105`。請自行準備合法取得的 APK 及 Garmin 資料，並確認具備修改及使用所需的權利。請保留完整的 Garmin 目錄，包括隱藏的 `.System` 資料夾。

### 歷史技術預覽版

先前的 v0.9.0 技術預覽版使用 ADB 及手動檔案傳輸。該版本的下載檔及 ADB 操作指南仍保留供歷史參考。 [技術預覽版](https://github.com/NavRevival-Lab/streetpilot-237-patcher/releases/tag/v0.9.0-tech-preview) · [歷史 ADB 操作指南](docs/TECH_PREVIEW_INSTALL.md)

### 歷史社群討論參考

[Mobile01 網友 **k-gg** 所發起的討論串](https://www.mobile01.com/topicdetail.php?f=228&t=6715746)提供 StreetPilot 2.37 及其於 Android 裝置上使用的歷史背景資訊。

NavRevival-Lab 並未提供、維護、驗證或管理外部討論所提及的第三方軟體及地圖資料。使用者應自行確認具有合法取得、修改及使用相關軟體與資料的權利。SHA-256 雜湊值相符可確認 APK 符合 EasyInstaller 支援的檔案版本。著作權授權須另行確認。

### 發行方式與授權

發行頁的 **Assets** 區列有 Windows ZIP、校驗檔及相符的 Temurin 原始碼封存檔。GitHub 自動產生的 **Source code** ZIP 及 tar.gz 包含此公開儲存庫的文件與授權檔。EasyInstaller 的私人應用程式原始碼位於此儲存庫之外。

本專案為獨立相容性改善計畫，不提供 StreetPilot 原始或修改後的 APK，亦不提供 Garmin 地圖。本專案與 Garmin 無隸屬、贊助或合作關係，亦未獲 Garmin 核准或背書。Garmin 和 StreetPilot 為其權利人的商標。RC.3 的專案自有程式及修補資料適用專案授權。隨附的第三方元件依各自條款授權。 [RC.3 二進位授權](LICENSE) · [歷史技術預覽版授權](licenses/TECH-PREVIEW-v0.9.0.txt)
