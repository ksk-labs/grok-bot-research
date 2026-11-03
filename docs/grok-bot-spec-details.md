# Grok Bot の仕様（詳細）

`docs/grok-bot-spec.md`（本文）の詳細編。第1回・第2回調査（2026-11-03）で確認した仕様を、領域ごとに格付け付きで記録する。出典 URL は情報源台帳 `data/sources.json` に対応する。特に断らない限り [一次情報で確定]（出典: docs.x.ai の各ページ、ページの Updated は大半が 2026-10-28／2026-10-29）。

## 1. 公式ドキュメントの構成（全25ページ＋関連）

出典: 公式インデックス https://docs.x.ai/llms.txt の Grok Bot 節。読了状況は第2回調査時点（全25ページ読了）。

- Get Started: overview（読了）、get-started（読了）、use-cases（読了）、mobile（読了）
- Work with Grok Bot: bots（読了）、shared-bots（読了）、chat-and-collaboration（読了）、tag-on-x（読了）、files-and-results（読了）、computer-and-apps（読了）、vault（読了）、skills-routines-and-automations（読了）
- Manage and protect: settings-and-notifications（読了）、approvals-security-and-privacy（読了）、teams-and-enterprises（第2回で読了）、deployment（第2回で読了）、identity-and-access（第2回で読了）、private-networks（第2回で読了）、proxies（第2回で読了）、computers（読了）、inference-hooks（第2回で読了。要約は security 内にもある）、security（読了）、security-faq（第2回で読了）
- Help: troubleshooting（第2回で読了）、faq（読了）
- 関連（The X Subscription 側）: x-subscription/grok-bot（検索結果で確認、本文未読）、x-subscription/grok-bot-sign-in（存在確認のみ）、x-subscription/referral-program（検索結果で確認）、x-subscription/pricing（読了）、x-subscription/usage-limits（読了）

## 2. Bot の定義・作成・管理

- Bot は名前・仕事を持ち文脈が蓄積する永続的な AI チームメイト。（overview）
- Grok（チャットアプリ）と Grok Bot は別アプリで、Grok Bot は Cursor アカウントでサインインする。（faq）
- 対応クライアント: macOS（Apple silicon／Intel）、Windows（x64／Arm64）、Linux（x64／Arm64、.deb／.rpm／AppImage）、iOS 18 以降、Android 9 以降、iPad は iPadOS 18 以降。（faq）
- 作成手順は「+ → Create a Bot → 名前 → Create」で、セットアップはワークフロービルダーではなくメッセージである。初期 Bot は自動で `Grok Bot` という名前で作られる。（bots、get-started）
- Bot を分ける基準は goal／ツール／スタイル／承認境界／定期スケジュールが distinct なこと。primary Bot が主窓口となり、shared Bot は primary になれない。（bots）
- 個人 Bot には description も Bot settings ページも無い（"Personal Bots no longer have a description or a Bot settings page"）。shared Bot のみ description を About で編集できる。（bots）
- メモリは Bot ごとに分離され、安定した好み・ルール・事実・作業ログ要約を保持する。氏名・タイムゾーン等の一部の事実だけ全 Bot で共有。メモリ画面はなく、確認・訂正・削除はチャットで依頼する。会話リセットではメモリは残り、Bot 削除でその Bot のメモリは消える。（bots）
- 複製（Duplicate、iPhone）は profile／settings／有効 skill／routine／avatar を引き継ぎ、会話履歴・学習メモリ・添付は引き継がない。（bots）[複数第三者の一致] でも同内容が伝えられている。
- Bot 削除は profile／会話／メモリ／routine／添付を消し不可逆だが、共有コンピュータ上のファイルやサインインは Bot 単位で分離されておらず残り得る。（bots）
- チーム共有 Bot（shared bots）には Collaborator／Manager の役割があり、Slack 連携が可能。Team Bots の製品発表は 2026-09-28。（shared-bots、x.ai/news/team-bots ※発表本文は検索結果のみで確認）

## 3. Skills の仕様

- skill は「タスクのやり方の再利用可能な指示セット」、routine は「1つの Bot にいつ実行するかを指示するもの」という二層構造。（skills-routines-and-automations）
- 有用な skill の記載項目6点: (1) when to use it (2) required inputs and access (3) sequence of work (4) how to validate (5) what to return (6) what requires approval。skill が含むべき内容は steps、decision rules、expected output、safety boundaries。（同上）
- 作り方はチャットで「Save the process we just used as a skill called …」と依頼する。呼び出しは名前で Bot に頼む。`@` は Bot・group・routine・app 用。（同上）
- ファイル形式（SKILL.md、frontmatter、ディレクトリ構造等）の公式仕様は存在しない。（同上および関連ページに記載なし）
- Private skills は全 Bot で共有される1つのライブラリで、Connect apps 側で Bot ごとに有効化する。チーム所属時は publish 可能で、publish には description が必須（他者の Bot が適用可否を判断するため）。Sync／Copy link／Unpublish が可能。アプリ同梱・テンプレート由来の skill は publish 不可。（同上）
- Teach a task はブラウザ操作を最大10分記録し、音声は記録しない。生成される skill は draft で、decision rules／failure handling／approval boundaries の追記が必要。段階的に有効化される機能。（同上）
- パッケージ化された skill は Connect apps から discover／install できる。（同上）

## 4. Routines／Automations の仕様

- 発動は (a) スケジュール (b) イベントの2種。イベント例: Slack メッセージ、GitHub／Linear／Sentry／PagerDuty イベント、Bot 自身のアドレス宛メール、webhook call。トリガーは Cursor アカウント側 integration が担い、Slack／GitHub アプリとは別接続が必要な場合がある。（skills-routines-and-automations）
- スケジュールは平文指定（例: "every weekday at 8:00 AM"、"every 2 hours"）で、保存内容は routine の When to run に言葉で表示される。タイムゾーンは Settings → Bot → Timezone（Auto-detect はこのコンピュータ追随）。（同上）
- 新規 routine は作成時に即実行されず次の予定時刻を待つ。即時試行は Test を使うが、Test は実作業を行う（サイト操作・ファイル変更・ツール呼び出しが起こる）。（同上）
- イベントトリガーは作成後の新規 activity のみが対象で、過去イベントでは起動しない。（同上）
- Slack トリガーの条件は Bot mention／語句 mention／リアクション／任意メッセージ、対象は1チャンネルまたは全 Slack。広すぎる listener は公式に非推奨。（同上）
- Webhook トリガーは desktop の routine 詳細に POST 先 URL、key（`Authorization: Bearer <key>` として送る）、コピー可能な header 全文の3項目を表示する。HTTP POST＋任意 JSON body を送り、Bot は body を routine instruction とともに受け取る。`200` は「受理して run 開始」であって完了ではない。それ以外は run 未開始。（同上）
- 上限: 1 Bot あたり routine 最大50件、各 routine の run 記録は直近20件保持、スケジュール間隔は最低5分。routine 削除は未来の run を止め不可逆、Bot 削除でその Bot の routine も消える。（同上）
- 実行レート制限: 全 routine 合計で最大300回/時、各 routine 最大200回/時。超過は `Automation run rate limit exceeded` で失敗し、自動リトライされない（Test や webhook 再送で手動再実行）。共有側の制限で自 routine が少なくても同エラーが出る既知問題があると公式が明記。（同上）
- 各 run は usage を消費する。時間毎スケジュール・短間隔・混雑チャンネルの Slack トリガーは「1日で1週間分の usage を使い切る」ことがあると公式が警告。長期間不在時、Grok Bot が routine 継続可否を尋ね、無応答なら pause する場合がある。（同上）
- 管理 UI: desktop では Bot 詳細の Details タブで一覧・pause/resume・Instruction／When to run／Webhook の閲覧、Pause/Resume・Test・Edit（チャット開始）・Delete。モバイルでは profile の Routines で Active／Schedule／Next run／Instruction／Run history（Running／Succeeded／Failed＋失敗理由）。作成・変更はチャットで Bot に依頼するのが正規経路。（同上）
- メールトリガーは送信者フィルタ（誰でも／特定アドレス／ドメイン `*@example.com`）が可能で、デフォルトでは標準のメール認証チェックを通過した送信者のみ対象。件名ではフィルタできない。（computer-and-apps）

