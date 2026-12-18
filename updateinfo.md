<!-- netsentinel-update: lang=en -->

# NetSentinel 1.2612.1813

## What's new

- **Information protection.** Before anything is sent to an external AI, the IP addresses and host names of internal devices, login names, mail addresses, passwords and similar values are replaced with placeholder names, and the original names are restored in the answer on your screen. It applies to both AI diagnosis and AI situation analysis, and is enabled by default. An administrator can choose what to protect and register words such as company names in Settings (Information protection). It is not encryption, and some information may not be recognized and may be sent as it is. The diagnosis may change slightly.
- **AI situation analysis.** "AI situation analysis" below "Alerts" sends a summary of the monitoring records of the last 24 hours or 7 days to an external AI (Gemini, OpenAI or Anthropic; your own API key is needed). It tells you the current situation, what to do now, and what was found with countermeasures. You can check what is sent beforehand, and nothing is sent until you click "Analyze".
- **Your public address is hidden from the AI.** AI diagnosis and AI situation analysis now hide your line's public address and host name that appear in attack records before sending.
- **Progress of AI training.** While no AI model has been created yet, the AI page shows how much normal traffic has been collected, how much the first training needs, and the main reasons why some records are not used for training.
- **Faster processing of large transfers.** Monitoring now needs less processing time when large amounts of data are transferred.
- **Built-in user manual.** Choose "Manual" in the menu at the upper right to read the user manual in your browser, in the same language as the web UI. Neither an Internet connection nor signing in is needed.
- **Check for updates at any time.** The release notes now have a "Check for updates" button for administrators, and show when the last check was made.
- **Update notice.** NetSentinel now checks once a day whether a newer version has been published and shows "Update available" to signed-in users. Administrators can read these release notes from the menu (Release notes) and choose "Do not show again". The check can be turned off in Settings (Update check).
- **Update from the web UI.** An administrator can choose "Update to (version)" in the release notes. The device downloads the new version, checks it and replaces the program (monitoring stops for about a minute; settings and records are kept). If the new version does not start, the device goes back to the previous one.
- Devices without an Internet connection are updated with the install package, as before.

## Windows

- On Windows the update is started on the PC that runs NetSentinel (open the web UI on that PC). Windows asks for an administrator confirmation once; NetSentinel is then closed, replaced and started again.
- The installer now closes a running NetSentinel by itself.

<!-- netsentinel-update: lang=ja -->

# NetSentinel 1.2612.1813

## 新しくなったところ

- **情報保護サービスを追加しました。** 外部の AI へ送る前に、組織内の機器の IP アドレスとホスト名、ログイン名、メールアドレス、パスワード等の値を仮の名前に置き換え、届いた回答では元の名前に戻して表示します。AI 診断と AI 状況分析の両方に効き、初期設定は有効です。管理者は「設定」の「情報保護サービス」で、保護する情報を選び、会社名などの語を登録できます。暗号化ではありません。また、保護する情報を見つけられずに、そのまま送ることがあります。診断が少し変わることがあります。
- **AI 状況分析を追加しました。** 「異常アラート」の下の「AI 状況分析」で、直近 24 時間または 7 日の監視の記録のまとめを外部の AI（Gemini・OpenAI・Anthropic。ご自分の API キーが必要です）に分析させ、今の状況、すぐにすること、見つかったことと対策を示させます。送る内容は先に画面で確かめられ、「分析する」を押すまで何も送りません。
- **回線の外部アドレスを AI に送らないようにしました。** AI 診断と AI 状況分析では、攻撃の記録に入る、お使いの回線の外部アドレスとホスト名を伏せてから送ります。
- **AI の学習の進み具合を表示します。** AI のモデルがまだ無い間、AI 異常検知の画面に、貯まった普段の通信の量、最初の学習に必要な量、学習に使わない記録の主な理由を表示します。
- **大量の転送のときの処理を速くしました。** 大量のデータが転送されているときの、監視の処理にかかる時間を短くしました。
- **マニュアルを内蔵しました。** 右上のメニューの「マニュアル」を選ぶと、利用マニュアルをブラウザーで読めます。Web 画面と同じ言語で表示します。インターネット接続もログインも不要です。
- **更新をいつでも確認できます。** 管理者は、更新情報の「更新の確認」ボタンで、その場で新しい版を確認できます。最後に確認した日時も表示します。
- **更新の知らせ。** 1 日 1 回、新しい版が公開されているかを確認し、ログインした利用者に「更新あり」と表示するようになりました。管理者は、メニューの「更新情報」からこの更新内容を読め、「以後表示しない」を選べます。確認は「設定」の「更新の確認」で OFF にできます。
- **Web 画面からの更新。** 管理者は、更新情報で「（版）に更新する」を選べます。機器が新しい版をダウンロードして確かめ、プログラムを入れ替えます（監視が 1 分ほど止まります。設定と記録は残ります）。新しい版が起動しなかったときは、前の版に戻します。
- インターネットにつながらない機器は、これまでどおり導入パッケージで更新します。

## Windows

- Windows では、NetSentinel を動かしている PC の上で更新を始めます（その PC で Web 画面を開きます）。Windows の管理者の確認が 1 回出て、NetSentinel を終了し、入れ替えて、起動し直します。
- インストーラーが、動いている NetSentinel を自分で終了させるようになりました。

