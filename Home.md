# OpenRTM Lua版
## 概要
このページではOpenRTM Lua版について説明します。

### RTミドルウェアとは？
[RTミドルウェア(RTM)](http://www.openrtm.org/openrtm/ja)はソフトウェアモジュールを組み合わせてロボットシステムを構築するための標準規格です。
ソフトウェアモジュールを**RTコンポーネント(RTC)**、ロボットシステムを**RTシステム**と呼びます。
既存のRTミドルウェアの実装として以下のようなものがあります。


|名称|製作元|言語|OS|コメント|
|:---|:---|:---|:---|:---|
|[OpenRTM-aist](http://www.openrtm.org/openrtm/ja)|産総研|C++、Java、Python|Windows、Linux、VxWorks、QNX。Macは公式ではサポートしていない。|もっとも使われているRTM実装(広く使われているとは言っていない)。OpenRTM-aistにはキラーアプリケーションと呼べるものが何もないため今一つ流行っていない。|
|[OpenRTM.NET](http://www.sec.co.jp/robot/openrtmnet/introduction.html)|SEC|.NET系(C#、Visual Basic.NET等)|Windows|.NET版RTミドルウェア。更新の頻度が少なく、最近はあまり使っていない。|
|[RTM on Android](http://www.sec.co.jp/robot/rtm_on_android/introduction.html)|SEC|Java|Android|Android版RTミドルウェア。使っていない。|
|HRTM|本田R&D|C++|Windows、Ubuntu、VxWorks|FSM4RTCのサポート等。オープンソースではないため外部では使われていない。|
|OpenRTM-erlang|産総研|Erlang||Erlang自体使ったことが無いのでよく分かりません。|
|OPRoS|ETRI|||よく知りません|
|GostaiRTC|GOSTAI、THALES|C++||よく知りません|


### OpenRTM Lua版の特徴

OpenRTM Lua版を使用することにより、既存のアプリケーション上でRTCを起動してC++やPythonのRTCと接続したり、Luaのライブラリを活用したRTCを作成するという事ができます。


OpenRTM Lua版には以下の3つの特徴があります。
#### 軽量
ソフトウェア一式で2MB程度と、他のRTミドルウェアの実装に比べて非常に軽量です。

Lua(2MB)>>>>C++(8MB)>Python(10MB以上)>>>Java(笑)

<!-- 
動作中のメモリ使用量もPython版と比較して小さくなっています。

以下はConsoleInコンポーネント実行時のメモリ使用量です。

C++(2.1MB)>>>Lua(12.5MB)>Python(15.3MB)>>Java(22.0MB)
-->

#### 他のソフトウェアへの組み込みが可能
Luaスクリプティング機能のあるソフトウェアであれば組み込み可能です。

以下は手元で動作確認したソフトウェアです。

AviUtlやNScripter2上でもRTCを起動できますが、実用性は皆無です。

剛体シミュレータ、ゲーム開発ツール等と相性がいいです。

例：

* V-REP, https://www.youtube.com/watch?v=EaQ2oOxfhSY
* BizHawk, https://www.youtube.com/watch?v=5dYfUjRzzQ8
* Laputan Blueprints, https://www.youtube.com/watch?v=FS52TlHDKiU
* AviUtl
* NScripter2
* LÖVE

#### 高速
JITコンパイラのLuaJIT利用により、C++に匹敵する速度で動作が可能です。

### OpenRTM Lua版を使う事による、RTMユーザーにとってのメリット
既存のRTMに対応していないアプリケーションをRTC化することにより、様々なRTシステムが開発可能になります。

またPythonでは処理が遅い、メモリ使用量が大きい部分をLuaJITで動作するRTCで実装することで、スクリプト言語による効率的な開発と高速な処理を両立させることが可能です。

### OpenRTM Lua版を使う事による、非RTMユーザーにとってのメリット
Luaスクリプト機能をサポートしているアプリケーションを様々なデバイス、あるいは他のアプリケーションと接続可能にします。
例えばLaputan Blueprints上の車、飛行機等をLEGO Mindstorms EV3のデバイスで操作するということができます。


## ダウンロード
* [OpenRTM Lua 0.1.1](https://drive.google.com/a/nobu777.net/uc?authuser=0&id=1GifXYwg9fkym20ijqrYwdqPaY4Spqb--&export=download)
* [OpenRTM Lua 0.1.0](https://drive.google.com/a/nobu777.net/uc?authuser=0&id=1So8CKFvfHM2dOEOsLggKd6M3V-Rx16E8&export=download)

## 動作確認
ダウンロードしたファイルを展開して、バッチファイルを起動するとサンプルコンポーネントが起動します。

* ConsoleIn.bat
* ConsoleOut.bat
* SeqIn.bat
* SeqOut.bat
* MyServiceConsumer.bat
* MyServiceProvider.bat
* ConfigSample.bat

RTSystemEditor、ネームサーバーはOpenRTM-aistのものを使用してください。

* [OpenRTM-aist](http://www.openrtm.org/openrtm/ja/node/6026)

## インストール方法
Lua for WindowsによりLuaをインストールしてください。

* [Lua for Windows](https://github.com/rjpcomputing/luaforwindows/releases)

Luaをインストールしたフォルダのluaフォルダに、[OpenRTM Lua版のソースコード](https://github.com/Nobu19800/RTM-Lua/archive/master.zip)のopenrtmフォルダをコピーしてください。

* 例：C:\Program Files (x86)\Lua\5.1\lua\openrtm


[LUA-RFC-4122-UUID-Generator](https://github.com/tcjennings/LUA-RFC-4122-UUID-Generator)をダウンロードして、luaフォルダ以下にLUA-RFC-4122-UUID-Generatorという名前のフォルダ名でコピーしてください。

* 例：C:\Program Files (x86)\Lua\5.1\lua\LUA-RFC-4122-UUID-Generator

これで完了です。

## RTC作成方法
ConsoleIn.luaのサンプルを例に、RTC作成方法を説明します。

### IDLパス指定
RTC.idl等のIDLファイルが存在するディレクトリのパスを指定する必要があります。
この部分についてはほかのRTM実装と勝手が違うので注意してください。

`openrtm_idl_path = "../idl"`

### モジュールロード
以下のようにモジュールのロードを行います。

<pre>
local Manager = require "openrtm.Manager"
local Factory = require "openrtm.Factory"
local Properties = require "openrtm.Properties"
local RTObject = require "openrtm.RTObject"

local InPort = require "openrtm.InPort"
local OutPort = require "openrtm.OutPort"
local CorbaConsumer = require "openrtm.CorbaConsumer"
local CorbaPort = require "openrtm.CorbaPort"
</pre>

### RTCの仕様を定義
以下のようにRTCの仕様を定義したテーブルを作成します。

<pre>
local consolein_spec = {
  "implementation_id","ConsoleIn",
  "type_name","ConsoleIn",
  "description","Console output component",
  "version","1.0",
  "vendor","Vender Name",
  "category","example",
  "activity_type","DataFlowComponent",
  "max_instance","10",
  "language","Lua",
  "lang_type","script"}
</pre>

### RTCのテーブル作成
RTCのテーブルを作成する関数を定義します。

<pre>
local ConsoleIn = {}
ConsoleIn.new = function(manager)
	local obj = {}
	setmetatable(obj, {__index=RTObject.new(manager)})
	function obj:onInitialize()
	   (省略)
	end
	function obj:onExecute(ec_id)
	   (省略)
	end

	return obj
end
</pre>

### データポート
アウトポート、インポート、サービスポートをonInitialize関数で追加します。

* アウトポート
<pre>
	function obj:onInitialize()
		self._d_out = {tm={sec=0,nsec=0},data=0}
		self._outOut = OutPort.new("out",self._d_out,"::RTC::TimedLong")
		self:addOutPort("out",self._outOut)

		return self._ReturnCode_t.RTC_OK
	end
</pre>

* インポート
<pre>
	function obj:onInitialize()
		self._d_in = {tm={sec=0,nsec=0},data=0}
		self._inIn = InPort.new("in",self._d_in,"::RTC::TimedLong")
		self:addInPort("in",self._inIn)

		return self._ReturnCode_t.RTC_OK
	end
</pre>

`OutPort.new("out",self._d_out,"::RTC::TimedLong")`のように、データ型は文字列で指定する必要があります。

### サービスポート(プロバイダ)
プロバイダ側のサービスポートを生成するためには、まずプロバイダのテーブルを作成します。

<pre>
local MyServiceSVC_impl = {}
MyServiceSVC_impl.new = function()
	local obj = {}
		(省略)
	function obj:echo(msg)
		(省略)
	end
	function obj:get_echo_history()
		(省略)
	end
	function obj:set_value(value)
		(省略)
	end
	function obj:get_value()
		(省略)
	end
	function obj:get_value_history()
		(省略)
	end

	return obj
end
</pre>

onInitialize関数内でポートの生成、登録を行います。

<pre>
	function obj:onInitialize()
		self._myServicePort = CorbaPort.new("MyService")
		self._myservice0 = MyServiceSVC_impl.new()
		self._myServicePort:registerProvider("myservice0", "MyService", self._myservice0, "../idl/MyService.idl", "IDL:SimpleService/MyService:1.0")

		self:addPort(self._myServicePort)

		return self._ReturnCode_t.RTC_OK
	end
</pre>

`self._myServicePort:registerProvider("myservice0", "MyService", self._myservice0, "../idl/MyService.idl", "IDL:SimpleService/MyService:1.0")`のように、IDLファイル名、インターフェース名を文字列で指定する必要があります。

### サービスポート(コンシューマ)
コンシューマ側のサービスポートを追加するには、以下のようにonInitialize関数内でポートの生成、追加を行います。
`self._myServicePort:registerConsumer("myservice0", "MyService", self._myservice0, "../idl/MyService.idl")`のようにIDLファイル名を文字列で指定する必要があります。

<pre>
	function obj:onInitialize()
		self._myServicePort = CorbaPort.new("MyService")
		self._myservice0 = CorbaConsumer.new("IDL:SimpleService/MyService:1.0")
		self._myServicePort:registerConsumer("myservice0", "MyService", self._myservice0, "../idl/MyService.idl")
		self:addPort(self._myServicePort)

		return self._ReturnCode_t.RTC_OK
	end
</pre>

オペレーションを呼び出す場合は、CorbaConsumerの_ptr関数でオブジェクトリファレンスを取得して関数を呼び出します。

<pre>
self._myservice0:_ptr():set_value(val)
</pre>

### コンフィギュレーションパラメータ設定
コンフィグレーションパラメータの設定には、まずRTCの仕様にコンフィグレーションパラメータを追加します。

<pre>
local configsample_spec = {
  (省略)
  "conf.default.int_param0", "0",
  "conf.default.int_param1", "1",
  "conf.default.double_param0", "0.11",
  "conf.default.double_param1", "9.9",
  "conf.default.str_param0", "hoge",
  "conf.default.str_param1", "dara",
  "conf.default.vector_param0", "0.0,1.0,2.0,3.0,4.0"}
</pre>

onInitialize関数で変数をバインドします。
値は`_value`というキーに格納されます。

<pre>
	function obj:onInitialize()
		self._int_param0 = {_value=0}
		(省略)


		self:bindParameter("int_param0", self._int_param0, "0")
		(書略)
		return self._ReturnCode_t.RTC_OK
	end
</pre>


### コールバック定義
onExecuteコールバックなどを定義する場合についても、関数を定義して処理を記述します。

<pre>
	function obj:onExecute(ec_id)
		io.write("Please input number: ")
		local data = tonumber(io.read())
		self._d_out.data = data
		OutPort.setTimestamp(self._d_out)
		self._outOut:write()
		return self._ReturnCode_t.RTC_OK
	end
</pre>



### RTC起動の関数定義


以下のようにRTCの登録、生成関数を定義します。

<pre>
local ConsoleInInit = function(manager)
	local prof = Properties.new({defaults_str=consolein_spec})
	manager:registerFactory(prof, ConsoleIn.new, Factory.Delete)
end

function MyModuleInit(manager)
	ConsoleInInit(manager)
	local comp = manager:createComponent("ConsoleIn")
end
</pre>

### マネージャ起動
以下のようにRTC生成関数を設定してマネージャを起動します。

<pre>
local manager = Manager
manager:init({})
manager:setModuleInitProc(MyModuleInit)
manager:activateManager()
manager:runManager()
</pre>


## ライセンス
MITライセンス

## 依存ライブラリ

* [Lua-5.1](https://www.lua.org/)
* [OiL-0.4](https://webserver2.tecgraf.puc-rio.br/~maia/oil/index.html)
* [LuaIDL](https://github.com/LuaDist/luaidl)
* [loop](https://github.com/LuaDist/loop)
* [LuaSocket](https://github.com/diegonehab/luasocket)
* [LUA-RFC-4122-UUID-Generator](https://github.com/tcjennings/LUA-RFC-4122-UUID-Generator)

## 他のRTM実装とデータポート通信する場合について
OpenRTM-aist 1.0系付属のDataPort.idlはOiLでは読み込めないため、OpenRTM-aist 2.0付属のDataPort.idlが必要になります。
現状、OpenRTM-aist 1.2以前、およびOpenRTM.NETと通信する手段はありませんが、開発中のOpenRTM-aist 2.0とは通信できます。

Python版のOpenRTM-aist 2.0(開発中)のインストール方法を説明します。

まずOpenRTM-aistをインストーラーでインストールしてください。
次に[TortoiseSVN](https://ja.osdn.net/projects/tortoisesvn/)等で以下からOpenRTM-aist Python版 2.0のソースコードを入手します。

* http://svn.openrtm.org/OpenRTM-aist-Python/branches/FSM4RTC/

setup.pyの以下の部分を変更します。

<pre>
#pkg_data_files_win32 = [("Scripts", ['OpenRTM_aist/utils/rtcd/rtcd_python.exe'])]
pkg_data_files_win32 = []
</pre>

OpenRTM-aist Python版 2.0のソースコードのディレクトリに移動して以下のコマンドを実行すると、インストーラーでインストールしたOpenRTM-aistを上書きします。※パスに日本語が含まれている場合に失敗することがあります。その場合はディレクトリを変更してコマンドを実行してください。

<pre>
python setup.py build
python setup.py install
</pre>

## LuaJITの利用

## 開発メモ
### コルーチン
Luaはマルチスレッドで動作させることができません。
そのためloopライブラリではコルーチンにより順番に処理を実行するようになっていますが、yieldによりコルーチンの動作を中断しないと他の処理が実行されないということになります。
ConsoleIn.luaのサンプルを試してみたら分かりますが、標準入力等で動作を止めてしまうと、ほかの処理も実行されず完全に停止します。
このためRTSystemEditorからの操作もできません。

### OiLのバージョン
OiLの最新版は2017年9月にリリースされた0.7.0なので、0.4はかなり古いです。最新版ではSSLの通信もできるらしいです。
ただLua for Windowsでインストールするのが簡単なので、0.4でとりあえず実装はしてあります。
Lua自体も5.1.5は古いので、5.2系には移行したいと思います。OiLの0.7系への対応もそのうちやります。

## 次期リリースでの追加、修正項目

※バージョン0.4までにRTCのソースコードの記述方法を大きく変更する可能性があります。現在動作しているLuaのRTCが動作しなくなる可能性もあるのでバージョンアップ時には注意してください。0.4以降はRTCの記述方法については変更しない予定です。

### 0.2.0(3月予定)
* コマンドライン引数の処理(0.1.1で実装済み)

現状では未実装のため実装する。
* OpenHRPExecutionContextの実装(0.1.1で実装済み)

トリガー駆動の実行コンテキストを実装する。
* ステップ実行の実装(0.1.1で実装済み)

orbのrun関数ではなく、step関数により処理を進める機能を追加する。
既存のloopによる実行か、step実行かはrumManager関数の引数により選択可能にする。
step実行の場合は必ずトリガー駆動の実行コンテキストを利用する。
この変更によりAviUtlやLaputan Blueprintsにも組み込めるようになります。
* ロガー機能の実装

現状では未実装のため実装する。
ファイル出力のみ。

* OiL 0.5への対応(0.1.1で対応済み)

OiLのバージョンで場合分けする。

* RTC実装コードの見直し

RTCの実装コードの記述方法について、現在の記述方法から変更する予定です。

* IDLパス設定方法の見直し

IDLパスの設定方法は変更します。
デフォルトでManager.luaのディレクトリからの相対位置で設定します。
また、Manager初期化時の引数でも設定できるようにします。


* LuaJitの環境整備


* RTC BuilderのLuaコード出力機能実装

独自のコードを追加する予定。


* コンポーネントの動的ロード
* 起動時にRTCをアクティブ化する機能
* 起動時にコネクタを接続する機能
* コンポーネント操作関数
* マネージャのマスター・スレーブ機能(一部)
* マネージャが正常に終了するように修正
* コネクタの自動切断機能




* LuaRocks対応
パッケージマネージャLuaRocksへの対応作業を行います。

* Ubuntuへのインストール手順の整備

### 0.3.0(8月予定)

* リスナの実装
* マネージャのマスター・スレーブ機能の未実装部分の実装
* ノード、ネームサーバーの名前付けポリシー拡張

現状では未実装のため実装する。


* マニュアルの整備


### 0.4.0(11月末予定)

* OiL 0.7への対応
* Lua 5.2への対応

* SSLによる通信機能

OiL 0.7のみサポートする。

* データポートのダイレクト接続機能
* SDOサービス実装
* 複合コンポーネント
* SimulatorExecutionContextの実装

現状では未実装のため実装する。


* トピック通信機能

メッセージブローカーを経由して通信する機能。OpenRTM Lua版独自の機能ではない。
メッセージブローカー自体はC++で実装し、InPortのバイナリデータをそのままOutPortから出力する。
トピック名を指定するとメッセージブローカーのInPort、OutPortに接続する。
メッセージブローカーはそれぞれ1つずつInPort、OutPortを保持している。
そのためRTCから接続するメッセージブローカーのInPortは同じであるが、コネクタプロファイルからトピック名を取得して、対応するOutPort側のコネクタにデータを送信する。





### 実装する予定のない機能
* New、PeriodicのPublisher

Luaにはマルチスレッドがないため、実装しても意味がありません。
* FSM4RTC

相当な労力を要するため、実装予定はありません。
* 共有メモリ通信
* CORBA_IORUtilの実装
* CPUAffinity設定
* ComponentObserverの実装
* FluentBitのロガー機能
* ExtTrigExecutionContextの実装
* コネクタのタイムスタンプ機能
* トピックベースのポート接続機能

現在のところ実装予定なし。
