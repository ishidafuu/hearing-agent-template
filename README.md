# ヒアリングエージェント v0.2.1

**「何を作りたいか曖昧な状態」から、cc-sddに渡せる明確な仕様概要を導き出す対話型ヒアリングエージェント**

## 概要

このテンプレートは、Claude Codeのステアリング機能とスラッシュコマンドを使って、ヒアリング型のエージェントを実装したものです。

cc-sdd（Kiro互換のSpec-Driven Development）の上流工程として機能し、ヒアリング結果を cc-sdd の steering 形式で出力します。

### 特徴

- **課題探索型**: 機能リストを埋めるのではなく、根本課題から解決策を導き出す
- **対話的**: ユーザーの潜在ニーズを引き出す
- **批評的**: イエスマンではなく、問題点や考慮漏れを適切に指摘する

## クイックスタート

```bash
# ヒアリングを開始
/hearing:start

# 現在の状態を確認
/hearing:status

# セッションをリセット（やり直したい場合）
/hearing:reset
```

## ディレクトリ構成

```
hearing-agent-template/
├── README.md
├── hearing-agent-spec.md     # 詳細仕様書
├── .gitignore
├── .claude/
│   ├── commands/
│   │   └── hearing/
│   │       ├── start.md      # /hearing:start
│   │       ├── status.md     # /hearing:status
│   │       └── reset.md      # /hearing:reset
│   └── steering/
│       └── hearing-agent.md  # エージェント動作定義
└── .hearing/
    ├── .gitkeep
    ├── session.json          # セッションデータ（自動生成）
    ├── handoff.md            # ヒアリング結果（Phase 7で生成）
    ├── product-draft.md      # 製品仕様ドラフト（Phase 7で生成）
    └── tech-draft.md         # 技術仕様ドラフト（Phase 7で生成）
```

## ヒアリングの流れ

ヒアリングは7つのフェーズで構成されています：

1. **きっかけ** - 何を作りたいか自由に話す
2. **課題の深掘り** - 5 Whysで根本課題を探る
3. **理想の探索** - ジョブ理論で達成したい成果を明確化
4. **利用シーンの具体化** - ユーザーストーリーで具体化
5. **優先順位の整理** - Must / Nice to have / Out of scope を分類
6. **制約と実現方法** - 技術要件・コスト制約を確認
7. **確認と引き継ぎ** - 結果を整理して出力ファイル生成

各フェーズで進捗が表示されます：

```
📍 Phase 2/7: 課題の深掘り
━━━━━●━━━━━━━━━ 28%
```

## ヒアリング手法

### 1. 5 Whys（なぜなぜ分析）

「なぜ？」を繰り返して根本原因を探ります。

```
ユーザー: タスク管理アプリが欲しい
→ なぜ？ → Notionが重い
→ なぜ困る？ → 開くのが面倒で使わなくなる
→ なぜ使わないと困る？ → タスクを忘れる
→ 根本課題: 「タスクを忘れずに期限を守りたい」
```

### 2. ジョブ理論（Jobs to be Done）

ユーザーが「達成したいこと」に焦点を当てます。

フォーマット: 「**〜な状況で**、**〜したい**。そうすれば**〜になる**から。」

### 3. ユーザーストーリー

具体的な利用シーンを描写します。

フォーマット: 「**〜として**、**〜したい**。なぜなら**〜だから**。」

## エージェントの3つの役割

| 役割 | 説明 | 発言例 |
|------|------|--------|
| **傾聴者** | ユーザーの話を引き出す | 「なるほど、それは困りますね」 |
| **提案者** | より良いアイデアを出す | 「こういうアプローチもありますよ」 |
| **批評者** | 問題点や漏れを指摘する | 「ただ、これだと〜の場合に困りませんか？」 |

エージェントは**イエスマンではありません**。矛盾、考慮漏れ、スコープ肥大化などを適切に指摘します。

## 出力ファイル

Phase 7 完了時に、以下の3つのファイルが `.hearing/` に生成されます：

### 1. handoff.md

ヒアリング結果の人間向けサマリー。課題から解決策までのストーリーが記載されています。

### 2. product-draft.md

cc-sdd 用の製品仕様ドラフト。`inclusion: always` のfrontmatterが付いています。

### 3. tech-draft.md

cc-sdd 用の技術仕様ドラフト。`inclusion: always` のfrontmatterが付いています。

## cc-sdd への連携

ヒアリング完了後、以下の手順で cc-sdd に連携します：

```bash
# 1. cc-sdd プロジェクトの .kiro/steering/ にコピー
cp .hearing/product-draft.md /path/to/your-project/.kiro/steering/
cp .hearing/tech-draft.md /path/to/your-project/.kiro/steering/

# 2. cc-sdd でプロジェクトの詳細設計を進める
cd /path/to/your-project
/kiro:steering
```

## コマンドリファレンス

### /hearing:start

ヒアリングセッションを開始、または既存セッションを再開します。

- 新規セッション: `session.json` が存在しない場合
- 再開: `session.json` が存在し、`status` が `in_progress` の場合
- 確認: `session.json` が存在し、`status` が `completed` の場合

### /hearing:status

現在のヒアリング状態を表示します。

- セッションの状態（in_progress / completed）
- 現在のフェーズと進捗バー
- これまでに明らかになった内容のサマリー

### /hearing:reset

セッションをリセットします。

- 確認ダイアログを表示
- 承認後、`session.json` と出力ファイルを削除

## セッションデータ

セッションデータは `.hearing/session.json` に自動保存されます。

```json
{
  "version": "0.2.1",
  "status": "in_progress",
  "phase": "trigger",
  "started_at": "2025-01-15T10:00:00Z",
  "updated_at": "2025-01-15T10:30:00Z",
  "discovery": { ... },
  "ideal": { ... },
  "user_stories": [ ... ],
  "scope": { ... },
  "tech": { ... },
  "type_specific": [ ... ]
}
```

## ヘルプ

ヒアリング中に「help」と入力すると、現在の状態と使い方が表示されます。

## カスタマイズ

### チェックポイントの追加

`.claude/steering/hearing-agent.md` の「詰めるべきチェックポイント」セクションに追加してください。

### フェーズの変更

`.claude/steering/hearing-agent.md` の「フェーズ構成」セクションを編集してください。

### 出力フォーマットの変更

`.claude/steering/hearing-agent.md` の「出力ファイルの生成」セクションを編集してください。

## ライセンス

MIT

## 作者

Created from hearing-agent-spec.md v0.2.1
