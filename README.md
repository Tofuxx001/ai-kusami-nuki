# AI臭み抜き（ai-kusami-nuki）

日本語の記事やブログを書くときに、LLMが出しがちな書き癖を避けさせるためのClaude用skillです。

短い文を重ねて逆接で落とす書き方や、「XではなくY」で言い換える書き方は、どれも文法的には正しいのに、読み手に型だと気づかれた時点で読み流されます。このskillは、書く前に言いたいことと具体的な材料を固めさせ、書いたあとに癖を点検させます。

癖の一覧は、日本語の文章を計量した研究（広島大学の卒業論文や言語処理学会の論文など）、WikipediaのSigns of AI writing、書き手による観察をもとにまとめました。出典は [SKILL.md](./SKILL.md) の末尾にあります。

## 入れ方

### Claude（claude.ai・デスクトップアプリ）

1. Settings > Capabilities で「Code execution and file creation」（新しい設定画面では「Create and edit files」）をオンにします。
2. このリポジトリの [ai-kusami-nuki.zip](./ai-kusami-nuki.zip) をダウンロードします。緑の「Code」ボタンにある「Download ZIP」は使わないでください。中のフォルダ名が `ai-kusami-nuki-main` になり、skillの名前と合わなくなります。
3. サイドバーの「プラグイン」を開き、右上の「追加」→「プラグインをアップロード」を選んで、ZIPをアップロードします。

サイドバーにまだ「カスタマイズ」が出ている場合は、その中の「スキル」から同じZIPをアップロードします。TeamプランやEnterpriseプランでは、組織の管理者がskillを有効にしている必要があります。

外すときは、プラグインのページでこのskillを開き、「追加済み」の横の「…」から「無効にする」か「削除」を選びます。画面ごとの手順は[Claudeのスキル導入方法](https://acetylcholine.synapstudio.com/blog/claude-skill-install)に載せています。

### Claude Code

個人用のskillフォルダにcloneします。

```sh
git clone https://github.com/Tofuxx001/ai-kusami-nuki.git ~/.claude/skills/ai-kusami-nuki
```

特定のプロジェクトだけで使うなら、そのプロジェクトの `.claude/skills/ai-kusami-nuki/` に置きます。claude.aiにアップロード済みなら、同じアカウントでログインしたClaude Codeにも読み込まれます。

## 使い方

記事、ブログ、note、長めのSNS投稿を書く・直すように頼むと、Claudeが必要に応じてこのskillを読み込みます。Claude Codeでは `/ai-kusami-nuki` で呼び出すこともできます。

すでにある文章を直すときは、主張・事実・数字は変えずに書き方だけを直します。具体的な材料が足りない箇所には、それらしい話を作らずに「何が足りないか」を返します。

AI判定ツールで判定されなくなることは保証しません。目指しているのは、読み手が型に気づいて読み流すのを減らすことです。

## 作った人

[Acetyl:Tech](https://acetylcholine.synapstudio.com)（株式会社SynapStudio）

## ライセンス

[MIT License](./LICENSE)
