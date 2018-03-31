このページでは物理シミュレータV-REP上で動作する上で動作するRTCを作成して、以下のようにPython版サンプルコンポーネントのジョイスティックコンポーネントと接続して車体を操作するシステムの作成を行います。

* https://www.youtube.com/watch?v=EaQ2oOxfhSY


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
|||
|---|---|
|モジュール名|VREPSample|



### インポート
|||
|---|---|
|ポート名|in|
|データ型|RTC::TimedFloatSeq|

## 動作確認
### ロボット配置
`robots`->`mobile`->`Robotnik_Summit_XL140701.ttm`をドラックアンドドロップして配置します。
![openrtmlua380](https://user-images.githubusercontent.com/6216077/37711260-7f81a71a-2d53-11e8-8af2-60da43c26fe0.png)
`new scene(scene1)`のツリーから`Robotnik_Summit_XL`の名前の右にあるアイコンをクリックするとLuaスクリプトの編集ウインドウが起動します。
![openrtmlua390](https://user-images.githubusercontent.com/6216077/37711268-858b96ac-2d53-11e8-86e6-6f98ca931ed9.png)
その上に先ほど作成した`VREPSample.lua`のソースコードを全て上書きしてください。
![openrtmlua420](https://user-images.githubusercontent.com/6216077/37711275-8b10246c-2d53-11e8-940d-0753acb63c8c.png)
### RTC起動

V-REP上で以下のボタンを押すとシミュレーションが開始してRTCが起動します。
![openrtmlua430](https://user-images.githubusercontent.com/6216077/37711279-8f7d9eee-2d53-11e8-99f3-49e041036896.png)
### RTSystem作成