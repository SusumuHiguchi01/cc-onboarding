# オンボーディング後の次のステップ

## 1. CLAUDE.mdを作る（最重要）

プロジェクトのルートに `CLAUDE.md` を置くと、Claude Codeが毎回読み込むコンテキストになる。

```markdown
# プロジェクト概要
このプロジェクトは〇〇です。

## 技術スタック
- Python 3.11
- ...

## コマンド
- `python todo.py` - アプリ起動
- `python -m pytest` - テスト実行

## 規約
- コミットメッセージは日本語OK
```

作り方：Claude Codeに `このプロジェクトのCLAUDE.mdを作って` と依頼するだけ。

---

## 2. 既存コードの理解・リファクタリング

```
todo.pyのコードを説明して
todo.pyをもっと読みやすくリファクタリングして
todo.pyにテストを追加して
```

---

## 3. MCPサーバー連携

Claude CodeはMCP（Model Context Protocol）で外部ツールと連携できる。

- GitHub MCP → PRの作成・レビュー
- Slack MCP → メッセージ送信
- Notion MCP → ドキュメント作成

設定方法：`claude mcp add`コマンドで追加。

---

## 4. /コマンド一覧

Claude Code内で使える便利なコマンド：

| コマンド | 説明 |
|---------|------|
| `/help` | ヘルプ表示 |
| `/exit` | 終了 |
| `/clear` | 会話履歴をクリア |
| `/bug` | バグレポートを送信 |
| `/doctor` | 環境診断 |

---

## 5. Gitワークフロー

```
新しい機能を作りたい。featureブランチを作って開発して
変更内容をレビューして問題なければコミットして
```
