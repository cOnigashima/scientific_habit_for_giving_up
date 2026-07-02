# 既存ドキュメント棚卸し

## 読んだ資料

### koremuri_handoff_package

| ファイル | 扱い | 内容 |
|---|---|---|
| `00_README.md` | 採用 | プロダクト名、コンセプト、決定事項、資料一覧 |
| `01_concept_and_decisions.md` | 採用 | 発想の変遷、AIなし方針、問い/実験/供養、4週/8週の意味 |
| `02_mvp_requirements.md` | 採用 | MVP定義、仮説、対象範囲、Must/Should/Later、機能要件 |
| `03_experience_flow.md` | 採用 | 初回、毎日、今日の1枚、死の谷、週次、供養の画面フロー。プロダクト仕様では「今日の問い」に改称 |
| `04_decks_and_copy.md` | 採用 | デッキ種別、出し分け、主要コピー、NGコピー。プロダクト仕様では「続ける設計」の問い群として整理 |
| `05_science_ai_data_metrics.md` | 採用 | 行動科学マッピング、AI方針、データモデル、内部エンジン、指標 |
| `06_open_questions_next_steps.md` | 採用 | 未決論点、推奨画面、次セッションへの推奨プロンプト |
| `koremuri_mvp_spec.json` | 採用 | 構造化サマリ。仕様確認に使用 |
| `ALL_IN_ONE_koremuri_handoff.md` | 参照外 | 個別ファイルの統合版と見なし、重複を避けるため個別ファイルを正とした |

結論:

- これムリのプロダクト仕様は `koremuri_handoff_package` を正本にする。
- 既存資料はコンセプト、体験、コピー、データ、指標まで揃っている。
- 実装直前の要件としては、閾値、日付/放置定義、通知、対象外入力、今日の問いの在庫、データ削除などが追加で必要。

### novel_ai_workflow_design_pack

| ファイル | 扱い | 内容 |
|---|---|---|
| `00_README.md` | 別系統 | AI小説制作ワークフロー設計パックの概要 |
| `01_discussion_summary.md` | 別系統 | episode-draft-tournament、Packet/Arc/Part、ledger、judge |
| `02_unit_taxonomy.md` | 別系統 | 小説制作単位の階層整理 |
| `03_workflow_blueprint.md` | 別系統 | Episode/Packet/Arc/Part/Manuscriptの制作ワークフロー |
| `04_persona_catalog.md` | 別系統 | writer/reviewer/selection/reviser/judge/ledger keeper |
| `05_prompt_templates.md` | 別系統 | 各ペルソナ用プロンプト構造 |
| `06_acceptance_and_judge_contracts.yaml` | 別系統 | Acceptance Contract / Judge Contract |
| `07_ledger_schema.yaml` | 別系統 | 小説制作ledgerのスキーマ |
| `08_review_test_suites.md` | 別系統 | 小説レビュー/ユニットテスト設計 |
| `09_design_review.md` | 別系統 | 強み、弱み、未確定論点 |
| `10_design_task_backlog.md` | 別系統 | AI小説制作ワークフローのタスク |
| `11_first_iteration_plan.md` | 別系統 | 1 Episodeでの初回実験運用 |
| `12_workflow_skeletons.yaml` | 別系統 | ワークフロースケルトン |
| `prompts/*.md` | 別系統 | 各ペルソナの個別プロンプト |

結論:

- これは「これムリ」のV0仕様ではなく、AI小説制作ワークフローの資料。
- V0の方針「AIなし」とも対象ドメインとも異なるため、`mvp-spec.md` には直接統合しない。
- ただし、将来AI機能を設計する場合は次の考え方が参考になる。

参考にできる考え方:

- 役割を分離する: 生成、レビュー、選択、改稿、判定、台帳更新を混ぜない。
- 合意済みcontractに照らしてjudgeする。
- AIに任せる範囲と人間確認条件を明示する。
- ledgerで状態を管理する。
- TASTEとFAILを分ける。
- 自動修正可能な問題と人間判断が必要な問題を分ける。

## 仕様統合上の判断

1. `docs/product` の主語は「これムリ」に固定する。
2. V0はAIなし。AI小説ワークフロー資料は混ぜない。
3. 仕様は `koremuri_handoff_package` の内容を統合し、実装前に不足している要件だけ補う。
4. 既存資料のコピーはそのまま丸写しせず、実装に使いやすい要件文に整理する。

## 現時点のドキュメント上の空白

- ワイヤーフレームはまだない。
- 実装技術スタックは未定。
- データ保存方式は未定。
- 通知仕様は未定。
- 対象外入力の安全導線は未定。
- 指標計測のイベント設計は未定。
- テンプレートの実データ量は未定。
- 4週/8週の判定閾値は未定。
- 供養後のリテンション導線は方向性のみ。
