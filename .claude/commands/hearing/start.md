---
description: ヒアリングセッションを開始または再開します
---

# ヒアリングセッション開始

`.hearing/session.json` を確認してください。

## 動作:

1. **ファイルが存在しない場合:**
   - 新規セッションを開始
   - 初期状態の `session.json` を作成
   - Phase 1（きっかけ）から開始

2. **ファイルが存在し、status が `completed` の場合:**
   - 前回のセッションは完了済み
   - ユーザーに確認: 「前回のセッションは完了しています。新しいセッションを開始しますか？ (yes/no)」
   - yes の場合: 既存ファイルをバックアップして新規開始
   - no の場合: 処理を中断

3. **ファイルが存在し、status が `in_progress` の場合:**
   - 前回の続きから再開
   - 現在のフェーズと進捗を表示
   - セッションを継続

## 初期 session.json の形式:

```json
{
  "version": "0.2.1",
  "status": "in_progress",
  "phase": "trigger",
  "started_at": "{現在時刻のISO 8601形式（UTC）}",
  "updated_at": "{現在時刻のISO 8601形式（UTC）}",

  "discovery": {
    "initial_idea": "",
    "current_situation": "",
    "pain_points": [],
    "root_cause": ""
  },

  "ideal": {
    "desired_outcome": "",
    "success_state": ""
  },

  "user_stories": [],

  "scope": {
    "must_have": [],
    "nice_to_have": [],
    "out_of_scope": []
  },

  "tech": {
    "preferences": [],
    "environment": null,
    "cost": ""
  },

  "type_specific": []
}
```

**重要:** セッションを開始したら、steering ファイル `.claude/steering/hearing-agent.md` の指示に従ってヒアリングを進めてください。
