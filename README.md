# JAXAのSkillsのデモ


JAXAさんが2026年に出した[Agent Skills](https://data.earth.jaxa.jp/api/javascript/v2.0.0/ja/docs/documents/Agent_Skills_Demo1.html)をClaude Codeに入れて、ウェブアプリを作ったよ。


## ファイル構成

```
project_root/
├── .claude/
│   └── skills/
│       └── jaxa-earth-api/       # プロジェクトレベルでSkillsを導入
├── assets/
│   └── img.png
├── japan_lst_2024.html           # Claude Codeが作成したHTMLファイル
├── .gitignore
└── README.md
```

ちなみにgithubには`.claude/...`以下のファイルはアップロードしてません。


## やったこと

1. [Agent SkillsのZIPファイル](https://data.earth.jaxa.jp/api/javascript/v2.0.0/ja/docs/media/agent-skills-demo1.zip)をダウンロードして解凍する。
1. 解凍したものをこのプロジェクトの./claude/skills/...下におく。
1. Claude Code をスタートして、「jaxa-earth-apiのスキルでは何ができますか」などと訊き以下のように返事が帰ってこればOK

<img src="./assets/img.png" width="400px">

4. そのまま、「2024年の日本の地表面温度の月次変化を調べたい,これってウェブアプリでできるだろうか？」と適当に質問したら、
1分30秒くらいで答えが帰ってきた。