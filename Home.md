# niconico Darkmode Wiki

開発方法とかをまとめてます。

![](https://github.com/AyumuNekozuki/niconico-darkmode/raw/master/lib/ss/ss1.png)

## 開発への参加方法
### 環境構築(Chrome)
1. 最新のリポジトリをDL
2. dockerとdocker-composeの実行環境を用意
3. [拡張機能の管理](chrome://extensions/)からデベロッパーモードを有効化
4. gitのルートディレクトリで`docker-compose up [-d]`を実行しコンパイルを実行
5. `dest`を読み込み編集

### 環境構築(Firefox)
1. 最新のリポジトリをDL
2. dockerとdocker-composeの実行環境を用意
3. [デバッグメニュー](about:debugging#/runtime/this-firefox)へ移動
4. gitのルートディレクトリで`docker-compose up [-d]`を実行しコンパイルを実行
5. `dest`を読み込み編集