# Grok Bot の設計推測

作成: 2026-11-03（第2回調査）。製品としての Grok Bot（xAI）が「どのような設計で動作しているか」を、公開情報から組み立てて整理する文書。仕様の確定事項は `docs/grok-bot-spec.md` と `docs/grok-bot-spec-details.md` にあり、本書はその上に立つ推測の層である。

## 凡例と約束

- [一次情報で確定]: xAI 自身のドキュメント・発表・公式ページで確認できる事実、または発言者本人の発言を本人の映像・音声で確認できる事実。推測の土台としてのみ使う（第三者作成の書き起こしだけでは一次情報としない。台帳 `data/sources.json` 冒頭の grade 定義と同義）。
- [複数第三者の一致]: 複数の独立した第三者資料が同じ内容を伝える。
- [単一第三者]: 1件の第三者資料だけが伝える。内部実装の主張はこの格付けが上限になることが多い。
- [推測]: 資料の組み合わせからの推論。直接の裏付けはない。推測には必ず根拠とした情報源を添える。
- 内部実装そのもの（サーバ側のコード、ルーターの実装、モデルの内部構成）は公開されていない。本書の推測は「公開された振る舞いと整合する設計の仮説」であり、実装の断定ではない。

## 1. コンピュータの共有と分離

### 確定した事実（土台）

- ユーザーごとに1台の永続クラウドコンピュータ（Firecracker microVM、米国所在、Cursor のクラウド）を全 Bot が共有する。ユーザー間の分離はハードウェアレベルで厳格だが、Bot 間はセキュリティ境界ではない。[一次情報で確定]
- 各 Bot は共有コンピュータ上に自分の screen を持ち、1つの screen で同時に動く computer-use タスクは1つまで。共有ワークスペースは `/workspace`。[一次情報で確定]
- ファイル・ブラウザ状態・サインインは通常の update／recovery を生き残り、プロジェクトフォルダ（node_modules、venv 等）は保存されない。バックアップは日次で暗号化。アイドル時は hibernate し、Terminate しても durable disk は保持される。[一次情報で確定]
- 会話履歴はコンピュータ外に保存され、コンピュータ内ファイルの削除では消えない。[一次情報で確定]
- Shared Bot の例外として、メンバー自身のチャットではそのメンバーのコンピュータで動き、チャンネル等では Bot 自身のコンピュータを持つ。[一次情報で確定]

### 推測

- **[推測] Bot のデータはコンピュータ上のエージェント別ディレクトリにファイルとして置かれている。** 根拠: Dr Eggbot テンプレート由来とされる design-a-grok-bot skill の写し（単一第三者、github-coolxeo-design-skill）が、プロファイルは `/home/box/agent-data/agents/<id>/profile.json`、routine は `/home/box/agent-data/agents/<id>/automations/` にあると書く。routine の保存先を Bot 自身がファイルとして数える運用（healthcheck が automations を列挙して存在を証明する）は Dr Eggbot テンプレート実物（一次情報）とも整合する。したがって「Bot の状態はクラウド側の専用 DB だけでなく、コンピュータ内のファイルとしても実体を持つ」という仮説は、振る舞いの観察と整合する。ただしパス名そのものは単一第三者の写しに依存し、正確なレイアウトは未確認。
- **[推測] screen は「表示と入力の競合を避けるための作業面」であって、プロセスや権限の分離単位ではない。** 根拠: 公式が「1 screen で同時に動く computer-use タスクは1つまで」としつつ「screen はセキュリティ境界ではない」と明記する（一次情報）。分離の単位がファイルや資格情報ではなく画面操作の直列化にある、という読みが最も素直である。
- **[推測] 共有コンピュータの設計目的は「引き継ぎの安さ」であり、分離の弱さは意図的なトレードオフである。** 根拠: 公式 FAQ 自身が「Bots share that machine (files, browser, logins), so they can hand work off and keep context」と共有の理由を引き継ぎと文脈の維持に置く（一次情報）。フォーラムでもスタッフが Bot 単位の分離を「未実装の機能要望」として扱っており（複数第三者、forum-confused-over-grok-bot)、現行設計では分離より連携を優先した、と読める。