## 5. 設定項目

- Settings ダイアログの pane は General／Computer／Vault／Usage & Billing／Updates の5つ（アカウントや rollout により一部非表示）。（settings-and-notifications）
- General の主な項目: 外観（Follow System／Light／Dark、Accent）、Language（20超の言語、日本語含む）、スペルチェック、Microphone、hardware acceleration、Timezone、Auto-review switch と Custom Rules、他 AI からの Memory Import。（同上）
- モデルピッカーは存在しない。Grok Bot がモデル選択を管理する。（同上、faq）
- Computer pane は Your computer（各デスクトップの Execution on this computer、Manage devices、Route traffic through this computer）と Bot's computer（Update／Reset）に分かれる。（同上）
- 通知は Bot 単位の Notifications スイッチで制御。macOS／Windows でデスクトップアプリ使用中は自分の Bot の通知はデスクトップ優先となり、入力待ちは約3分後に電話へ通知される等の規則がある。グループチャットには Bot 単位の通知スイッチはない。（同上）
- 公式ガイド Grok Bot 101 では「Bot の設定は3つのフィールド」とされるが、フィールド名は記事中の画像（Anatomy of a bot）内にあり、テキスト取得では読み取れなかった。（x.ai/bot/guides/grok-bot-101）

## 6. 権限・承認・セキュリティ

- Auto Review は独立したレビューモデルが shell コマンド、connected app 利用、computer use、automation writes（routine／trigger 変更）、Cloud Agent・subagent 等の delegation を実行前に評価し、許可／承認要求／拒否を行う。デフォルト ON。OFF にすると Custom Rules は保持されるが使われない。組み込み安全チェックはルールによらず常に適用される。（security、approvals-security-and-privacy）
- Custom Rules は plain words で1アクションごとに書き、Allow automatically／Ask first の2種。各最大20件、各最大1,000文字。競合時は Ask first が勝つ。Allow が20件満杯で Always allow を押すと最古の Allow ルールが削除され、その旨が通知される。個人ルールはアカウントに保存され全端末に適用される。管理者が強制する team rules はロックされ、個人ルールは厳しくする方向にしか働かない。（approvals-security-and-privacy）
- 承認カードの選択肢は原則 Allow once／Always allow／Deny。Deny したアクションは次のユーザー・メッセージまで再試行しない。チャット起点のカードはタイマーで失効しないが、routine 等のバックグラウンド起点のカードは30分で失効する（Expired 表示、未実行）。新規メッセージ送信や Auto Review 設定変更でも開いているカードは閉じる。（同上）
- Connect apps はアカウント全体に有効で全 Bot が使える。OAuth トークンは Cursor の connector backend に保持され、Bot はトークンを受け取らずにツールを呼ぶ。アプリは認可したアカウントの権限を超えることはできず、sharing の変更もできない。（computer-and-apps）
- 連携の制約例: Gmail は1メールボックスのみ接続可、Slack は接続した Slack ユーザーとして投稿しそのユーザーが投稿できるチャンネルのみ、Google Calendar は Meet の待機室等の設定変更や Zoom リンク追加は不可、X plugin は自分の X developer account の X API credits が必要。（同上）
- カタログにない MCP サーバも Bot が URL またはコンピュータ上で動くコマンドで追加でき、コマンド起動のサーバは他 Bot からも利用可能。プライベートネットワーク上／プライベート CA のサーバ追加は事前承認が必要。（同上）
- 1Password 連携は personal／Family アカウント対応、要 1Password 8.12.42 以降。各ログインをユーザーが承認し、値は Bot に見えない。支払いカードは埋めない。対象は Personal（Family では Private）vault のみで共有 vault は対象外。（同上）
- Bot には固有の ID や資格情報がなく、サインインしたメンバーとして行動し、その人以上の権限を持ち得ない。team-managed connectors のみ team／service-account 資格情報を使い得る例外。（security）
- ローカルコンピュータ実行は別権限で、Settings → Computer → Your computer の Execution on this computer で Ask every time（デフォルト）／Always allow／Never allow をデスクトップごとに設定する。チーム管理者が上限を課すことができ、厳しい方が適用される。（approvals-security-and-privacy）
- Vault はログイン／カード／連絡先を保持し、Bot はパスワード・カード番号・セキュリティコードを見ない。アカウント全体が対象で Bot 単位の制限はできない。shared Bot では Vault は使えず Secrets を使う。保存値は write-only（パスワード非表示、カードは下4桁のみ）。CSV インポートは 5 MB 未満、端末上で読み取りアップロードしない。（vault）
- Vault に保存したカードは毎回承認なく checkout で自動入力される。毎回承認したい場合はカードを保存しないことが公式の対処。（vault）
- ネットワーク: 送信元はデフォルトで共有の静的 egress IP（顧客専用 IP はなし）。デスクトップ経由ルーティングで自分のデスクトップの IP を見せることができる。Network Controls は Enterprise のみで、モードは Allow All／Defaults + Team Allowlist／Team Allowlist Only、宛先はドメインおよびポート付き IP 範囲で件数上限なし、実行中コンピュータには約1分で自動適用。connector policy とは別層。MCP サーバへ同じリストを適用するには別スイッチ Apply to MCP servers が必要（デフォルト OFF）。（security）
- 認証基盤: Anysphere（Cursor）が ISO/IEC 27001 と ISO/IEC 42001（発行 Schellman）を取得し、Grok Bot は現行スコープに含まれる。（security）
- 監査: Audit Logs（Enterprise のみ、SIEM ストリーム可）と Action Recording（Enterprise のみ、デフォルト OFF、内部ストアに90日保持、OpenTelemetry Export 可）は別パイプライン。（security）
- Inference hooks（Enterprise、beta）は署名付きで各モデルリクエストを自組織の AI セキュリティサーバへ送り、モデル実行前に allow/deny させる。新規設定は Shadow mode から始まる。対象はモデル入力であり実行中のアクションではない。（security）
- ID 管理: Cursor アカウントでサインインし既存の Cursor SSO が適用される。SAML 2.0 SSO は Okta／Microsoft Entra／Google Workspace／OneLogin 対応。SCIM 2.0 プロビジョニングは Enterprise のみ。（security）

## 7. コンピュータ環境

