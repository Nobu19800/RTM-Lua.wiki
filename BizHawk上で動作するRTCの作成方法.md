# BizHawk上で動作するRTCの作成方法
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


次に`openrtm-lua-x.y.z(x86)\clibs\`以下のファイルを全て`BizHawk-1.12.2\`以下にコピーしてください。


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


## ROMの入手
BizHawkで動作可能なROMイメージを入手してください。
市販のゲームソフトのROMイメージのダウンロードは違法のため、以下のようなフリーのROMイメージを入手してください。

* [TkShoot 1.00(NES研究室)](http://hp.vector.co.jp/authors/VA042397/nes/games.html#TKSHOOT)

## 動作確認
### BizHawkの起動
`EmuHawk.exe`をダブルクリックして実行してください。

### RTC起動
### RTSystem作成