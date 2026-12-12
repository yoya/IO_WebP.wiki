[[Home]] > [[WebP 形式|Format]]

# WebP 形式

WebP ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_WebP で読みたい人は「レベル 3」から読んでください。
IO_WebP での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | WebP を使ったことがある人 | WebP とは何か、3 つの形 |
| 2. 基礎 | バイナリを読んでみたい人 | RIFF とチャンク、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | VP8X, ALPH, ANIM, ANMF のフィールド、VP8 と VP8L のヘッダのビット |
| 4. 実務 | 実際のファイルを扱う人 | チャンクの順序、落とし穴、安全、道具 |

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

ANMF は、中にチャンクを入れる入れ子のチャンクです。
コマの位置は 2 で割って入れるので、奇数の位置には置けません。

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

VP8L (可逆)

| 位置 | 大きさ | 内容 | IO_WebP のキー |
|---|---|---|---|
| 0 | 1 | シグネチャ `2f` | `signature` |
| 1 | 14 ビット | 幅 - 1 | `image_width` (1 を足した値) |
| | 14 ビット | 高さ - 1 | `image_height` (1 を足した値) |
| | 1 ビット | アルファを使っているか (ヒント) | `alpha_is_used` |
| | 3 ビット | 版 (0 でなければならない) | `version_number` |

VP8L のビットは、バイトの下位ビットから順に読みます。この後に、変換・色キャッシュ・ハフマン符号などの画像データが続きます。

# レベル 4: 実務

## 大きさはどこを見るか

- 拡張の形なら VP8X のキャンバスの大きさを使います。
- 単純な形なら VP8 か VP8L のヘッダの大きさを使います。

## チャンクの順序

拡張の形では、画像を組み立てるのに使うチャンクを次の順に置きます。

`VP8X` → `ICCP` → `ANIM` → `ANMF` (アニメーションのとき) または `ALPH` → `VP8 ` / `VP8L` (静止画のとき)

`EXIF` と `XMP `、知らないチャンクは、どこにあってもよいことになっています。順序が違うファイルは、読む側が失敗とするべき (SHOULD) とされています。

## よくある落とし穴

- **RIFF の大きさ**: 大きさの欄はファイル全体の大きさから 8 を引いた値です。ファイルの後ろに余分なデータがあっても、読む側は無視してよいことになっています。
- **パディング**: 奇数の大きさのチャンクの後の 1 バイトを忘れると、次のチャンクの位置がずれます。
- **大きさの上限**: VP8 と VP8L の幅・高さは 14 ビットなので、16383 (VP8) や 16384 (VP8L) までです。キャンバスは 24 ビットなので、もっと大きく書けます。
- **アルファと色**: 非可逆の WebP で半透明の部分の色は、エンコーダが変えてしまうことがあります (`cwebp -exact` で残せます)。
- **対応状況**: 古いブラウザや画像ソフトは、拡張の形やアニメーションを読めないことがあります。

## 安全

- **libwebp の脆弱性**: 2023 年に、可逆 (VP8L) のハフマン表を作る処理のヒープオーバーフロー (CVE-2023-4863) が攻撃に使われました。libwebp を使う多くのブラウザやアプリが更新されました。可逆のデータは、信用できないものとして扱います。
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

[テストデータ生成コード](https://github.com/yoya/IO_WebP/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_WebP/blob/master/tests/run.php)

## 仕様

- [RFC 9649 WebP Image Format](https://www.rfc-editor.org/rfc/rfc9649) (2024 年)
- [WebP Container Specification](https://developers.google.com/speed/webp/docs/riff_container) (RIFF の形)
- [WebP Lossless Bitstream Specification](https://developers.google.com/speed/webp/docs/webp_lossless_bitstream_specification) (VP8L)
- [RFC 6386 VP8 Data Format and Decoding Guide](https://www.rfc-editor.org/rfc/rfc6386) (VP8)