- 全 Bot はアカウントに割り当てられた1台の持続的クラウドコンピュータを共有する。ブラウザ cookie／サインインセッション、ファイル、コマンドライン資格情報が共有され、Bot 間ハンドオフが可能になる代わりに、Bot 分離はセキュリティ境界ではない。（computer-and-apps）
- 各 Bot は共有コンピュータ上に自分の screen を持ち並行作業できるが、1 Bot がその screen で同時に実行できる computer-use タスクは1つだけ。screen は作業面の分離であってセキュリティ境界ではない。（同上）
- ユーザー間は厳格に分離され、各ユーザーのコンピュータは dedicated かつ hardware-isolated。セキュリティ文書では「メンバーごとに1つの microVM、米国所在」。コンピュータは Cursor のクラウドで動く。（同上、security）
- 共有ワークスペースは `/workspace`。ファイル・ブラウザ状態・対応サインインは通常の update／recovery を生き残るが、node_modules や Python venv 等のプロジェクトフォルダは保存されず再インストールが必要。会話履歴はコンピュータ外に保存され、コンピュータ内ファイルを消しても消えない。（同上）
- Update／Recover／Reset の差: software update は全て保持、computer update／Recover／Reset は Bot・ファイル・ログインを保持するがインストール済みアプリとパッケージを除去し、到達不能時は直近変更が失われ得る。（同上）
- アイドルなコンピュータは自動で hibernate する（削除ではない）。バックアップは日次で暗号化され別回復施設へ複製される。組織単位の保持ポリシーや個別コンピュータの point-in-time restore は提供されない。サービス終了後のデータ削除／返却は DPA に基づき書面指示から30日以内。（security）
- オンプレミス、自社境界内配置、bring-your-own-image はいずれも未対応。ホストは Cursor 托管のみ。（security）
- 管理者（Enterprise）はダッシュボードから最大100名/回で VM の Recreate／Terminate／Delete VMs and Data／Delete All Grok Bot Data を実行でき、チームあたり同時1オペレーションまで。Terminate Inactive Computers は「30日間メッセージなし」で asleep なコンピュータを自動 Terminate する設定でデフォルト OFF、routine の自律実行は「メッセージ」に数えない。いずれも durable disk は保持され、次回メッセージでファイル・ログイン付きで再開する。（computers）
- Bot 用メールアドレスは `mail.grokbot.com` で1つだけ取得でき、改名・削除不可、再発行なし。plus alias 利用可。受信添付は最大10件・各10 MB・合計25 MB。送信は受信者最大50名、添付同制限、実行ファイル添付不可。チームでは管理者が Agent Email を有効化しないと使えずデフォルト OFF。（computer-and-apps）
- X の公開情報はアカウント接続なしで読み取り専用検索が可能。DM・ブックマーク・ホームタイムライン等は X plugin の接続が必要。（同上）
- 数値スペック（CPU・メモリ・ディスク容量）は公式ドキュメントに記載なし。容量については「almost full のときに Bot が最大ファイル名とサイズを提示して知らせる」と述べるのみ。（同上）

## 8. モデルとデータ

- タスクごとに Grok Bot が最適なバックエンドモデルを選ぶ。第1者 SpaceXAI モデルか sub-processor リスト掲載の第三者モデルで、リクエストごとに変わり得る。ユーザーは特定モデルへの誘導／回避ができず、実行モデルは表示されない。使用量表示はモデル名ではなく Grok Bot usage として記録される。チームの Cursor モデル allowlist/blocklist は Grok Bot に適用されない。（faq）
- 認証とデータ設定は Cursor に従い、学習オプトアウトも Cursor アカウント設定に従う。クラウド保存が必須のため Legacy Privacy Mode は未対応。Privacy Mode 有効時は顧客データを学習に使わない。Zero Data Retention は Cursor の既存プロバイダ契約に従う（ただし abuse/safety 分類でフラグされたデータは調査用に保存され得る）。（faq、security）

## 9. 料金・枠

- The X Subscription の定価: Free $0、Plus $8/月（年 $80）、Premium $30/月（年 $300）、Super $100/月（年 $1,000）、Ultra $200/月（年 $2,000）。Included usage は相対表記で Premium 4x／Super 15x／Ultra 50x（Plus は Base）。チーム席も Premium $30／Super $100／Ultra $200 per seat で同等の usage。税別。（x-subscription/pricing）
- 製品ページ x.ai/bot の価格表でも Premium $30／Super $100（Premium の 3.5x usage）／Ultra $200（Premium の 12x usage）とされ、Premium に own computer、ツールへのサインイン、スケジュール routine、週次 Grok Bot usage 込みが含まれる。倍率の表現が pricing ドキュメント（15x／50x）と製品ページ（3.5x／12x）で異なる点は、基準の取り方の違いとして併記し統合しない。（x.ai/bot）
- Grok Bot は Premium／Super／Ultra に同梱され、Plus と Free には含まれない。レガシー Cursor では全ての有料個人プランと Cursor Teams に含まれ、個別の SuperGrok／SuperGrok Plus／SuperGrok Heavy／X Premium+ のリンク、または self-serve Grok Business の seat でも利用できる。SuperGrok Lite と Grok Enterprise はリンク不可。リンクは恒久的で自分では移せない。複数経路がある場合は週次 usage が多い方1つが適用され合算されない。（overview、faq）
- 利用枠は seat ごとの週次共有プールで、Grok Bot・Grok・Cursor の対象第1者利用で共有し、製品別に分割されない。週次でリセットされる。チームでは seat ごとにプールを持ち seat 間では共有しない。超過分は Additional Usage（top-up で買うクレジット）で賄う。第三者モデルの Cursor 利用はプール対象外で初回から Additional Usage。（x-subscription/usage-limits）
- 試用: アクセス画面で Start Trial が出るアカウントは usage credit＋7日ウィンドウの試用が可能で、有料プランへ自動転換しない。credit はメッセージ数ではなく agent steps と tokens で消費され、大きなタスク1つで使い切ることがあり、消費分は戻らない。（faq）
- 発表時点（2026-08-11）の記述: 「Grok Bot 独自の usage が付き、既存の Grok／Cursor プランの usage にはカウントされない」、対象は SuperGrok／SuperGrok Plus／SuperGrok Heavy、Cursor Pro／Pro+／Ultra、Cursor Teams Standard／Premium の加入者で beta、Enterprise は waitlist。（x.ai/news/introducing-grok-bot）現行ドキュメントの共有プール記述がこれを置き換えている。
- Enterprise 版は 2026-09-03 発表で access／network／audit controls を追加。Grok・Cursor Enterprise 顧客は2週間無料で組織全体を招待可能とされた。（x.ai/news/grok-bot-for-enterprise）
- 添付ファイル制限（desktop）: 1メッセージあたり添付20件、画像は各25 MB・合計200 MB、文書／音声等は各250 MB、動画は各1 GB。生成仕様: 画像は 1:1／4:3／3:4／16:9／9:16、動画クリップは1〜15秒（デフォルト6秒）、デフォルト480p（720p 指定可）、MP4 保存、参照画像は最大14枚等。（files-and-results）
- グループチャットは2〜6 Bot で作る。各 Bot の返信（グループ内・Bot 間メッセージ含む）は全て自分の usage を消費する。（chat-and-collaboration）
- X での `@bot` タグ付けは X アカウントの所在国基準で判定され、オーストラリア、英国、EU、アイスランド、リヒテンシュタイン、ノルウェーでは未提供。動画/GIF を含む投稿、`@grok` 同時タグ等では `@bot` は返信しない。（tag-on-x）
- 紹介プログラム: Premium／Super／Ultra（X Subscription）契約・米国在住・checkout から7日以上が紹介者条件。友人は2週間 Premium 無料（カード必須）、有料転換後に紹介者へ usage reset が支払い7日後に付与され有効期限6ヶ月。Apple/Google のアプリ内課金は対象外。（x-subscription/referral-program、検索結果経由で確認）

## 10. テンプレートの仕様

