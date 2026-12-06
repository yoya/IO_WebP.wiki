[[Home]] > [[機能|API]]

# 機能

プロパティとメソッドの一覧です。配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_WebP

| メソッド | 内容 |
|---|---|
| `parse($webpdata)` | WebP のデータを読み、`FileHeader` と `ChunkList` を作る |
| `parseChunk($bit)` | `IO_Bit` の現在の位置からチャンクを 1 個読み、次のチャンクの位置に進める (`parse()` の中で使う) |
| `dump($opts)` | 構造を表示する。`$opts['hexdump']` が真なら、RIFF ヘッダと各チャンク (ヘッダ・中身・パディング) の元のバイト列を 16 進ダンプで添える。引数は省略できない (`array()` を渡す) |
| `build($opts = [])` | `FileHeader` と `ChunkList` から WebP を組み立てて文字列で返す。RIFF の `Size` と各チャンクの大きさは計算し直す。VP8 / VP8L / VP8X / ALPH のヘッダは値から書き、中身の残り・VP8 の開始コード・その他のチャンク・パディングは元の入力から写す。書き戻せないもの (`_offset` の無い VP8X 以外のチャンク、入力で途中で切れたチャンク、ヘッダの値より短いチャンク、4 バイトでない `Header`) は `Exception` |
| `buildChunk($idx, $chunk)` | `build()` の中でチャンクを 1 個作る |
| `getInputUI32LE($offset)` | `_webpdata` の `$offset` から 32 ビット (リトルエンディアン) を読む (元のチャンクの大きさを引くのに使う) |

| プロパティ | 内容 |
|---|---|
| `FileHeader` | RIFF ヘッダ (`FourCC`, `Size`, `Signature`) |
| `ChunkList` | チャンクの配列。各チャンクの `_offset` は入力の中での位置 |
| `_webpdata` | `parse()` に渡したデータ (`dump()` の 16 進ダンプと `build()` が使う) |

## サンプル

| スクリプト | 内容 |
|---|---|
| `sample/webpdump.php [-h] -f <file>` | `parse()` して `dump()` する。`-h` で 16 進ダンプを添える |
| `sample/webprebuild.php -f <file>` | `parse()` して `build()` した結果を標準出力に出す。`-f -` で標準入力から読む。例外のときはメッセージを標準エラーに出して終了コード 1 |
