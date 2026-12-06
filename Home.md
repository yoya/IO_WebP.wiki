# 紹介

IO_WebP は、WebP (RIFF コンテナ) のチャンク構造を解釈してダンプする PHP ライブラリです。
チャンクの一覧と、VP8 (非可逆)・VP8L (可逆)・VP8X (拡張)・ALPH (アルファ) のヘッダの値を読め、書き換えた内容を WebP に書き出せます。
バイト・ビット単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

composer でも、PHP の include_path に置いても動きます。PHP 5.4 以降と IO_Bit (3.1 以降か 4.x) が必要です。

```
% composer require yoya/io_webp
```

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_WebP.git
% cp -r IO_Bit/IO IO_WebP/IO <PHP_INCLUDE_DIR>/.
```

## できること

- RIFF ヘッダ (`RIFF`, 大きさ, `WEBP`) とチャンクの列を読む
- VP8 (非可逆): フレームの種別、バージョン、幅・高さ、拡大の指定
- VP8L (可逆): シグネチャ、幅・高さ、アルファの有無、バージョン
- VP8X (拡張): ICC・アルファ・Exif・XMP・アニメーションのフラグ、キャンバスの幅・高さ
- ALPH (アルファ): 前処理・フィルタ・圧縮の方式
- 構造のダンプ (`sample/webpdump.php`)。`-h` で RIFF ヘッダと各チャンクの元のバイト列を 16 進ダンプで添える
- 書き出し (`build()`)。上のヘッダの値を書き換えたり、チャンクを取り除いたりして WebP に戻す。大きさは計算し直し、何も変えなければ元と同じバイト列になる (`sample/webprebuild.php`)

画像のデコードはしません。ANMF の中のチャンクの値は書き換えられません。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_WebP/wiki/Design) | クラス、FileHeader と ChunkList のキー、チャンクの読み方と書き方、既知の制限 |
| [利用方](https://github.com/yoya/IO_WebP/wiki/Usage) | チャンクの一覧・画像の大きさを読む・書き換えて書き出すコード例、webpdump.php (`-h` を含む)、webprebuild.php |
| [機能](https://github.com/yoya/IO_WebP/wiki/API) | プロパティとメソッドの一覧 |
| [WebP 形式](https://github.com/yoya/IO_WebP/wiki/Format) | WebP の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_WAV](https://github.com/yoya/IO_WAV/wiki) | 同じ RIFF の形式 |
| [IO_ICC](https://github.com/yoya/IO_ICC/wiki) | ICCP チャンクに入る ICC プロファイル |
| [IO_Exif](https://github.com/yoya/IO_Exif/wiki) | EXIF チャンクに入る Exif |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

失敗すると終了コード 1 を返します。IO_Bit は vendor/ (composer install) か include_path から読みます。composer install していなければ `php -d include_path=.:../IO_Bit tests/run.php` で動かします。
