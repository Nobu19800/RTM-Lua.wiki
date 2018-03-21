# V-REP上で動作するRTCの作成方法
## V-REPのインストール
以下からV-REPのインストーラーを入手してインストールしてください。

* http://www.coppeliarobotics.com/downloads.html

## V-REPにOpenRTM Lua版をインストール
BizHawkをインストールしたフォルダ(`C:\Program Files\V-REP3`)にOpenRTM Lua版の各ファイルをコピーします。

以下から64bit用のOpenRTM Lua版ファイル一式(OpenRTM Lua x.y.z 64bit)をダウンロードしてください。

* [ダウンロード](ダウンロード)

OpenRTM Lua版からBizHawkにファイルをコピーします。

`openrtm-lua-x.y.z(x86)\lua\`以下のファイルを全て`C:\Program Files\V-REP3\V-REP_PRO_EDU\lua\`以下にコピーしてください。


次に`openrtm-lua-x.y.z(x86)\clibs\`以下のファイルを全て`C:\Program Files\V-REP3\V-REP_PRO_EDU\`以下にコピーしてください。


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

## 動作確認
### RTC起動
### RTSystem作成