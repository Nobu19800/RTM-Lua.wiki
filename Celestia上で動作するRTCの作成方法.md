以下のページに移動しました。

* https://nobu19800.github.io/RTM-Lua/docs/


## 概要
## Celestiaの入手
## CelestiaにOpenRTM Lua版をインストール

`lua5.1.dll`の上書きが必要。

## Celestiaの設定

`celestia.cfg`の編集が必要。

<pre>
  ScriptSystemAccessPolicy "allow"
</pre>

## RTC作成

<pre>
celestia:requestsystemaccess()
</pre>

## 動作確認