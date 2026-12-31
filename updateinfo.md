<!-- netsentinel-update: lang=en -->

# NetSentinel 1.2612.3123

## Fixed in this version

- The "Of which industrial" line of the traffic chart on the dashboard could show the names of industrial protocols that are not in use. It now shows only the industrial protocols that are actually used.

## What's new

### Industrial protocols (OT)

- **Industrial protocol monitoring.** NetSentinel now reads what the commands in industrial protocols do, and "Industrial protocols" shows the kinds and numbers of commands for each pair of sender and device. It covers Modbus/TCP, S7comm, S7comm-plus, FINS, EtherNet/IP, MC protocol / SLMP, DNP3, IEC 60870-5-104, BACnet/IP, OPC UA, PROFINET DCP, MQTT, IEC 61850 and others (see the manual for the full list). Commands that are not usual, dangerous operations and unusual writes are reported as alerts. It only looks at the traffic and is enabled by default; an administrator can turn it off in Settings (Industrial protocol (OT) monitoring).
- **Write monitoring.** "Write monitoring" shows where values are written on control devices and what is written.
- **Device inventory.** "Device inventory" lists the devices seen in industrial protocol traffic, with the vendor, model, version and name they answered. New devices and changes are reported as alerts and stay "unapproved" until an administrator approves them.
- **Querying devices.** An administrator can ask a device for its model and version from the inventory, for devices that support it.
- **Vulnerabilities.** "Vulnerabilities" matches the devices in the inventory with published advisories and reports candidates.
- **Map and zones.** "Map and zones" shows which devices talk to each other. You can group devices into zones; new communication between zones is reported as an alert and stays "unapproved" until an administrator approves it.
- **Risk scores.** "Risk scores" ranks devices by alerts, vulnerability candidates and other findings, and creates a report.

### Alerts and detection

- **Operator's judgment.** In the alert detail you can record your judgment (within normal operation, handled, false positive, investigating) when you acknowledge an alert. It is kept in the audit log and shown in reports.
- **MITRE ATT&CK.** The alert detail shows the number of the related MITRE ATT&CK technique.
- **Outbound communication.** Regularly repeated connections to outside hosts, suspected data transfer using DNS and unusually large uploads are now reported as alerts.
- Alerts now show the sender and destination more often, and the traffic chart on the dashboard shows the names of industrial protocols.

### Reports

- **Standards report.** "Standards report" summarizes the monitoring results against the requirements of IEC 62443-3-3 or NIST CSF 2.0. Each requirement gets an action level (immediate action required, investigation required, keep watching, no action required), and the report lists what was found together with the operator's judgment. It can be exported as CSV, HTML or PDF.
- **Saved reports.** "Saved reports" keeps risk scores and standards reports as they were. Reports can be saved automatically on a schedule (daily, weekly or monthly), opened later, exported as PDF, and sent by e-mail as a PDF.
- **Report language.** Reports can be created in English or Japanese, whichever language the web UI is shown in.

### Integration and multiple sites

- **syslog and Webhook.** Alerts can be forwarded to other systems by syslog or Webhook.
- **API keys.** Other systems can read alerts, devices, status and reports with an API key.
- **Response requests.** NetSentinel can ask another system, by Webhook, to block a device or an address. NetSentinel itself does not block anything.
- **Central management of sites.** One NetSentinel can show the status of the NetSentinel units at several sites: "Sites", "Site devices", "Site alert search" and "Site report summary". It can distribute detection settings, rule sets, threat intelligence and vulnerability information to the sites, and can watch whether the detection settings of a site differ from the baseline.

## Licenses

- The features unlocked by a license file now depend on the plan. With the trial, all features can be used for 30 days.
- **Standard:** alert notifications (e-mail), access from the internet, saving packets, automatic backup on alerts, risk scoring and vulnerabilities.
- **Pro:** everything in Standard, plus AI diagnosis and situation analysis (external AI), forwarding to other systems (syslog, Webhook), response requests, API keys, central management of sites, standards report, saving reports and scheduled reports, and querying devices.
- Monitoring, detection and alerts keep working without a license and after a license has expired. You can check which features are available in "License" in the menu at the upper right.

<!-- netsentinel-update: lang=ja -->

# NetSentinel 1.2612.3123

## この版で直ったところ

- ダッシュボードの通信量のグラフの「うち産業用」の行に、使っていない産業用プロトコルの名前が表示されることがありました。実際に使っている産業用プロトコルだけを表示するようにしました。

## 新しくなったところ

### 産業用プロトコル（OT）

