## MoonScriptとは？

* https://moonscript.org/

Luaトランスレータ言語です。ロゴがダサいのが特徴です。
MoonScriptは以下のようなコードを記述します。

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