- 共有手順（作成者側）: Bot の Settings 右下の Share as Template → anonymized な private 版が作られる（この時点では公開されない）→ Bot が memories、skills、routines、plugins を読み取ってパッケージ化 → View Details で同梱される context／memories／integrations を確認 → 公開範囲は Team のみか public link → Publish で live 化しリンク発行 → Copy Link で配布。複雑なテンプレート（API キーや custom MCP が要るもの）では、セットアップ手順を Bot に指示文として encode しておくことが公式に推奨される。（x.ai/bot/guides/templates-for-grok-bot）
- 含まれるもの: Bot の instructions、relevant memories（個人／内部向けはデフォルトで除外）、first-party skills、routines（トリガー）、first-party plugins。Flora の列挙では name、title、contract、skills、routines、declared plugins。（同ガイド、x.ai/bot/marketplace/bots/flora）
- 含まれないもの: secrets、personal／private skills、個人情報、custom code／scripts、非標準プラグイン（MCP サーバーやスクリプト類は利用側で再用意が必要）。Flora の列挙では plant logs、photos、journal HTML、computer、logins、conversation、wallpaper。テンプレートは clone ではなく recipe で、受け取った側の Bot が自分の版を作る。（同上）
- インストール手順（利用者側）: テンプレートページで Add to Grok Bot → 自分の Bot アプリで開かれる → 同梱される context と integrations をレビュー → Add Bot → 元 Bot とは別個の新しいコピーができる。同梱 plugins は付いてくるが、新 Bot 側で再インストールが必要。（同ガイド）
- ページ形式は2種類: (a) Marketplace 長文形式 `x.ai/bot/marketplace/bots/<slug>` は、要約の後に Bot の指示文（persona／contract）全文に近い内容が公開され、末尾 Additional Details に Price: 0 USD（実読した6件すべて）。(b) 共有リンク形式 `x.ai/bot/<id>` はタイトルと要約のみで、第三者作成の場合は免責文と「Add to Grok Bot」ボタンが出る。（実読したテンプレート各ページ）
- 指示文の共通の型（実読6件: Dr Eggbot、Company Docs Q&A、Flora、Stalk Bot、Distro Bot、Haggle Bot）: one job の明示、anti-jobs の列挙、FIRST RUN 手順（例: `stalk-setup`、`distro-setup`、Dr Eggbot の `/setup-pstack`）、手順の本体は同梱 skill 側に置き本文は委譲する形、routines は ship disabled／paused で timezone 確認後にユーザーが有効化、送信・公開・支出変更はその都度ユーザーの明示的 yes が必要、voice の指定。（各テンプレート本文）
- Haggle Bot（第2回で実読、作成者 Daniel Gartshein、Marketplace の From Grok Bot Team 枠、Price: 0 USD）: SaaS 支出の棚卸しと値引き交渉の下書きが one job で、anti-jobs は支出・署名・PO・外部送信の全面禁止（送信は対象ごとの明示の go が必要で、曖昧なら go ではないと明記）。FIRST RUN は haggle-setup インタビュー5項目（支出ソースの接続、台帳シートの宛先、更新優先ウィンドウ既定120日、承認者と署名者、任意の Slack／Notion ソース）で回答をメモリへ保存し、DAY TWO ではメモリが揃っていればインタビューを省略する分岐がある。機会の判定バー（実データに裏付けられた金額、具体的な仕組み、なぜ今か。1つ欠ければ LEAD 扱い）、代替調査のバー（3件以上の実名代替、価格はリストページ＋購入者ベンチマーク＋実購入者の信号、全数値に出典と日付）、台帳の Focus 分類（Switch／Renegotiate／Waste／Sticky、各タグに金額付きの Why 必須）、外部メールの書式と署名の細則（運用者として送る、agent の痕跡なし、署名にメールアドレスを入れない、引用符 ID に触れない）までを含む。（x.ai/bot/marketplace/bots/haggle-bot）
- Dr Eggbot（Marketplace 版 `dr-eggbot-v2`）の内容: 役割は高品質な Grok Bot を設計する Bot で、少数の preference questions の後に CreateAgent で Bot を作成する。コーディング Bot には poteto-mode の基準（one job、unslopped、verified）、非コーディング Bot には one job／one voice／explicit anti-jobs／no leftover tools を適用。設計ルーブリックは design-grok-bot skill にあると明記。pstack が live skills と template copies に統合され packed plugin としても入手可能と記載。import 後 first run で `/setup-pstack` を実行し、実 repo があり verify-* skill が無ければ `/create-verification-skill`、transcript-healthcheck／routine-healthcheck の存在を automations で証明し無ければ作成。standing healthchecks は transcript-healthcheck（平日 8:44 PT）と routine-healthcheck（月曜 8:49 PT）の2本。自分自身は共有テンプレート化をデフォルトにしない。Additional Details: Price: 0 USD。（x.ai/bot/marketplace/bots/dr-eggbot-v2）
- Dr Eggbot の帰属の留保: 短縮形ページ `x.ai/bot/_jOdbfkB16zxu7MRcmReE` は同一名称・同一要約でありながら「third-party user が作成、SpaceXSI 製ではない」という免責付きで表示された。同一 Bot の二つのページ形式で帰属表示が食い違うため、「Dr Eggbot が xAI 公式製テンプレートである」とは公開ページからは確定できない。別テンプレート Wise Old Bot の文面が Dr Eggbot を "the official bot for building bots" と呼ぶ例はあるが、それはそのテンプレート自身の文面であり xAI 公式の帰属表明ではない。（同短縮形ページ、後述の第三者実例）
- Bot への働きかけは3経路: Chat、Routines and triggers、Bot 同士のメッセージ。権限は自然言語のルール（Settings > General > Agent）＋別個の review agent の allow／block／escalate、allow/block リストで制御する設計で、「モデルが書かれたルールを守ることを信頼している」旨の留保もガイドに明記。Cursor と同じ MCP サーバー、plugins、skills をサポートし、同一サービスに複数アカウント接続が可能。1つの Bot にログインすると他 Bot からもそのサイトに到達できる。（x.ai/bot/guides/grok-bot-101）

## 11. 利用者の作成実例と解説（第三者）

格付けは [複数第三者の一致] でも、同じ公式文書の引き写し同士の一致を含むため割り引く。実測と明言しているのは twitterapi.io（公式 marketplace 90ページの parse 等）と Cursor フォーラムの再現報告など少数。

- テンプレートはコピーではなく recipe で、追加すると受取側アカウントに独立したコピーができ、作成者はその後の利用・会話・ファイルを見られず、作成者の更新も自動反映されない（one-time snapshot）。含まれるのは instructions、選択された memories、skills、routines、first-party integrations/plugins で、conversation history、bot の computer/files、signed-in sessions、API keys/secrets、custom MCP servers、scripts/custom code は含まれない。[複数第三者の一致]
- 共有方法は Share／Share as Template → Public link または Team-only link → 受取側が preview で identity/description/skills/routines を確認 → Add to Grok Bot。完了には Grok Bot app が必要。Enterprise/Teams では管理者が public publish を制限でき、Enterprise は既定 Team-only とする資料もある。公開リンクはリンクを知る誰でも開け Bot の shared configuration が見えるため、公開前に API key、内部URL、顧客データを除くべきだと複数資料が警告する。[複数第三者の一致]
- 新規作成は New／Cmd・Ctrl+N → Create new agent、その後 Bot actions → Edit Profile で name、title、description、avatar を設定する、と複数資料が伝える（手順の表現は資料で揺れる。また description 欄については現行公式ドキュメントと食い違う。公式側が優先）。[複数第三者の一致]
- 利用者が設計できる中核は「1 bot = 1つの狭い job」で、job、利用 source/tools、成果物の形式、approval boundary、欠けた情報への対処を role/description に書くことが推奨される。[複数第三者の一致]
- approval を利用者が決められる: send／publish／purchase／delete／production change 等を approval 必須にできる。Require Approval（Ask first）と Always Allow が競合したら Require Approval が勝つ（公式の Custom Rules の記述と整合）。パスワード、passkey、2FA、CAPTCHA、支払い確認では bot が止まり、利用者が画面を引き継ぐ（takeover）と複数資料が書く。[複数第三者の一致]
- Test run は sandbox ではなく実作業を行うため、approval は完了済み作業を巻き戻さない、と複数資料が警告する（公式ドキュメントとも整合）。[複数第三者の一致]
- テンプレート作成に API も file format もない。bot は Grok Bot app 内で作り Share as Template で公開するしかない。したがって外部の支援ツールは「貼り付け用 block を順番に並べた kit」を作る形になる。[単一第三者]
- GitHub 上の `bots/<name>/` を fetch して CreateAgent で入れる方式は、その repo 独自の発明であり、公式に文書化された導入経路ではない。正規の経路は template Add である。[単一第三者]
- 具体的な利用者テンプレート実例: Company Docs Q&A（公開 docs を先に search/fetch して引用し、次に Slack/Notion/Linear/Drive 等を additive に使う設計。Price: 0 USD）、Forge by Robert（キーワード1つから bot recipe を出す template foundry）、Wise Old Bot by Josh（新規所有者向けに team を1 step ずつ組む coach。公式の Dr Eggbot テンプレートを先に入れさせる構成）、Desk Doorbell by SPQRK（外部の local window と webhook routine で連携する設計）、Product Idea Stress Test（創業者向けの検証フレームを本文で仕様化）、Inbox Zero Assistant（Gmail 整理の無料テンプレート）。[単一第三者（各テンプレート本文そのもの）]
- How I AI（Lenny's Newsletter）の単独回で、ホストが自前 stack を Grok Bot に全面移行し、複数 inbox の管理、PR review、SOC 2 compliance、顧客 support、subscription audit 等を別々の名前・job・scope の bot に分けたとされる。multi-account support が決め手だった点は複数資料が伝えるが、アカウント数は要約間で食い違う（下記）。[単一第三者／一部 複数第三者の一致]
- テンプレートで skill が届かない不具合: Cursor フォーラムの bug report（複数利用者が再現、staff が tracking 中と回答、2026-09-17 以降発生とされる）では、preview に skill が出ても export は `"skills": []` で import 先に届かない。[複数第三者の一致（フォーラム内の再現報告）]

