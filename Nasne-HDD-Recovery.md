# Sites

https://blog.hogehoge.com/2022/06/nasne-HDD-Replace.html  
https://minkara.carview.co.jp/userid/473462/blog/47490684/  
https://nishy-software.com/ja/network/nasne-3/  
https://nishy-software.com/ja/network/nasne-2/  

https://ameblo.jp/zutuku/amemberentry-12863745733.html  

SONY製nasne  
内蔵HDDを4TBにする時の注意点。  
 ※MQ04シリーズ※　バッファーサイズ128MiB  
記録方式がSMRの場合は、失敗するようです。  
HDDのバッファーサイズが、8MiBから128MiBへ拡張されたことでHDDへの書き込みタイミングがズレ書き込み失敗に繋がっています。  
メリカリ等で売られている換装/修復キットを使われる場合は、バッファーサイズが8MiBを基準にソフトが作られているためバッファーサイズが変わるとタイムラグを設ける等のプログラム知識がある程度必要になります。  
MQ01シリーズであれば基本的に記録方式がCMRになりバッファーサイズが8MiBとなります。  

これであれば、換装/修復キットを使っても問題なくセットアップができます。  

私のnasneは基本的に内蔵ディスクはSSDを利用しているため、キャッシュレスSSD（蝉族）は問題ありませんでしたが、キャッシュ有りSSDの時にハマりました。  

書き込みに失敗するのです。  

Linuxの書き込み手順を見直していて気がついたのがキャッシュの多さ、SSD販売ページにはキャッシュが幾ら載せてあるかの記載が無い物が多く、メーカーページにも載ってません。  

キャッシュの種類もDRAMとSLCに別れています。  

クルーシャルは両方のせています。  

[もちろぐ参照](https://chimolog.co/bto-best-ssd/#%E3%80%90SATA%E3%81%A7%E3%81%8A%E3%81%99%E3%81%99%E3%82%81%E3%80%91Crucial_MX500)
MX500  

DRAM:Micron DDR3 SDRAM（DDR3-1866）1GB  

SLCキャッシュ:非公開（28GB）  

人柱の情報から逆算してタイムラグを修正します。  

私のブログに記載してある物は、バッファーサイズが8MiBです。  

SSDのキャッシュの部分がバッファーサイズとなります。  

HDD（8MiB）の場合は数分でセットアップが終わりますが、SSDでキャッシュ有りの場合は間延びして十数分掛かります。  

同様にHDD（128MiB）も、待ちの時間を挟まないと必ず失敗します。  

IT経験者は気が付きますが、普通の人は気づかないでしょう。  

換装/修復キットの中身を書き換える必要があります。  

手打ちで行う場合は、砂時計を１コマンド毎に１回ひっくり返す等の仕草が必要となります。  

[踏み台](https://www.shinyadk-taxi.com/information/index.html)　FW保存先  


