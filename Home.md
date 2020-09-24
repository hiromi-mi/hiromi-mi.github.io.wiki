# 暫定文章置き場

Welcome to the hiromi-mi.github.io wiki!

[hiromi-mi](https://hiromi-mi.github.io/) による仮文章置場です。
今のところ [OSASK](http://www.osask.jp/) 関連の資料を置いてあります。コメントなどあれば Issues にどうぞ。

**リンクフリーですが、ここにある資料は予告なく移動削除されることがあります。**

## 把握している *.osask.jp の一覧
筆者が把握している限りですが...
* [khfdpl.osask.jp/wiki/](http://khfdpl.osask.jp/wiki/)
* [k.osask.jp/klog/](http://k.osask.jp/klog/)
* [k.osask.jp/](http://k.osask.jp/)
* [hdp.osask.jp](http://hdp.osask.jp/)
* [essen.osask.jp](http://essen.osask.jp/)
* [hrb.osask.jp/](http://hrb.osask.jp/) `http://hrb.osask.jp/wiki_utf/` があったように記憶しているが現在は 403
* [osecpu.osask.jp](http://osecpu.osask.jp/wiki/)
* [oswiki.osask.jp](http://oswiki.osask.jp/)

nika さん管理
* [com-nika.osask.jp](http://com-nika.osask.jp/)

osask.net に転送されるもの
* arc.osask.jp
* wiki.osask.jp

hideyosi さん管理
* [osask.net](http://osask.net/)

そのほか
* dot.osask.jp osaskdot.hideyosi.com に転送されるが廃止

osask.tk : あっきいさんにより管理されていたが 2020.9.24 時点で運用終了？

## OSASK 関連の情報源

2000年4月以降の 旧OSASK-ML のアーカイブは OSASK コミュニティ とくに hideyosi さんにより管理されており、
[旧OSASK-MLアーカイブ](http://oldml.osask.net) にて閲覧できます。

2000年3月までの旧OSASK-ML および更に前の旧OSASK-ML 旧システムver. (旧旧OSASK-ML?) さらに OSASK-Shell-ML のアーカイブは、OSASK の [Wiki:Impressions](http://osask.net/w/354.html) から見つけられる 当時の Geocities のサイトから閲覧できます。

手元では Internet Archive のサイトを利用し (感謝!) 手元に保存してあります。個人個人のメールですので再配布を行なうつもりはありませんが、 OSASK に関わってこられた方からの連絡がもしあればなるべく対応できたらなと考えています。

## ディレクトリとタグシステムの構想

OSASK のシェルに関する議論は 1998 年ごろ、OSASK-Shell-ML にて行なわれていたようです。

「OSASKのファイルシステム」という資料が参考になります。

## OTASK の由来とリリースについて

OSASK-ML [OSASK:017] にあるように

OTASK: Osask's Temporary And Self-contained Kernel

というものがあり、筆者の認識では TOWNS版とAT 版が存在し、Ver1.0 から Ver1.5 が少なくとも存在したようです。

なお、筆者は OTASK/AT Ver1.5f のバイナリファイルを所持しています。

## GUIGUI01 メモの目次

[Wiki:GUIGUI01](http://osask.net/w/444.html) の目次です。

### メタ

* [「ぐいぐい01」のマニュアル](http://osask.net/w/141.html)
* [メモの目次](http://osask.net/w/129.html)

### ガイド

* [naskで.g01アプリを作る (旧版) GUIGUI01/memo18](http://osask.net/w/442.html)
* [GOで「ぐいぐい01」アプリを作る(1) GUIGUI01/memo19](http://osask.net/w/140.html)
* [GOで「ぐいぐい01」アプリを作る(2) GUIGUI01/memo24](http://osask.net/w/171.html)
* [GOで「ぐいぐい01」アプリを作る(3) GUIGUI01/memo25](http://osask.net/w/264.html)
* [GOで「ぐいぐい01」アプリを作る(4) GUIGUI01/memo26](http://osask.net/w/174.html)
* [GOで「ぐいぐい01」アプリを作る(5) GUIGUI01/memo27](http://osask.net/w/346.html)
* [naskで.g01アプリを作るには(1) GUIGUI01/memo30](http://osask.net/w/235.html)

### ブログのような記事

* [busyboxの真似 GUIGUI01/memo28](http://osask.net/w/364.html)

### 広報記事

* [やや一般向けの「ぐいぐい01」の説明 GUIGUI01/memo23](http://osask.net/w/61.html)
* [くだらない夢 GUIGUI01/memo29](http://osask.net/w/271.html)
* [リンク集 GUIGUI01/memo21](http://osask.net/w/133.html)

### 近況記事

* [近況 GUIGUI01/memo14](http://osask.net/w/462.html) : COM64-GRE などどのサイズ改良に言及
* [2008年のまとめ GUIGUI01/memo17](http://osask.net/w/353.html)
* [「ぐいぐい01」とCOM64plus GUIGUI01/memo20](http://osask.net/w/191.html)
* [2009.01.09以降の近況 GUIGUI01/memo22](http://osask.net/w/278.html)
* [helloの改良の歴史 (118→16） GUIGUI01/memo15](http://osask.net/w/71.html)

### 仕様記事

* [abcdw007のAPIパケットの特徴 GUIGUI01/memo16](http://osask.net/w/265.html)
* [gas2nask GUIGUI01/memo13](http://osask.net/w/433.html)

いずれも未完結です。

# about hh4
実行バイナリの即値ヒストグラム
Last Update: 2020.9.24

osdev-jp 発の話題

hh4 の内部構造決定に定数の分布をみたらどうか、とのhikalium さんの意見に勝手に呼応して調べてみている. 
本節の内容は CC0-1.0 とします.

## はじまり
定数出現頻度について、即値だけならad-hoc に収集できそうだったのでワンライナーを書いた.
```
$ objdump --disassemble {filenames} | grep "\$0x[[:xdigit:]]*" --only-matching | cut --characters="2-" > log.log
```
逆アセンブル結果中の即値が 0x34 などと抽出されるので,
```
$ sort log.log | uniq --count | sort --reverse
```
こうしてみると即値ごとの出現回数ランキング上位から見られます. `wc --line logs.log` で全体の即値件数が分かるので, それらから割合も分かる.

## パッケージ全体での傾向を見る

目的: パッケージごとよく使われる定数値を知りたい。それらにばらつきがあるかを調べたい。

私案: 手元PC にあるリバースエンジニアリングが禁止されていない自由ソフトウエアについて、各パッケージごとに実行バイナリと共有ライブラリと静的ライブラリに分けて処理をする.  するとパッケージごとバイナリの種類ごとによく使われる literal ランキングが分かるので、全体として上位にあるliteral と、そのhh4での型を抜き出す.

### Arch Linux での実装
```
for packname in $( expac -Q '%n\t%L'  | grep -v " \?custom" | awk '{ print $1}'); do objdump -d $(pacman -Qlq $packname) | grep "\$-\?0x[[:xdigit:]]\+" -o | cut -c "2-"> ${packname}_raw.log; sort ${packname}_raw.log | uniq -c | sort -r -n > ${packname}.csv; done
```
問題点: 実行バイナリと共有ライブラリが混ざっている

### 例1 (2020.9.24)
私案1 を実行に移した. Arch Linuxにおいて 手元にある (a52dec から celt までのバイナリファイルがある自由ソフトウエア) 52パッケージに対してそれぞれ処理を行い, 上位10位までを抜き出した.

```
head -n 10 -q *.csv  | awk '{print $2}' | sort | uniq -c | sort
```

結果
```
      1 0x100
      1 0x1000
      1 0x11
      1 0x12
      1 0x14
      1 0x16
      1 0x2000
      1 0x2710
      1 0x2a
      1 0x2f
      1 0x38
      1 0x3d
      1 0x3f
      1 0x40
      1 0x4000
      1 0x431bde82d7b634db
      1 0x47
      1 0x48
      1 0x49
      1 0x5306
      1 0x5f
      1 0x65
      1 0x69
      1 0x7fff
      1 0x80
      1 0x9
      1 0x930
      1 0x96
      1 0xe
      1 0xf0
      1 0xf4240
      1 0xfe00fe00
      1 0xff
      1 0xff00ff00
      1 0xffff
      1 0xffffff80
      1 0xffffffb5
      1 0xfffffffe
      1 0xffffffff00000000
      2 0x73
      2 0xffffffea
      2 0xfffffffffffffff0
      3 0x1f
      4 0x50
      4 0x6
      4 0x7
      4 0xc
      4 0xf
      5 0x28
      5 0x30
      9 0xa
      9 0xffffffffffffffff
     14 0x5
     27 0x18
     28 0x20
     33 0xffffffff
     34 0x10
     42 0x3
     43 0x4
     49 0x2
     51 0x0
     51 0x8
     52 0x1
```

パッケージごとの傾向が似通っているのでは？

### 例2
H8300-GCC-hh4.md 参照

## Encoding Criteria
```c
// SPDX-License-Identifier: CC0-1.0

#include <stdio.h>
#include <stdlib.h>

// value (v) は hh4 で何bit で表わされるか?
long long hh4_num2bits(long long v) {
   // FIXME
   if (value <= 6) {
      return 4; 
   }
}

int main(int argc, const char **argv) {
   if (argc < 2) {
      printf("Usage: %s filename\n", argv[0]);
      exit(1);
   }

   FILE *fp = fopen(argv[1], "r");
   if (fp == NULL) {
      puts("fopen failed");
      exit(1);
   }

   long long sum = 0;

   while (!feof(fp)) {
      long long cnt = 0; // 出現回数
      long long val = 0; // 即値
      long long contribution = 0; // 出現回数 * hh4_num2bits(val)
      fscanf(fp, "%Ld\t%Lx\n", &cnt, &val);
      contribution = cnt * hh4_num2bits(val);
      sum += contribution;

      // 個々の定数ごとに何bits 使うか把握したいとき
      // printf("%Ld\t0x%Lx\t%Ld\n", cnt, val, contribution);
   }
   printf("sum: %Ld bits\n", sum);
   return 0;
}
```

これでおそらくエンコーディング方式の効率性を定量的に比較できるようになる
(無論簡単な分布であればそれをtable にmap してしまうのが一番効率よくなるが, そうではなくある程度 "実装が簡単で拡張性がある" 中でこの値が小さいほうがいいかなと)
* 入力1: `{定数分布 as 上の実験で書いたファイルとして定数分布を格納}` をコマンドライン引数
* 入力2: エンコーディングフォーマットにおいて 値 →  使用する bit数 の関係  `hh4_num2bits()`
* 出力: 定数分布を全て表すのに必要なbit数の総和

??? 拡張モードを考慮すると `hh4_num2bits()` の実装がよくわからない

### 課題
1. 現状の処理では負の数も全部2の補数表現で集計されているものの、byte なのかdword なのかを知らないまま処理しているので負の数を -1 などと集計するのができない
(追記: mov 先のレジスタを見れば何byte を期待しているかは一応分かるものの、もはや上のようなテキスト処理では調べられなくなって手間がかかる)