## 12. 再現・類似実装（第三者）

- Grok Bot 本体も marketplace も GitHub にはない。xAI の GitHub org にも bot 本体や template catalog に相当する repo はない。[単一第三者（大規模調査）]
- OpenBot（CopilotKit）: Grok Bot の open-source analog として launch 直後に公開された self-hosted 実装。MIT、bring-your-own model keys、任意 harness を bot にできる。ただし alpha で policy enforcement は未証明と資料自身が留保する。[単一第三者]
- OpenGrokBot: OpenClaw の distribution として組み立てる方式で、「clone ではない、recipe である」と自ら位置づける。[単一第三者（repo 本体）]
- BOTROSTER: 「xAI が Grok Bot として出した形の独立した self-hostable 実装。xAI と無関係で同社の code を含まない」と明記し、named teammates＋共有する1台の durable computer、MCP 優先・なければ browser、consequential action は事前確認を仕様の核として再現している。[単一第三者（repo 本体）]
- Rakazo、OpenMausBot、同名の別プロジェクト pmwasim/OpenBot 等の代替実装がある。再現者が必須と見なした要素（共有1台のコンピュータ、名前付き永続 teammate、承認）は製品仕様の輪郭を示すが、いずれも本家との機能等価性は第三者資料だけでは主張できない。[単一第三者]

## 13. 数字の食い違い（統合しない）

- テンプレート総数: 公式 marketplace に link された全 template を parse して 90（うち54が「From Grok Bot Team」collection）とする実測、独立 directory の「View all 90」、130（2026-08-29 時点の別集計）、604 public templates／160 creators（2026-10-30 check の独立 index）、725 live share links、751（Toolify の独立 directory）、1,938（gtemplate.net の public Grok Bots 総数）、7,116（completeaitraining.com の AI Library 総数、重複計上の疑い）等が併存する。母集団が違うため単一の総数は提示できない。（各出典は台帳に記録）
- 料金の入り方（第三者）: 最安は Cursor Pro $20/月とする表（2026-09 時点）と、2026-10-12 以降は新規購入者は The X Subscription 経由で Premium $30 が最安となり $20 の Cursor Pro 経路は新規には無くなったとする更新が併存する。Cursor Teams の単価も $40/seat/月とする表と Premium Teams $120/seat/月とする表が併存する。公式の現行価格表（第9節）が優先されるが、レガシー経路の現況は第三者の記述に依存する。
- Usage プール（第三者）: 「Grok Bot の usage は通常の Grok／Cursor allowance とは別で週次 reset」とする資料と、「The X Subscription では weekly pool は Cursor と Grok apps と共有される同じ pool」とする資料が併存する。現行公式ドキュメントは共有プールであり、本書では公式を正とするが、プラン世代で仕様が変わった可能性は残る。
- 上限値の格付け: 第三者の間では「上限値 50／50／20／Teach a Task 10分／group 2〜6 は docs.x.ai 由来」とする資料群と、「1つの第三者が報じたもので xAI は未確認」とする資料が対立していた。本調査で公式ドキュメントを直接読んだ結果、routine 50件、run 記録20件、間隔最短5分、Teach a Task 10分、group 2〜6 Bot はすべて公式に明記があることを確認した。一方「Bot と group chat 合計50」は公式の読了範囲に無く、未確認のままである。
- multi-account の数: How I AI ホストについて「six inboxes／six Gmail accounts」とする要約と「four email addresses and seven Slack workspaces」とする要約が併存する。
- 対応プラットフォーム: 2026-08-31 時点の docs を見たレビューは「Linux desktop app は無い」としたが、現行公式ドキュメントは Linux（.deb／.rpm／AppImage）と Android 9 以降を含む。時期差による変化であり、現行は公式が正。
- install count: 公式 marketplace の90ページ全てで install-count field が 0 だったという第三者の実測があり、人気の指標として使えない。

## 14. 第2回で読了した公式ドキュメント8ページの要点

いずれも [一次情報で確定]（出典: docs.x.ai、ページの Updated は 2026-10-28）。各ページの詳細な記録は台帳 `data/sources.json` の該当 doc-* の note にも残した。

### 14.1 Teams と Enterprise（teams-and-enterprises）

- アクセス経路: 個人は有料 Cursor プラン／SuperGrok リンク／Grok Business 席、Teams は同梱、Enterprise はダッシュボードで有効化する。Teams は既定で有効でオフスイッチはなく、Privacy Mode (Legacy) とレガシー従量でないプランでは無効。
- セキュリティモデルの4原則: ユーザー単位の分離（Firecracker microVM）、既定でアクセスなし、Auto Review による承認関門、管理制御。
- 構成要素: ローカル端末はシンクライアント、環境はユーザーごとに1台の永続 microVM で全 Bot が共有、Bot は Vault の値を値を見ずに埋め SSO・パスキーはメンバーへ引き継ぐ、連携アプリには Cursor の MCP ポリシーが全面適用され OAuth トークンは Cursor バックエンドが保持、Cloud Agents への委譲は管理者が spawn を無効化できる、Privacy Mode では学習せず検証不能時は学習しない側に倒れる。
- Shared Bot の例外: メンバー自身のチャットではそのメンバーのコンピュータと usage で動作し、Slack チャンネルやグループでは Bot 自身のコンピュータを持ち、所有者・Manager が入れた secrets・アプリ・ファイルは全メンバーのチャットで使える。各メンバーのチャットは所有者からも非公開。
- Enterprise 専用制御: 組織スイッチ、SCIM 2.0、Enforce Auto-review、チーム Auto-review ルール（Ask first が勝つ）、Inference hooks、Network Controls（Allow All／Defaults + Team Allowlist／Team Allowlist Only の3モード。Apply to MCP servers は既定オフ。グループポリシーはロック時を除きチームを置き換え、ネットワークは最も厳しい方が勝つ）、Team Setup Scripts、Allow Sudo（既定オン）。
- Team Secrets: チーム最大100件・1値32KB・合計96KB。値は環境変数名としてのみ見え、PATH・HOME・SAND_*・LD_* は予約で拒否される。スクリプト実行中のみ環境に存在し、出力は秘匿処理される。セットアップ元が複数チームのコンピュータには秘密が届かない。変更は次回スクリプト実行で反映。管理はダッシュボードのみで Admin API は不可。Bot へ直接は渡らない。
- コンピュータ運用: 一括操作（Recreate／Terminate／Delete／全データ削除）、Terminate Inactive Computers（30日メッセージなし、既定オフ、routine 実行はメッセージに数えない）。
- Action Recording は既定オフでメタデータのみ秘匿処理済み、OTel エクスポートは cursor.surface=grok_bot タグ。Audit Logs は SIEM 連携可。
- グループ設定はネットワーク以外は「広げるだけ」で最も緩い結果が適用される。テンプレートの公開共有は Enterprise では既定オフ、その他は許可で開始し、既に公開済みにもサーバ側で強制できる。
- Agent Email の制御は既定オフ。Bot が書いたメール（routine 発含む）はメンバーが Send を押すまで下書き。
- ローカル実行の上限は管理者が設定でき（既定はメンバー委任、メンバーの既定は毎回聞く。Never allow が推奨）。
- FAQ: Grok Bot 専用の支出上限はない。Conversation Insights（Enterprise）は会話を Type of Work と Level of Automation で分類する。

