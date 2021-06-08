## そもそも　manifest.json とは
ブラウザ拡張機能の`manifest.json`では、拡張機能の名称・バージョン・アイコンなどの基本事項に加え、権限(`Permission`)の設定や、どのページのでどのスクリプトを動かすといったことを記述しているファイルです。

## サービス対応時のmanifest.jsonの記述について
これまで(v2.3.0以前)は`content_scripts`の記述がバラバラでしたが、統一することにしました。以下の優先度で記述をお願い致します。

### `content_scripts`の記述順
以下の優先度で上から順に記述してください。

1. javascriptを実装しているページ
2. iframeに対してダークモードを指定しているもの
3. サービスの優先度順（後術）

#### ① javascriptを利用しているページ
主に以下のものが当てはまります。

-  ダークモードにするための`main.js`などを指定しなければならないページ
    - 主にサービスドメイン: 例: `*://live.nicovideo.jp/*`
- ダークモードを強制解除しなければならないページ
    - クリエイター奨励プログラムの確定申告用書類出力ページなど

また、この時、ページビューの高速化を行うため、ダークモード化するページには`"run_at": "document_start"`を付与してください。
ダークモードを強制解除するページについては付与しなくて結構です。

以下、例文
```json manifest.json
{
  "matches": [
    "*://www.nicovideo.jp/*",
    "*://live.nicovideo.jp/*",
    "*://live2.nicovideo.jp/*",
    "*://site.live.nicovideo.jp/*",
    "*://commons.nicovideo.jp/*",
    "*://inform.nicovideo.jp/oshirase/*"
  ],
  "js":["js/jquery-3.5.1.min.js","js/main.js"],
  "css":["style_for/parts/header.css"],
  "run_at": "document_start"
}
```

#### ② iframeに対してダークモードを指定しているもの
主に以下のものが当てはまります。

- 公式でiframeを利用してページを実装しているもの
    - 例: ユーザーページ内生放送視聴履歴 など　

この時、以下のものを指定するようお願い致します。指定していない場合、正常に動作しません。

- `"js":["js/jquery-3.5.1.min.js","js/iframe_action.js"]`
- `"all_frames": true`

以下、例文
```json manifest.json
  {
    "matches": [
      "*://site.nicovideo.jp/userlevel/user*"
    ],
    "js":["js/jquery-3.5.1.min.js","js/iframe_action.js"],
    "css":["style_for/video/mypage/iframe/user-level.css"],
    "all_frames": true
  }
```

#### ③ サービスの優先度順
それ以下については以下の記述順で記述してください。

- 総合（総合TOPやRSSなどニコニコ全体のもの）
- 動画（ガレージ含む）
- 生放送
- コモンズ
- 実況
- その他ページ

上記以外のサービスに対応する場合は、基本、総合ヘッダーやサービス一覧ページの記述順を参考にしてください。

---

何かわからないことがあれば Twitter @nekozuki_dev まで