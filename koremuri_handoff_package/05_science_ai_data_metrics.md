# これムリ 科学メソッド・AI方針・データ・指標

## 基本方針

ユーザーに科学を勉強させない。  
でも、裏側では科学的な行動変容メソッドをUXに埋め込む。

ユーザーに見せる言葉：

- 何が邪魔した？
- 入口を作る
- 最低版
- 今日の問い
- 今週の実験
- 戻る約束
- 今ではなかった
- 供養する
- また今度のしおり

ユーザーに見せない言葉：

- COM-B
- SMART
- Implementation Intention
- Self-monitoring
- Habit Automaticity
- Self-Determination Theory
- Goal Disengagement

## 行動科学メソッド対応表

| メソッド | 裏側での意味 | これムリでの見せ方 |
|---|---|---|
| SMART Goals | 曖昧な目標を具体化する | できた/できないが分かる形にする |
| ハードル低下 | 行動を小さくする | 最低版、無理な日版 |
| Context cue | 文脈キュー | 何の直後にやる？ |
| Implementation Intention | if-then計画 | 明日の約束、戻る約束 |
| Coping Planning | 障壁への事前対策 | 邪魔予測、戻る道 |
| Self-monitoring | 自己記録 | 毎日の3択チェック |
| Immediate Reward | 即時報酬 | 終わった直後の小さな気持ちよさ |
| Temptation Bundling | 楽しみとの束ね | この習慣の時だけ好きな音楽/飲み物 |
| COM-B | 行動の原因分類 | 何が邪魔した？ |
| Fogg Behavior Model | 動機・能力・きっかけ | やる気/大きさ/入口を見る |
| Self-efficacy | できる感覚 | 最低版でも成功 |
| Self-Determination Theory | 自律性 | アプリは命令せず選択肢を出す |
| Identity-based habit | 自己像との接続 | 今日の行動はどんな自分の証拠？ |
| Relapse prevention | 途切れた後の復帰 | 戻る約束、復帰実験 |
| Fresh Start Effect | 区切りで再開 | 3日/1週/4週/8週、月初、放置後 |
| Habit automaticity | 自動性測定 | 考えずに始められた？ |
| Goal disengagement/reengagement | 目標から離れ、別目標へ再関与 | 供養、置き換え、また今度のしおり |
| Self-compassion | 自責を下げる | 運が悪かった、今ではなかった |

## SMARTの扱い

SMARTをそのまま出さない。

これムリでの翻訳：

| SMART | ユーザーへの問い |
|---|---|
| Specific | 具体的に何をする？ |
| Measurable | できた/できないはどう判定する？ |
| Achievable | しんどい日でもできる最小版は？ |
| Relevant | なぜ今これを試したい？ |
| Time-bound | 何の直後にやる？ |

SMARTだけでは弱い。  
これムリでは以下まで含める。

> SMART + Trigger + Minimum + Recovery + Memorial

## COM-B的な障壁分類

| できなかった理由 | 解釈 | 出す実験 |
|---|---|---|
| 忘れた | 入口がない | トリガー/既存行動に接続 |
| 時間がなかった | サイズ/機会が合わない | 小さくする、時間変更 |
| 面倒だった | 開始障壁が高い | 開始動作だけ |
| 疲れていた | エネルギー不足 | 時間帯変更、無理な日版 |
| 場所が悪かった | 環境不一致 | 場所変更 |
| 道具がなかった | 摩擦が高い | 前日準備 |
| 気分が乗らなかった | 報酬/動機不足 | 即時報酬、誘惑バンドリング |
| 意味を感じなかった | 価値接続不足 | 意味を問い直す |
| 予定外 | 復帰設計不足 | 戻る約束 |
| 運が悪かった | 時期/文脈 | 休む、今ではなかった、供養候補 |

## AI方針

### V0

AIなし。

理由：

- 従量課金
- 無料で使わせると収益化と矛盾
- 汎用相談アプリになるリスク
- GPTsやスケジューラーとの差別化が弱くなる
- 自由チャットはコストも品質も制御しにくい

V0で使うもの：

- 自由入力 + キーワード分類
- カテゴリ推定/確認
- テンプレート提案
- 問いデッキ
- 実験デッキ
- ルールベース判定
- 構造化レポート

### V0.5

開発者向けAI。

- カード文言生成
- テンプレート作成
- カテゴリ別例文作成
- QAテスト

ユーザーデータは使わない。

### V1

有料AI機能。

- AI習慣設計レビュー
- AI週次レビュー
- AI供養レポート
- AI再設計提案

制限：

- 自由チャットなし
- 1操作1生成
- 入力は要約ログのみ
- 出力は構造化
- 無料ユーザーには使わない、または初回1回のみ

### V2

AI適応エンジン。

- ルールで候補を出す
- AIが文面や微調整をする
- ユーザーごとの効きやすい実験を学習

## データモデル案

### Habit

```ts
type Habit = {
  id: string
  userId: string
  rawInput: string
  title: string
  category: 'exercise' | 'learning' | 'creative_work' | 'tidying' | 'lifestyle' | 'other'
  reason?: string
  normalAction: string
  minimumAction: string
  impossibleDayAction: string
  trigger: string
  location?: string
  expectedObstacles: ObstacleReason[]
  status: 'active' | 'paused' | 'redesigned' | 'memorialized' | 'completed'
  startDate: Date
  protocolDay: number
  currentWeek: number
}
```

### CheckIn