### 14.2 配布と更新（deployment）

- リリースフィード JSON は `https://api2.cursor.sh/updates/api/download/stable/{platform}/sand`（platform は darwin-arm64、darwin-x64、win32-x64-user、win32-arm64-user、linux-x64、linux-arm64。フィールドは version／commitSha／downloadUrl／debUrl／rpmUrl）。版固定 URL は downloads.cursor.com/grokbot/stable/ 配下。
- Windows はユーザー単位インストール（%LOCALAPPDATA%\Programs、サイレント /S）。Linux の .deb は署名付き apt リポジトリ、.rpm は yum リポジトリを追加する。
- 更新経路: dmg／exe／AppImage はアプリ自動更新（Automatic Updates 既定オン）、deb／rpm はパッケージマネージャのみ。旧ビルドはサポート終了（最低版・最大経過期間ともリモート設定で非公開）で全面に「Update required」が出る。
- ホストコンピュータは MDM 未登録で、イメージは Cursor が維持する。新イメージへの移行はアイドル時の背景再作成、メンバーの Update Bot's Computer、管理者の Recreate VMs。Team Setup のマニフェスト変更は実行中コンピュータへ約1日で反映される。監査イベントは grok_bot_vm／grok_bot_vm_bulk。

### 14.3 ID とアクセス（identity-and-access）

- IdP 側に Grok Bot 専用アプリは作らず、既存の Cursor アプリへの割り当てを広げる。SAML 2.0（Okta／Entra／Google Workspace／OneLogin）。SCIM は Enterprise のみで、解除は自動。
- コンピュータは Linux・MDM 未登録のため Okta FastPass が動かず、デバイス信頼ルールはコンピュータブラウザで失敗する。対処は管理対象外 Linux セッションに絞った高優先ルール（Okta: デバイスプラットフォーム Other Desktop、状態 Any、Password＋別の要素、耐フィッシング必須にしない。Entra: Linux 向け条件付きアクセスで MFA のみ必須、Windows／macOS を除外、レポート専用から開始）。
- 連携アプリのサインインはコンピュータを経由しないため、このルールの対象外。パスキーは Team Setup で入れたパスワードマネージャ経由なら可。失効は IdP 側が持ち、管理者はいつでもコンピュータを Terminate できる。

### 14.4 私的ネットワーク（private-networks）

- 到達方法は2つ: (a) メンバーのデスクトップ経由ルーティング（Settings → Computer。プライベート／VPN に解決されるサイトは組織許可がない限りブロックされ、ブロック件数が表示される）、(b) Team Setup Scripts（Enterprise のみ）でネットワーククライアントを全コンピュータへ入れる運用パターン（Cursor はフックだけ提供し、運用は組織側）。
- マニフェスト構造は manifestId＋entries[{id, setup, check}]、Form／JSON の両方で編集できる。スクリプトはコンピュータユーザー＋sudo で、起動時と約1日周期の更新時に順次実行され、各30分タイムアウト。失敗してもコンピュータは止まらず後で再試行される。Check Script が終了コード0なら setup を省略し、setup 後にも再確認する。秘密は Team Secret を環境変数で読むのみでスクリプト本文に書かない。
- 実例: Tailscale（社内 exit node 経由。認証はブラウザのログイン URL か、Team Secret にした再利用可能なタグ付き auth key「TS_AUTHKEY」。subnet router はパイロット検証を要する）と Cloudflare Tunnel（コンピュータには cloudflared クライアントのみ、コネクタは社内側。TCP は `cloudflared access tcp` でリスナは永続しない）。
- ネットワークポリシーは別層で、allowlist 方式ではクライアントの接続先（調整サーバ・リレー等）も許可リストへ入れる。ポリシー変更は実行中へ約1分、スリープ中は起床時に適用。通常トラフィックは共有静的 IP から出て、顧客専用 egress IP はない。スクリプト結果のフリート表示はない。

### 14.5 プロキシ（proxies）

- デスクトップアプリの接続先は *.cursor.sh（API・チャット・サインイン・承認）と入れ子の *.*.cursorvm.com（ホストコンピュータ、形式は `<computer>.<cluster>.cursorvm.com`）。許可リストは *.cursor.sh、*.cursor-cdn.com、*.cursorapi.com、*.cursorvm.com、*.*.cursorvm.com（両方必須）、cursor.com、downloads.cursor.com。
- 全ドメインで TLS 検査のバイパスと応答バッファリング無効化が必須（検査する場合は HTTP/2 か HTTP/1.1 フォールバック、SSE の無バッファ通過、長時間接続の維持が必要）。Zscaler Client Connector は社外でも動き続けるため、全ロケーション・全プロファイル（ローミング・オフネットワーク含む）へ適用する。
- 検証: `curl -v https://api2.cursor.sh` の issuer が Amazon RSA であること、`nslookup test.us9.cursorvm.com`。ホストコンピュータ自身のトラフィックはデスクトップ経由ルーティング時を除きゲートウェイを通らない。

### 14.6 Inference hooks（inference-hooks）

