# 作り方  
  
## 手順  
部品表に従い、各部品をはんだ付けしてください。  

---
  
●コネクタ変換/分岐だけを行う場合  
  
## 部品表(BOM)  
| Ref | Name | Qty./Note |
|:---|:---|:---|
|J2 |DE15 VGA connector | N/A |
|J3 |DA15 connector | N/A |
|J9,J11 |JST B8B-XH-A connector | 2pcs |
|J6 |16pin 2.54mm pitch IDC BOX-HEADER | N/A |
|J8 |10pin 2.54mm pitch IDC BOX-HEADER | N/A |
|J10,12|3.5mm steleo audio jack. MJ-495A, PRT-08032, etc. | 2pcs |
|SW1-3|3pin 2.54mm pitch Pin header | N/A |
|SW1-3|2.54mm pitch Jumper | 3pcs, install to SW1-3 |
  
---  
  
●複合同期合成、Sync stripperを付ける場合に必要な電源部  
　足の並びが3種類あるTO-220-3/TO-92-3パッケージのレギュレータのいずれにも対応できるユニバーサルなスルーホール構成になっています。  
　未使用のIN GNDのホールはコンデンサを付けることもできるように側面にGNDのスルーホールを用意しています。  
  
    （●はGND、○は電源入出力のスルーホール）  
    IN  ○●●  
    OUT ○●●  
    GND ●　　  
    IN  ○●●  
    OUT ○●●  
  
---
  
　レギュレータの真ん中のピンがIN、OUT、GNDのどれになっているかにあわせて差し込みます。  
　例をあげますので、参考にしてください。  
  
    例えばL78L33(TO-92)ではピンを以下のように指します。  
    データシート記載のピン番号で示します。  
    IN  ○●●  
    OUT ３●●  
    GND ２　　  
    IN  １●●  
    OUT ○●●  
  
	L78L33の場合、入力側コンデンサに0.33uFのMLCC、出力側コンデンサに0.1uFのMLCCを使用してください。  
  
| Ref | Name | Qty./Note |  
|:---|:---|:---|  
|C3 | Capacitor 0.33uF CC or MLCC | N/A |  
|C5 | Capacitor 0.1uF CC or MLCC | N/A |  
|U1 | L78L33 3.3V LDO | N/A |  
  
---
  
    HT7533-1(TO-92)ではピンを以下のように指します。  
    データシート記載の型番印字された面から見て左・中・右をＬ・Ｍ・Ｒで示します。  
    IN  ○●●  
    OUT ○●●  
    GND Ｌ　　  
    IN  Ｍ●●  
    OUT Ｒ●●  
  
	HT7533-1の場合、入力側・出力側コンデンサに10uFのMLCCまたは電解コンデンサを使用してください。  
  
---
  
    LM1117-3.3(TO-220)ではピンを以下のように指します。  
    データシート記載のピン番号で示します。  
    IN  ３●●  
    OUT ２●●  
    GND １　　  
    IN  ○●●  
    OUT ○●●  
  
	LM1117の場合、入力側・出力側コンデンサはデータシートを参考に選んでください。  
  
---  
  
●複合同期合成を付ける場合  
  
　SMD用のフットプリントも用意していますが、ここではスルーホールを使用する場合で説明します。  
 
| Ref | Name | Qty./Note |
|:---|:---|:---|
|J16 |JST S8B-XH-A connector | N/A |
|J17 |JST S2B-XH-A connector | N/A |
|J15 |JST B8B-XH-A connector | N/A |
|R5,R6,R9 | Resistor 150Ω 1/4W | 6pcs |
|R8 | Resistor 10KΩ 1/4W | N/A |
|C1 | Capacitor 0.1uF CC or MLCC | 3pcs |
|U2 | 14pin DIP IC SOCKET 300mil | N/A |
| N/A | CMOS XOR gate logic ic (74HC86/74AC86/74AHC86) | install to U2 |
  
---
    
●Sync stripperを付ける場合  
| Ref | Name | Qty./Note |
|:---|:---|:---|
|J13 |JST B8B-XH-A connector | N/A |
|R12 | Resistor 620Ω 1/4W | N/A |
|R13 | Resistor 381KΩ 1/4W | N/A |
|R14 | Resistor 470Ω 1/4W | N/A |
|C4,C6,C7 | Capacitor 0.1uF CC or MLCC | 3pcs |
|C2 | 510pF CC or MLCC | 1pcs |
|U3 | EL1883 SOIC8 | N/A |
    
    
  
  