## 2. 実行モデルと起床の流れ

### 確定した事実（土台）

- routine の発動はスケジュールと出来事（Slack、GitHub／Linear／Sentry／PagerDuty、Bot 宛メール、webhook）。webhook は POST＋任意 JSON、`Authorization: Bearer <key>`、200 は受理であって完了ではない。新規 routine は即実行されず、Test は実作業を行う。[一次情報で確定]
- routine の上限とレート: 1 Bot あたり50件、run 記録は直近20件、間隔最短5分、全体300回/時・1件200回/時、超過は失敗し自動再試行なし。[一次情報で確定]
- スケジュール指定は公式 UI では平文（"every weekday at 8:00 AM" 等）で表示される。[一次情報で確定]

### 推測

- **[複数第三者の一致] 全ての起床要因は1つのルーターを通ってその会話のキューに入り、1ターンずつ処理される。** 根拠: Lee Robinson 本人の Stanford CS146S 講演「How always-on agents work」（2026-10-08、video-lee-cs146s）の書き起こし（transcript-lee-cs146s）が「commands will come in they get put into this queue and then it calls the agent loop」「putting things into the queue in the back of the line」「three or four messages very quickly... batch those together. So, it's just one turn」と述べ、Apurv Khare（third-apurv-grok-bot-works）と xiaohu.ai（third-xiaohu-always-on-agents）の独立した解説も Router and Session Queue と会話ごとのキューを同じく伝える。Builder.io の記事（third-builderio-one-week）と合わせ、同一の講演を伝える第三者報告が複数一致する。ユーザー、routine、webhook、他の Bot、背景作業の完了のいずれも同じ入口を通るという主張は、公式の「webhook は受理であって完了ではない」「routine の Test は実作業」等の振る舞いとも矛盾しない。ただし共有の根は講演1件であり、公式ドキュメントの裏付けは依然ない。2026-11-06 の AQ-031 再確認で格付けを [単一第三者] から変更。
- **[複数第三者の一致] 起床したターンの冒頭で、モデルは「言うべきことがあるか（Anything worth saying?）」を判断し、沈黙（Quiet is allowed）が許される。ユーザーへ届くツールは SendToUser のみ。** 根拠: 講演の書き起こし（transcript-lee-cs146s）が「it doesn't always immediately send you a message. It knows when to be quiet」と述べ、Apurv Khare（third-apurv-grok-bot-works）も「The agent then decides whether anything is worth saying: if yes, it calls SendToUser; if no, it stays quiet」と同じく伝える。**[推測] 沈黙の場合にもフルなモデルターンがかかるため usage は消費される。** 根拠: 講演の流れではターンは起床すれば走り、その末に発言の要否を判断する（Builder.io も「Every wake is a model turn」と述べる）。公式の「短間隔 routine は1日で1週間分の usage を使い切ることがある」という警告（一次情報）とも整合するが、usage 内訳の公式説明はなく、沈黙ターンの課金は未確認。2026-11-06 の AQ-031 再確認で、判断の部分の格付けを [単一第三者] から変更し、usage の部分を推測として分離。
- **[複数第三者の一致] webhook 起床は「[routine]」ターンとして会話に入り、`<webhook_event>` ブロック（headers の content-type と user-agent、body_digest の sha256、body、timestamp_ms）を含む。webhook URL の形式は `https://api2.cursor.sh/automations/webhook/<id>`。** 根拠: pstack の make-bot-ui skill が cursor/plugins と複数ミラーで一致する内容（github-pstack-make-bot-ui）。公式ドキュメントの webhook 仕様（POST＋JSON＋Bearer key）とは矛盾せず、その内側の表現形式を補う。
- **[推測] routine の内部表現は cron 形式のスケジュールであり、平文指定はその表示層である。** 根拠: design-a-grok-bot の写し（単一第三者）が routine 作成を update_state（target routine、action create）で行い、スケジュールを `44 8 * * 1-5` のような cron 形式で書く。公式 UI の平文表示と矛盾しない（平文→cron への変換層がある、という仮説）。
- **[推測] Bot 同士の連携は専用のメッセージ経路（SendToAgent）で、相手 Bot の会話への投入として行われる。** 根拠: design-a-grok-bot の写し（単一第三者）が「他の Bot の routine はここからは書けない。新しい Bot へ SendToAgent で明示の指示を送り、相手に update_state を呼ばせる」と書く。グループチャットで Bot 同士が仕事を渡す公式発表（一次情報）とも整合する。キュー仮説（上記）と合わせると、Bot 間通信も「相手の会話キューへの投入」として一元化されている可能性が高い。
- **[複数第三者の一致] 各ターンの後に背景パスがメモリプロファイルを書き換える（最大100事実・4,000文字という上限の主張を含む）。** 根拠: Builder.io の記事（third-builderio-one-week）に加え、Apurv Khare（third-apurv-grok-bot-works）が講演の内容として「Profile: Core facts about you, up to 100 facts in 4,000 characters」と、Franklin Javier（third-franklinjavier-agent-loop）が「The lecture's profile always enters the prompt, with up to 100 facts in 4,000 characters」と独立に同じ数値を伝える。公式の「メモリは好み・ルール・事実・作業ログ要約を保持し、画面はなくチャットで訂正する」（一次情報）とは矛盾しない。ただし共有の根は同一の講演1件であり、数値は講演のスライド由来の報告であって、講演の書き起こし本文には「100 facts」「4,000」の文言は現れない（2026-11-06 に書き起こし全文で確認）。公式ドキュメントに上限の数値の記載は依然ない。2026-11-06 の AQ-031 再確認で格付けを [単一第三者] から変更。

