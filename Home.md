# RGBHV_RGBS_CONV
Display/Monitor video signal converter PCB (RGBHV &lt;--> RGBS ./ etc. )

  
  
***
# 概要
主に日本製のレトロPCのRGB信号を、コネクタ変換・信号変換・分岐を行うボードです。
Rev1.5でサブボードをスタックして扱うコネクタを増やせるようにしています。
プロジェクトにはKiCad PCB 5.0用のプロジェクトファイルとガーバーが含まれます。

![Rev15 converter pcb_photo 2](https://github.com/antarcticlion/RGBHV_RGBS_CONV/blob/master/images/Rev.1.5/Rev1.5_photo01.jpg)  

## PCB Artwork
Rev1.5A  
![Rev15A converter pcb_art 1](https://github.com/antarcticlion/RGBHV_RGBS_CONV/blob/master/images/Rev.1.5/Rev1.5A_SIDE_A.png)  
![Rev15A converter pcb_art 2](https://github.com/antarcticlion/RGBHV_RGBS_CONV/blob/master/images/Rev.1.5/Rev1.5A_SIDE_B.png)  

Rev1.5 Extra1 (デジタルRGB用サブボード)
![Rev15A converter pcb_art 2](https://github.com/antarcticlion/RGBHV_RGBS_CONV/blob/master/images/Rev.1.5/Rev1.5_EXTRA1_SIDE_A.png)  
![Rev15A converter pcb_art 2](https://github.com/antarcticlion/RGBHV_RGBS_CONV/blob/master/images/Rev.1.5/Rev1.5_EXTRA1_SIDE_B.png)  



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
- Arcade-Game PCBs (クイズココロジー2／上海2／子育てクイズ マイエンジェル）(信号分岐、コネクタ変換)
- 上記の他、PC8001シリーズ(Digital RGB)、PC6001mk2(8色のみ)、SMC777(デジタルRGB)で動作報告をいただいております。ありがとうございます。
### Video signal dst.
- GBS-8200/GBS-8220/HD9800V/HD-VC9900(RGBS)
- Some VGA monitors (DE15/VGA)


