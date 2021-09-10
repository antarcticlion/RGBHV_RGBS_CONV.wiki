# その他諸々

## OSSCと組み合わせることはできるか？
RGB MULTI CONVのDE15コネクタとOSSCのDE15コネクタをVGAケーブルでつないで、ケーブル変換だけ使うことはできるはずです。

## FM-7はこれとGBSを使って今時のモニターにつなぐことができる？
PC88互換のデジタルRGB端子を持つものは、多分映るんじゃ無いかな？
FM77D2～FM77AVのDSUB-9pデジタルRGBは変換ケーブルで映ります。
RGBIの16色デジタルRGBはサポートしてません。

## Sync stripperは(LM1881)必要ないのか？

GBSの液晶コントローラーのMTV230Mのデータシートを見ると、HSYNC/VSYNC入力ピンが信号をHIGHと判断する下限はVDDx0.7なので、3.3Vの70%＝2.31V以上をHIGHと見なします。  
3.3VのCMOSロジックから出力されるのは3.2V程度でしょうから、そのまま直結できます。  
  
https://pdf1.alldatasheet.com/datasheet-pdf/view/116781/ETC1/MTV230M.html  
  
MTV230MのHSYNC/VSYNC入力ピンは5Vオープンドレインで耐圧6Vなので、5vppの信号を直結しても(ノイズの問題は別として)特に問題ないはずです。  


## ロジックICの前後に付けてる抵抗は何？

信号の反射を若干減らします。


## gbs-controlを付けると画像が安定しない事がある

gbs-controlを付けない素のgbsなら手動設定でだいたい安定します。


## 24KHzのソースが白飛びする。

ジオメトリ設定 CLAMP ST 4 : CLAMP SP 5 で試して下さい。だいたい直ります。
