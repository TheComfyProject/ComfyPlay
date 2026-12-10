<div align="center">

# ComfyPlay

[English](README.md) · **日本語**

**4つのゲーム、それぞれ1つのHTMLファイル。**

ComfyCards、DrawTogether、ComfyReversi、ComfyWord。アカウント不要、インストール不要、
サーバー不要。ファイルを開けば、CPU対戦、同じ画面での対戦、
部屋コードを使ったP2P対戦で遊べます。

[![Version](https://img.shields.io/badge/version-v1.3--public-blue)](https://github.com/TheComfyProject/ComfyPlay/releases/tag/v1.3-public)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyPlay/)

### [オンラインで試す](https://thecomfyproject.github.io/ComfyPlay/) &nbsp;·&nbsp; [リリースをダウンロード](https://github.com/TheComfyProject/ComfyPlay/releases/latest)

</div>

## ゲーム一覧

| ゲーム | 内容 | プレイ |
|---|---|---|
| **ComfyCards** | テンポの速い4人用カードゲーム。色か数字を合わせ、ドローカードを重ね、Last Cardを宣言します。 | [ComfyCards.html](ComfyCards.html) |
| **DrawTogether** | 共有お絵描きボード。1つのキャンバスに、みんなでリアルタイムに描きます。 | [DrawTogether.html](DrawTogether.html) |
| **ComfyReversi** | CPU対戦、同じ画面での2人対戦、オンライン対戦ができるリバーシ。 | [ComfyReversi.html](ComfyReversi.html) |
| **ComfyWord** | 5文字の英単語を6回以内に当てるゲーム。 | [ComfyWord.html](ComfyWord.html) |

### ComfyCards

![ComfyCards](docs/screenshots/comfycards.png)

- **4つのモード**: Quick Match、Wild Arena、2v2チーム戦、P2Pルーム
- **ハウスルール**: ドローのスタッキング、7-0の交換と回転、ジャンプイン、ブリッツタイマー
- **進行要素**: プレイでコインとトロフィーを獲得し、テーブルのテーマに使えます
- **オンラインでも手札は非公開**: 各プレイヤーが受け取るのは自分のカードだけです

### DrawTogether

![DrawTogether](docs/screenshots/drawtogether.png)

- **共有キャンバス**: 部屋の全員が同じボードに、ライブで描きます
- **部屋コードとパスワード**: 参加は6文字のコード、パスワードは任意
- **ツール**: 色、カスタムカラー、消しゴム、元に戻す、ダークボード、PNG保存
- **ホスト管理**: ホストが部屋と描画を管理できます

### ComfyReversi

![ComfyReversi](docs/screenshots/comfyreversi.png)

- **3つの遊び方**: CPU対戦、同じ画面でのローカル2人対戦、P2Pオンライン
- **部屋コードとパスワード**: 参加は6文字のコード、パスワードは任意
- **ゲーム内チャット**: ボードの横でクイックリアクションとメッセージ
- **手の検証**: オンラインの手は信頼せず、検証してから受け付けます

### ComfyWord

![ComfyWord](docs/screenshots/comfyword.png)

- **大きな単語リスト**: 答え候補3,443語、入力可能単語8,645語
- **ハードモード**: 明かされたヒントを次の推測で必ず使います
- **統計**: プレイ数、勝率、連勝、推測回数の分布
- **結果共有**: ネタバレなしの絵文字グリッドをコピーできます

## v1.3-publicの更新内容

- **ComfyWord:** 4つ目のゲームを追加しました。5文字の英単語を6回以内に当てるゲームで、ハードモード、統計、テーマ、結果共有に対応します。単語リストはENABLE（パブリックドメイン）とSCOWL由来で、完全な通知はComfyWord.htmlに埋め込まれています。

## v1.2-publicの更新内容

- **ComfyCards:** +4チャレンジ表示、スコアボードの手札枚数、2v2の味方によるキャッチ、終了後の操作、二重報酬、タイマーの競合、手札ソートを修正しました。
- **DrawTogether:** 消しゴム幅の不一致、切断中に描いた線、幽霊線、Redoの上限処理、壊れた保存鍵で部屋が使えなくなる問題を修正しました。
- **ComfyReversi:** 部屋パスワードを平文送信からチャレンジレスポンス方式に変更しました。旧バージョンでは、このバージョンがホストするパスワード付き部屋に参加できません。

## オンライン対戦の仕組み

オンラインルームはP2Pで、PeerJSのシグナリングを使ってブラウザ同士を
直接接続します。ゲームサーバーもアカウントもありません。6文字の部屋コードを
一緒に遊びたい人に共有し、部屋を非公開にしたい場合はパスワードを設定してください。

知っておいてほしいこと:

- **オンラインルームにはインターネットが必要です**。シグナリング接続のためです。
  CPU対戦とローカル対戦は完全オフラインで動きます。
- **IPアドレスは部屋の他のプレイヤーに見えます**。直接のP2P接続では
  どれも同じです。コードは信頼できる人にだけ共有してください。
- **ホストのブラウザが部屋を動かします**。ホストが離脱すると部屋は終了します。

## 始め方

### 方法1: オンラインで遊ぶ

[ライブデモ](https://thecomfyproject.github.io/ComfyPlay/)を開いて、
ゲームを選んでください。

### 方法2: ダウンロードしてローカルで遊ぶ

リリースをダウンロードして解凍し、4つのHTMLファイルのどれかをブラウザで
開いてください。各ファイルは自己完結していて、CPU対戦とローカル対戦は
オフラインで動きます。

## アップデート

起動時にこのリポジトリの `version.json` を確認します。新しいバージョンがあれば、リリースへのリンク付きで通知が表示されます。オフライン時や確認に失敗した場合は、アップデートを確認できない旨が表示されます。どちらの場合もアプリ自体はそのまま使えます。取得するのはバージョンファイルだけで、ユーザーデータは送信されません。

## プライバシー

どこにもアップロードされません。プロフィール、コイン、設定、描画、単語ゲームの統計は
ブラウザのローカルストレージに残ります。オンライン対戦は上記の通り
ブラウザ同士を直接接続します。

## ライセンス

MIT。[LICENSE](LICENSE)をご覧ください。