## 3. 権限と承認の流れ

### 確定した事実（土台）

- Auto Review（独立したレビューモデル、既定オン）が shell、連携アプリ利用、computer use、automation の書き換え、委譲を実行前に評価し、許可／承認要求／拒否を行う。Custom Rules は Allow automatically／Ask first が各最大20件・各最大1,000文字、競合時は Ask first が勝つ。承認カードは Allow once／Always allow／Deny で、背景起点のカードは30分で失効する。[一次情報で確定]
- Vault は Bot が値を見ない write-only の設計で、共有 Bot では Vault ではなく Secrets を使う。Team Secrets はスクリプト実行中のみ環境に存在し、Bot へ直接は渡らない。[一次情報で確定]
- ローカル実行はデスクトップごとに Ask every time（既定）／Always allow／Never allow で、管理者の上限と厳しい方が適用される。[一次情報で確定]
- Inference hooks（Enterprise、beta）はモデル実行「前」にモデル「入力」だけを検査し、deny は次のモデル呼び出しを止めるだけで実行済みの行動は止めない。ツール呼び出しと結果は実行後の後続フレームにのみ現れる。[一次情報で確定]
- Auto Review は全ての副作用を見るわけではない（メモリ書き込み、大半の設定変更は対象外）。[一次情報で確定]

### 推測

