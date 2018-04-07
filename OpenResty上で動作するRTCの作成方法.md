## 概要
このページではWEBアプリサーバーOpenResty上で動作するRTCを作成して、以下のようにPython版サンプルコンポーネントのジョイスティックコンポーネントと接続してWEBブラウザ上でジョイスティックの位置を表示するシステムの作成を行います。

* 

## OpenRestyの入手
以下からopenresty-1.13.6.1-win32.zipをダウンロードして適当な場所に展開してください。

* https://openresty.org/en/download.html

## ディレクトリ構成
以下のサイトを参考にしてディレクトリを作成する。

* (OpenRestyはどれくらいお気軽なウェブアプリ環境なのか。)[https://qiita.com/mah0x211/items/8870d7d1063f3d754076]

<pre>
rtc-server
    |
    |----conf
    |     |----mime.types
    |     |----nginx.conf
    |
    |----logs
    |     |----access.log
    |     |----error.log
    |
    |----luahooks
    |     |----image.lua
    |
    |
    |----public
    |      |----images
    |              |----index.html
    |              |----sample.html
    |              |----test.gif
</pre>

`nginx.conf`には以下のように記述してください。

<pre>
worker_processes    1;
events {
    worker_connections  1024;
    accept_mutex_delay  100ms;
}

http {
    sendfile            on;
    tcp_nopush          on;
    include             mime.types;
    default_type        text/html;
    index               index.html;

    #
    # log settings
    #
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  logs/access.log main;

    # 
    # lua global settings
    #
    lua_package_path        '$prefix/luahooks/?.lua;;';
    lua_check_client_abort  on;
    lua_code_cache          on;

    #
    # initialize script
    #
    init_by_lua_file        luahooks/init.lua;

    #
    # public
    #
    server {
        listen      1080;
        root        public/images;

        #
        # content handler
        #
        location /index.html {
            default_type text/html;
            content_by_lua_file        luahooks/image.lua;
        }
    }
}
</pre>

`test.gif`には以下のような画像を用意してください。

![test](https://user-images.githubusercontent.com/6216077/38457885-4d09958c-3ad1-11e8-8d34-febc84097171.gif)

`sample.html`には以下のように記述してください。

* https://github.com/Nobu19800/RTM-Lua-Sample/blob/master/OpenRestySample/rtc-server/public/images/sample.html

## OpenRestyにOpenRTM Lua版をインストール


`rtc-server`のフォルダにOpenRTM Lua版の各ファイルをコピーします。

以下から32bit用のOpenRTM Lua版ファイル一式(OpenRTM Lua x.y.z 32bit)をダウンロードしてください。

* [ダウンロード](ダウンロード)

OpenRTM Lua版からOpenRestyにファイルをコピーします。

openrtm-lua-x.y.z(x86)\lua\以下のファイルを`idl`フォルダ以外全てrtc-server\Lua\以下にコピーしてください。



`lua51.dll`の上書きが必要。

idlディレクトリの位置には注意が必要。


### Lua CJSONのビルド

データはJSON形式で取得しますが、Lua CJSONはこちらでバイナリを用意していないのでビルドしてください。

以下からソースコードをダウンロードしてCMake、Visual Studioでビルドしてください。

* https://github.com/mpx/lua-cjson

Visual Stduio 2017の場合はビルド時にエラーが出ます。
CMakeLists.txtの以下の部分を削除してからビルドしてください。

<pre>
add_definitions(-Dsnprintf=_snprintf)
</pre>

## RTC作成

<pre>
package.path = package.path..";./lua/?.lua"
package.cpath = package.cpath..";./clibs/?.dll"
</pre>

## 動作確認