- Enterprise・beta。全ての対象モデルリクエストを、モデル実行前に組織の AI セキュリティサーバへ署名付き prompt フレームで送り allow／deny を受ける。失敗は deny ではない（モードで決まる）。
- 検査対象はモデル入力のみ。ツール呼び出しと結果は実行後の後続フレームにのみ現れ、Bot の返信自体がツール呼び出しであるため、メンバーが返信を受け取った後にしかフレームに含まれない。deny は次のモデル呼び出しを止めるだけで、実行済みの行動は止めない。
- エンドポイント要件: https 443、公開到達可能、公開 CA 証明書、リダイレクト・トンネル不可、URL に資格情報・クエリ・フラグメント不可（2048字まで）。カスタムヘッダは最大16件（書き込み専用で、URL を変えると値は消える。Content-、Proxy-、X-Forwarded-、Webhook-、X-Cursor- 等の接頭辞は予約で不可）。
- 署名は Standard Webhooks（webhook-id／webhook-timestamp／webhook-signature、HMAC-SHA256 の v1。秘密は whsec_ で始まり一度だけ表示、ローテーションは約1分で切替）。Test Connection は source.application=config-test の合成フレーム。
- モード: Shadow（既定。背景送信で何も待たず、deny は監査ログ記録のみ、高負荷時はスキップされ得る）、Allow the Request（失敗時は通す）、Block the Request（失敗時は止める）。設定を読めない場合は通して failed open（config_unavailable）として記録する。Verdict Timeout は 1〜10,000ms（既定5,000）。接続失敗時のみ同じ webhook-id で1回再試行。Requests Inspected (%) はターン単位（subagent 含む）で粘着。サーキットブレーカはサーバ責任の持続的失敗で発動し送信停止、10分後から Test Connection で自動復旧。Cursor 側の一時停止（kill switch）もある。
- ブロック通知 UI: タイトル「Blocked by your organization's policy」、deny_reason＋Blocked Message（500字まで）、Edit／Reset ボタン。Shared Bot では送信者だけに通知され、routine はダッシュボードの実行履歴に記録される。
- 対象範囲: ターンの全ステップ、subagent、会話要約、routine。Shared Bot はそのチームのフック、個人 Bot は所有者の選択中チームのフックに従う。対象外: モデルの応答、システムプロンプト・ツール定義・隠れた推論、補助呼び出し（チャットタイトル生成、Auto Review、メモリ保存）、他の Cursor 機能、実行中の行動。
- フレーム形式: HTTPS POST のコンパクト JSON。ヘッダは content-type: application/json、user-agent: cursor-inference-hooks/1、accept-encoding: identity。本文は {type: "prompt", request_id, tenant_id, actor {type: "user", id, email_address は常時 null}, source {application: "grok-bot" または "config-test"}, session_id（Bot 単位の不透明 ID で会話は特定しない）, model（Cursor のモデル識別子、報告用）, messages, metadata は常時空}。messages のロールは user／assistant、ブロックは text／tool_use／tool_result／attachment。ツール結果は user 側に置かれ、ルール・共有メモリ・利用可能アプリ等の文脈は通常 attachment の text で届く。画像はメディア種別とサイズのみで、バイト列や URL は含まない。各フレームはその時点までの会話全体を持ち（差分ではない）、長くなると要約が古いメッセージに置き換わる。返信は tool_use の input に現れる。秘密の値は文脈に決して含まれない。
- 判定応答: HTTP 200 の JSON {action: allow|deny, deny_reason（通知に表示、500字で切り捨て）, reference_id（50字まで、監査ログに記録）}。64KiB 超の応答は失敗、64MiB 超のフレームも失敗。監査ログのイベントは ID とコードのみで、プロンプト内容・deny 理由・秘密は含まない。失敗理由の列挙: timeout、non_200_status、unparseable_response、oversized_response、invalid_action、transport_error、tls_error、endpoint_rejected、frame_too_large、endpoint_not_allowlisted、config_unavailable、kill_switch。フレームは判定後に破棄され、保持はエンドポイント側の責任。

### 14.7 セキュリティ FAQ（security-faq）

- ユーザーごとに Firecracker microVM、同一ユーザー内は全 Bot 共有。チームのモデル allowlist は Grok Bot に適用されず、SpaceXSI の第一者モデルと sub-processor リストの第三者モデルを使う。
- データ所在は米国、Cursor の US-only data residency プログラム対象。オンプレ・自社境界内・BYOI は未対応。顧客向け EDR フィードは内蔵しない。
- コンピュータ再作成でサインインセッションが落ちることがある。Terminate は durable disk を保持する。Anysphere は ISO/IEC 27001 と ISO/IEC 42001（Schellman 発行）を取得し Grok Bot は現行スコープ内。
- コネクタポリシーとネットワークポリシーは別層（アプリを止めても Web サイトは止まらない）。コネクタのメンバーへの配布（必須・既定オン）は不可。Auto Review は全ての副作用を見るわけではない（メモリ書き込み、大半の設定変更は対象外）。egress 範囲は共有静的で、アカウントチームから入手する。

### 14.8 トラブル対処（troubleshooting）

- 最も破壊的でない手順から行う。完全再起動が第一手。障害確認は status.cursor.com の Grok Bot 行。
- コンピュータ到達不能時の復旧順序: Retry→アプリ再起動→Update Bot's Computer→Recover computer→Reset は最後の手段。更新の種類: ソフトウェア更新は全て保持（インストール済みアプリ含む）、フルコンピュータ更新は Bot・ファイル・ログインを保持しアプリとパッケージを除去（後刻予約可）、Recover は保存データから新規構築。
- プロジェクトフォルダ（node_modules、Python venv 等）は保存されず再インストールが必要。会話履歴はコンピュータ外に保存され、コンピュータ内ファイルの削除（rm -rf 含む）では消えず、同期済みファイルは durable copy から復元される。
- Bot が見えない場合は Hidden Bots を確認。ディスクほぼ満杯時は Bot が一度だけチャットで最大ファイル名とサイズを示して知らせ、許可なく削除しない。
- usage 切れは週次リセットで、追加はプリペイドクレジット（X Subscription）かオンデマンド（レガシー Cursor）。
- ログイン・2FA・CAPTCHA は Take over で本人が行い、パスワードやコードを通常チャットに貼らない。Mac／Windows ではハードウェアセキュリティキーの設定あり。
- データセンタ IP からの接続を落とすサイトには Route traffic through this computer か Execution on this computer を使う。
- 接続アプリの状態: Needs auth／Disconnected／Disabled by team admin／Connected。「Added」はインストール済みの意味でサインイン済みではない。認証は約10分以内に完了する。
- 公開 X は内蔵で接続不要、X プラグインは自分の X 開発者アカウントのクレジットが必要（console.x.com で残高確認）。承認は背景開始の作業では約30分で失効する。
- 既知問題: 設定が正しくても「Local tools are turned off...」と誤表示される場合があり再起動では直らない（Cursor 側の問題）。版が14日より古く新版があると Update required。アプリ更新とコンピュータ更新は別物。サポートは Support → Send Feedback、メールは support@x.ai。秘密情報を含めない。

## 15. 第2回: プラットフォーム横断収集の要点

第2回（2026-11-03）で公式ドキュメント以外から集めた情報。出典と格付けは台帳の各項目に対応する。

### 15.1 公式発表の追加

- 「Grok Bot, now on more plans」（2026-08-26）は当時、SuperGrok／SuperGrok Plus／SuperGrok Heavy／Cursor Pro／Pro+／Ultra／Cursor Teams（Standard・Premium）への同梱拡大を発表した。当時の記述は「Grok Bot には独自の usage が付き、既存の Grok・Cursor プランの usage に数えない」で、X Subscription では後の共有週次プール記述に置き換わり、レガシー Cursor 経路では別枠の週次 allowance として残っている（15.2 のスタッフ回答と整合）。特徴としてテキストスレッド UX、グループチャットで Bot 同士が仕事を渡すこと、常時オンの自分のコンピュータ、仕事を見せて覚えさせる routine が挙げられ、役割例は sales prospector、website builder、digital declutterer、customer support、game artist、office manager、inbox manager、meeting stand-in、refunds manager。当時は Enterprise は waitlist。[一次情報で確定]

### 15.2 Cursor フォーラム（スタッフ回答を含む）

