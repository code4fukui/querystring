# querystring
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

Denoのための軽量なクエリ文字列ライブラリです。

## 機能

- クエリ文字列の解析と文字列化
- クエリ文字列のデコードとエンコード
- クエリ文字列の値のエスケープとアンエスケープ

## 使用方法

`querystring`モジュールを使用するには、Denoスクリプトでインポートします:

```javascript
import { querystring } from './querystring.js';
```

次の機能を使用できます:

- `querystring.parse(str, seq = "&", eq = "=", options)`: クエリ文字列をオブジェクトに解析します。
- `querystring.decode(str, seq, eq, options)`: `querystring.parse()`の別名です。
- `querystring.stringify(obj, sep, eq, options)`: オブジェクトをクエリ文字列に変換します。
- `querystring.encode(obj, sep, eq, options)`: `querystring.stringify()`の別名です。
- `querystring.escape(str)`: URLで使用するための文字列をエンコードします。
- `querystring.unescape(str)`: URLでエンコードされた文字列をデコードします。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
