## 概要
このページでは物理シミュレータLaputan Blueprints上で動作する上で動作するRTCを作成して、以下のようにPython版サンプルコンポーネントのジョイスティックコンポーネントと接続して車体を操作するシステムの作成を行います。

* https://www.youtube.com/watch?v=FS52TlHDKiU

## Laputan Blueprintsの入手
以下からLaputan Blueprintsを入手してください。

* https://sites.google.com/site/laputanblueprints2016/do

## Laputan BlueprintsにOpenRTM Lua版をインストール
Laputan Blueprintsを展開したフォルダにOpenRTM Lua版の各ファイルをコピーします。

以下から32bit用のOpenRTM Lua版ファイル一式(OpenRTM Lua x.y.z 32bit)をダウンロードしてください。

* [ダウンロード](ダウンロード)

OpenRTM Lua版からLaputan Blueprintsにファイルをコピーします。

`openrtm-lua-x.y.z(x86)\lua\`以下のファイルの内`idl`フォルダ以外を全て`Laputan\Laputan Files\LuaModules\`以下にコピーしてください。
ファイルを上書きするかどうか聞かれますが、構わずコピーしてください。

![openrtmlua260](https://user-images.githubusercontent.com/6216077/37710287-86942c6a-2d50-11e8-8b74-a3ba3fadbaa8.png)



`idl`フォルダは`Laputan\Laputan Files\`以下にコピーしてください。

![openrtmlua290](https://user-images.githubusercontent.com/6216077/37710299-8fe0648c-2d50-11e8-90ac-0e018d95076f.png)



次に`openrtm-lua-x.y.z(x86)\clibs\`以下のファイルを全て`Laputan\Laputan Files\LuaModules\`以下にコピーしてください。

![openrtmlua270](https://user-images.githubusercontent.com/6216077/37710296-8d201ff8-2d50-11e8-9e48-4c41aec1d5de.png)


## Laputan Blueprintsの設定
`LB.exe`を実行してLaputan Blueprintsを起動してください。
`Help`->`Preference`を選択して設定ウインドウを開いてください。

![openrtmlua140](https://user-images.githubusercontent.com/6216077/37710208-4c02cef8-2d50-11e8-924a-3e5454fecbb3.png)


`Lua IO Lib`、`Lua OS Lib`のチェックボックスをオンにしてください。

![openrtmlua150](https://user-images.githubusercontent.com/6216077/37710209-4df6c296-2d50-11e8-89c8-720c434cadd3.png)


## RTC作成
RTC BuilderによるRTCの基本的な作成手順は以下のページを参考にしてください。

* [RTC作成手順](RTC作成手順)

上のページの作成手順に従って、以下の仕様のRTCを作成してください。

### 基本プロファイル
|||
|---|---|
|モジュール名|LBSample|



### インポート
|||
|---|---|
|ポート名|in|
|データ型|TimedFloatSeq|

## LB-Dataファイルの編集
Laputan Blueprintsのサンプル`car.lbd`を編集します。
`Open bluprint`ボタンを押してファイルを選択してください。
![openrtmlua160](https://user-images.githubusercontent.com/6216077/37710218-541e0b66-2d50-11e8-802d-114a82b43e9b.png)

`car.lbd`を開いたら、`Edit Controls`ボタンを押して`Controls`ウインドウを開いてください。
![openrtmlua170](https://user-images.githubusercontent.com/6216077/37710221-567b8dfc-2d50-11e8-9d75-68941dc8fe0a.png)

右側に表示された`Controls`ウインドウの下の赤枠のタブを開いてボタンをクリックしてください。
![openrtmlua180](https://user-images.githubusercontent.com/6216077/37710237-650571da-2d50-11e8-8847-2509b2b7ee13.png)

`Lubricator`ウインドウに表示されたソースコードを編集します。
![openrtmlua190](https://user-images.githubusercontent.com/6216077/37710256-710a545a-2d50-11e8-8ca4-95b5828f7ce0.png)

以下のコードを上書きしてください。


念のために`Save blueprint`ボタンを押してファイルを保存してください。
![openrtmlua200](https://user-images.githubusercontent.com/6216077/37710263-75e015f0-2d50-11e8-9bb0-362cf3cdb8c0.png)






## 動作確認
### RTC起動
RTC Builderで生成した`LBSample.lua`を`Laputan\Laputan Files\LuaModules\`以下にコピーしてください。
![openrtmlua370](https://user-images.githubusercontent.com/6216077/37711256-7b70a36a-2d53-11e8-8780-568e7266ae59.png)

LB上で`Experiment/Design`ボタンを押すとシミュレーションを開始します。
![openrtmlua210](https://user-images.githubusercontent.com/6216077/37710266-77d3511a-2d50-11e8-9953-a0d834e8e9ac.png)



### RTSystem作成