```ts
type CheckIn = {
  id: string
  habitId: string
  date: string
  result: 'done' | 'minimum_done' | 'missed'
  obstacleReason?: ObstacleReason
  note?: string
  cardShownId?: string
  cardAction?: 'opened' | 'answered' | 'skipped'
}
```

### ObstacleReason

```ts
type ObstacleReason =
  | 'forgot'
  | 'no_time'
  | 'too_bothersome'
  | 'tired'
  | 'bad_location'
  | 'no_tools'
  | 'low_mood'
  | 'no_meaning'
  | 'unexpected_event'
  | 'bad_luck'
  | 'other'
```

### DailyCard

```ts
type DailyCard = {
  id: string
  type: 'question' | 'micro_experiment' | 'comfort' | 'observation' | 'recovery_promise' | 'memorial_hint' | 'automaticity'
  title: string
  body: string
  applicableResults?: Array<'done' | 'minimum_done' | 'missed'>
  applicableCategories?: HabitCategory[]
  applicableObstacles?: ObstacleReason[]
  cooldownDays?: number
  priority: number
  responseType: 'none' | 'single_choice' | 'multi_choice' | 'free_text' | 'yes_no'
  choices?: string[]
}
```

### WeeklyReview

```ts
type WeeklyReview = {
  id: string
  habitId: string
  weekNumber: number
  doneCount: number
  minimumDoneCount: number
  missedCount: number
  executionRate: number
  topObstacle?: ObstacleReason
  consecutiveMissesMax: number
  inactiveDaysCount: number
  selectedQuestionCardId?: string
  selectedExperimentId?: string
  userDecision: 'continue' | 'accept_experiment' | 'modify_experiment' | 'shrink' | 'change_timing' | 'replace' | 'pause' | 'memorialize' | 'skip_review'
}
```

### MemorialReport

```ts
type MemorialReport = {
  id: string
  habitId: string
  finalDecision: 'not_now' | 'memorialized' | 'replace_later' | 'pause' | 'other'
  triedDurationDays: number
  totalDone: number
  totalMinimumDone: number
  totalMissed: number
  triedExperimentIds: string[]
  topObstacles: ObstacleReason[]
  learnedThings: string[]
  nextVersion?: string
  retryCondition?: string
  generatedSummary: string
}
```

## 内部エンジン

### Daily Card Selection

入力：

- 今日の結果
- 今日の障壁
- 習慣カテゴリ
- プロトコル日数
- 最近出したカード
- 連続未実行
- 週の実行率
- 既に試した実験

例：

```txt
if result == done:
  choose from observation/reward/identity/automaticity

if result == minimum_done:
  choose from minimum_affirmation/recovery/self_efficacy

if result == missed and obstacle == forgot:
  choose from entrance/question/trigger_micro_experiment

if result == missed and obstacle == no_time:
  choose from shrink/time_review/comfort

if result == missed and obstacle == bad_luck:
  choose from comfort/timing_review/rest

if consecutiveMisses >= 3:
  include recovery_promise or memorial_hint

if inactiveDays >= 7:
  show recovery_or_memorial_options
```

### Weekly Experiment Selection

```txt
topObstacle == forgot
  → entrance experiment / trigger experiment

topObstacle == no_time
  → shrink experiment / timing change

topObstacle == too_bothersome
  → start-only experiment / shrink

topObstacle == tired
  → timing review / impossible-day version

topObstacle == no_tools
  → prepare environment

topObstacle == low_mood
  → immediate reward / temptation bundling

topObstacle == no_meaning
  → meaning review

topObstacle == unexpected_event
  → recovery plan

topObstacle == bad_luck
  → timing review / rest / not-now

executionRate < 0.3 for 2 weeks
  → week judgement / memorial option

inactiveDays >= 7
  → recovery_or_memorial_options
```

### Milestone Engine

```txt
Day 0: contract
Day 1: ignition
Day 3: three-day valley
Day 7: week 1 review
Day 14: life fit review
Day 21: meaning/reward review
Day 28: primary + memorial judgement
Day 56: Koremuri judgement
```

## 主要指標

### Activation

- 習慣登録完了率
- 最低版設定率
- 8週間契約完了率
- Day1チェックイン率
- Day2チェックイン率

### Engagement

- 7日チェックイン率
- 今日の1枚オープン率
- 今日の1枚回答率
- 週次レビュー到達率
- 今週の実験採用率

### Habit Experiment Metrics

- 実行率
- 最低版率
- 未実行率
- 復帰率
- 障壁分布
- 実験後改善率
- 実験履歴数

### Milestone Metrics

- Day3到達率
- Day7レビュー完了率
- Day14到達率
- Day21到達率
- Day28判定完了率
- Day56判定完了率

### Memorial Metrics

- 供養導線表示率
- 供養開始率
- 供養完了率
- 供養後納得度
- 自責軽減スコア
- また今度のしおり作成率
- 供養後次習慣開始率

## North Star候補

1. 4週間後に、ユーザーが「続ける/変える/供養する」のいずれかを納得して選べた割合。
2. 供養または継続判定後に、「自分の意志の弱さだけではない」と感じた割合。
3. 8週間後に、定着・再設計・供養のいずれかに到達した割合。

## 供養後アンケート

```txt
この習慣をいったん手放すことに、どれくらい納得していますか？
1〜5
```

```txt
今回、続かなかった理由を「自分の意志の弱さだけ」ではないと思えましたか？
1〜5
```

```txt
今回の実験で、自分について何か分かりましたか？
1〜5
```

```txt
また時期が来たら、別の形で試したいと思いますか？
1〜5
```
