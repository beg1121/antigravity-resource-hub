# Antigravity Resource Hub 🌌

このリポジトリは、Antigravityエージェント環境で使用される共通スキル、運用ルール、および汎用開発ライブラリの中央保管庫（Single Source of Truth）です。

## 📁 ディレクトリ構造

### 🤖 `agents/`
エージェントの能力と行動指針を定義するディレクトリ。
- **`skills/`**: 各種スキルの定義ファイル（`SKILL.md`）。
  - `custom/`: プロジェクト固有、またはコミュニティで推奨される機能拡張。
  - `official/`: Anthropic公式ガイドラインに準拠した標準スキル群。
- **`rules/`**: エージェントの基本挙動を制御するシステムプロンプト・ルール（`startup.md`, `code_style.md`等）。

### 📚 `libs/`
複数のワークスペースで再利用可能な汎用リソース。
- **`ui-components/`**: プレミアムなUI/UXを実現するためのCSS/JSコンポーネント。
- **`utils/`**: 共通のロジックやヘルパー関数群。

---

## 🚀 導入方法

新しいワークスペースでこれらのリソースを使用するには、以下の手順に従ってください：

1. **構成の確認**: Notionの「Skills Registry」を参照し、プロジェクトに必要なリソースを確認。
2. **リソースの取得**: 
   ```bash
   # 例: スキルディレクトリをプロジェクトへコピー
   cp -r path/to/antigravity-resource-hub/agents/skills .agents/
   ```
3. **初期化**: プロジェクトの `master_prompt` を通じて、取得したリソースをエージェントにロード。

---
*Powered by Antigravity Design Philosophy.*
