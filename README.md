# My CLAUDE Code Collection

Claude Codeで用途別に利用できるCLAUDE.md集

## 📚 概要

このリポジトリは、Claude Codeを使った作業を効率化するための、用途別プロンプト集です。各種ドキュメント執筆や開発タスクに特化したプロンプトファイルを提供します。

## 🎯 収録プロンプト

### テクニカルライティング

#### Writer_Zenn.md
Zennのテクニカル記事執筆を支援するプロンプト

**主な機能:**
- Zenn独自のMarkdown記法（メッセージ、アコーディオン、埋め込みなど）
- Front Matterの設定ガイド
- 記事タイプ別（tech/idea）のテンプレート
- 執筆チェックリスト
- SEO対策のヒント

**使用方法:**
```bash
# Claude CodeでWriter_Zenn.mdを参照しながら記事執筆
```

#### Writer_Qiita.md
Qiitaのテクニカル記事執筆を支援するプロンプト（準備中）

## 🚀 使い方

### 1. リポジトリをクローン
```bash
git clone https://github.com/nahisaho/My_CLAUDE_Code.git
cd My_CLAUDE_Code
```

### 2. Claude Codeで利用
各`.md`ファイルをClaude Codeのコンテキストとして参照することで、専門的な執筆・開発支援を受けられます。

### 3. プロンプトの活用例

**Zenn記事執筆の場合:**
```
Writer_Zenn.mdを参照して、以下の記事を執筆してください：

【記事の種類】tech
【タイトル案】React Server Componentsの基本と実装パターン
【対象読者】React経験者でRSCを初めて使う人
【主な内容】RSCの概念説明と実装例
【含めたいキーワード】React, Next.js 14, Server Components
```

## 📁 ファイル構成

```
My_CLAUDE_Code/
├── README.md           # このファイル
├── Writer_Zenn.md     # Zenn記事執筆支援プロンプト
└── Writer_Qiita.md    # Qiita記事執筆支援プロンプト（準備中）
```

## 🛠️ 今後の追加予定

- [ ] Writer_Qiita.mdの充実
- [ ] コードレビュー支援プロンプト
- [ ] テスト作成支援プロンプト
- [ ] ドキュメント作成支援プロンプト
- [ ] リファクタリング支援プロンプト

## 💡 プロンプトのカスタマイズ

各プロンプトファイルは自由にカスタマイズ可能です。自分の執筆スタイルやプロジェクトの要件に合わせて編集してください。

## 🤝 コントリビューション

プロンプトの改善提案や新しいプロンプトの追加は歓迎します。

1. Fork this repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📝 ライセンス

MIT License

## 🔗 関連リンク

- [Claude Code](https://claude.com/claude-code)
- [Zenn](https://zenn.dev/)
- [Zenn Markdown ガイド](https://zenn.dev/zenn/articles/markdown-guide)
- [Qiita](https://qiita.com/)

## 👤 Author

nahisaho

---

**Claude Codeを使って、より効率的なドキュメント作成を！**
