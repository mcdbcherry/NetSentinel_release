# NetSentinel

(日本語は英語の後にあります。Japanese follows the English.)

NetSentinel monitors your network and reports suspicious traffic and behavior that differs from normal.
It only watches the traffic: it does not block anything and does not change how your network works.

This repository publishes the NetSentinel installers. The files in the release are always the latest version;
the file names and the download addresses stay the same when a new version is published.

- Product page: <https://mcdb.jp/netsentinel.html>
- User manual: <https://mcdb.jp/data/Product/netsentinel/manual/index-en.html>
- Contact: <support.netsentinel@gmail.com>

## Downloads

| Platform | File | Requirements |
| :--- | :--- | :--- |
| SIMATIC IoT2050 | [netsentinel-iot2050.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-iot2050.tar.gz) | An IoT2050 with Docker (a unit set up with the NetSentinel microSD image already has it) |
| Raspberry Pi | [netsentinel-rpios-desktop-arm64.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-rpios-desktop-arm64.tar.gz) | Raspberry Pi 3 / 4 / 5 (1 GB of memory or more), Raspberry Pi OS 64-bit based on Debian 13 (trixie) or later, Docker |
| Linux x86_64 | [netsentinel-ubuntu24.04-desktop-x86_64.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-ubuntu24.04-desktop-x86_64.tar.gz) | Ubuntu 24.04 LTS or later (Desktop or Server), Docker Engine |
| Linux arm64 | [netsentinel-ubuntu24.04-desktop-arm64.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-ubuntu24.04-desktop-arm64.tar.gz) | Ubuntu 24.04 LTS or later (Desktop or Server), Docker Engine |
| Windows (x64) | [netsentinel-windows-x64.msi](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-windows-x64.msi) | Windows 10 / 11 (64-bit), [Npcap](https://npcap.com/) |

- Each file has a `.sha256` file next to it for checking the download (see "Checking a download" below).
- `update-manifest.json` and `updateinfo.md` are read by an installed NetSentinel when it looks for a newer version.
  You do not need to download them.
- microSD card images (a complete system with the OS) for SIMATIC IoT2050 and Raspberry Pi are available from the
  [product page](https://mcdb.jp/netsentinel.html).

## Installing

An installer can be used for a new installation or to update an installed NetSentinel. Settings and records are kept.

### SIMATIC IoT2050, Raspberry Pi, Linux

Copy the file to the device and run the following on it. The example is for Linux x86_64; for the other platforms,
replace the file name (the folder has the same name without `.tar.gz`).

```sh
sudo apt-get install -y docker.io        # first time only
tar xzmf netsentinel-ubuntu24.04-desktop-x86_64.tar.gz
cd netsentinel-ubuntu24.04-desktop-x86_64
sudo sh install.sh                       # add --no-autostart to not start it at boot
```

- On the IoT2050, run `sh install.sh` as root. A unit set up with the NetSentinel microSD image does not need the first line.
- Docker Desktop cannot monitor the real network. Use Docker Engine.
- The package contains `readme.md`, which describes the wiring, the installation and the first steps for that platform
  (English and Japanese).

### Windows

1. Install [Npcap](https://npcap.com/) (a packet capture driver). It is not included in the NetSentinel installer.
   Without Npcap, NetSentinel starts but cannot monitor traffic.
2. Run `netsentinel-windows-x64.msi` and follow the steps. Windows asks for an administrator confirmation.
3. Choose "NetSentinel" in the start menu.

### After installing

1. To monitor the traffic between other devices, connect the monitoring port to the **mirror (SPAN) port** of your switch,
   and use another port (or Wi-Fi) for management. The details are in `readme.md` and in the manual.
2. Open `https://<IP address of the device>:9110/` in a browser. The address is also shown on the NetSentinel screen
   (the status board: Settings > Web UI access).
3. The web UI uses HTTPS with a certificate the device creates itself, so the browser shows a warning the first time.
   Check that the certificate SHA-256 is the same as the one shown on the NetSentinel screen, then continue.
4. Sign in as `admin` with the initial password shown on the NetSentinel screen (on Linux, also in the installer output;
   on Windows, in "Connection URLs and certificate..." of the tray icon). Change it at the first login.

## Updating

- **From the web UI.** When the device can reach the Internet, NetSentinel checks once a day whether a newer version has
  been published and shows "Update available" to signed-in users. An administrator can read the release notes and start
  the update from the web UI. On Windows, start it on the PC where NetSentinel is installed; Windows asks for an
  administrator confirmation once.
- **By hand.** Download the file again and install it in the same way as the first time. Use this for devices without
  an Internet connection.

## Checking a download

Linux (run it in the folder that has both files):

```sh
sha256sum -c netsentinel-ubuntu24.04-desktop-x86_64.tar.gz.sha256
```

Windows (PowerShell; the value must be the same as the one in the `.sha256` file):

```powershell
Get-FileHash -Algorithm SHA256 netsentinel-windows-x64.msi
```

## License

- Without a license, all features can be used for 30 days from the first start as a trial period.
- When the trial period ends, the features that need a license stop. Traffic monitoring, anomaly detection and alerts
  keep working.
- The available features depend on the plan (Standard or Pro). See the [product page](https://mcdb.jp/netsentinel.html)
  for the plans and how to purchase a license.
- This repository distributes the installers only. It does not contain the source code.

---

# NetSentinel（日本語）

NetSentinel は、ネットワークの通信を監視し、不審な通信や普段と違う動きを検出して知らせるソフトウェアです。
通信を見るだけで、遮断はしません。お使いのネットワークの動きも変えません。

このリポジトリでは、NetSentinel のインストーラーを公開しています。リリースにあるファイルは、いつも最新の版です。
新しい版を公開しても、ファイル名とダウンロードのアドレスは変わりません。

- 製品ページ: <https://mcdb.jp/netsentinel.html>
- 利用マニュアル: <https://mcdb.jp/data/Product/netsentinel/manual/index.html>
- お問い合わせ: <support.netsentinel@gmail.com>

## ダウンロード

| 対象 | ファイル | 必要なもの |
| :--- | :--- | :--- |
| SIMATIC IoT2050 | [netsentinel-iot2050.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-iot2050.tar.gz) | Docker が入っている IoT2050（NetSentinel の microSD イメージで用意した機器には入っています） |
| Raspberry Pi | [netsentinel-rpios-desktop-arm64.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-rpios-desktop-arm64.tar.gz) | Raspberry Pi 3 / 4 / 5（メモリー 1 GB 以上）、Debian 13（trixie）以降をもとにした 64 ビットの Raspberry Pi OS、Docker |
| Linux x86_64 | [netsentinel-ubuntu24.04-desktop-x86_64.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-ubuntu24.04-desktop-x86_64.tar.gz) | Ubuntu 24.04 LTS 以降（Desktop・Server のどちらも可）、Docker Engine |
| Linux arm64 | [netsentinel-ubuntu24.04-desktop-arm64.tar.gz](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-ubuntu24.04-desktop-arm64.tar.gz) | Ubuntu 24.04 LTS 以降（Desktop・Server のどちらも可）、Docker Engine |
| Windows（x64） | [netsentinel-windows-x64.msi](https://github.com/mcdbcherry/NetSentinel_release/releases/download/v1.0/netsentinel-windows-x64.msi) | Windows 10 / 11（64 ビット）、[Npcap](https://npcap.com/) |

- それぞれのファイルに、ダウンロードしたものを確かめるための `.sha256` が並んでいます（下の「ダウンロードしたファイルの確認」）。
- `update-manifest.json` と `updateinfo.md` は、導入済みの NetSentinel が新しい版を確認するときに読むファイルです。
  ダウンロードする必要はありません。
- SIMATIC IoT2050・Raspberry Pi 用の microSD カードイメージ（OS を含む一式）は、
  [製品ページ](https://mcdb.jp/netsentinel.html)からダウンロードできます。

## 導入

インストーラーは、新規の導入にも、導入済みの NetSentinel の更新にも使えます。設定と記録は残ります。

### SIMATIC IoT2050・Raspberry Pi・Linux

ファイルを機器にコピーし、機器の上で次のコマンドを実行します。例は Linux x86_64 用です。ほかの対象では、
ファイル名を読み替えてください（フォルダの名前は、ファイル名から `.tar.gz` を除いたものです）。

```sh
sudo apt-get install -y docker.io        # 初回だけ
tar xzmf netsentinel-ubuntu24.04-desktop-x86_64.tar.gz
cd netsentinel-ubuntu24.04-desktop-x86_64
sudo sh install.sh                       # 自動起動しない場合は --no-autostart
```

- IoT2050 では、root で `sh install.sh` を実行します。NetSentinel の microSD イメージで用意した機器では、1 行目は要りません。
- Docker Desktop では実際のネットワークを監視できません。Docker Engine を使ってください。
- パッケージの中の `readme.md` に、その対象での配線・導入・使い始めの手順があります（英語と日本語）。

### Windows

1. [Npcap](https://npcap.com/)（パケット取得ドライバー）をインストールします。NetSentinel のインストーラーには含まれていません。
   Npcap が無くても NetSentinel は起動しますが、通信の監視はできません。
2. `netsentinel-windows-x64.msi` を実行し、画面の手順に従います。Windows の管理者の確認が出ます。
3. スタートメニューの「NetSentinel」を選びます。

### 導入の後

1. ほかの機器どうしの通信を監視するには、監視用のポートをスイッチの**ミラーポート**（SPAN）につなぎ、
   管理には別のポート（または Wi-Fi）を使います。詳しくは `readme.md` と利用マニュアルにあります。
2. ブラウザで `https://<機器の IP アドレス>:9110/` を開きます。アドレスは NetSentinel の画面
   （状況ボードの「設定 > Web 画面へのアクセス」）にも表示されます。
3. Web 画面は、機器が自分で作った証明書の HTTPS です。初めて開くとブラウザが警告を出すので、証明書の SHA-256 が
   NetSentinel の画面に表示される値と同じことを確かめてから進んでください。
4. `admin` と、NetSentinel の画面に表示される初期パスワードでログインします（Linux では導入の出力にも、
   Windows ではタスクトレイのアイコンの「接続先の URL・証明書...」にも表示されます）。最初のログインで変更してください。

## 更新

- **Web 画面から。** 機器がインターネットにつながっていれば、NetSentinel は 1 日 1 回、新しい版が公開されているかを
  確認し、ログインした利用者に「更新あり」と知らせます。管理者は、更新情報を読んで、Web 画面から更新を始められます。
  Windows では、NetSentinel を入れた PC の上で始めます。Windows の管理者の確認が 1 回出ます。
- **手で。** ファイルをダウンロードし直し、最初と同じ手順で導入します。インターネットにつながらない機器は、
  この方法で更新します。

## ダウンロードしたファイルの確認

Linux（2 つのファイルがあるフォルダで実行します）:

```sh
sha256sum -c netsentinel-ubuntu24.04-desktop-x86_64.tar.gz.sha256
```

Windows（PowerShell。表示された値が `.sha256` のファイルの値と同じであること）:

```powershell
Get-FileHash -Algorithm SHA256 netsentinel-windows-x64.msi
```

## ライセンス

- ライセンスが無い場合は、初めて起動した日から 30 日間、試用期間としてすべての機能を使えます。
- 試用期間が過ぎると、ライセンスが必要な機能は止まります。通信の監視、異常の検知、アラートの表示は、そのまま使えます。
- 使える機能は、プラン（スタンダード・プロ）によって違います。プランとライセンスの購入については、
  [製品ページ](https://mcdb.jp/netsentinel.html)をご覧ください。
- このリポジトリで配布しているのはインストーラーだけです。ソースコードは含みません。
