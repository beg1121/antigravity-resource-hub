---
name: notion-bridge
description: "NotionのプロジェクトDBとGitHubリポジトリを同期・管理。GitHubの操作やNotionのページ更新が必要な際に、Single Source of Truth（SSoT）を維持するために使用します。"
---

# Notion Bridge Skill

## 🎯 役割
Notionのプロジェクト管理ページとGitHubリポジトリ間の一貫性を保ちます。

## 📋 主要ワークフロー
1. **ステータス同期**: Notionの進捗状況を読み取り、GitHubのブランチやIssueに反映。
2. **情報の読み出し**: Notionから開発要件や運用ルールを抽出し、エージェントのコンテキストに注入。
3. **成果物の報告**: タスク完了後、Notionの該当ページを更新し、完了報告を自動生成。

## 📐 運用規則
- **SSoT**: 常にNotionの情報を正（公式）とし、GitHub側をそれに合わせます。
- **ブランチ命名**: `feature/conv-[CONV_ID]` 形式を厳守。

## 📚 詳細リファレンス
- 同期プロセスの詳細: `references/sync-workflow.md`
