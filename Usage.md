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
