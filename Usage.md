[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、配列のキーは [[設計|Design]] にあります。

## チャンクの一覧

```php
require_once 'IO/WebP.php';

$webp = new IO_WebP();
$webp->parse(file_get_contents('alpha.webp'));
echo $webp->FileHeader['FourCC'], ' ', $webp->FileHeader['Signature'], PHP_EOL;  // RIFF WEBP
foreach ($webp->ChunkList as $chunk) {
    echo $chunk['Header'], ' ', $chunk['TagSize'], PHP_EOL;
}
```

```
RIFF WEBP
VP8X 10
ALPH 202
VP8  742
```

## 画像の大きさと種類

拡張形式 (VP8X) ならキャンバスの大きさ、そうでなければ VP8 か VP8L のヘッダの大きさを使います。

```php
require_once 'IO/WebP.php';

$webp = new IO_WebP();
$webp->parse(file_get_contents($argv[1]));
foreach ($webp->ChunkList as $chunk) {
    switch ($chunk['Header']) {
    case 'VP8X':  // 拡張形式はキャンバスの大きさ
        echo "extended {$chunk['image_width']}x{$chunk['image_height']} alpha:{$chunk['L']} anim:{$chunk['A']}\n";
        break 2;
    case 'VP8 ':  // 非可逆
        echo "lossy {$chunk['width']}x{$chunk['height']}\n";
        break 2;
    case 'VP8L':  // 可逆
        echo "lossless {$chunk['image_width']}x{$chunk['image_height']} alpha:{$chunk['alpha_is_used']}\n";
        break 2;
    }
}
```

```
% php size.php input.webp
lossy 640x480
% php size.php alpha.webp
extended 640x480 alpha:1 anim:0
% php size.php lossless.webp
lossless 640x480 alpha:1
% php size.php anim.webp
extended 4x4 alpha:0 anim:1
```

## webpdump.php

チャンク構造をダンプします。

```
% php vendor/yoya/io_webp/sample/webpdump.php
Usage: php webpdump.php [-h] -f <webpfile>
% php vendor/yoya/io_webp/sample/webpdump.php -f input.webp
FourCC:RIFF Size:1610 Signature:WEBP
Header:VP8  TagSize:1598
    key_frame:0 version:0 show_frame:1 first_part_size:942
    width:640 horizontal_scale:0 height:480 vertical_scale:0
% php vendor/yoya/io_webp/sample/webpdump.php -f alpha.webp
FourCC:RIFF Size:982 Signature:WEBP
Header:VP8X TagSize:10
    I(icc):0 L(alpha):1 E(exif):0 X(xmp):0 A(anim):0
    image_width:640 image_height:480
Header:ALPH TagSize:202
    P(process):0 F(filter):0 C(compress):1
    (alpha bitstream)
Header:VP8  TagSize:742
    key_frame:0 version:0 show_frame:1 first_part_size:587
    width:640 horizontal_scale:0 height:480 vertical_scale:0
% php vendor/yoya/io_webp/sample/webpdump.php -f lossless.webp
FourCC:RIFF Size:222 Signature:WEBP
Header:VP8L TagSize:209
 signature:0x2f image_width:640 image_height:480
```

`-f` が無いか、ファイルが読めないときは、使い方を表示して終了コード 1 で終わります。

`-h` を付けると、RIFF ヘッダと各チャンク (チャンクヘッダ・中身・パディング) の元のバイト列を、それぞれの情報の後に 16 進ダンプで出します (`dump(array('hexdump' => true))` と同じ)。

```
% php sample/webpdump.php -h -f tests/data/meta.webp
FourCC:RIFF Size:84 Signature:WEBP
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  52 49 46 46 54 00 00 00  57 45 42 50              RIFFT   WEBP
Header:VP8X TagSize:10
    I(icc):1 L(alpha):0 E(exif):1 X(xmp):1 A(anim):0
    image_width:16777216 image_height:1
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000                                       56 50 38 58              VP8X
0x00000010  0a 00 00 00 2c 00 00 00  ff ff ff 00 00 00            ,         
Header:ICCP TagSize:5

             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000010                                             49 43                IC
0x00000020  43 50 05 00 00 00 69 63  63 30 31 00              CP    icc01 
(略)
```

## 書き換えて書き出す

`FileHeader` と `ChunkList` の値を書き換えて `build()` を呼ぶと、WebP のバイト列が返ります。RIFF の `Size` と各チャンクの大きさは書いた中身から計算し直します (`TagSize` の値は使いません)。下は Exif を取り除く例です (VP8X の `E` のフラグも下ろす)。

```php
require_once 'IO/WebP.php';

$webp = new IO_WebP();
$webp->parse(file_get_contents('tests/data/meta.webp'));
foreach ($webp->ChunkList as $idx => $chunk) {
    if ($chunk['Header'] === 'VP8X') {
        $webp->ChunkList[$idx]['E'] = 0;            // Exif のフラグを下ろす
    } else if ($chunk['Header'] === 'EXIF') {
        unset($webp->ChunkList[$idx]);              // EXIF チャンクを取り除く
    }
}
file_put_contents('output.webp', $webp->build());
```

```
% php sample/webpdump.php -f output.webp
FourCC:RIFF Size:72 Signature:WEBP
Header:VP8X TagSize:10
    I(icc):1 L(alpha):0 E(exif):0 X(xmp):1 A(anim):0
    image_width:16777216 image_height:1
Header:ICCP TagSize:5

Header:VP8L TagSize:8
 signature:0x2f image_width:16384 image_height:16384
Header:XMP  TagSize:4

Header:ABCD TagSize:0

```

チャンクの中身は元の入力 (`_webpdata` の `_offset` の位置) から写すので、新しく足せるのは値だけで中身が決まる VP8X だけです。何も変えずに書き出すと元と同じバイト列になります。`sample/webprebuild.php` はそれをするサンプルです (`-f -` で標準入力から読む)。

```
% php sample/webprebuild.php -f tests/data/anim.webp > out.webp
% cmp tests/data/anim.webp out.webp && echo same
same
```
