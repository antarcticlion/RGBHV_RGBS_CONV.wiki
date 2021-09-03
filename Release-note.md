
# Release note

## Rev 1.0D release
2021/JUL/29
DIN8コネクタのバグFIX
2021/AUG/24
ケーブル中継用小基板を追加

## Rev 1.0C release
2021/JUL/09  
RGBSへの音声パターンカット
レギュレータバリエーションの追加

## Rev 1.0B release
2021/MAY/11  
3.3Vレギュレータによる電源安定化
3.3V駆動の5VトレラントCMOSロジックでGBS出力の無調整化(SN74AHC86推奨)
GBS8200のCSYNC入力ラインに100Ωのプルダウン抵抗を付けるパターンをなんとなく追加(GBS無改造で同様の効果)
DA15のPC8801m2SR仕様のオーディオ信号を3.5mmステレオジャックに引き出した

## Rev 0.5B release
2020/JUN/10  
5BのKicadソースコードをアップロード
CC BY-SA 4.0とMITライセンスのデュアルライセンス化

## Rev 0.5B pre-release
2020/MAR/25  
RGBS OUTのJ15をVRで電圧降下させるパターンを追加。
検証済み。2KRの多回転VRを使用し、GBS8200/8220のR34が1KRの場合はVRの値を1KRに、R34が2.2KRの場合は1.4KRに設定して、現物合わせで微調整してください。
訂正：1KRで300R、2.2KRで450R

## Rev 0.5A release
2019/AUG/28  
あまり使わないコネクタ、SYNCセパレータを削除。
エッジ端のDA15コネクタは動作未確認。

## Rev 0.4A release candidate
2019/MAR/04  
コネクタ位置を調整。
動作確認中。

## Rev 0.4
2019/MAR/04  
初公開。X1用のDIN6ピンコネクタは動作未確認です。他は動作確認済み。  
2019/MAR/31  
X1用のDIN6ピンコネクタ動作確認  
  