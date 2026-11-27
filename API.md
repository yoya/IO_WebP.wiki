[[Home]] > [[機能|API]]

# 機能

プロパティとメソッドの一覧です。配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_WebP

| メソッド | 内容 |
|---|---|
| `parse($webpdata)` | WebP のデータを読み、`FileHeader` と `ChunkList` を作る |
| `parseChunk($bit)` | `IO_Bit` の現在の位置からチャンクを 1 個読み、次のチャンクの位置に進める (`parse()` の中で使う) |
| `dump($opts)` | 構造を表示する。`$opts` は見ないが、引数は省略できない (`array()` を渡す) |

| プロパティ | 内容 |
|---|---|
| `FileHeader` | RIFF ヘッダ (`FourCC`, `Size`, `Signature`) |
| `ChunkList` | チャンクの配列 |
| `_webpdata` | `parse()` に渡したデータ |
