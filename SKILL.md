---
name: ai-dev-onboarding
description: AI駆動開発（Claude Code）の初心者向けオンボーディングSkill。macOSターミナルでClaude Codeをゼロからセットアップし、実際にアプリを作りGitコミットまで体験させる。「AI駆動開発を学びたい」「ターミナルでAIコーディングを始めたい」「CC環境を整えたい」という場面で必ず使うこと。
---

# Claude Code オンボーディング（初心者向け）

このSkillは、Claude Codeを初めて使う人が**1時間以内に**AI駆動開発の基本サイクルを体験できるようにガイドするためのものです。

## 対象者
- Claude Codeを一度も使ったことがない人
- ターミナルの基本操作（コマンド入力）はできる
- Claude.aiの有料プラン（Pro以上）を持っている

## 進め方の原則
- **方式②推奨**：ユーザーが実行し、Claudeが解説する
- 一度に1ステップずつ進める
- エラーが出ても慌てない。よくあるケースは `references/troubleshooting.md` を参照
- 各ステップ後に必ず結果を確認してから次へ

---

## STEP 0: 事前確認

### 必要なもの
- macOS（Catalina以降）
- Claude.aiのPro・Max・Teams・Enterpriseいずれかのアカウント
- ターミナルアプリ（macOS標準搭載）

### 環境確認コマンド
ユーザーに以下を実行させる：

```bash
node --version   # v18以上あればOK（なくても新方式では不要）
git --version    # インストール済みか確認
claude --version # インストール済みか確認（未インストールならSTEP 1へ）
```

---

## STEP 1: インストール

### シェルの確認
macOS Catalina以降はデフォルトシェルが **zsh**。ターミナルに `-zsh` と表示されているのは正常。

### インストールコマンド（ネイティブインストーラー推奨）

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**なぜネイティブインストーラーか？**
- Node.jsのバージョン問題が起きない
- バックグラウンドで自動アップデート
- `npm install` の旧方式より安定

### インストール後の設定

`.zshrc` が存在しない場合（よくある）：

```bash
echo 'export PATH="$HOME/.local/bin:$HOME/.claude/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 確認

```bash
claude --version
# 例: 2.1.71 (Claude Code) と表示されればOK
```

---

## STEP 2: 認証

```bash
claude
```

起動すると `Select login method:` が表示される。

| 選択肢 | 使う場面 |
|--------|---------|
| `Claude.ai (browser login)` | claude.aiの有料アカウントを持っている場合 ✅ |
| `Anthropic Console (API key)` | APIキーを別途発行している開発者向け |

ブラウザが開いたらclaude.aiでログイン・承認する。

### 起動時の追加質問

| 質問 | 回答 |
|------|------|
| `Use Claude Code's terminal setup?` | Yes |
| `Accessing workspace: /Users/xxx` | Yes |

`? for shortcuts >` が表示されたら起動成功。

---

## STEP 3: プロジェクト作成

Claude Codeは「**起動したフォルダ＝プロジェクト**」として動く。まず練習用フォルダを作る。

```bash
/exit  # Claude Codeを終了（またはCtrl+C）
```

```bash
mkdir ~/claude-practice && cd ~/claude-practice
git init
```

**なぜgit initするのか？**
Claude CodeはGitと深く連携する。コミット・差分確認・ブランチ操作を自然言語で依頼できる。

---

## STEP 4: 最初のAI駆動開発体験

プロジェクトフォルダでClaude Codeを起動：

```bash
claude
```

入力待ち（`>`）になったら日本語で指示：

```
シンプルなTodoアプリをPythonで作って
```

### Claude Codeの動き方（解説ポイント）

1. コードを生成して表示
2. `Do you want to create todo.py?` → **Yesを選ぶ**
3. ファイルが作成される

**重要な設計思想**：Claude Codeは必ず人間の確認を取ってから行動する。AIが勝手に何でもやらないための安全装置。

---

## STEP 5: 実行・操作体験

```
todo.pyを実行して、タスクを3つ追加してみて
```

`Do you want to proceed?` → **Yesを選ぶ**

**解説ポイント**：
- コードを書くだけでなく**実行もできる**
- ターミナルコマンドの実行権限も持っている
- 「動かして確認する」まで一気にやってくれる

---

## STEP 6: Gitコミット体験

```
このプロジェクトをgitでコミットして
```

Claude Codeが自動でやること：
- `git status` で状態確認
- 適切なファイルだけ `git add`
- **コミットメッセージを自動生成**
- `Co-Authored-By: Claude` を追記（Claudeと共同作業の記録）

---

## STEP 7: .gitignore体験

```
.gitignoreを作成してtodos.jsonを除外して
```

| ファイル | コミットすべきか |
|---------|---------------|
| `todo.py` | ✅ コードはコミット |
| `todos.json` | ❌ データはコミットしない |
| `.gitignore` | ✅ この設定自体はコミット |

---

## AI駆動開発の基本サイクル

```
日本語で指示
　　↓
Claudeがコード生成・実行
　　↓
人間が確認（Yes/No）
　　↓
Gitにコミット（メッセージも自動）
　　↓
また次の指示へ
```

---

## 次のステップ（オンボーディング後）

詳細は `references/next-steps.md` を参照：

- CLAUDE.mdでプロジェクトのコンテキストを設定する
- 既存コードの説明・リファクタリングを依頼する
- MCPサーバーを使って外部ツールと連携する
- GitHub連携（PRの作成・レビューなど）

---

## トラブルシューティング

詳細は `references/troubleshooting.md` を参照。
