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
- PC-8801mk2 (Digital RGB 8p)  
- PC-8801mk2MR/FH (Digital RGB 8p/Analog RGB DA15)  
- PC-9801DA/U2 (Analog RGB DA15)  
- PC-9801VX41 (Digital RGB 8p/Analog RGB DA15)  
- X1 Turbo model40 (Digital RGB 8p)  
- X1 Turbo model30 (Digital RGB 6p)  
- MZ-700 (Digital RGB 8p)  
- FM-7 (Digital RGB 8p)  
- FM-new7 (Digital RGB 8p)  
- BASIC Master Level 3 (Digital RGB 8p)  
- Arcade-Game PCBs (クイズココロジー2／上海2／子育てクイズ マイエンジェル）
- 上記の他、PC8001シリーズ(Digital RGB)で動作報告をいただいております。ありがとうございます。
### Video signal dst.
- GBS-8200 (RGBS)
- Some VGA monitors (DE15/VGA)

  

