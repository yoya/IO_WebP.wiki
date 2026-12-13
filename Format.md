[[Home]] > [[WebP 形式|Format]]

# WebP 形式

WebP ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_WebP で読みたい人は「レベル 3」から読んでください。
IO_WebP での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | WebP を使ったことがある人 | WebP とは何か、3 つの形 |
| 2. 基礎 | バイナリを読んでみたい人 | RIFF とチャンク、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | チャンク種別の全一覧、VP8X, ALPH, ANIM, ANMF のフィールド、VP8 と VP8L のヘッダのビット、VP8L の変換と予測モード、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | チャンクの順序、アニメーションの合成、版の歴史、落とし穴、安全と CVE、道具、うんちく |

例に使うファイルは、16x16 の単色の画像を libwebp 1.6.0 の `cwebp` と `gif2webp` で変換したものです。

| ファイル | 作り方 | 大きさ |
|---|---|---|
| `lossy.webp` | `cwebp -q 80 rgb.png` (赤一色) | 68 バイト |
| `lossless.webp` | `cwebp -lossless rgb.png` | 36 バイト |
| `alpha.webp` | `cwebp -q 80 alpha.png` (半透明の青) | 102 バイト |
| `anim.webp` | `gif2webp -lossy anim.gif` (赤と青の 2 コマ、0.5 秒ずつ) | 200 バイト |

# レベル 1: 入門

## WebP とは

WebP は、Google が 2010 年に発表した画像の形式です。Web の画像を JPEG や PNG より小さくすることを目的にしています。

- **非可逆圧縮**は、動画の形式 VP8 の 1 コマ (キーフレーム) の符号化をそのまま使います。JPEG の代わりです。
- **可逆圧縮** (VP8L) は WebP のために作られた方式です。PNG の代わりです。
- アルファ (透明度)、アニメーション、ICC プロファイル、Exif、XMP も入れられます。GIF の代わりにもなります。
- 2024 年に RFC 9649 として仕様がまとめられました。

## 3 つの形

WebP は、RIFF という入れ物 (WAV や AVI と同じもの) に、画像データのチャンクを入れたものです。中に入るものによって 3 つの形があります。

