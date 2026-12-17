# Irogra Server Manager (Irogra SM)

[日本語](#日本語) | [English](#english)

## 日本語

Minecraft Java Editionのサーバーを、画面の操作で作成・管理できるWindows用アプリです。
サーバーの作成、Javaの準備、Modの追加、ワールドの切り替えまで、このアプリ1つでできます。

**[ダウンロードはこちら（GitHub Releases）](https://github.com/tamami0/Irogra-Server-Manager---Irogra-SM/releases)**

- **Setup.exe**：インストーラー版。お使いのWindowsに合う版が自動で選ばれます
- **Portable.zip**：インストール不要。Windowsの版に合うファイルを選び、すべて展開して使ってください

### 画面

**コンソール**

![コンソール](screenshots/console.png)

**Mod・プラグイン・データパックの検索**

![Mod・プラグイン・データパックの検索](screenshots/mods.png)

**ワールド管理**

![ワールド管理](screenshots/worlds.png)

**プレイヤー管理**

![プレイヤー管理](screenshots/players.png)

**ワールド設定**

![ワールド設定](screenshots/world-settings.png)

**アプリの設定**

![アプリの設定](screenshots/settings.png)

**ポート開放**

![ポート開放](screenshots/port.png)

### 主な機能

- **サーバー作成**：Vanilla / Fabric / Forge / NeoForge / Spigot / Paper / Youer / Taiyitist / Mohist
- **取り込み**：今あるサーバーフォルダーをドラッグ＆ドロップ
- **起動・停止**：複数サーバーの一括操作、色分けコンソール、コマンド候補
- **Java**：必要なJavaの自動取得、メモリ設定
- **Mod・プラグイン・データパック**：検索と導入、前提Modの取得
- **ワールド管理**：作成、切り替え、取り込み、保管、削除
- **ワールド設定**：server.propertiesの編集と自動保存
- **プレイヤー管理**：OP、ホワイトリスト、キック、BAN
- **公開の手助け**：IPとポートのコピー、ファイアウォール許可、UPnPでのポート開放

### 対応OSと版ごとの違い

| | Windows 10 / 11 | Windows 8 / 8.1（先行版） | Windows 7 |
| --- | --- | --- | --- |
| ビルド | 12.0 | 12.0 | 11.1 |
| 画面 | WinUI 3 | WPF（Metro風） | WPF（Aero Glass） |
| 必要なもの | 特になし | .NET Framework 4.6.1（8）/ 4.8（8.1） | SP1 64bit、.NET Framework 4.8 |
| CPU・RAM監視 | ○ | ○ | × |
| 過去ログのドラッグコピー | ○ | ○ | × |
| Modの一括更新・版の選択 | ○ | × | × |
| 再起動なしのワールド移動（Beta） | ○ | × | × |
| CurseForgeワールドのアプリ内検索（APIキー要） | ○ | × | ○ |

Windows 10 / 11版は、Windows 11（マイカ）・Windows 10（アクリル）のデザインに加えて、Windows 8風・Windows 7風のデザインと、日本語・英語・関西弁の表記を選べます。
Windows 7版は、OS本来のAero Glassで表示されます（Windows 10 / 11版のWindows 7風は再現デザインです）。

> Windows 7版は動作確認済みです。**Windows 8 / 8.1版は、実機での動作確認をしていません。**
> Windows 7 / 8 / 8.1 / 10は、Microsoftの通常サポートが終了しています。Windows 10は、拡張セキュリティ更新プログラム（ESU）に登録した場合のみ、2027年10月12日まで個人向けのセキュリティ更新を受けられます。
> 古いOSでは、新しいMinecraftやJavaが動かないことがあります。

### 動作確認用のクライアント起動（Windows 10 / 11版）

サーバーの動作確認用に、Minecraftを起動できます。画面右下のビルド番号を7回クリックすると表示されます。
起動には、**Minecraft Java Editionを購入済みのMicrosoftアカウント**でのサインインが必要です。

### 使う前に知っておいてほしいこと

- **個人開発のため、更新の頻度は低めです**
- **自動バックアップ機能はありません。** 大切なデータは定期的にコピーしてください
- 初回起動時に、Minecraft EULAへの同意が必要です
- Paperを使うには、設定で自分の連絡先（URLかメール）の入力が必要です
- ポート開放をしても、回線やルーターによっては外部から接続できないことがあります
- Modやサーバーの組み合わせによっては、正常に動かないことがあります

### 免責事項

本ソフトの使用によって起きた問題や損害（ワールドデータの消失、PCやネットワークの不具合など）について、作者は法令で認められる範囲で責任を負わず、一切の保証をしません。自己責任でご利用ください。

本ソフトは署名していないため、起動時にWindowsの警告（SmartScreen）が出ることがあります。必ずこのGitHubのReleasesから入手してください。

### 既知の問題

- Windows 10デザインとWindows 7風デザインで、ワールド設定の一覧表示が右に寄る問題
- Windows 10 / 11版で、デザインや表記を何度も切り替えるとメモリ使用量が増える問題（調査中）

### 通信とデータ保存

使う機能に応じて、次のサービスに接続します。

- Mojang、Fabric、Forge、NeoForge、Paper、Spigot、MohistMC、GitHub（サーバー本体の取得）
- Adoptium、BellSoft（Javaの取得）
- Modrinth、Hangar、CurseForge（Mod・プラグイン・ワールド）
- api.ipify.org（グローバルIPの確認）
- Microsoft、Xbox（クライアント起動のサインイン）

設定は `%LOCALAPPDATA%` 内の `IrograSM`（Windows 8は`IrograSM.Win8`、8.1は`IrograSM.Win81`、7は`SerManager.Win7`）に保存します。

### 注意

- Mojang Studios、Microsoftとは関係のない非公式ツールです
- このリポジトリは配布用です。ソースコードは公開していません
- Discord Bot連携は開発者専用の機能です

### ライセンス

© 2026 tamami. All rights reserved.
無料で利用できますが、無断での再配布・改変・販売は禁止です。詳しくは [LICENSE.txt](LICENSE.txt) をご覧ください。
CmlLib、SharpZipLib、LZMA、Windows App SDK、.NETなどの第三者ソフトウェアは、それぞれのライセンスに従います（配布ファイル内の `licenses` フォルダー）。

---

## English

A Windows app for creating and managing Minecraft Java Edition servers through a graphical interface.

**[Download from GitHub Releases](https://github.com/tamami0/Irogra-Server-Manager---Irogra-SM/releases)**

- **Setup.exe**: Installer. Recommends the edition for your version of Windows
- **Portable.zip**: No installation. Pick the file for your Windows version and extract everything

### Screenshots

The screenshots show the Japanese interface of the Windows 10 / 11 edition.

**Console**

![Console](screenshots/console.png)

**Mod, plugin and datapack search**

![Mod, plugin and datapack search](screenshots/mods.png)

**World management**

![World management](screenshots/worlds.png)

**Players**

![Players](screenshots/players.png)

**World settings**

![World settings](screenshots/world-settings.png)

**App settings**

![App settings](screenshots/settings.png)

**Port forwarding**

![Port forwarding](screenshots/port.png)

### Features

- **Server types**: Vanilla / Fabric / Forge / NeoForge / Spigot / Paper / Youer / Taiyitist / Mohist
- **Import**: Drag and drop an existing server folder
- **Control**: Start and stop multiple servers, colored console, command suggestions
- **Java**: Automatic download and memory settings
- **Mods, plugins, datapacks**: Search and install, including required mods
- **Worlds**: Create, switch, import, store and delete
- **Settings**: Edit server.properties with auto-save
- **Players**: OP, whitelist, kick and ban
- **Going online**: Copy IP and port, firewall rule, UPnP port forwarding

### Editions

| | Windows 10 / 11 | Windows 8 / 8.1 (early version) | Windows 7 |
| --- | --- | --- | --- |
| Build | 12.0 | 12.0 | 11.1 |
| UI | WinUI 3 | WPF (Metro style) | WPF (Aero Glass) |
| Requirements | None | .NET Framework 4.6.1 (8) / 4.8 (8.1) | SP1 64-bit, .NET Framework 4.8 |
| CPU / RAM monitor | Yes | Yes | No |
| Drag to copy past logs | Yes | Yes | No |
| Bulk mod update, version choice | Yes | No | No |
| World travel without restart (Beta) | Yes | No | No |
| In-app CurseForge world search (API key) | Yes | No | Yes |

The Windows 10 / 11 edition offers native Windows 11 (Mica) and Windows 10 (Acrylic) designs, plus Windows 8-style and Windows 7-style designs, with Japanese, Kansai dialect and English.
The Windows 7 edition uses the native Aero Glass of the OS (the Windows 7-style design in the Windows 10 / 11 edition is a recreation).

> The Windows 7 edition has been tested. **The Windows 8 / 8.1 editions have not been tested on real hardware.**
> Microsoft has ended regular support for Windows 7, 8, 8.1 and 10. Windows 10 PCs enrolled in Extended Security Updates (ESU) get consumer security updates until October 12, 2027.
> Newer Minecraft or Java versions may not run on older systems.

### Test client launcher (Windows 10 / 11)

Launches Minecraft to check your server. Click the build number seven times to show it.
It requires signing in with a **Microsoft account that owns Minecraft: Java Edition**.

### Before you use it

- **This is a one-person project, so updates are infrequent**
- **There is no automatic backup.** Copy important data regularly
- You must accept the Minecraft EULA on first launch
- Paper requires your own contact (URL or email) in Settings
- Port forwarding may not work with every router or provider
- Some mod and server combinations may not work

### Disclaimer

This software comes with no warranty. To the extent permitted by law, the author is not liable for any problem or damage arising from its use, including loss of world data or trouble with your PC or network. Use it at your own risk.

The software is not code-signed, so Windows may show a SmartScreen warning when you run it. Be sure to download it only from the Releases page of this repository.

### Known issues

- With the Windows 10 and Windows 7 designs, the World settings list is shifted to the right
- In the Windows 10 / 11 edition, memory use may grow after repeatedly switching design or language (under investigation)

### Network access and data

Depending on the features you use, the app connects to Mojang, Fabric, Forge, NeoForge, Paper, Spigot, MohistMC, GitHub, Adoptium, BellSoft, Modrinth, Hangar, CurseForge, api.ipify.org, Microsoft and Xbox.

Settings are stored under `%LOCALAPPDATA%` in `IrograSM` (`IrograSM.Win8`, `IrograSM.Win81` or `SerManager.Win7` for older editions).

### Notes

- Unofficial tool, not affiliated with Mojang Studios or Microsoft
- This repository is for distribution only. The source code is not public
- Discord Bot integration is for the developer only

### License

© 2026 tamami. All rights reserved.
Free to use. Redistribution, modification and sale without permission are not allowed. See [LICENSE.txt](LICENSE.txt).
Third-party software such as CmlLib, SharpZipLib, LZMA, Windows App SDK and .NET remains under its own licenses (see the `licenses` folder in the distributed files).
