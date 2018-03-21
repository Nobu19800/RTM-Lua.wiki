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

![openrtmlua340](https://user-images.githubusercontent.com/6216077/37710309-97ec79f4-2d50-11e8-9f3c-3efd55eac308.png)


次に`openrtm-lua-x.y.z(x86)\clibs\`以下のファイルを全て`C:\Program Files\V-REP3\V-REP_PRO_EDU\`以下にコピーしてください。


![openrtmlua360](https://user-images.githubusercontent.com/6216077/37710315-9af9581a-2d50-11e8-803d-560ab910f990.png)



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
![openrtmlua380](https://user-images.githubusercontent.com/6216077/37711260-7f81a71a-2d53-11e8-8af2-60da43c26fe0.png)
![openrtmlua390](https://user-images.githubusercontent.com/6216077/37711268-858b96ac-2d53-11e8-86e6-6f98ca931ed9.png)
![openrtmlua420](https://user-images.githubusercontent.com/6216077/37711275-8b10246c-2d53-11e8-940d-0753acb63c8c.png)
![openrtmlua430](https://user-images.githubusercontent.com/6216077/37711279-8f7d9eee-2d53-11e8-99f3-49e041036896.png)

### RTSystem作成