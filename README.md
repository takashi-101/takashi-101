## 樋口 隆史｜FDE（Forward Deployed Engineer）／AI業務支援士（IT整備士協会 認定）
（福岡／AIエージェントを中心に、現場の声を聞く時間を増やし、顧客の使いやすさ（UI/UX）を高めて生産性を上げる）

**行政・大学の現場で業務の仕組みを組み直し、定着させてきた。その経験を、外に出せない情報を守る生成AIの設計と試作に生かす。**

| 見極める | 測る | 守る | 見張る | 定着させる |
|---|---|---|---|---|
| 任せる業務と人に残す業務の切り分け | AIの出力を原典と照合 | 外に出せない情報の境界 | AIエージェントの点検 | 現場の道具と引き継ぎ |
| [gyomu-tanaoroshi](https://takashi-101.github.io/gyomu-tanaoroshi/)<br>[ittsukan-tool](https://takashi-101.github.io/ittsukan-tool/) | [local-llm-record](https://github.com/takashi-101/local-llm-record)<br>[jissoku-agent](https://github.com/takashi-101/jissoku-agent) | [fde-hybrid-router](https://github.com/takashi-101/fde-hybrid-router)<br>[pii-guard-gateway](https://github.com/takashi-101/pii-guard-gateway)<br>[readonly-mcp](https://github.com/takashi-101/readonly-mcp) | [agent-ledger](https://github.com/takashi-101/agent-ledger)<br>[mcp-tool-lock](https://github.com/takashi-101/mcp-tool-lock)<br>[agent-trace-review](https://github.com/takashi-101/agent-trace-review) | [madoguchi-kaito](https://takashi-101.github.io/madoguchi-kaito/)<br>[shinsei-fubi-check](https://takashi-101.github.io/shinsei-fubi-check/)<br>[fde-handover-runbook-gen](https://github.com/takashi-101/fde-handover-runbook-gen) |

**設計の考え方**：試行錯誤が不可能な取り返しのつかない部分だけ、最初に固める／閉域・読み取り専用・人の承認が前提／担当者が替わっても回る形で引き渡す

[経歴サイト](https://takashi-101.github.io/)　｜　[ポートフォリオ](https://takashi-101.github.io/portfolio/)

<details>
<summary>公開しているもの（全27件・使いやすさの★つき）</summary>

★は、ITに詳しくない方にとっての使いやすさです。

**★★★★★　押すだけで開き、そのまま使える**

- [madoguchi-kaito](https://github.com/takashi-101/madoguchi-kaito) ［[開く](https://takashi-101.github.io/madoguchi-kaito/)］ — マニュアルや例規の原文を根拠に、窓口・庁内の問い合わせへの回答をそろえるツール
- [gyomu-tanaoroshi](https://github.com/takashi-101/gyomu-tanaoroshi) ［[開く](https://takashi-101.github.io/gyomu-tanaoroshi/)］ — 現場の担当者が業務を棚卸しし、経験が要る業務の判断の分かれ目を事務引継ぎ記録として残すツール
- [palantir-applied-notional-project](https://github.com/takashi-101/palantir-applied-notional-project) ［[開く](https://takashi-101.github.io/palantir-applied-notional-project/)］ — Palantir Learn の実践課題を、ブラウザだけで動く1枚のページで作った成果物（データの掃除・車両一覧・不具合の受付箱）

**★★★★☆　押すだけで開く。最初に少し準備が要る**

- [shinsei-fubi-check](https://github.com/takashi-101/shinsei-fubi-check) ［[開く](https://takashi-101.github.io/shinsei-fubi-check/)］ — 申請書の記載漏れ・書式の誤り・添付書類の不足を、受付の時点で確かめるツール
- [scs-star3-selfcheck](https://github.com/takashi-101/scs-star3-selfcheck) ［[開く](https://takashi-101.github.io/scs-star3-selfcheck/)］ — SCS評価制度の★3を自分で点検し、結果を専門家の確認に回せる形で書き出すツール（外部への通信なし）

**★★★☆☆　押すだけで開く。専門の言葉が多い**

- [ittsukan-tool](https://github.com/takashi-101/ittsukan-tool) ［[開く](https://takashi-101.github.io/ittsukan-tool/)］ — 要件定義から定着までの7工程を1本で通して扱うツール（詰まっている工程だけでも使える）

**★★☆☆☆　ダウンロードしてから開く**

- [fde-checklist](https://github.com/takashi-101/fde-checklist) — 現場のネットワークに入れない前提で閉域ローカルLLMの導入を進めるチェックリスト（6フェーズ24項目）と、生成AIの配置判定ツール
- [ai-decision-audit](https://github.com/takashi-101/ai-decision-audit) — AIへの依頼文と出力を並べ、依頼文に書かれていないのにAIが決めたことに印を付けて、採る・採らないを記録するWebツール
- [funding-guide](https://github.com/takashi-101/funding-guide) — AI導入・人材育成に使える公的制度28件を、受給者を分けて整理し、条件付きで試算するWebアプリ

**★☆☆☆☆　技術者向け（命令文を打って動かす）**

- [jissoku-agent](https://github.com/takashi-101/jissoku-agent) — 業務量の実測データを分析するAIエージェント。LLMには数値を書かせず指標IDで参照させ、指標の取り違えまで検出する（LangGraph・MCP・ローカルLLM）
- [fde-hybrid-router](https://github.com/takashi-101/fde-hybrid-router) — 機密区分で問い合わせを振り分けるルーター。個人情報を含むものはマスキングしてローカルLLM（Ollama）に送る。クラウド側は差し替え口と見本
- [mcp-tool-lock](https://github.com/takashi-101/mcp-tool-lock) — MCPの道具に仕込まれた指示と、承認後の書き換えを見つける。公式の参照サーバーで検証し、GitHub Actionとしても使える
- [agent-ledger](https://github.com/takashi-101/agent-ledger) — MCPの設定とAgent Skillsから、AIエージェントの道具の台帳を作り、危ない設定に印を付ける
- [agent-trace-review](https://github.com/takashi-101/agent-trace-review) — AIエージェントの行動記録（OpenTelemetry）から、人の承認を経ない書き込み・送信や、繰り返しの暴走を見つける
- [fde-eval-harness](https://github.com/takashi-101/fde-eval-harness) — fde-hybrid-router とローカルLLMを架空の13件で評価し、結果をRESULTS.mdに記録した評価ハーネス
- [pii-guard-gateway](https://github.com/takashi-101/pii-guard-gateway) — AIへ渡す前に氏名・電話・メール・個人番号・住所・金額を目印に置き換え、改ざんに気づける監査ログを残す前処理（検出できない範囲も明記）
- [fde-saas-webhook-bridge](https://github.com/takashi-101/fde-saas-webhook-bridge) — Webhookの汎用の受信サーバー。署名検証・二重処理の防止・再試行・DLQ（処理できなかった通知の退避先）を1コマンドのデモで確かめられる
- [readonly-mcp](https://github.com/takashi-101/readonly-mcp) — AIに決まった文書だけを安全に読ませる、読み取り専用のMCPサーバー
- [local-llm-record](https://github.com/takashi-101/local-llm-record) — 閉域のPCでローカルLLMに規程文書を読ませ、出力を原典と1行ずつ照合した測定記録と、導入・運用のための関連ツール
- [gennai-oss-closed-port](https://github.com/takashi-101/gennai-oss-closed-port) — デジタル庁の源内OSSとローカルLLMを、メモリ16GB・GPUなしのノートPC1台で動かした記録
- [remove-keep-marks](https://github.com/takashi-101/remove-keep-marks) — Wordの見出しの行頭に出る黒い点（■）を元の設定ごと外し、ページ最下部に取り残された見出しを検出するスクリプト

**現場で使う小さな道具（★☆☆☆☆）**

導入や運用の現場で使う確認を、1つずつ切り出した小さな部品です。どれも Python の標準ライブラリだけで動きます。

- [fde-ops-doctor](https://github.com/takashi-101/fde-ops-doctor) — Pythonの版・空き容量・設定ファイル・SQLiteの整合性を1コマンドで確かめる、運用の一次切り分けツール
- [fde-rag-chunk-auditor](https://github.com/takashi-101/fde-rag-chunk-auditor) — 文書を決まった文字数で分割し、文の途中で切れたチャンクの数を数える点検ツール
- [fde-prompt-version-registry](https://github.com/takashi-101/fde-prompt-version-registry) — プロンプトを版ごとに内容のハッシュと評価スコアつきで記録し、2つの版のスコアを比べる
- [fde-csv-schema-validator](https://github.com/takashi-101/fde-csv-schema-validator) — 業務CSVのID列の欠損・重複と、日付の表記を確かめる前処理
- [fde-cost-quota-guard](https://github.com/takashi-101/fde-cost-quota-guard) — 見積額と台帳の合計が上限を超えるかを判定する、予算の台帳
- [fde-handover-runbook-gen](https://github.com/takashi-101/fde-handover-runbook-gen) — 日次確認コマンド・連絡先・切り戻し手順から、決まった形の運用引き継ぎ書（Markdown）を作る

</details>

<details>
<summary>学びの記録（求められる力と、その根拠）</summary>

| 求められる力 | 動くもので示す（このGitHub） | 学びの裏付け（Credly） |
|---|---|---|
| 生成AI・LLMの実装（RAG・エージェント・MCP） | [jissoku-agent](https://github.com/takashi-101/jissoku-agent)、[fde-hybrid-router](https://github.com/takashi-101/fde-hybrid-router)、[mcp-tool-lock](https://github.com/takashi-101/mcp-tool-lock)、[agent-ledger](https://github.com/takashi-101/agent-ledger)、[agent-trace-review](https://github.com/takashi-101/agent-trace-review)、[fde-eval-harness](https://github.com/takashi-101/fde-eval-harness)、[readonly-mcp](https://github.com/takashi-101/readonly-mcp)、[ittsukan-tool](https://github.com/takashi-101/ittsukan-tool)、[madoguchi-kaito](https://github.com/takashi-101/madoguchi-kaito)、[shinsei-fubi-check](https://github.com/takashi-101/shinsei-fubi-check)、[local-llm-record](https://github.com/takashi-101/local-llm-record)、[gennai-oss-closed-port](https://github.com/takashi-101/gennai-oss-closed-port)、[gyomu-tanaoroshi](https://github.com/takashi-101/gyomu-tanaoroshi)、[fde-rag-chunk-auditor](https://github.com/takashi-101/fde-rag-chunk-auditor)、[fde-prompt-version-registry](https://github.com/takashi-101/fde-prompt-version-registry)、[ai-decision-audit](https://github.com/takashi-101/ai-decision-audit)、[palantir-applied-notional-project](https://github.com/takashi-101/palantir-applied-notional-project) | 33件（[IBM RAG and Agentic AI Professional Certificate V3](https://www.credly.com/badges/3baa9254-f73c-4769-9448-77fb24473c1d)、[IBM Generative AI Engineering Professional Certificate](https://www.credly.com/badges/7364adab-8350-4eef-b94c-94e8dc659570) ほか） |
| ソフトウェア開発（テスト・CI・コンテナ） | テストとCI（24本）：[jissoku-agent](https://github.com/takashi-101/jissoku-agent)、[mcp-tool-lock](https://github.com/takashi-101/mcp-tool-lock)、[agent-ledger](https://github.com/takashi-101/agent-ledger)、[agent-trace-review](https://github.com/takashi-101/agent-trace-review)、[pii-guard-gateway](https://github.com/takashi-101/pii-guard-gateway)（49件）、[fde-saas-webhook-bridge](https://github.com/takashi-101/fde-saas-webhook-bridge)（26件）、[fde-eval-harness](https://github.com/takashi-101/fde-eval-harness)（18件）、[fde-hybrid-router](https://github.com/takashi-101/fde-hybrid-router)（16件）ほか | 4件（[Software Engineering Essentials](https://www.credly.com/badges/618186c3-f4a3-4a32-bb49-eaea27067721)、[Full Stack Software Developer Assessment V2](https://www.credly.com/badges/7602bb7f-42d7-4c25-ac1e-130f70404e6d) ほか） |
| データ活用（Python・SQL・BI） | [jissoku-agent](https://github.com/takashi-101/jissoku-agent)、[fde-saas-webhook-bridge](https://github.com/takashi-101/fde-saas-webhook-bridge)、[palantir-applied-notional-project](https://github.com/takashi-101/palantir-applied-notional-project)、[fde-ops-doctor](https://github.com/takashi-101/fde-ops-doctor)、[fde-csv-schema-validator](https://github.com/takashi-101/fde-csv-schema-validator) | 16件（[Data Analysis with Python](https://www.credly.com/badges/a1425bcf-2c74-43eb-a7f9-2edd448788db)、[Generative AI for Business Intelligence (BI) Analysts Specialization](https://www.credly.com/badges/7d74aacd-a96a-48ea-aa73-0d667bf7bd6f) ほか） |
| クラウドと閉域の基盤 | [fde-saas-webhook-bridge](https://github.com/takashi-101/fde-saas-webhook-bridge)、[local-llm-record](https://github.com/takashi-101/local-llm-record)、[gennai-oss-closed-port](https://github.com/takashi-101/gennai-oss-closed-port)、[fde-checklist](https://github.com/takashi-101/fde-checklist)、[fde-ops-doctor](https://github.com/takashi-101/fde-ops-doctor)、[fde-cost-quota-guard](https://github.com/takashi-101/fde-cost-quota-guard)、[fde-handover-runbook-gen](https://github.com/takashi-101/fde-handover-runbook-gen) | 26件（[Well-Architected Proficient](https://www.credly.com/badges/02e7928f-cf12-4e2e-83c3-d47b12386eb8)、[AWS Knowledge: Amazon ECS](https://www.credly.com/badges/b73f91ba-c58c-42ce-a05a-c8909e4a4354) ほか） |
| セキュリティ・ガバナンス | [fde-hybrid-router](https://github.com/takashi-101/fde-hybrid-router)、[mcp-tool-lock](https://github.com/takashi-101/mcp-tool-lock)、[agent-ledger](https://github.com/takashi-101/agent-ledger)、[agent-trace-review](https://github.com/takashi-101/agent-trace-review)、[pii-guard-gateway](https://github.com/takashi-101/pii-guard-gateway)、[fde-saas-webhook-bridge](https://github.com/takashi-101/fde-saas-webhook-bridge)、[readonly-mcp](https://github.com/takashi-101/readonly-mcp)、[ittsukan-tool](https://github.com/takashi-101/ittsukan-tool)、[madoguchi-kaito](https://github.com/takashi-101/madoguchi-kaito)、[shinsei-fubi-check](https://github.com/takashi-101/shinsei-fubi-check)、[local-llm-record](https://github.com/takashi-101/local-llm-record)、[fde-checklist](https://github.com/takashi-101/fde-checklist)、[scs-star3-selfcheck](https://github.com/takashi-101/scs-star3-selfcheck)、[palantir-applied-notional-project](https://github.com/takashi-101/palantir-applied-notional-project) | 11件（[Google Cybersecurity Professional Certificate(v.2)](https://www.credly.com/badges/90bbb775-f9b8-4aef-bc24-1ed7c67d17e4)、[AWS Knowledge: Security Champion](https://www.credly.com/badges/ddab077d-58eb-4807-bec1-69e5c6aeb9a5) ほか） |
| 業務改革・AX推進（課題の整理から定着まで） | [agent-trace-review](https://github.com/takashi-101/agent-trace-review)、[ittsukan-tool](https://github.com/takashi-101/ittsukan-tool)、[fde-checklist](https://github.com/takashi-101/fde-checklist)、[gyomu-tanaoroshi](https://github.com/takashi-101/gyomu-tanaoroshi)、[funding-guide](https://github.com/takashi-101/funding-guide)、[fde-handover-runbook-gen](https://github.com/takashi-101/fde-handover-runbook-gen) | 21件（[Process Mining - From Theory to Execution](https://www.credly.com/badges/fdace98e-d7e0-4429-a86b-b37adc7e548e)、[Generative AI for Business Analysts Specialization](https://www.credly.com/badges/5ededfbd-080b-428a-a9f5-1560d59c4d2e)、Lean Six Sigma White Belt ほか） |
| 生成AIの業務活用 | [ittsukan-tool](https://github.com/takashi-101/ittsukan-tool)、[ai-decision-audit](https://github.com/takashi-101/ai-decision-audit) | 20件（[Google AI Professional Certificate](https://www.credly.com/badges/21e73f9f-cfd5-4c8c-9940-fa0be8089c7e)、[Generative AI Fundamentals Specialization](https://www.credly.com/badges/124df6a8-cf0a-4f15-81d0-49b39ae90cfa) ほか） |

各リポジトリの README の「根拠（学習）」に、機能ごとの学びと照会先を同じ7つの区分で載せています。

Credly：https://www.credly.com/users/takashi-higuchi.2d0eec27 （130件とその他1件。2026年11月13日時点。上の表の件数は、この計131件を7分野に1件ずつ振り分けたもの）

JavaScriptを使わずに読める形式（Credlyの一覧に載る130件）：https://www.credly.com/users/takashi-higuchi.2d0eec27/badges.json

お金と制度の裏付け：2級ファイナンシャル・プランニング技能士（国家検定）、AFP（日本FP協会）。保険・年金・税・不動産・相続・事業承継までを横断して扱う資格。日本FP協会のFP相談会で相談員を務めた（2010年・2026年）

医療・健康の裏付け：2022年度 医療イノベーション人材養成プログラム修了（東京科学大学〔旧 東京医科歯科大学〕・医療系産学連携ネットワーク協議会 主催・2022年12月）、医学図書館に配属（2015年4月〜2017年9月）し、医療系の電子ジャーナルからレファレンス（利用者の文献探しの相談対応）まで、図書館業務を一通り経験

生成AIの業務活用に関わる資格：AI業務支援士（特定非営利活動法人IT整備士協会・2026年7月）、生成AIパスポート（一般社団法人生成AI活用普及協会・2023年10月）、FDE検定 レベル1 アソシエイト合格（IoT検定制度委員会・2026年9月）、東京大学 教育における生成AI活用推進リーダープログラム（GiEL）修了（2026年11月）、Palantir Learn（米Palantir社のデータ基盤 Foundry・AIP）修了バッジ18件（2026年10月）

データサイエンスの修了：東京大学データサイエンススクール 3コース修了（現在の名称でベーシックコース、概要速習コース、Pythonを使ったデータサイエンス挑戦コース・2019〜2020年。受講当時の分析言語はR）

教育の裏付け：社会教育士（文部科学省の委嘱による講習）、履修証明・インストラクショナルデザイン（熊本大学・学校教育法に基づく）、「インタラクティブ・ティーチング」アカデミー修了生の称号 第5号（東京大学 大学総合教育研究センター・日本教育研究イノベーションセンター）、実務家教員FDプログラム修了（社会情報大学院大学、現 社会構想大学院大学）、ファカルティディベロッパー（2025年3月31日時点で全国8名）・カリキュラムコーディネーター（日本高等教育開発協会）

行政・教育のデジタル活用に関わる役割・認定：デジタル推進委員（デジタル庁任命・2025年12月）、地域DXプロデューサー（一般社団法人デジタル田園都市国家構想応援団・2025年9月）、教育CIO養成課程 修了（社会構想大学院大学 先端教育研究所・2025年3月）

</details>