- **[推測] 承認の流れは「モデルの提案 → Auto Review の振り分け → （必要なら）人のカード → 実行」という単一の関門に集約されている。** 根拠: 公式ドキュメントが列挙する審査対象（shell、連携アプリ、computer use、automation 書き換え、委譲）が副作用のほぼ全経路を覆い、対象外が明示的にメモリ書き込みと設定変更に限られる（一次情報）。つまり「書く前に止める」設計は実行系に寄せてあり、状態の書き換え（メモリ・設定）は別の統制（チャットでの訂正、監査ログ）に委ねられている、という構造が読み取れる。
- **[推測] Enterprise の統制は二層で、入力側は Inference hooks、実行側は Auto Review とチームルールが担い、両者の間には意図的な隙間（実行済み行動は入力検査では止められない）がある。** 根拠: inference-hooks の仕様自身が「deny は次のモデル呼び出しを止めるだけ」と限界を明記する（一次情報）。製品設計として、入力検査は「止める」ためではなく「記録し、次のターンを止める」ための層だと位置づけられている。
- **[推測] 確認 UI の標準はタップ可能なカード（SendToUser の質問ウィジェット）で、平文の選択肢提示は設計上の反パターンとして扱われている。** 根拠: design-a-grok-bot の写し（単一第三者）が「人間のタップが要る Bot には SendToUser の質問ウィジェットを persona に焼き込む。平文の『which tap?』や A/B/C の文字メニューは禁止」と明記する。承認カードの公式仕様（一次情報）とも方向が一致する。

## 4. 連携の構造

### 確定した事実（土台）

- Connect apps はアカウント全体で有効で、OAuth トークンは Cursor の connector backend が保持し、Bot はトークンを受け取らずにツールを呼ぶ。連携アプリには Cursor の MCP ポリシーが全面適用される。[一次情報で確定]
- カタログにない MCP サーバは URL またはコンピュータ上で動くコマンドで追加でき、コマンド起動のサーバは他 Bot からも利用できる。私的ネットワーク・私的 CA のサーバ追加は事前承認が必要。[一次情報で確定]
- ネットワーク統制（宛先 allowlist）とコネクタポリシーは別層。私的ネットワークへの到達はデスクトップ経由ルーティングか Team Setup Scripts（Enterprise）。[一次情報で確定]
- コマンドラインに置いた資格情報（スクリプト＋専用 API キー方式）は全 Bot 共有になる、と公式が警告する。[一次情報で確定（twitterapi.io の引用経由でも確認）]

### 推測

- **[推測] 連携の中心は「Bot のコンピュータ」ではなく「Cursor のバックエンド」で、コンピュータはブラウザ操作とコマンド実行の面、バックエンドはトークン保持とポリシー適用の面を担う二層構造である。** 根拠: OAuth トークンをバックエンドが保持すること（一次情報）、連携アプリのサインインはコンピュータを経由しないため IdP のデバイス信頼ルールの対象外であること（一次情報、identity-and-access)、MCP ポリシーがアプリ側に全面適用されること（一次情報）。この分離により、コンピュータを再作成しても連携が生き残る（実際、フルコンピュータ更新でもログインが保持される旨の記述と整合する）。
- **[推測] skill は「連携の不足を埋める実行可能な指示書」として設計されており、API キーをコンピュータに置く運用まで公式に想定されている。** 根拠: X データへの到達経路として「スクリプトと専用 API キーをコンピュータに置いて skill として保存する方式」が公式の警告付きで流通していること（単一第三者、third-twitterapi-x-ecosystem。ただし警告文自体は公式の引用とされる）。MCP 化できないサービスを skill＋スクリプトで吸収する設計思想が読み取れる。

## 5. 指示書（skill、routine、プロンプト）の型

### 確定した事実（土台）

- 有用な skill の記載項目6点は公式: (1) いつ使うか (2) 必要な入力とアクセス (3) 作業の順序 (4) 検証の方法 (5) 何を返すか (6) 何に承認が要るか。skill にファイル形式の公式仕様はない。[一次情報で確定]
- テンプレート実読6件の共通の型: one job、anti-jobs、FIRST RUN 手順（呼ぶ skill 名まで指定）、手順の本体は同梱 skill 側へ委譲、routine は初期無効でタイムゾーン確認後に有効化、送信・公開・支出は都度 yes、voice の指定。[一次情報で確定（テンプレート本文の観察）]
- Haggle Bot では判定基準が数値と条件で書かれる（機会の3条件、代替は3件以上・全数値に出典と日付）。[一次情報で確定]

### 推測と型の抽出

