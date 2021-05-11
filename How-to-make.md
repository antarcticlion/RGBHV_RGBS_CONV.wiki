# 作り方
## 手順
1. 部品表に従い、各部品をはんだ付けしてください。  
1. 向きがある部品は写真を参照してください。  

## 部品表(BOM)
## 部品表(BOM)
| Ref | Name | Qty./Note |
|:---|:---|:---|
|J2 |DE15 VGA connector | N/A |
|J3 |DA15 connector | N/A |
|J1 |DIN 8pin connector (e.g.HOSIDEN TCS4480-0140577) | N/A |
|J4 |DIN 6pin connector (e.g.HOSIDEN TCS4460-0140577) | N/A |
|J5,J7,J9,J11,J15 |JST B8B-XH-A connector | 5pcs |
|J16 |JST S8B-XH-A connector | N/A |
|J17 |JST S2B-XH-A connector | N/A |
|J6 |16pin 2.54mm pitch IDC BOX-HEADER | N/A |
|J8 |10pin 2.54mm pitch IDC BOX-HEADER | N/A |
|R1-R3,R5,R6,R9 | Resistor 150Ω 1/4W | 6pcs |
|R8 | Resistor 10KΩ 1/4W | N/A |
|C1,C3,C5 | Capacitor 0.1uF CC or MLCC | 3pcs |
|C4,C6 | Capacitor 10uF CC or MLCC | 2pcs |
|U1 | 14pin DIP IC SOCKET 300mil | N/A |
|U3 | HT7533-1 3.3V LDO | N/A |
| N/A | CMOS XOR gate logic ic (74HC86/74AC86/74AHC86) | install to U1 |


  
  
***
# デザインと使い方解説
## 構成

ボードはアナログRGBS信号コネクタ、アナログRGBHV信号コネクタ、デジタルRGBHV信号コネクタ、デジタルアナログ変換回路、同期信号合成回路の5パートで構成されます。  
![Descroption](https://github.com/antarcticlion/RGBHV_RGBS_CONV/blob/master/part_dsc.jpg)  

RGBの信号はデジタルRGBHV部とその他で、同期信号はアナログRGBS信号部とその他で分離しており、各コネクタは同一バス上に配置されています。  
各部２つづつある8ピンXHコネクタを使って、任意の信号位置で複数ボードをカスケード接続可能です。  

### アナログRGBS信号コネクタ
8ピンのXHコネクタが２つ。出力に使います。  
2ピンの電源コネクタといずれかの8ピンコネクタをGBSと接続します。（接続ケーブルはopposite sideです。安く売ってるsame sideだと映りません）

### アナログRGBHV信号コネクタ
8ピンのXHコネクタが2つ、IDC DA15コネクタ用16ピンヘッダ、IDC 10ピンヘッダ、PCBマウントDA15コネクタ、VGA DE15コネクタの、合計6つのコネクタがあり、入出力両方に使います。
DA15コネクタから音声信号を引き出してあります。
アナログRGBSとは同期信号が分離しており、HVからSへは同期信号合成回路を通過します。 
J6コネクタには、リボンケーブルを使用し、DA15のIDCコネクタを付けることでDA15コネクタを増設できます。  

### デジタルRGBHV信号コネクタ
ここで言うデジタルRGBは、主に日本で1980年代頃のパソコンに搭載されていた仕様で、8色表示のものに対応しています。RGBIの16色には対応していません。  
8ピンのXHコネクタが２つ、8ピンDINが1つ、6ピンDINが1つ、合計4つのコネクタがあり、入力に使います。  
8ピンDINはPC9801、PC8801シリーズ等で使われていたピン配置にしてあり、給電は無視します。  
6ピンDINはSHARP X1シリーズ用(turbo model40を除く)のピン配置にしてあります。 X1 turbo model40は8ピンDINコネクタを使用すれば表示可能です。
これら2つのDINコネクタは、各PC標準のケーブルではなく、オス-オス仕様のDINコネクタストレートケーブルを使用します。  

### デジタルアナログ変換回路
150Ωの抵抗でデジタルRGB信号を、アナログRGB信号のレベルに変換します。  

### 同期信号合成回路
XORゲートICを使用してHSYNC信号とVSYNC信号からCSYNC信号を作ります。
5Vトレラントな3.3Vで動作する74シリーズCMOS XORロジック(74HC86/74AC86/74AHC86)を使用します。推奨はSN74AHC86Nです。
電源はGBSから（5V-12V）入力します。コンデンサ等は耐圧16V以上がおすすめです。

## 動作確認済機種
### Video signal src.
- IBM-PC compatible (VGA)  
- PC-8801mk2 (Digital RGB)  
- PC-8801mk2MR/FH (Digital RGB/Analog RGB DA15)  
- PC-9801DA/U2 (Analog RGB DA15)  
- PC-9801VX41 (Digital RGB/Analog RGB DA15)  
- X1 Turbo model40 (Digital RGB)  
- X1 Turbo model30 (Digital RGB)  
- Arcade-Game PCBs (クイズココロジー2／上海2／子育てクイズ マイエンジェル）
- 上記の他、PC8001シリーズ(Digital RGB)で動作報告をいただいております。ありがとうございます。
### Video signal dst.
- GBS-8200 (RGBS)
- Some VGA monitors (DE15/VGA)

  

