## MoonScriptとは？

* https://moonscript.org/

Luaトランスレータ言語です。ロゴがダサいのが特徴です。

Luaは言語仕様が小さいため非常に軽量に動作するという特徴がありますが、クラス、配列のようなものを定義したい場合は全てテーブルによりトリッキーなコードを記述する必要があります。

MoonScriptは以下のように、他のオブジェクト指向言語と近い形式でクラスや継承を記述できます。

<pre>
class BaseClass
    new: (v1) =>
        self.v1 = v1

    print_func: =>
        print(self.v1)

class SubClass extends BaseClass
    new: (v1,v2) =>
        super v1
        self.v2 = v2

    print_func: =>
        super!
        self.v2 += 1
        print(self.v2)

test_func = (bc) -> 
    bc\print_func!

obj = SubClass(1,2)
test_func(obj)
test_func(obj)
test_func(obj)

</pre>


見た目はLuaとだいぶ違いますが、このコードをLuaに変換して実行しています。

* Pythonのようなインデント記法
* オブジェクト指向(class)、クラスの継承
* `+=`、`-=`等の演算子
* `->`による関数定義
* オブジェクトの関数を呼び出す場合は、`\`記号で関数名を区切る
* `local`を使わなくてもローカル変数になる


他にもいろいろと違いはあるのですが、それについては以下のサイトなどを参考にしてください。

* [MoonScript 0.5.0 - Language Guide](http://moonscript.org/reference/)


## インストール
### Windows

インストール方法不明。知っている人がいれば教えてください。

### Ubuntu

LuaRocksでインストールします。

<pre>
sudo luarocks install moonscript
</pre>


## RTCの作成

ConsoleIn.moonのサンプルを例に、RTC作成方法を説明します。

### モジュールロード
以下のようにモジュールのロードを行います。

<pre>
openrtm  = require "openrtm"
openrtm_ms = require "openrtm_ms"
</pre>


###RTCの仕様を定義

以下のようにRTCの仕様を定義したテーブルを作成します。

<pre>
consolein_spec = {
  ["implementation_id"]:"ConsoleIn",
  ["type_name"]:"ConsoleIn",
  ["description"]:"Console input component",
  ["version"]:"1.0",
  ["vendor"]:"Nobuhiko Miyamoto",
  ["category"]:"example",
  ["activity_type"]:"DataFlowComponent",
  ["max_instance"]:"10",
  ["language"]:"MoonScript",
  ["lang_type"]:"script"}
</pre>


### RTCのテーブル作成

RTCをクラスで定義します。

<pre>
class ConsoleIn extends openrtm_ms.RTObject
	-- コンストラクタ
	-- @param manager マネージャ
	new: (manager) =>
		super manager
		(省略)

	-- 初期化時のコールバック関数
	-- @return リターンコード
	onInitialize: =>
		(省略)


	-- アクティブ状態の時の実行関数
	-- @param ec_id 実行コンテキストのID
	-- @return リターンコード
	onExecute: (ec_id) =>
		(省略)
</pre>


### データポート
アウトポート、インポート、サービスポートをonInitialize関数で追加します。

#### アウトポート

<pre>
	new: (manager) =>
		super manager
		-- データ格納変数
		self._d_out = openrtm.RTCUtil.instantiateDataType("::RTC::TimedLong")
		-- アウトポート生成
		self._outOut = openrtm_ms.OutPort("out",self._d_out,"::RTC::TimedLong")

	-- 初期化時のコールバック関数
	-- @return リターンコード
	onInitialize: =>
		-- ポート追加
		@addOutPort("out",self._outOut)

		return self._ReturnCode_t.RTC_OK
</pre>


データの出力を行う場合は、`self._d_out`に送信データを格納後、`self._outOut`のwrite関数を実行します。


<pre>
-- 出力データ格納
self._d_out.data = 1
-- データ書き込み
self._outOut\write()
</pre>


#### インポート

<pre>
	new: (manager) =>
		super manager
		-- データ格納変数
		self._d_in = openrtm.RTCUtil.instantiateDataType("::RTC::TimedLong")
		-- インポート生成
		self._inIn = openrtm_ms.InPort("in",self._d_in,"::RTC::TimedLong")


	-- 初期化時のコールバック関数
	-- @return リターンコード
	onInitialize: =>
		-- ポート追加
		@addInPort("in",self._inIn)

		return self._ReturnCode_t.RTC_OK
</pre>

`openrtm.RTCUtil.instantiateDataType`関数により、データを格納する変数を初期化できます。

`openrtm.OutPort.new("out",self._d_out,"::RTC::TimedLong")`のように、データ型は文字列で指定する必要があります。

入力データを読み込む場合は、`self._inIn`の`read`関数を使用します。


<pre>
-- バッファに新規データがあるかを確認
if self._inIn\isNew()
	-- データ読み込み
	data = self._inIn\read()
	print("Received: ", data)
	print("Received: ", data.data)
</pre>


### サービスポート

#### プロバイダ

プロバイダ側のサービスポートを生成するためには、まずプロバイダのクラスを定義します。

<pre>
-- @class MyServiceSVC_impl
-- サービスプロバイダ
class MyServiceSVC_impl
	-- コンストラクタ
	new: () =>
		self._echoList = {}
		self._valueList = {}
		self._value = 0
		
	-- echoオペレーション
	-- @param msg 入力文字列
	-- @return msgと同じ文字列
	echo: (msg) =>
		table.insert(self._echoList, msg)
		print("MyService::echo() was called.")
		oil = require "oil"
		for i =1,10
			print("Message: ", msg)
			openrtm.Timer.sleep(0.1)
		
		print("MyService::echo() was finished.")
		return msg

	-- get_echo_historyオペレーション
	-- @return echoリスト
	get_echo_history: () =>
		CORBA_SeqUtil = require "openrtm.CORBA_SeqUtil"
		print("MyService::get_echo_history() was called.")
		openrtm.CORBA_SeqUtil.for_each(self._echoList, seq_print())
		return self._echoList

	-- set_valueオペレーション
	-- @param value 設定値
	set_value: (value) =>
		table.insert(self._valueList, value)
		self._value = value
		print("MyService::set_value() was called.")
		print("Current value: ", self._value)


	-- get_valueオペレーション
	-- @return 現在の設定値
	get_value: () =>
		print("MyService::get_value() was called.")
		print("Current value: ", self._value)
		return self._value
    
	-- get_value_historyオペレーション
	-- @return 値リスト
	get_value_history: () =>
		CORBA_SeqUtil = require "openrtm.CORBA_SeqUtil"
		print("MyService::get_value_history() was called.")
		openrtm.CORBA_SeqUtil.for_each(self._valueList, seq_print)
		return self._valueList
</pre>


onInitialize関数内でポートの生成、登録を行います。

<pre>
	new: (manager) =>
		super manager
		-- サービスポート生成
		self._myServicePort = openrtm_ms.CorbaPort("MyService")
		-- プロバイダオブジェクト生成
		self._myservice0 = MyServiceSVC_impl()

	-- 初期化時のコールバック関数
	-- @return リターンコード
	onInitialize: =>
		-- サービスポートにプロバイダオブジェクトを登録	
		self._myServicePort\registerProvider("myservice0", "MyService", self._myservice0, "idl/MyService.idl", "IDL:SimpleService/MyService:1.0")
		-- ポート追加
		@addPort(self._myServicePort)

		return self._ReturnCode_t.RTC_OK
</pre>

`self._myServicePort\registerProvider("myservice0", "MyService", self._myservice0, "../idl/MyService.idl", "IDL:SimpleService/MyService:1.0")`のように、IDLファイル名、インターフェース名を文字列で指定する必要があります。



### サービスポート

#### コンシューマ

コンシューマ側のサービスポートを追加するには、以下のようにonInitialize関数内でポートの生成、追加を行います。 `self._myServicePort\registerConsumer("myservice0", "MyService", self._myservice0, "../idl/MyService.idl")`のようにIDLファイル名を文字列で指定する必要があります。


<pre>
	new: (manager) =>
		super manager
		-- サービスポート生成
		self._myServicePort = openrtm_ms.CorbaPort("MyService")
		-- コンシューマオブジェクト生成
		self._myservice0 = openrtm_ms.CorbaConsumer("IDL:SimpleService/MyService:1.0")



	-- 初期化時のコールバック関数
	-- @return リターンコード
	onInitialize: =>
		-- サービスポートにコンシューマオブジェクトを登録
		fpath = openrtm.StringUtil.dirname(debug.getinfo(1)["short_src"])
		_str = string.gsub(fpath,"\\","/").."idl/MyService.idl"

		self._myServicePort\registerConsumer("myservice0", "MyService", self._myservice0, _str)
		-- ポート追加
		@addPort(self._myServicePort)

		return self._ReturnCode_t.RTC_OK
</pre>

オペレーションを呼び出す場合は、CorbaConsumerの`_ptr`関数でオブジェクトリファレンスを取得して関数を呼び出します。


<pre>
self._myservice0\_ptr()\set_value(val)
</pre>


### コンフィギュレーションパラメータ設定

コンフィグレーションパラメータの設定には、まずRTCの仕様にコンフィグレーションパラメータを追加します。


<pre>
configsample_spec = {
  (省略)
  ["conf.default.int_param0"]:"0",
  ["conf.default.int_param1"]:"1",
  ["conf.default.double_param0"]:"0.11",
  ["conf.default.double_param1"]:"9.9",
  ["conf.default.str_param0"]:"hoge",
  ["conf.default.str_param1"]:"dara",
  ["conf.default.vector_param0"]:"0.0,1.0,2.0,3.0,4.0"}
</pre>

onInitialize関数で変数をバインドします。 値は`_value`というキーに格納されます。

<pre>
	new: (manager) =>
		super manager
		self._int_param0 = {_value:0}
		self._int_param1 = {_value:1}
		self._double_param0 = {_value:0.11}
		self._double_param1 = {_value:9.9}
		self._str_param0 = {_value:"hoge"}
		self._str_param1 = {_value:"dara"}
		self._vector_param0 = {_value:{0.0, 1.0, 2.0, 3.0, 4.0}}
		
	-- 初期化時のコールバック関数
	-- @return リターンコード
	onInitialize: =>
		-- コンフィギュレーションパラメータを変数にバインドする
		@bindParameter("int_param0", self._int_param0, "0")
		@bindParameter("int_param1", self._int_param1, "1")
		@bindParameter("double_param0", self._double_param0, "0.11")
		@bindParameter("double_param1", self._double_param1, "9.9")
		@bindParameter("str_param0", self._str_param0, "hoge")
		@bindParameter("str_param1", self._str_param1, "dara")
		@bindParameter("vector_param0", self._vector_param0, "0.0,1.0,2.0,3.0,4.0")


		print("\n Please change configuration values from RTSystemEditor")
		return self._ReturnCode_t.RTC_OK
</pre>


### コールバック定義

onExecuteコールバックなどを定義する場合についても、関数を定義して処理を記述します。

<pre>
	onExecute: (ec_id) =>
		io.write("Please input number: ")
		data = tonumber(io.read())
		-- 出力データ格納
		self._d_out.data = data
		-- 出力データにタイムスタンプ設定
		openrtm.OutPort.setTimestamp(self._d_out)
		-- データ書き込み
		self._outOut\write()
		return self._ReturnCode_t.RTC_OK
</pre>


### RTC起動の関数定義

以下のようにRTCの登録、生成関数を定義します。

<pre>
-- ConsoleInコンポーネントの生成ファクトリ登録関数
-- @param manager マネージャ
ConsoleInInit = (manager) -> 
	prof = openrtm_ms.Properties({defaults_map:consolein_spec})
	manager\registerFactory(prof, ConsoleIn, openrtm.Factory.Delete)
	

-- ConsoleInコンポーネント生成
-- @param manager マネージャ
MyModuleInit = (manager) -> 
	ConsoleInInit(manager)
	comp = manager\createComponent("ConsoleIn")
</pre>


### マネージャ起動

<pre>
manager = openrtm.Manager
manager\init(arg)
manager\setModuleInitProc(MyModuleInit)
manager\activateManager()
manager\runManager()
</pre>