- **[単一第三者] Bot 定義の最小形は4フィールド（one job、anti-jobs、voice、wake）で、description が persona の全体である。** 根拠: design-a-grok-bot の写し。Dr Eggbot テンプレート実物の設計ルーブリック（一次情報）と方向が一致し、「名前と description だけで Bot を作る CreateAgent」という記述は、個人 Bot に description 欄が無い現行仕様（一次情報）とは別に、作成 API の内側の姿を示す可能性がある。ここは食い違いとして注意が要る: 公式ドキュメントは「個人 Bot に description は無い」とし、写しは「description が persona の全体」とする。作成時の引数としての description と、後から編集できる欄としての description は別物、という読みが両立する。
- **[推測] 指示書の型は3層に分かれる: (a) persona（最初のメッセージ／description）には job と境界だけを置き、(b) 手順の本体は skill に分離し、(c) 定期実行は routine に分離する。** 根拠: テンプレート6件の実物観察（一次情報）と、公式の skill／routine の二層定義（一次情報）、Superhuman の解説「ルールは最初のメッセージに、繰り返しは Routine に、成果物は Library のファイルで」（単一第三者）が同型を指す。
- **[単一第三者] routine のプロンプトの実務的な型は「モード宣言＋探索範囲＋照合基準＋捏造禁止＋成果物の形＋送信境界」で構成される。** 根拠: 求人ハンティング Bot の無料テンプレート全文（video-job-hunting-bot)。DEMO_MODE（下書きのみ）、TRUTH RULE（経歴を捏造しない）、DM は1日最大5件まで下書きのみ、といった境界の書き方は Haggle Bot の anti-jobs（一次情報）とも同型であり、単一事例だけの癖とは言いにくい。
- **[複数第三者の一致] skill は実務上 SKILL.md ファイルとして流通し、Bot の workflows／skills ディレクトリへフォルダごとコピーして使う運用が成立している。** 根拠: コミュニティ skill 集 coolxeo/grok-bot-skills の README と導入手順。公式仕様ではないが、「ファイル形式は公式に無い」という確定事項と矛盾しない（製品内ではチャットで作る指示書、持ち運びの段ではファイル化される、という二面性）。
- **[推測] healthcheck 型 routine（transcript-healthcheck 平日、routine-healthcheck 週次）が「Bot 群の自己監査」の定型として設計に組み込まれている。** 根拠: Dr Eggbot テンプレート実物が import 後の first run で2本の存在を証明し無ければ作る（一次情報）、出所監査でも両者が Dr Eggbot テンプレートと強い一致を示す（複数第三者、github-coolxeo-credits)。監査の内容は「週次のトークン・無駄の監査」「平日の friction スキャン」「提案は承認を経てから適用」で、無報告時は静かであることが型に含まれる。

## 6. モデルと usage の設計

### 確定した事実（土台）

- 固定モデル名は非公表でモデルピッカー自体がなく、モデルはリクエストごとに変わり画面に出ない。チームのモデル allowlist は Grok Bot に適用されない。[一次情報で確定]
- usage は週次プール（X Subscription では Grok・Cursor と共有、レガシー Cursor 経路では別枠の週次 allowance というスタッフ回答がある）。[一次情報で確定／複数第三者の一致]

### 推測

