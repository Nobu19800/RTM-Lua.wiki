## 概要
このページではゲームエミュレータBizHawk上で動作するRTCを作成して、以下のようにPython版サンプルコンポーネントのジョイスティックコンポーネントと接続してゲームを操作するシステムの作成を行います。

* https://www.youtube.com/watch?v=5dYfUjRzzQ8

## BizHawkの入手
以下からBizHawk 1.12.2をダウンロードして適当な場所に展開してください。

* https://github.com/TASVideos/BizHawk/releases/tag/1.12.2

※1.13.0以降のバージョンでは何故か動作できていません。

## BizHawkにOpenRTM Lua版をインストール
BizHawkを展開したフォルダにOpenRTM Lua版の各ファイルをコピーします。

以下から32bit用のOpenRTM Lua版ファイル一式(OpenRTM Lua x.y.z 32bit)をダウンロードしてください。

* [ダウンロード](ダウンロード)

OpenRTM Lua版からBizHawkにファイルをコピーします。

`openrtm-lua-x.y.z(x86)\lua\`以下のファイルを全て`BizHawk-1.12.2\Lua\`以下にコピーしてください。

![openrtmlua220](https://user-images.githubusercontent.com/6216077/37710270-7aa40934-2d50-11e8-9f3c-0c654bc6bab6.png)


次に`openrtm-lua-x.y.z(x86)\clibs\`以下のファイルを全て`BizHawk-1.12.2\`以下にコピーしてください。

![openrtmlua230](https://user-images.githubusercontent.com/6216077/37710277-7d9883ae-2d50-11e8-953e-b110d209d5a4.png)


## RTC作成
RTC BuilderによるRTCの基本的な作成手順は以下のページを参考にしてください。

* [RTC作成手順](RTC作成手順)

上のページの作成手順に従って、以下の仕様のRTCを作成してください。

### 基本プロファイル
|||
|---|---|
|モジュール名|BizHawkSample|


### インポート
|||
|---|---|
|ポート名|in|
|データ型|RTC::TimedFloatSeq|


![openrtmlua240](https://user-images.githubusercontent.com/6216077/37710279-80d5d2ec-2d50-11e8-9fd7-e35613d4081e.png)


### ファイル編集

## ROMの入手
BizHawkで動作可能なROMイメージを入手してください。
市販のゲームソフトのROMイメージのダウンロードは違法のため、以下のようなフリーのROMイメージを入手してください。

* [TkShoot 1.00(NES研究室)](http://hp.vector.co.jp/authors/VA042397/nes/games.html#TKSHOOT)

## 動作確認
### BizHawkの起動
`EmuHawk.exe`をダブルクリックして実行してください。

![openrtmlua70](https://user-images.githubusercontent.com/6216077/37710168-2e32b99c-2d50-11e8-9a67-2a6d3af88d08.png)

`Emulation`->`Pause`をクリックしてゲームを一時停止してください。

![openrtmlua90](https://user-images.githubusercontent.com/6216077/37710175-30e36b32-2d50-11e8-9dfc-8d26ec9e6102.png)


### RTC起動
`Tools`->`Lua Console`をクリックしてLua Consoleウインドウを表示してください。

![openrtmlua80](https://user-images.githubusercontent.com/6216077/37710172-2fb1a936-2d50-11e8-9c54-7d61c6ea57d0.png)

`Open Script`ボタンをクリックしてファイルを開いてください。

![openrtmlua100](https://user-images.githubusercontent.com/6216077/37710200-476d6538-2d50-11e8-8584-b5a318a818b3.png)

### RTSystem作成

`Emulation`->`Pause`をクリックするとゲームを再開します。

![openrtmlua90](https://user-images.githubusercontent.com/6216077/37710175-30e36b32-2d50-11e8-9dfc-8d26ec9e6102.png)
