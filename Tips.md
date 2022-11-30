# VSCode
## Restart Server
`Ctrl + Shift + P`で出てくるコマンドで言語周りのサーバーを再起動できる。  
コード補完関係の設定を変更した後、適用されない場合は試してみること。

![restart_server](https://user-images.githubusercontent.com/7401408/204092788-3ad73fb7-fd98-44ca-80f7-a427c2879916.png)

# JavaScript
- [JavaScript の Array.some と Array.includes の使い分け、値・参照型の動作の違い](https://qiita.com/Nossa/items/4a425e57ec4b7eedb7cb#:~:text=includes%20%E3%81%AF%E7%89%B9%E5%AE%9A%E3%81%AE%E8%A6%81%E7%B4%A0,Copied!&text=some%20%E3%81%AF%E9%85%8D%E5%88%97%E3%81%AE%E5%B0%91%E3%81%AA%E3%81%8F%E3%81%A8%E3%82%82,true%20%2F%20false%20%E3%81%A7%E8%BF%94%E3%81%97%E3%81%BE%E3%81%99%E3%80%82)
- [Map - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)

# TypeScript
- [オプショナルチェーン (optional chaining)](https://typescriptbook.jp/reference/values-types-variables/object/optional-chaining)

## 型定義
自作のものはグローバルに読み込ませるより、必要な時にだけ読み込ませる方が良い。
- [TypeScriptでグローバルな型定義ファイルを用意する](https://zenn.dev/fagai/articles/7f76a3b3b5a415)
- [自作の型定義ファイルに ".d.ts" と付けない方がいい](https://techlab.q-co.jp/articles/category/TypeScript/)

# Vite
公式：https://ja.vitejs.dev/guide/
- [Vite 環境で index.html から環境変数を参照する](https://dev.classmethod.jp/articles/vite-index-html-read-env-variables/)
- [Viteの中で環境変数の使用](https://zenn.dev/pyhrinezumi/articles/5d4de84af2c110)
- [Vite ＋ React + TypeScript で 環境変数ファイルを作成する](https://zenn.dev/longbridge/articles/575190b038f805)

# React
公式：https://ja.reactjs.org/docs/hello-world.html

- [React:関数コンポーネントとクラスコンポーネントの違い](https://www.twilio.com/blog/react-choose-functional-components-jp)
- [Vite + React で path alias を使いたい！](https://chaika.hatenablog.com/entry/2022/05/14/083000)
- [create-react-appで作成したプロジェクトにimportのaliasを設定する](https://zukucode.com/2021/06/react-create-app-import-alias.html)
- [react-helmetでサイトにHeadタグをつける](https://zenn.dev/mgmgshake/articles/83d6865486c331)
- [react-helmetを設定したらWarning: Using UNSAFE_componentWillMount in strict mode is not recommended and may indicate bugs in your code.と怒られた](https://qiita.com/akifumii/items/5779955e2227eeca0a9b)
- [2022年版：OGPの正しい設定方法まとめ。確認方法や画像サイズも](https://webdesign-trends.net/entry/12993)

## faviconとOG画像の画像形式について
faviconはSVGを使う。OG画像はJPG, PNG, WEBP, GIFのいずれかを使う（SVGはサポート外）

# Highcharts
公式：https://www.highcharts.com/docs/chart-concepts/understanding-highcharts

- [highcharts Y軸タイトルを上部に水平に記述する](http://norinoritakanori.blog90.fc2.com/blog-entry-520.html?sp)
- [Highchartsメモ](https://ryotah.hatenablog.com/entry/2017/07/23/103019)

# GitHub Actions
公式：https://docs.github.com/ja/actions

- [カスタムワークフローで GitHub Pages デプロイが可能に](https://developer.mamezou-tech.com/blogs/2022/09/08/github-pages-new-deploy-method/)
- [GitHub Actions のトリガーで任意のファイルやフォルダーを指定する・除外する (Paths フィルター)](https://blog.beachside.dev/entry/2022/04/19/191500)
- [github actionsのartifactsを使ってuploadしたファイルを別jobで呼び出す](https://zenn.dev/jordan/articles/b6c1e905adab31)

## if文
- [ifelseやswitch文のようにGitHub Actionsのステップの実行を制御したい](https://budougumi0617.github.io/2020/11/21/execute_steps_with_iflese_in_github_actions/)
- [[GitHub Actions] branch conditional](https://github.com/orgs/community/discussions/26349)（if分岐でブランチを条件にする場合の記述について）

## Secrets
機密性の高い環境変数を設定する場合
- [[便利] GitHub ActionsのSecretの使い所と使い方](https://tech-aru.com/githubactions_secret_use/)