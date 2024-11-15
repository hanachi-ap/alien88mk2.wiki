Installation Guide

# ALIEN88 Mk-II Installation Guide


- [ALIEN88 Mk-II Installation Guide](#alien88-mk-ii-installation-guide)
  - [キット同梱物の確認](#キット同梱物の確認)
  - [キット以外に必要なパーツの準備](#キット以外に必要なパーツの準備)
  - [Required tools](#required-tools)
  - [1.Assemble the body](#1assemble-the-body)
  - [3. Assemble Stabilizers](#3-assemble-stabilizers)
  - [4. Put Switchs and a Caps](#4-put-switchs-and-a-caps)
  - [5. Test](#5-test)
    - [5-1 Confirmation of connection](#5-1-confirmation-of-connection)
    - [5-2 Test Matrix](#5-2-test-matrix)
  - [Trouble-shooting](#trouble-shooting)

## キット同梱物の確認

自作キットを入手したらまず同梱物の確認を行ってください

|パーツ| 数量|
| ------------- | ------------- |
| メインインボード(PCB)  | 1枚 |
| アクリル製トッププレート |1枚 |
| アクリル製ボトムプレート   |1枚 |
|Chock v1用2Uスタビライザー|5組|
|スペーサー M2 3mm |9個|
|ネジ M2 3mm |9個|
|ネジ M2 5mm |9個|
|ゴム足  |6個|
|タビライザアタッチメント(2U→3U変換) |4個|
|スタビライザ用スペーサ 4種  |計10枚|


## キット以外に必要なパーツの準備
キット以外に必要となる部品を準備します。


|パーツ| 数量|
| ------------- | ------------- |
| Choc v1 ロープロファイルスイッチ | 90個 |
| Choc v1 用キーキャップ  |1セット ※1 |
| ロータリーエンコーダーノブ   |1個 ※2 |
|USB Type-Cケーブル|1本|


- (※1) ALIEN88 Mk-IIは次のキーキャップに適合するようにデザインされています。
   - ChocFox Legend Keycap set
   - ChocFox CFX

- (※2) アルプスアルパインEC12 ロープロファイルのエンコーダーと互換のあるノブを準備ください。
国内で簡単に手に入る確認済みのものは [こちらのページ](encoderknob.md)で紹介しています。

## Required tools
組立に必要な道具を準備します。

- 必須なツール
  - 精密ドライバー (プラス0番)

- 必要に応じてあると良いツール
  - ラジオペンチ (折れてしまったキースイッチの足をもとに戻すために使用)
  - 紙やすり (PCBのバリ削り用。#120くらいの粗めのもの)
  - 黒のマジックペン (基板の側面を装飾目的で黒く塗るため)
  - スイッチプラー (キースイッチを取り外す道具。なくても爪先で引っ掛ければ取れます)

## 1.Assemble the body

キーボードを組み立てます。

1. もしアクリル板に保護紙がついている場合は組み立てる前に剥がし取ります。
2. ボトムプレートにスペーサを9箇所取り付けます (裏表に注意)
3. ボトムプレートの上に、PCB、トッププレートの順に重ねてネジ止めします。
  
  <img src="img/fig2.png" alt="img" title="Assemble the body" width=700>

## 3. Assemble Stabilizers

スタビライザーを組み立てます。

1. スタビライザーのステムをソケットに下方向から挿入します(向きに注意)
2. バーを挿入します
3. スタビライザー用プレート(A)を上方向からかぶせます
4. スタビライザー用プレート(B)とともに本体へ取り付けます
  
  <img src="img/fig3.png" alt="img" title="Assemble Stabilizers" width=700>

5. 3Uサイズのキーをスタビライザに装着するには、付属のアタッチメントを使用します。
  <img src="img/fig3-1.jpg" alt="img" title="Assemble Stabilizers" width=700>

   パーツがライナーで繋がっている場合は切り離してください。

## 4. Put Switchs and a Caps

1. スイッチをキーボードへ取り付けます (スイッチの足折れに注意)

   <img src="img/fig4-1.png" alt="img" title="Put Switches" width=700>


2. キーキャップを取り付けます

    キーレイアウトの例:

    <img src="img/fig4-2.png" alt="img" title="typical cap arrangement" width=700>


## 5. Test

### 5-1 Confirmation of connection

キーボードをUSBケーブルでPCへ接続し、次の項目を確認してください。

- [ ] ホストPCに、「ALIEN88 Mk-II」という名前のキーボードとして認識されること
- [ ] キーボードのLEDライトが光ること

### 5-2 Test Matrix

1. VIALというツールを使用してイッチの試験を行います。方法は2種類。

   1. WebブラウザからVIALを使う
      
      下記URLを開き、画面の 'Start Vial Web' をクリックします。
       
       https://get.vial.today/
   
      アプリのインストールが不要なので簡単ですがキーテストを行う際 F1やF11などにブラウザが反応してしまうのでちょっと注意が必要です

   2. アプリをダウンロードしてVIALを使う
      
      下記URLを開き、画面の 'Download VIAL' をクリックします。

      https://get.vial.today/
  
       自分の環境に必要なモジュールをインストールしてVIALアプリを起動します。
       アプリ版の場合はキーマップの保存と読み込みが可能なので、可能であればこちらを推奨します。


2. デバイスリストから"ALIEN88 Mk-II"を選択し接続ボタンをクリックします

    <img src="img/remap1.png" alt="img" title="remap1" width=700>

    キーマップ編集画面が開いたら、上部タブから 'Matrix Tester'をクリック

- Test Matrixモードでは、キーボードのスイッチが正しく反応するかを確認することができます。

   すべてのキーの動作を確認してください。
   
  <img src="img/remap3.png" alt="img" title="remap3" width=700>

   ロータリーエンコーダーは出荷時はマウスホイール左右が割り当てられているので、なにか手近のアプリで試してください。


反応しないキーがあった場合 は [trouble shooting](#trouble-shooting) を参照して下さい。

すべてのキーの反応が確認できれば、組み立ては完了です


## Trouble-shooting

- 反応しないキーがある
  
  多くの場合、原因は次の2点です。順に確認して対処して下さい。

    1. キースイッチのピンが折れている

        スイッチをキーボードに乗せるときピンが折れているかもしれません。ほとんどのキーが反応しないトラブルはこれが原因です。一度スイッチを取り外して確認して下さい。
      
        もし足が折れていたらラジオペンチを使ってそっと伸ばしてから再び取り付けて下さい。

    2. スイッチソケットのハンダ不良
    
        スイッチの足も問題ない場合は、他のスイッチと一を交換してみてください。
        それでも反応がない場合は基板の問題の可能性があります。

        可能であれば基盤を取り外して裏面をよく確認してみてください。製造時もしくは輸送時に
        何らかの原因でハンダ不良になっている可能性があります。
       
        問題が解決できない場合は販売元に連絡してください。
        あなたがハッカーであればハンダを当ててリペアしてみてください。



--------
[HOME](../README.md)
