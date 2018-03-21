# Laputan Blueprints上で動作するRTCの作成方法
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

`idl`フォルダは`Laputan\Laputan Files\`以下にコピーしてください。

次に`openrtm-lua-x.y.z(x86)\clibs\`以下のファイルを全て`Laputan\Laputan Files\LuaModules\`以下にコピーしてください。

## Laputan Blueprintsの設定
`LB.exe`を実行してLaputan Blueprintsを起動してください。
`Help`->`Preference`を選択して設定ウインドウを開いてください。

`Lua IO Lib`、`Lua OS Lib`のチェックボックスをオンにしてください。


## RTC作成
RTC BuilderによるRTCの基本的な作成手順は以下のページを参考にしてください。

* [RTC作成手順](RTC作成手順)

上のページの作成手順に従って、以下の仕様のRTCを作成してください。

### 基本プロファイル
|パラメータ名|設定値|
|---|---|



### インポート
|パラメータ名|設定値|
|---|---|---|---|

## LB-Dataファイルの編集
Laputan Blueprintsのサンプル`car.lbd`を編集します。



## 動作確認
### RTC起動
### RTSystem作成