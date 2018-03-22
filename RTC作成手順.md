## ひな型の作成
### RTC Builderの起動

OpenRTP起動後に、ワークスペースの指定を行います。

ここで指定したディレクトリにプロジェクトが生成されるため、指定したディレクトリは覚えておいてください。
![openrtp_lua1-1](https://user-images.githubusercontent.com/6216077/37707312-152fd43e-2d46-11e8-8150-8d1be7bc99bd.png)

Welcomeページが開きますが、×を押して消してください。
![openrtp_lua2-1](https://user-images.githubusercontent.com/6216077/37707316-17978546-2d46-11e8-8b65-90189970459a.png)

右上のパースペクティブを開くボタンを押してください。
![openrtp_lua3-1](https://user-images.githubusercontent.com/6216077/37707321-1996b718-2d46-11e8-99a9-7396937bf1a5.png)

一覧から`RTC Builder`をダブルクリックするとRTC Builderが起動します。
![openrtp_lua4-1](https://user-images.githubusercontent.com/6216077/37707324-1bfc0b20-2d46-11e8-949b-0a07d3353dae.png)

### コード生成

#### プロジェクト作成
プロジェクトを作成します。
左上の`Open New RtcBuilder Editor`ボタンを押してください。
![openrtp_lua5-1](https://user-images.githubusercontent.com/6216077/37707327-1e30d48e-2d46-11e8-9a71-a936c22ca712.png)

プロジェクト名は適当な名前に設定してください。
ここでは`test_lua`と設定します。
![openrtp_lua6-1](https://user-images.githubusercontent.com/6216077/37707331-21bf3456-2d46-11e8-9349-f6719d8c451b.png)

#### 基本情報の設定
RTCの情報を入力します。
基本タブを開いている場合は、モジュール名、バージョン、カテゴリ名等の基本情報を入力することができます。
ここでは`モジュール名`に`test_lua`と設定します。

![openrtp_lua7-1](https://user-images.githubusercontent.com/6216077/37707334-23ad57de-2d46-11e8-8231-d3cdbe4693e7.png)

#### アクティビティの設定
アクティビティの設定を行います。

まずRTCの基本的な動作として**状態遷移**があります。
RTCは生成状態、**非アクティブ状態**、**アクティブ状態**、**エラー状態**の4種類が存在します。
このうち生成状態については、即座に非アクティブ状態に遷移するため特に気にする必要はありません。


![rtse_lua](https://user-images.githubusercontent.com/6216077/37748753-63a05c6a-2dc8-11e8-9e96-272dfb84f60b.png)

非アクティブ状態は処理の開始を待っている状態であり、アクティブ状態は処理を実行している状態です。
例えばロボットを制御するなどの処理はアクティブ状態時に実行するため、処理を開始するためにはアクティブ状態にする必要があります。



アクティビティには以下の種類があり、RTCの状態遷移により実行されます。
以下のアクティビティコールバック関数に、ロボットを制御するなどの処理を記述します。

|アクティビティ名|処理|
|---|---|
|onInitialize|初期化処理|
|**onActivated**|アクティブ化されるとき1度だけ呼ばれる|
|**onExecute**|アクティブ状態時に周期的に呼ばれる|
|**onDeactivated**|非アクティブ化されるとき1度だけ呼ばれる|
|onAborting|ERROR状態に入る前に1度だけ呼ばれる|
|onReset|resetされる時に1度だけ呼ばれる|
|onError|ERROR状態のときに周期的に呼ばれる|
|onFinalize|終了時に1度だけ呼ばれる|
|onStateUpdate|onExecuteの後毎回呼ばれる|
|onRateChanged|ExecutionContextのrateが変更されたとき1度だけ呼ばれる|
|onStartup|ExecutionContextが実行を開始するとき1度だけ呼ばれる|
|onShutdown|ExecutionContextが実行を停止するとき1度だけ呼ばれる|


アクティビティタブを開いてください。
今回はonExecuteコールバックのみを有効にします。
onExecuteをクリック後、下のON・OFFボタンをONに設定してください。

![openrtp_lua8-1](https://user-images.githubusercontent.com/6216077/37707337-2661bfa6-2d46-11e8-9489-3c203ca61601.png)


#### データポートの設定
データポートの設定を行います。
データポートは連続的なデータをやり取りするためのポートです。
データの出力ポートが**OutPort**、入力ポートが**InPort**です。

![rtse_lua2](https://user-images.githubusercontent.com/6216077/37749380-05806f3c-2dcb-11e8-87d0-c1a9f3baa13f.png)

今回はTimedLong型のデータをやり取りするInPort、OutPortを追加します。
データポートタブを開いてください。
以下の`Addボタン`を押すとポートを追加できます。

![openrtp_lua10-1](https://user-images.githubusercontent.com/6216077/37707345-29a9997c-2d46-11e8-806c-8f35e1a962be.png)


ポート名を変更するには、名前をクリックしてください。

##### InPortの設定

以下のInPortを設定してください。

|||
|---|---|
|ポート名|in|
|データ型|RTC::TimedLong|

##### OutPortの設定

以下のOutPortを設定してください。

|||
|---|---|
|ポート名|out|
|データ型|RTC::TimedLong|


TimedLong型はタイムスタンプ付きのLong型データを格納できます。


![openrtp_lua11-1](https://user-images.githubusercontent.com/6216077/37707348-2d0a0296-2d46-11e8-9570-41eda10ec03c.png)
![openrtp_lua12-1](https://user-images.githubusercontent.com/6216077/37707350-2fdf5a0c-2d46-11e8-945b-b017526added.png)

## ソースコード編集
![openrtp_lua13-1](https://user-images.githubusercontent.com/6216077/37707356-348067a4-2d46-11e8-8f13-fbb217106fb7.png)
![openrtp_lua14-1](https://user-images.githubusercontent.com/6216077/37707362-37cb57fc-2d46-11e8-9858-63dcc20db600.png)
![openrtp_lua15-1](https://user-images.githubusercontent.com/6216077/37707369-3a97d780-2d46-11e8-90de-d8fe7062cd4b.png)


## 動作確認
### RTC起動
### RTSystem作成
![openrtp_lua16-1](https://user-images.githubusercontent.com/6216077/37707376-3db70184-2d46-11e8-837a-9bd5c08a91dc.png)
![openrtp_lua18-1](https://user-images.githubusercontent.com/6216077/37707382-42d8f60e-2d46-11e8-853e-10969208041c.png)


#### RT System Editor起動
#### ポート接続、アクティブ化 