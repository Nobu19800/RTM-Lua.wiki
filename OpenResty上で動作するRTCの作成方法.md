## 概要
## Celestiaの入手
## CelestiaにOpenRTM Lua版をインストール

`lua51.dll`の上書きが必要。

idlディレクトリの位置には注意が必要。

## RTC作成

<pre>
package.path = package.path..";./lua/?.lua"
package.cpath = package.cpath..";./clibs/?.dll"
</pre>

## 動作確認