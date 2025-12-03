---
description: 現在のヒアリング状態を表示します
---

# ヒアリング状態の確認

`.hearing/session.json` を読み取り、現在のヒアリング状態を表示してください。

## 表示内容:

1. **セッションの状態**
   - ステータス: `in_progress` または `completed`
   - 開始日時
   - 最終更新日時

2. **現在のフェーズと進捗**
   - 現在のフェーズ名と番号（例: Phase 2/7: 課題の深掘り）
   - 進捗バー（例: ━━━━━●━━━━━━━━━ 28%）

3. **これまでに明らかになった内容のサマリー**
   - Phase 1（きっかけ）: `discovery.initial_idea` を表示
   - Phase 2（課題の深掘り）: `discovery.root_cause`, `discovery.pain_points` を表示
   - Phase 3（理想の探索）: `ideal.desired_outcome` を表示
   - Phase 4（利用シーン）: `user_stories` の数を表示
   - Phase 5（優先順位）: `scope.must_have`, `scope.nice_to_have` の数を表示
   - Phase 6（制約と実現方法）: `tech.environment`, `tech.preferences` を表示
   - Phase 7（確認と引き継ぎ）: 完了済みの場合は出力ファイルの場所を表示

## フェーズと進捗率の対応:

| phase | フェーズ名 | 進捗率 |
|-------|-----------|--------|
| trigger | Phase 1: きっかけ | 14% |
| problem_discovery | Phase 2: 課題の深掘り | 28% |
| ideal_exploration | Phase 3: 理想の探索 | 42% |
| user_stories | Phase 4: 利用シーンの具体化 | 57% |
| prioritization | Phase 5: 優先順位の整理 | 71% |
| constraints | Phase 6: 制約と実現方法 | 85% |
| confirmation | Phase 7: 確認と引き継ぎ | 100% |

## セッションが存在しない場合:

「ヒアリングセッションが開始されていません。`/hearing:start` で開始してください。」と表示してください。