- セキュリティモデルの要約投稿（スタッフ deanrie）: Bot 単位の分離は未実装で、機能要望「Grok Bot: per-Bot file/folder and database permission isolation on the same account」へ誘導している。公式ドキュメントの記述と一致。[複数第三者の一致（スタッフ回答を含む）]
- usage の扱い（スタッフ回答）: Pro では Grok Bot 用の別枠の週次 allowance があり、アプリ内 % 表示が正確な指標。週次プールを使い切ると、オンデマンド有効時は共有の On-Demand プールへ溢れる。[複数第三者の一致（スタッフ回答）]
- アクセス有効化（スタッフ回答）: 全有料個人プラン（Pro／Pro+／Ultra）と self-serve Teams で有効化済み。割合・地域の段階展開はない。レガシー従量でないプランでは SuperGrok リンク含め一切不可。usage-based への移行は一方向。[複数第三者の一致（スタッフ回答）]
- Grok Bot と Cursor Projects の住み分け（スタッフの整理）: Projects はリポジトリ中心の調整役（Cloud Agents 上）、Grok Bot は名前付き常駐 Bot でリポジトリ外の仕事に強い。利用者の連携実例: Grok Bot の routine webhook へ POST して同じ Bot・同じセッションを保つ、Project の Automation webhook はセッション開始に1回だけ、git の beat branch でハートビート、Git inbox で内容交換。[複数第三者の一致]
- Android は 2026-09-02 に提供開始の告知スレッドがある。[単一第三者]

### 15.3 X と marketplace の生態系（第三者分析）

- twitterapi.io の分析: X から marketplace 関連投稿840件を収集。テンプレート共有は2026年8月下旬、marketplace は2026年9月上旬に開始し、公式 @bot が「You can now add Bot templates from our marketplace」と投稿して社内調達 Bot の Haggle Bot を共有した。2026年10月中旬にプラグイン提出フォーム（x.ai/bot/marketplace/submit-a-plugin）のリンクが X で広まった。90件中13件が X 連携を掲載。X 開発者アカウントなしで X データへ届く経路は2つ: スクリプトと専用 API キーをコンピュータに置いて skill として保存する方式（コマンドライン資格情報は全 Bot 共有になるという公式の警告を引用）、またはカスタム MCP コネクタ。[単一第三者]
- allthings-elon.com（2026-09-05）: Musk が Haggle Bot を「gamechanger」として X で紹介した。marketplace は11カテゴリ。立ち上げ時プラグイン220件という主張と、アカウントあたり Bot とグループチャット合計50という主張は、いずれも単一第三者で未確認（合計50については第13節のとおり公式の裏付けがない）。[単一第三者]

### 15.4 利用実態の集計と評決（第三者）

- dpawlan/ai-assistant-benchmark: 公開 X と Reddit から Grok Bot のフィードバック1,173行（2026-09-22 時点）を集計。分類は use-case 72、complaint 32、praise 19、comparison 17、bug 11 等。観察されたパターン: パワーユーザーの不具合（単純な日次 X ポーリングでも routine が不安定、削除した Bot のデータ残留）、受信箱の清掃（1日2回、数百件を自動削除）、SubHaggle で約$200節約という use-case、モデルを選べないことへの不満、単一の調整デスクに名前付き専門家を置く形が支持されるという観察。[複数第三者の一致（集計データ）]
- CellCog の評決（競合他社の開示あり）: 強みは導入の容易さ（ニュースレター評者が2026-08-14 に約8時間で約12 Bot を構築）と API のないサイトへ届くブラウザ到達性。弱みは週次枠を数日で使い切ること、ブラウザのクラッシュとプロファイルリセット、エージェントの停滞、文脈とモデルの制御の欠如。[単一第三者]

### 15.5 動画の実例

- 求人ハンティング Bot の動画は、説明文に無料テンプレートのプロンプト全文が載っている。型: DEMO_MODE（下書きのみ、送信しない）、平日毎時の routine で X の求人投稿を検索し CV と照らしてスコア、TRUTH RULE（経歴を捏造しない）、調整は最大3箇条で各行に CV の行をタグ付け、応募は公式フォーム経由、DM は1日最大5件まで下書きのみ（Bot 自身は送信しない）、成果物はトラッカーと面接準備パック。実績の主張（3日で52件スコア、面接プロセス5件）は作成者の自己申告で未検証。[単一第三者]
- Firecrawl のリード生成動画は作成プロンプト全文が公開されている（「Create a bot called Lead Finder... never make up contacts, and never email anyone」）。Firecrawl プラグインは x.ai/bot/plugin/789 として配布。[単一第三者]
- Superhuman の「Give AI a Real Job」は4部の Bot 公式を提示する: 仕事ごとに1 Bot、ルールは最初のメッセージに、繰り返しは Routine に、成果物はチャット回答ではなく Library のファイルで。[単一第三者]
- 個人生活フリートの構築記録: Barry（毎時 routine で他 Bot を見張る PA）、Agent Mail の受信箱 Bot、家事管理（Amazon／Target／Instacart）、学習 Bot（X・HN・Reddit を朝8時に要約）、支払いは Stripe Link CLI、Teach a Task の利用。[単一第三者]
- 解説動画6本のまとめ（PJFP、2026-09-26〜10-05）: 共通パターンは「1 Bot・1 仕事・1 スケジュール、送信と支出には承認」。AI Master は Scout／Clerk／Ledger／Pen／Foreman の5 Bot を構築。[単一第三者]

### 15.6 GitHub の skill 生態系

- coolxeo/grok-bot-skills（Dani Acosta）: Grok Bot 向け skill 集で、各 skill は読みやすい SKILL.md ファイル。導入は Skills CLI（`npx skills add coolxeo/grok-bot-skills`）か、フォルダ名と SKILL.md を一緒に Bot の workflows／skills ディレクトリへコピーする方式。公式仕様ではないが、skill がファイルとして流通する実態の証拠。Grok Bot への CLI 導入は未検証と README 自身が明記する。[複数第三者の一致]
- 同リポジトリの出所監査（credits.md、2026-09-17 監査）: design-a-grok-bot は Dr Eggbot テンプレートと pstack／poteto-mode からの適応で強いテンプレート一致があり、make-bot-ui は pstack 版のほぼ逐語コピー、routine-healthcheck と transcript-healthcheck は Dr Eggbot テンプレートと強い一致（週次のトークン・無駄監査、平日の friction スキャン、提案への承認）。公式 Engineer Bot ページの作成者は Lingxi Li（SpaceXAI のエンジニア）で、pstack とは別に帰属すべきと明記されている。pstack の正本は cursor/plugins リポジトリ。[複数第三者の一致]
- design-a-grok-bot の SKILL.md 実物: Bot は4フィールド（one job、anti-jobs、voice、wake）で定義され、CreateAgent は name と description のみを受け取り description が persona の全体であること、作成後はコンピュータ上の `/home/box/agent-data/agents/<id>/profile.json` を読み戻して確認すること、routine は `/home/box/agent-data/agents/<id>/automations/` に置かれ update_state（target routine、action create）で cron 形式のスケジュール（例: `44 8 * * 1-5`）とともに作ること、Bot への指示は SendToAgent、ユーザーへの確認は SendToUser の質問ウィジェット（タップ可能なカード）で行い平文の選択肢提示は禁止であること、エージェントの削除ツールは存在しないことが書かれている。Dr Eggbot テンプレート由来の写しとされる単一リポジトリの内容であり、内部パス等の詳細は [単一第三者] として扱う。ただし routine の cron 形式と healthcheck 2本の存在は Dr Eggbot テンプレート実物（第10節）と整合する。[単一第三者]
- pstack の make-bot-ui（cursor/plugins、複数ミラーで一致）: 既存の Grok Bot webhook を起こすローカルページ／ダッシュボードを作る skill。webhook URL の形式は `https://api2.cursor.sh/automations/webhook/<id>`。sender key は `~/.config/pstack/grok-bot/<slug>.env`（ディレクトリ 0700、ファイル 0600）に置きブラウザへは渡さない。起床は「[routine]」ターンで、`<webhook_event>` ブロック（headers の content-type と user-agent、body_digest の sha256、body、timestamp_ms）を含む。他の実行環境（OMP／Pi）には routine ストア、受信 webhook、秘密リクエストカード（SendToUser）、update_state がなく作れない、という能力境界の明記がある。[複数第三者の一致]