- **産業用プロトコルの監視を追加しました。** 産業用プロトコルの通信から「何をする命令か」を読み取り、「産業用プロトコル」の画面に、命令を送る側と機器の組ごとに、命令の種類と数を表示します。Modbus/TCP、S7comm、S7comm-plus、FINS、EtherNet/IP、MC プロトコル / SLMP、DNP3、IEC 60870-5-104、BACnet/IP、OPC UA、PROFINET DCP、MQTT、IEC 61850 などに対応します（すべての一覧はマニュアルにあります）。普段に無い命令、危険な操作、普段と違う書き込みを、アラートで知らせます。通信を見るだけで、初期設定は有効です。管理者は「設定」の「産業用プロトコル（OT）の監視」で無効にできます。
- **書き込みの監視を追加しました。** 「書き込みの監視」の画面で、制御機器のどこに、どんな値が書き込まれているかを確かめられます。
- **機器の台帳を追加しました。** 「機器の台帳」の画面に、産業用プロトコルの通信に現れた機器を、機器が答えたメーカー、型式、版、名前と一緒に一覧で表示します。新しい機器と変化はアラートで知らせ、管理者が承認するまで「未承認」として残します。
- **機器への問い合わせを追加しました。** 管理者は、機器の台帳から、対応している機器に型式と版を問い合わせられます。
- **脆弱性の対応づけを追加しました。** 「脆弱性の対応づけ」の画面で、台帳の機器と公開されている勧告を突き合わせ、候補を知らせます。
- **地図とゾーンを追加しました。** 「地図とゾーン」の画面で、どの機器同士が通信しているかを確かめられます。機器をゾーンに分けると、ゾーンをまたぐ新しい通信をアラートで知らせ、管理者が承認するまで「未承認」として残します。
- **リスクの点数を追加しました。** 「リスクの点数」の画面で、アラート、脆弱性の候補などから機器に順位を付け、報告書を作れます。

### アラートと検出

- **担当者の判断を記録できます。** アラートの詳細で、確認するときに判断（通常の運用の範囲内、対応済み、誤検知、調査中）を記録できます。判断は監査ログに残り、報告書に表示します。
- **MITRE ATT&CK に対応しました。** アラートの詳細に、かかわる MITRE ATT&CK の技法の番号を表示します。
- **外部への通信の検出を追加しました。** 外部への定期的にくり返す接続、DNS を使ったデータの持ち出しの疑い、普段より大量の送信を、アラートで知らせます。
- アラートに送信元と宛先を表示できる場合を増やしました。ダッシュボードの通信量のグラフに、産業用プロトコルの名前を表示します。

### 報告

- **規格に沿った報告を追加しました。** 「規格に沿った報告」の画面で、監視の結果を IEC 62443-3-3 または NIST CSF 2.0 の要求ごとにまとめます。要求ごとに対応の区分（直ちに対応が必要、調査が必要、経過を観察、対応不要）を付け、検出した内容と担当者の判断を一覧にします。CSV、HTML、PDF で書き出せます。
- **報告の保存と自動作成を追加しました。** 「保存した報告」の画面で、リスクの点数と規格に沿った報告を、そのときの内容のまま保存できます。決めた時刻（毎日・毎週・毎月）に自動で保存でき、後から開くこと、PDF で書き出すこと、PDF にしてメールで送ることができます。
- **報告書の言語を選べます。** 報告書は、Web 画面の表示の言語にかかわらず、日本語または英語で作れます。

### 外部との連携と多拠点

- **syslog と Webhook に対応しました。** アラートを、syslog または Webhook で外部の仕組みに転送できます。
- **API キーを追加しました。** 外部の仕組みから、API キーを使って、アラート、機器、本体の状態、報告を読めます。
- **対応の依頼を追加しました。** 機器やアドレスの遮断を、Webhook で外部の仕組みに依頼できます。NetSentinel 自身は遮断しません。
- **多拠点の集中管理を追加しました。** 1 台の NetSentinel から、複数の拠点の NetSentinel の状態を確かめられます（「拠点の一覧」「拠点の機器」「拠点のアラートの検索」「拠点の報告のまとめ」）。検出の設定、ルール集、脅威情報、脆弱性の情報を拠点へ配ることができ、拠点の検出の設定が基準と違わないかを見張れます。

## ライセンス

- キーファイルで使えるようになる機能が、プランによって変わりました。試用版では、すべての機能を 30 日間使えます。
- **スタンダード：** 異常の通知（メール）、外部からの接続、パケットの保存、異常の検知での自動バックアップ、リスクの点数づけ、脆弱性の対応づけ。
- **プロ：** スタンダードのすべての機能に加えて、AI 診断・AI 状況分析（外部 AI）、外部の仕組みへの転送（syslog・Webhook）、対応の依頼、API キー、多拠点の集中管理、規格に沿った報告、報告の保存と自動作成、機器への問い合わせ。
- 監視・検出・アラートの表示は、ライセンスが無くても、期限が切れても動き続けます。今使える機能は、右上のメニューの「ライセンス」で確かめられます。
