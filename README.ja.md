# APD Plugin — Autopilot Development Framework

[English](README.md) | 日本語

> **人間は意思決定だけ、AI が自律で完走する**

Autopilot Development（APD）は、AI エージェントが自律的にソフトウェアを開発し、人間は「意図を決める」と「完成後の実機確認」の2点のみで関わる開発フレームワークです。Claude Code プラグインとして提供されます。

## フロー

```
意図・Spec ← 人間+AI（意図を固め、Spec を承認）
   ↓
Build      ← AI 自律完走（途中で止まらない）
   ↓
実機確認   ← 人間が実機で触って受け入れ
```

人間は **意図を決める**（Intent / Spec 承認）と **完成後の実機確認** の2点のみ担当する。Build 中の進行管理・並列化・タスク追跡・品質ゲートは Claude Code 本体の機能（`/goal`、subagent、dynamic workflows、hooks、および experimental で既定無効の agent teams）に委譲する。APD は薄い規約レイヤに留まる。Build は承認を受けてその場で auto mode のまま完走し、長時間の無人実行には `/goal` を使ってもよい。

コマンドを打たなくても回る。何かを作る・変える依頼をすると、AI が区分（Design / Spec / Plan / 設計なし）を判定して設計を提案し、承認は、会話に出る 1 画面の要約（できるようになること・やらないこと・判断が要る点）を見て決めればよく、Spec ファイルを開く必要はない。「この方向で実装して」と承認すれば実装・テスト・PR まで進む。開始時に draft PR を開き、動かせるものはアプリを動かして確かめ、完成した diff を会話を見ていないレビュー役に 1 回見せ、CI が緑になったところで完了する。Spec を作るほどでない変更は Plan（会話に出す軽い設計）で扱い、`/apd:init` していないリポジトリでも使える。

## インストール

```bash
# マーケットプレース追加
/plugin marketplace add koyakimu/apd-framework

# プラグインインストール
/plugin install apd@apd-marketplace
```

## プロジェクトへの初期化

プロジェクトディレクトリで:

```
/apd:init
```

これにより:

- `.claude/rules/apd/` にフレームワーク方針がコピーされる（Claude Code が自動ロード）
- `docs/apd/` ディレクトリが作成される（フラット構造）
- プロジェクトの issue トラッカーを backlog にする（GitHub issues は自動で判定。GitLab・Linear・Jira など他を使う場合は Claude に伝える）。無ければ `docs/apd/todo.md` を作成

## スキル

| コマンド | 役割 |
|---------|------|
| `/apd:init`    | プロジェクト初期化 |
| `/apd:design`  | Design 文書（北極星）の対話的作成 |
| `/apd:spec`    | Spec ドラフト生成・更新（full / add / bugfix モード） |
| `/apd:plan`    | Spec を作らない変更の軽い設計（会話に提示 → 承認 → Build） |
| `/apd:go`      | 承認済み Spec の Build（既定はその場で実装。長時間の無人実行は `/goal` 用の達成条件を組み立て） |
| `/apd:status`  | 現在地と次の一手を案内（ファイル状態＋会話文脈から判定） |
| `/apd:migrate` | 既存プロジェクトを現行のドキュメント構造へ移行（[MIGRATION.md](MIGRATION.md) 参照） |

`docs/apd/` は **生きた 3 ファイル** で構成される: `design.md`（北極星）、`decisions.md`（判断ログ）、`spec-{feature}.md`（機能ごと）。ドキュメントは編集し続け、履歴は git が持つ。人間の確認面は PR と issue。

詳細は `QUICKREF.md`、設計原理は `APD-FRAMEWORK.md` を参照。

## 言語

スキル・ルール・テンプレート・参照ドキュメントは英語で書かれていますが、APD は**指示する人の言語**で動きます。Claude は話しかけられた言語で会話し、Design・Spec・判断ログ・Plan・PR 本文・issue もその言語で書きます。テンプレートのセクション名（`## Acceptance Criteria` など）・ID・frontmatter のキーはそのまま残します。CLAUDE.md など既存のファイルを編集するときは、そのファイルの言語に合わせます。

## 評価シナリオ

`evals/` に、設計の区分が期待どおりに働くかを確かめる 12 ケースがある。依頼に対して設計から始めるか（`new-product` / `new-feature` / `devtool-plan` / `test-infra-plan`）、ユーザーが指定した区分に従うか（`plan-override`）、承認後にその場で実装するか（`approved-build`）、typo・質問・原因の明らかなバグ修正に割り込まないか（`typo` / `question` / `obvious-bugfix`）を見る。このほか `holdout` タグの 3 ケースが、挙動を変えないリファクタリング・設定値の変更・レビューの依頼を扱う。これは確認専用で、通すためにフックやスキルの文言を調整しない。各ケースは APD あり・なしの 2 arm で回り、差（Δ）が APD の効果になる。プラグインのルートで次を実行する（1 回で 72 run と採点が走る）:

```bash
claude plugin eval . --scaffold --allow-tools Write Edit --threshold 0.8 --max-cost-usd 10
```

モデルを変えて試すときは `--model` を付ける。実行間でスコアを比べるときは `--model` と `--judge-model` の両方を固定する。HTML のレポートは既定で claude.ai の非公開 artifact として公開されるので、手元に留めるなら `--no-publish` を付ける。一部のケースだけ回すときは `--case <glob>` を付ける（名前が一致するケースが走る。例: `--case typo`、`--case '*-plan'`）。タグで絞るなら `--tag holdout`。fixture を変えたら `evals/_fixture/fixture.sh` を直して `scripts/sync-eval-fixtures.sh` で各ケースにコピーする。

## プラグイン構成

| パス | 内容 |
|------|------|
| `.claude-plugin/plugin.json` | プラグインマニフェスト |
| `skills/` | スラッシュコマンド（`init`, `design`, `spec`, `plan`, `go`, `status`, `migrate`）と、必要なときに読み込む参照ファイル |
| `hooks/` | SessionStart フック（設計の区分を context に注入する。`cat` のみ） |
| `evals/` | `claude plugin eval` の評価シナリオ |
| `rules/apd/` | フレームワーク方針（`/apd:init` でプロジェクトにコピー。毎セッション読み込まれるので、すべての変更に当てはまる内容だけを置く） |
| `templates/` | ドキュメントテンプレート |
| `scripts/` | 保守用スクリプト（バージョン更新・移行チェック・評価 fixture の同期） |
| `docs/` | 保守者向けの経緯資料とアイコンの元データ（プラグインからは読み込まない） |

## ライセンス

MIT。[プライバシーポリシー](PRIVACY.md)も参照。