- **[一次情報で確定] モデル選択は「タスクごとに最適なバックエンドを選ぶルーター」であり、第一者モデル以外（他社のモデルを含む）も候補になる。** 根拠: Cursor の公式ヘルプ「Which AI models power Grok Bot?」（doc-cursor-models）が「Grok Bot is not tied to a single model. For each task, it uses the backend model most likely to deliver the best outcome. That can be a first-party xAI model or a third-party model from a provider on the sub-processor list」と明記し、FAQ（doc-faq）も「routing a task to Opus 5.5 doesn't change what it costs you per token」と第三者モデルの具体名（Claude Opus 5.5）を例示する。2026-10-07 の Musk の発言（最適なバックエンドモデルを使い、Claude Opus 5.5・Midjourney・Suno に言及）と整合する。ただし実際にどのモデルがいつ使われるか（ライブの組み合わせ）は「The set of models changes over time」とされており、Opus 5.5 が現時点で実際に使われているかは未確認。2026-11-06 の AQ-031 再確認で格付けを [単一第三者] から変更。
- **[単一第三者] 費用設計の原則は「アイドルはほぼ無料、活動は安く」で、常時オンの成立条件として提示されている。** 根拠: Builder.io の記事が伝える Lee の費用原則（"Always-on only works if idle agents are nearly free and active ones are cheap"）。hibernate の仕様（一次情報）や、沈黙にもターンがかかるという主張と合わせると、usage 設計は「起床回数×ターン単価」の管理が中心、という仮説が立つ。

## 7. 推測の一覧（根拠と反証条件）

| # | 推測 | 根拠 | 格付け | 反証・確定の条件 |
| --- | --- | --- | --- | --- |
| 1 | Bot の状態はコンピュータ内のエージェント別ディレクトリにファイルとして置かれる | design-a-grok-bot の写しの内部パス記述、Dr Eggbot の automations 列挙運用 | 単一第三者＋推測 | 公式ドキュメントや実機での確認 |
| 2 | 起床は単一ルーター＋会話キューで1ターンずつ処理される | Lee の講演（書き起こしで確認）＋複数解説の一致 | 複数第三者の一致 | 公式ドキュメントでの Router／Queue の明記 |
| 3 | 沈黙の判断にもモデルターンと usage がかかる | 講演（書き起こしで確認）＋複数解説の一致、usage の部分は講演の流れと公式警告からの推測 | 複数第三者の一致（判断）＋推測（usage） | usage 内訳の公式説明 |
| 4 | webhook 起床ターンは `<webhook_event>` ブロックを含む | make-bot-ui skill（複数ミラー一致） | 複数第三者の一致 | 公式 webhook 仕様の詳細公開 |
| 5 | routine の内部表現は cron 形式 | design-a-grok-bot の写し | 単一第三者 | 公式の内部仕様の公開 |
| 6 | Bot 間連携は相手の会話への投入として一元化されている | SendToAgent の記述、グループチャットの公式発表 | 推測 | 公式の技術解説の公開 |
| 7 | メモリはターン後の背景パスが書き換える（上限の主張あり） | 講演のスライド由来として複数解説が同じ数値を伝える | 複数第三者の一致 | メモリ仕様の公式詳細 |
| 8 | 連携はバックエンド（トークン・ポリシー）とコンピュータ（操作）の二層 | OAuth 保持、IdP 対象外、MCP ポリシーの各公式記述の組み合わせ | 推測 | 公式アーキテクチャ図の公開 |
| 9 | 指示書は persona／skill／routine の3層に分離するのが型 | テンプレート実物6件、公式の二層定義、第三者解説 | 推測（実物観察に基づく） | 反例となる公式テンプレートの出現 |
| 10 | モデルルーターは他社モデルも候補にし得る | Cursor 公式ヘルプと FAQ（Opus 5.5 を例示） | 一次情報で確定（他社モデルへのルーティング自体。ライブの組み合わせは未確認） | ライブで使われるモデルの組み合わせの公式開示 |

## 8. 確定できないまま残る設計上の問い

- 起床ルーターとキューの実在と形（講演と複数の第三者報告で一致したが、公式ドキュメントの裏付けはまだない）。
- メモリの内部表現と上限（100事実・4,000文字は講演のスライド由来として複数の第三者報告が一致するが、公式ドキュメントの記載はまだない）。
- Bot 作成時の引数としての description と、現行仕様の「description 欄は無い」の関係。
- usage の消費単価（ターン、ステップ、トークンの換算）と、沈黙ターンの扱い。
- モデルの選択ロジックと、他社モデルの実際の採用範囲（他社モデルへのルーティング自体は公式に確定。ライブの組み合わせは未確認）。
