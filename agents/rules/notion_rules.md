# Antigravity 運用ルール (Synced from Notion)

## 1. 基本原則 (Core Principles)
- 常に最新のドキュメントを正として動作すること。
- プロジェクト開始時に必ず .agents/ フォルダ構造を初期化すること。
- task.md, implementation_plan.md, walkthrough.md の3点セットを必ず作成・更新すること。

## 2. 並行会話の管理 (Parallel Conversation Management)
- 各会話は固有の conversation-id を持ち、状態が独立していることを確認する。
- ファイル変更の競合を避けるため、各会話ごとに専用の git ブランチ（例: feature/conv-[ID]）を作成して作業することを強く推奨する。

## 3. Ultimate Master Prompt
(Synced from Notion)
