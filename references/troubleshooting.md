# トラブルシューティング

## インストール関連

### `source: no such file or directory: ~/.zshrc`
**.zshrcが存在しない**（まっさらな環境では普通）

```bash
echo 'export PATH="$HOME/.local/bin:$HOME/.claude/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### `command not found: claude`
PATHが通っていない。上記の.zshrc設定を試す。

### `curl: command not found`
macOSでは通常インストール済みのはず。Xcodeコマンドラインツールをインストール：
```bash
xcode-select --install
```

---

## 認証関連

### ブラウザが開かない
手動でURLをコピーしてブラウザに貼り付ける。ターミナルにURLが表示されているはず。

### `Claude Code requires a paid account`
無料プランでは使えない。Pro（$20/月）以上が必要。

---

## Git関連

### `Error: Exit code 128` + `No commits yet`
エラーではなく正常。まだ一度もコミットしていない状態を示している。

### `git: command not found`
Gitをインストール：
```bash
xcode-select --install
```
またはHomebrew経由：
```bash
brew install git
```

---

## シェル関連

### ターミナルに `-zsh` と表示されている
正常。macOS Catalina以降のデフォルトシェルはzsh。bashではなくzshで問題なく動く。