![WebP ファイルの 3 つの形](https://raw.githubusercontent.com/wiki/yoya/IO_WebP/images/webp-overview.svg)

1. **単純 (非可逆)**: `VP8 ` のチャンクが 1 つだけ。
2. **単純 (可逆)**: `VP8L` のチャンクが 1 つだけ。
3. **拡張**: 先頭に `VP8X` のチャンクがあり、何が入っているかをフラグで示します。アルファ付きの非可逆、アニメーション、メタデータ付きはこの形です。

# レベル 2: 基礎

## RIFF ヘッダ

ファイルの先頭 12 バイトは次の形です。

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 4 | `RIFF` |
| 4 | 4 | 大きさ (この後ろ、8 バイト目からファイルの終わりまで) |
| 8 | 4 | `WEBP` |

## チャンク

その後は、チャンクの並びです。

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 4 | 種類 (FourCC)。4 文字の ASCII |
| 4 | 4 | 中身の大きさ (n) |
| 8 | n | 中身 |
| 8 + n | 0 か 1 | n が奇数なら、0 のバイトを 1 つ足す (パディング) |

チャンクの大きさにパディングは含みません。次のチャンクは 8 + n を偶数に切り上げた位置から始まります。
`VP8 ` の種類は、`VP8` の後に空白 (0x20) を付けた 4 文字です。

## 数はリトルエンディアン

RIFF と WebP のチャンクの数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば `3c 00 00 00` は 60 です。
WebP では 3 バイトの数 (24 ビット) もよく使います。

## 実際のバイト列

`lossy.webp` を `xxd` で見ると、こうなっています。

```
00000000: 5249 4646 3c00 0000 5745 4250 5650 3820  RIFF<...WEBPVP8 
00000010: 3000 0000 d001 009d 012a 1000 1000 0140  0........*.....@
00000020: 2625 a002 74ba 01f8 0003 b000 fef2 eb7f  &%..t...........
00000030: fcd8 15cd 73ef f7ff d2e0 fd2e 0fd2 e0ff  ....s...........
00000040: d290 0000                                ....
```

- 0 バイト目から `RIFF`、大きさ `3c 00 00 00` (60 = 68 - 8)、`WEBP`。
- 12 バイト目から `VP8 ` のチャンク。大きさ `30 00 00 00` (48)。
- 20 バイト目からが VP8 のデータで、`9d 01 2a` は VP8 のキーフレームの開始コードです (レベル 3)。

`alpha.webp` は拡張の形です。

```
00000000: 5249 4646 5e00 0000 5745 4250 5650 3858  RIFF^...WEBPVP8X
00000010: 0a00 0000 1000 0000 0f00 000f 0000 414c  ..............AL
00000020: 5048 0a00 0000 0107 50c0 8808 4444 ff03  PH......P...DD..
00000030: 5650 3820 2e00 0000 9001 009d 012a 1000  VP8 .........*..
```

`VP8X` (大きさ 10)、`ALPH` (大きさ 10)、`VP8 ` (大きさ 46) の順に並んでいます。

## IO_WebP で見る

`sample/webpdump.php` は、チャンクの並びと、主なチャンクのヘッダの値を表示します ([[利用方|Usage]])。

```
% php sample/webpdump.php -f alpha.webp
FourCC:RIFF Size:94 Signature:WEBP
Header:VP8X TagSize:10
    I(icc):0 L(alpha):1 E(exif):0 X(xmp):0 A(anim):0
    image_width:16 image_height:16
Header:ALPH TagSize:10
    P(process):0 F(filter):0 C(compress):1
    (alpha bitstream)
Header:VP8  TagSize:46
    key_frame:0 version:0 show_frame:1 first_part_size:12
    width:16 horizontal_scale:0 height:16 vertical_scale:0
```

```
% php sample/webpdump.php -f lossless.webp
FourCC:RIFF Size:28 Signature:WEBP
Header:VP8L TagSize:15
 signature:0x2f image_width:16 image_height:16
```

`TagSize` はチャンクの中身の大きさです。

# レベル 3: 詳細

## チャンク種別の全一覧

RFC 9649 で定義されたチャンクは、RIFF ヘッダを除いて 10 種類です。FourCC は 4 文字の ASCII を並べたもので、仕様はこれをリトルエンディアンの 32 ビット整数とみなします (下の「整数」の列)。大文字と小文字は区別します。

![チャンクの種類と入れ子](https://raw.githubusercontent.com/wiki/yoya/IO_WebP/images/webp-chunk-types.svg)

| FourCC | バイト列 | 整数 | 中身 | 個数・位置 | IO_WebP |
|---|---|---|---|---|---|
| `RIFF` + `WEBP` | `52 49 46 46` / `57 45 42 50` | `0x46464952` / `0x50424557` | ファイルのヘッダ。大きさ (4) を挟む | 先頭に 1 つ | `FileHeader`。中身は確かめない |
| `VP8 ` | `56 50 38 20` | `0x20385056` | VP8 のキーフレーム (RFC 6386) | 単純な形で 1 つ、または拡張の形の画像データ | ヘッダの 10 バイトを値に直す |
| `VP8L` | `56 50 38 4c` | `0x4c385056` | 可逆のビットストリーム | 単純な形で 1 つ、または拡張の形の画像データ | ヘッダの 5 バイトを値に直す |
| `VP8X` | `56 50 38 58` | `0x58385056` | フラグとキャンバスの大きさ (10 バイト) | 拡張の形の先頭に 1 つ | 値に直す |
| `ALPH` | `41 4c 50 48` | `0x48504c41` | 1 バイトのヘッダとアルファのデータ | フレームごとに 0〜1。`VP8 ` の直前。`VP8L` のフレームには置かない (SHOULD NOT) | ヘッダの 1 バイトを値に直す |
| `ANIM` | `41 4e 49 4d` | `0x4d494e41` | 背景色 (4)、ループ回数 (2) | フラグ A が 1 なら必須で 1 つ。フラグが 0 なら無視する | 種類と大きさだけ |
| `ANMF` | `41 4e 4d 46` | `0x464d4e41` | 位置・大きさ・表示時間・フラグ (16 バイト) と、中のチャンク | フレームの数だけ、表示順に | 種類と大きさだけ (中に入らない) |
| `ICCP` | `49 43 43 50` | `0x50434349` | ICC プロファイル | 0〜1 (2 つ目以降は無視してよい)。画像データより前 | 種類と大きさだけ |
| `EXIF` | `45 58 49 46` | `0x46495845` | Exif | 0〜1 (同上)。順序の制約なし | 種類と大きさだけ |
| `XMP ` | `58 4d 50 20` | `0x20504d58` | XMP | 0〜1 (同上)。順序の制約なし | 種類と大きさだけ |
| ほかの FourCC | | | 未知のチャンク (unknown chunk) | ファイルの最後か ANMF の最後に置ける。読む側は無視し、書く側は元の順で残す | 種類と大きさだけ |

`VP8 ` と `XMP ` の 4 文字目は空白 (0x20) です。

libwebp の `mux.h` には、ANMF と ALPH の間に `WEBP_CHUNK_DEPRECATED` (コメントは「FRGM から廃止」) という欠番が残っています。FRGM は初期の実験的な「フラグメント」のチャンクで、libwebp の更新履歴には、実験的なフラグメント関係の項目を demux から外したと書かれています。RFC 9649 には載っていません。

`tests/data/meta.webp` は、キャンバスの幅を 24 ビットの上限 (16777216) にし、ICCP・EXIF・XMP と、未知のチャンク `ABCD` (大きさ 0) を入れたファイルです。

```
% php sample/webpdump.php -f tests/data/meta.webp
FourCC:RIFF Size:84 Signature:WEBP
Header:VP8X TagSize:10
    I(icc):1 L(alpha):0 E(exif):1 X(xmp):1 A(anim):0
    image_width:16777216 image_height:1
Header:ICCP TagSize:5

Header:VP8L TagSize:8
 signature:0x2f image_width:16384 image_height:16384
Header:EXIF TagSize:3

Header:XMP  TagSize:4

Header:ABCD TagSize:0

```

ICCP (5 バイト) と EXIF (3 バイト) は奇数の大きさなので、後ろにパディングの `00` が付きます。

## VP8X (拡張の形の先頭)

![VP8X チャンク](https://raw.githubusercontent.com/wiki/yoya/IO_WebP/images/webp-vp8x.svg)

| 位置 | 大きさ | 内容 | IO_WebP のキー |
|---|---|---|---|
| 0 | 1 | フラグ (上の図) | `Rsv` `I` `L` `E` `X` `A` `R` |
| 1 | 3 | 予約 (0) | `Reserved` |
| 4 | 3 | キャンバスの幅 - 1 | `image_width` (1 を足した値) |
| 7 | 3 | キャンバスの高さ - 1 | `image_height` (1 を足した値) |

キャンバスの幅 × 高さは 2^32 - 1 以下でなければなりません。

## ALPH (アルファ)

非可逆 (VP8) の画像に付けるアルファです。可逆 (VP8L) はアルファを自分で持てるので、VP8L と一緒に ALPH を置くべきではない (SHOULD NOT) とされています。
中身の先頭 1 バイトがヘッダで、その後がアルファのデータです。

| ビット (上位から) | 名前 | 内容 | IO_WebP のキー |
|---|---|---|---|
| 7〜6 | Rsv | 予約 (0) | `Rsv` |
| 5〜4 | P | 前処理。0: なし、1: 段階を減らした | `P` |
| 3〜2 | F | フィルタ。0: なし、1: 横、2: 縦、3: 勾配 | `F` |
| 1〜0 | C | 圧縮。0: なし (1 画素 1 バイト)、1: 可逆 (VP8L の形、ヘッダ無し) | `C` |

`alpha.webp` のヘッダは `01` で、可逆で圧縮しています。

- フィルタの予測値は、F = 0 なら 0、1 なら左 (A)、2 なら上 (B)、3 なら clip(A + B - C) です (C は左上)。復元した値は (予測値 + 値) mod 256 です。
- 左上 (0, 0) の予測値は 0 です。横と勾配のフィルタでは、左端の画素は 1 つ上の画素から、縦と勾配のフィルタでは、上端の画素は 1 つ左の画素から予測します。
- C = 1 のとき、アルファは VP8L の画像ストリームとして入り、大きさのヘッダはありません (大きさはほかから分かるので、重ねて持つと誤りのもとになる、という理由)。復号した ARGB の緑 (G) のチャンネルがアルファの値です。VP8L では緑だけに使える変換 (緑を引く変換など) があり、圧縮に有利だからです。
- C = 0 のときは、幅 × 高さのバイトが走査順にそのまま並びます。
- P は情報のためのビットで、デコーダが使わなくてもかまいません。

`tests/data/alpha.webp` の ALPH は `P:1 F:2 C:1` (ヘッダ `19`) です。

## ANIM と ANMF (アニメーション)

VP8X のフラグ A が 1 のとき、ANIM が 1 つと、コマごとに ANMF が並びます。

ANIM の中身 (6 バイト)

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 4 | 背景色 (青・緑・赤・アルファの順の 4 バイト) |
| 4 | 2 | ループ回数。0 は無限 |

ANMF の中身

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 3 | X 位置 / 2 |
| 3 | 3 | Y 位置 / 2 |
| 6 | 3 | 幅 - 1 |
| 9 | 3 | 高さ - 1 |
| 12 | 3 | 表示時間 (ミリ秒) |
| 15 | 1 | 上位 6 ビットは予約。ビット 1 は B (0: アルファで重ねる、1: 上書き)、ビット 0 は D (0: そのまま、1: 背景色で消す) |
| 16 | | コマの画像: ALPH (あれば) と VP8 か VP8L のチャンク |

ANMF は、中にチャンクを入れる入れ子のチャンクです。中のチャンクも RIFF の決まりどおり、奇数の大きさならパディングが付きます。
コマの位置は 2 で割って入れるので、奇数の位置には置けません。

- 背景色はヒントで、ビューアが使わなくてもかまいません。背景色のアルファは、VP8X のフラグ L が 0 でも不透明でなくてよいとされています。
- ループ回数は「アニメーションを何回繰り返すか」で、合成の手順の説明では 0 でない値 N のとき繰り返しは N - 1 回 (全体で N 回の再生)、0 は無限です。
- 表示時間は 1 ミリ秒単位です。0 (や 10 以下) の扱いは実装に任されていて、多くのツールやブラウザは GIF と同じような下限を設けている、と RFC にあります。
- B (blend) が 0 のときのアルファ合成は、乗算済みでない (not premultiplied) RGBA で次の式です。合成後のアルファが 0 なら RGB も 0 にします。RFC は、色プロファイル (無ければ sRGB) を考慮して線形の色空間で合成するのが望ましい (SHOULD) としています。

```
blend.A   = src.A + dst.A * (1 - src.A / 255)
blend.RGB = (src.RGB * src.A + dst.RGB * dst.A * (1 - src.A / 255)) / blend.A
```

![アニメーションの合成の手順](https://raw.githubusercontent.com/wiki/yoya/IO_WebP/images/webp-anim-assembly.svg)

IO_WebP は ANIM と ANMF の中を読みません。種類と大きさだけを表示します。

```
% php sample/webpdump.php -f anim.webp
FourCC:RIFF Size:192 Signature:WEBP
Header:VP8X TagSize:10
    I(icc):0 L(alpha):0 E(exif):0 X(xmp):0 A(anim):1
    image_width:16 image_height:16
Header:ANIM TagSize:6

Header:ANMF TagSize:72

Header:ANMF TagSize:68

```

## そのほかのチャンク

| 種類 | 内容 |
|---|---|
| `ICCP` | ICC プロファイル (VP8X のフラグ I) |
| `EXIF` | Exif (TIFF の形。[IO_TIFF の Format](https://github.com/yoya/IO_TIFF/wiki/Format)) (フラグ E) |
| `XMP ` | XMP (フラグ X) |

## VP8 と VP8L のヘッダ

画像データの先頭には、画像の大きさなどが入っています。

![VP8 と VP8L の先頭](https://raw.githubusercontent.com/wiki/yoya/IO_WebP/images/webp-bitstream.svg)

VP8 (RFC 6386 のキーフレーム)

| 位置 | 大きさ | 内容 | IO_WebP のキー |
|---|---|---|---|
| 0 | ビット 0 | フレームの種別。0 がキーフレーム | `key_frame` |
| 0 | ビット 1〜3 | 版 | `version` |
| 0 | ビット 4 | 表示するか | `show_frame` |
| 0 | ビット 5〜23 | 最初のパーティションの大きさ | `first_part_size` |
| 3 | 3 | 開始コード `9d 01 2a` | |
| 6 | 2 | 下位 14 ビットが幅、上位 2 ビットが拡大の指定 | `width`, `horizontal_scale` |
| 8 | 2 | 下位 14 ビットが高さ、上位 2 ビットが拡大の指定 | `height`, `vertical_scale` |

`key_frame` は名前に反して、0 のときがキーフレームです。WebP の画像はキーフレームなので、普通は 0 です。

版 (version) は RFC 6386 で次のように決められています。参照実装はこれで再構成フィルタとループフィルタを切り替えますが、RFC は、ループフィルタについてはデコードに影響しない (効くのはフレームヘッダの設定だけ) と書いています。

| 版 | 再構成フィルタ | ループフィルタ |
|---|---|---|
| 0 | バイキュービック | 通常 |
| 1 | バイリニア | 簡易 |
| 2 | バイリニア | なし |
| 3 | なし | なし |
| 4〜7 | 予約 | |

拡大の指定 (horizontal_scale, vertical_scale) は、0 が拡大なし、1 が 5/4 倍、2 が 5/3 倍、3 が 2 倍です。デコード結果の大きさは変えず、表示するときの拡大の方法は自由です。`tests/data/alpha.webp` の VP8 は `version:1`、`horizontal_scale:3`、`vertical_scale:1` にしてあります。

VP8L (可逆)

| 位置 | 大きさ | 内容 | IO_WebP のキー |
|---|---|---|---|
| 0 | 1 | シグネチャ `2f` | `signature` |
| 1 | 14 ビット | 幅 - 1 | `image_width` (1 を足した値) |
| | 14 ビット | 高さ - 1 | `image_height` (1 を足した値) |
| | 1 ビット | アルファを使っているか (ヒント) | `alpha_is_used` |
| | 3 ビット | 版 (0 でなければならない) | `version_number` |

VP8L のビットは、バイトの下位ビットから順に読みます。この後に、変換・色キャッシュ・ハフマン符号などの画像データが続きます。
alpha_is_used はヒントで、デコードに影響させてはいけません (SHOULD NOT)。版が 0 以外なら誤りとして扱います (MUST)。

## VP8L の中身

![VP8L のデコードの流れ](https://raw.githubusercontent.com/wiki/yoya/IO_WebP/images/webp-vp8l.svg)

ヘッダの後は、1 ビットの「変換あり」と 2 ビットの変換の種類の組が繰り返され、`0` のビットで変換の並びが終わります。各変換は 1 回までしか使えません。デコードでは、書かれた順と逆の順に変換を戻します。

| 値 | 変換 | 中身 |
|---|---|---|
| 0 | PREDICTOR_TRANSFORM | ブロックごとに 14 種類の予測モードから選び、予測との差を持つ |
| 1 | COLOR_TRANSFORM | ブロックごとに、緑から赤・青を、赤から青を予測する係数を持つ |
| 2 | SUBTRACT_GREEN_TRANSFORM | 赤と青から緑を引く。データを持たない |
| 3 | COLOR_INDEXING_TRANSFORM | パレット (最大 256 色)。色数が 16 以下なら 2・4・8 個の画素を 1 つにまとめる。パレットの範囲外の番号は透明な黒 (`0x00000000`) にする (SHOULD) |

予測モード (L は左、T は上、TR は右上、TL は左上の画素)

| モード | 予測値 | モード | 予測値 |
|---|---|---|---|
| 0 | `0xff000000` (不透明の黒) | 7 | Average2(L, T) |
| 1 | L | 8 | Average2(TL, T) |
| 2 | T | 9 | Average2(T, TR) |
| 3 | TR | 10 | Average2(Average2(L, TL), Average2(T, TR)) |
| 4 | TL | 11 | Select(L, T, TL) |
| 5 | Average2(Average2(L, TR), T) | 12 | ClampAddSubtractFull(L, T, TL) |
| 6 | Average2(L, TL) | 13 | ClampAddSubtractHalf(Average2(L, T), TL) |

- 画像の左上の画素の予測値は `0xff000000`、上端の行は L、左端の列は T と、モードにかかわらず決まっています。
- 右端の列の画素の TR は、画像の外ではなく、同じ行の左端の画素を使います。
- 色キャッシュの大きさは 2^color_cache_code_bits で、color_cache_code_bits は 1〜11 です。それ以外の値は壊れたビットストリームです。キャッシュの位置は `(0x1e35a7bd * color) >> (32 - bits)` で求め、衝突は解決しません。
- 緑のチャンネルの符号の種類は 256 + 24 + 色キャッシュの大きさです。256 未満は緑の値、256〜279 は LZ77 の長さ (24 種類)、280 以上は色キャッシュの番号です。距離の符号は 40 種類です。
- LZ77 の距離の符号 1〜120 は特別で、現在の画素の近く (上 7 行の左 8 〜右 7 の 112 画素と、同じ行の左 8 画素) を指します。121 以上は走査順の距離 + 120 です。

## 特別な値と決まり

| 項目 | 決まり |
|---|---|
| RIFF の大きさ | 8 バイト目からの大きさ。最大は 2^32 - 10 で、ファイル全体は最大 4 GiB - 2 バイト。チャンクの大きさはどれも偶数なので、RIFF の大きさも偶数 |
| RIFF の後ろ | 大きさの後にデータを置かない (SHOULD NOT)。読む側は無視して読んでもよい (MAY) |
| パディング | 奇数の大きさのチャンクの後の 1 バイトで、0 でなければならない (RIFF との適合のため) |
| 単純な形の大きさ | VP8 か VP8L のヘッダの幅・高さを、キャンバスの大きさとみなす |
| VP8X の大きさ | RFC は将来フィールドが増えたら無視せよとするが、libwebp のデコーダは大きさが 10 でなければ誤りにする |
| キャンバスの面積 | 幅 × 高さは 2^32 - 1 以下。libwebp は 2^32 以上を誤りにする |
| 予約のビット | 0 で書き、読む側は無視する (VP8X の Rsv・R・24 ビットの予約、ANMF のフラグの上位 6 ビット、ALPH の Rsv) |
| VP8 の開始コード | `9d 01 2a`。キーフレームの 3 バイトのフレームタグの後 |
| VP8L のシグネチャ | `2f`。IO_WebP は違う値でも警告を出して読み進める (`tests/data/badsig.webp`) |
| ICCP が無いとき | sRGB とみなす (SHOULD) |
| VP8 の色変換 | Y'CbCr から RGB へは Recommendation 601 を使う (SHOULD) |
| libwebp の上限 | `MAX_CANVAS_SIZE` 2^24、`MAX_LOOP_COUNT` 2^16、`MAX_DURATION` 2^24、`MAX_POSITION_OFFSET` 2^24 (`format_constants.h`) |

# レベル 4: 実務

## 大きさはどこを見るか

- 拡張の形なら VP8X のキャンバスの大きさを使います。
- 単純な形なら VP8 か VP8L のヘッダの大きさを使います。

## チャンクの順序

拡張の形では、画像を組み立てるのに使うチャンクを次の順に置きます。

`VP8X` → `ICCP` → `ANIM` → `ANMF` (アニメーションのとき) または `ALPH` → `VP8 ` / `VP8L` (静止画のとき)

`EXIF` と `XMP `、知らないチャンクは、どこにあってもよいことになっています。順序が違うファイルは、読む側が失敗とするべき (SHOULD) とされています。
画像を組み立てるのに要るチャンクを先に置くのは、全部を受け取る前にデコードを始められるようにするため、と RFC は理由を書いています。

## 版の歴史

| 時期 | できごと |
|---|---|
| 2010 年 9 月 30 日 | libwebp の最初の版。軽量のデコーダだけ |
| 2011 年 2 月 23 日 | 0.1。エンコーダが付いた |
| 2012 年 7 月 19 日 | 0.1.99 (0.2.0 の先行版)。アルファと可逆 (VP8L) のエンコーダ・デコーダ |
| 2013 年 3 月 20 日 | 0.3.0。色プロファイル、メタデータ (XMP / EXIF)、アニメーションのコンテナの仕様が確定。`gif2webp` を追加 |
| 2013 年 12 月 19 日 | 0.4.0。アニメーションに合成方法 (blending method) を追加 |
| 2018 年 4 月 2 日 | 1.0.0。`gif2webp` などの表示時間 10 ms 以下の扱いを、ブラウザに合わせて変更 |
| 2023 年 9 月 13 日 | 1.3.2。可逆のデコーダの CVE-2023-4863 を修正 |
| 2024 年 11 月 | RFC 9649 |

可逆とアニメーションは後から足されたので、古い読み手はこれらを読めないことがある、と RFC 9649 の相互運用性の節にあります。

## よくある落とし穴

- **RIFF の大きさ**: 大きさの欄はファイル全体の大きさから 8 を引いた値です。ファイルの後ろに余分なデータがあっても、読む側は無視してよいことになっています。
- **パディング**: 奇数の大きさのチャンクの後の 1 バイトを忘れると、次のチャンクの位置がずれます。
- **大きさの上限**: VP8 と VP8L の幅・高さは 14 ビットなので、16383 (VP8) や 16384 (VP8L) までです。キャンバスは 24 ビットなので、もっと大きく書けます。
- **アルファと色**: 非可逆の WebP で半透明の部分の色は、エンコーダが変えてしまうことがあります (`cwebp -exact` で残せます)。
- **対応状況**: 古いブラウザや画像ソフトは、拡張の形やアニメーションを読めないことがあります。

## 安全

- **libwebp の脆弱性**: 2023 年に、可逆 (VP8L) のハフマン表を作る処理のヒープオーバーフロー (CVE-2023-4863) が攻撃に使われました。CVE の記述では、Chrome 116.0.5845.187 より前と libwebp 1.3.2 が対象で、細工した HTML ページで範囲外への書き込みができるとされています。libwebp の 1.3.2 の更新履歴は、これを可逆のデコーダのセキュリティ修正としています。libwebp を使う多くのブラウザやアプリが更新されました。可逆のデータは、信用できないものとして扱います。
- **RFC の注意**: RFC 9649 のセキュリティの節は、整数オーバーフロー、ヒープ・スタックの範囲外の読み書き、未初期化のデータ、NULL 参照、資源の使い果たしを挙げています。メタデータ (XMP, Exif) や独自のチャンクを解釈するなら、それぞれの形式の注意も当てはまります。
- **大きさ**: キャンバスやコマの大きさを掛けてメモリを取る前に、上限を確かめます。
- **チャンクの大きさ**: チャンクの大きさがファイルの残りより大きいことがあります。RIFF の大きさとも比べます。
- **アニメーション**: コマの数や表示時間 0 のコマを大量に入れて、処理に時間を使わせることができます。

## 道具

| 道具 | 使い方 |
|---|---|
| `webpinfo file.webp` (libwebp) | チャンクの一覧と、各チャンクの値。`-diag` などで検査も |
| `cwebp` / `dwebp` (libwebp) | PNG などから WebP を作る / WebP を PNG などにする |
| `gif2webp` / `img2webp` (libwebp) | アニメーションの WebP を作る |
| `webpmux -info file.webp` (libwebp) | チャンクを追加・取り出し・削除する |
| `xxd file.webp` | バイト列をそのまま見る |
| `php sample/webpdump.php -f file.webp` | IO_WebP でチャンクを表示する (`-h` でバイト列も) |

`webpinfo` は、IO_WebP の `TagSize` (中身の大きさ) ではなく、8 バイトのヘッダとパディングを含めた大きさ (`length`) を表示します。

```
% webpinfo alpha.webp
File: alpha.webp
RIFF HEADER:
  File size:    102
Chunk VP8X at offset     12, length     18
(略)
Chunk ALPH at offset     30, length     18
Chunk VP8  at offset     48, length     54
(略)
```

## IO_WebP でどこまで読めるか

- RIFF ヘッダとチャンクの並びを読み、VP8, VP8L, VP8X, ALPH のヘッダの値を読みます。
- ANMF の中のチャンクには入りません。ANIM, ICCP, EXIF, XMP は種類と大きさだけです。
- 読んだ値を書き換えて `build()` で WebP に書き出せます (大きさは計算し直し、中身の残りは元のまま)。
- 画像のデコードはしません。`RIFF` と `WEBP` のシグネチャを確かめません。

詳しくは [[設計|Design]] の「既知の制限」にあります。

## ANMF の原点は 2 画素刻み

テストデータの `tests/data/anim.webp` (上の例の `anim.webp` とは別のファイル) のキャンバスは 100 × 80 です。第 2 フレームの ANMF の X、Y、幅、高さの 24 ビットの値は、順に `5, 10, 49, 39` です。原点は 2 倍、大きさは 1 を足して戻すので、左上は (10, 20)、大きさは 50 × 40 で、右端の画素は x = 59、下端は y = 59 です。矩形の原点は偶数の座標に限られますが、大きさは奇数でもかまいません。

同じフレームの表示時間は 200 ms、フラグは 3 で、矩形を上書きして描き、表示の後はその矩形を ANIM の背景色で塗ります。IO_WebP は ANMF の中を読まないので、テストでも ANMF は 1 つのチャンクとして数えます。ここに書いた矩形と中の VP8L の値は、テストデータの生成コードから読み取ったものです。

```mermaid
flowchart TD
A["ANMF の 24 ビットの値 (リトルエンディアン)"] --> B["X=5, Y=10"]
A --> C["W=49, H=39"]
B -->|倍にする| D["左上 10,20"]
C -->|1 を足す| E["幅 50、高さ 40"]
D --> F["100 × 80 の一部を更新"]
E --> F
```

## うんちく

- **RIFF の慣習を守らない**: RIFF では、大文字だけの FourCC はどの RIFF 形式にも共通の標準チャンク、形式に固有のものは小文字、という慣習があります。WebP はこれに従わず、`VP8X` や `ANMF` のような固有のチャンクも大文字です (RFC 9649 2.3 節の注)。
- **VP8 は動画の形式**: 非可逆の WebP は、On2 Technologies の VP8 動画のキーフレーム 1 枚です。そのため VP8 のヘッダには、静止画には意味の無い show_frame や、表示用の拡大の指定 (5/4 倍など) が残っています。
- **アルファは緑に入る**: ALPH を可逆で圧縮するとき、アルファの値は ARGB の緑のチャンネルに入れます。緑には緑を引く変換などが使えて圧縮に有利だから、と RFC は理由を書いています。
- **ループ回数の数え方の違い**: GIF の NETSCAPE2.0 の値 N を「最初の再生の後に N 回繰り返す」と読む実装 (Wuffs など) がある一方、WebP の ANIM の N は全体で N 回の再生です。GIF から変換するときは 1 ずれることがあります ([IO_GIF の Format](https://github.com/yoya/IO_GIF/wiki/Format) の実装差の表)。

[テストデータ生成コード](https://github.com/yoya/IO_WebP/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_WebP/blob/master/tests/run.php)

## 仕様

- [RFC 9649 WebP Image Format](https://www.rfc-editor.org/rfc/rfc9649) (2024 年)
- [WebP Container Specification](https://developers.google.com/speed/webp/docs/riff_container) (RIFF の形)
- [WebP Lossless Bitstream Specification](https://developers.google.com/speed/webp/docs/webp_lossless_bitstream_specification) (VP8L)
- [RFC 6386 VP8 Data Format and Decoding Guide](https://www.rfc-editor.org/rfc/rfc6386) (VP8。9.1 節のフレームタグと版、拡大の指定)
- [libwebp の NEWS](https://chromium.googlesource.com/webm/libwebp/+/refs/heads/main/NEWS) (版の歴史)
- libwebp のソース: [format_constants.h](https://chromium.googlesource.com/webm/libwebp/+/refs/heads/main/src/webp/format_constants.h), [mux.h](https://chromium.googlesource.com/webm/libwebp/+/refs/heads/main/src/webp/mux.h), [webp_dec.c](https://chromium.googlesource.com/webm/libwebp/+/refs/heads/main/src/dec/webp_dec.c)
- [CVE-2023-4863](https://www.cve.org/CVERecord?id=CVE-2023-4863)
