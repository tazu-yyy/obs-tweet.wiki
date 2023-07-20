## obs-tweet
### 概要
OBS（Open Broadcaster Software）の配信開始を検知して自動ツイートを行うスクリプトです。  
デフォルト設定では配信開始時、および1時間経過するごとにツイートされます。

### 必要なもの
* Python 3.10以上
* pip

### インストール手順
1. Pythonのインストール  
Pythonをインストールしていない場合は、[Python公式サイト](https://www.python.org/downloads/windows/)から最新のPython 3.xをのembedをダウンロード、展開します。  
![obs_tweet01](https://github.com/tazu-yyy/obs-tweet/assets/2570904/151eefa3-4925-4153-a80e-5f143f56469a)
![obs_tweet02](https://github.com/tazu-yyy/obs-tweet/assets/2570904/92428261-e25c-4825-b785-2570485a55d4)

1. get-pip.pyをダウンロード  
https://bootstrap.pypa.io/get-pip.py  
上のリンクを右クリックし、名前をつけてリンク先を保存。
保存したget-pip.pyを、python.exeのある場所に移動します。  
![obs_tweet03](https://github.com/tazu-yyy/obs-tweet/assets/2570904/0fdd8738-ed41-4e62-80e6-e9803c505b80)

1. obs_tweet.pyをダウンロード  
https://raw.githubusercontent.com/tazu-yyy/obs-tweet/main/obs_tweet.py  
上のリンクを右クリックし、名前をつけてリンク先を保存。好きな場所に保存します。

1. Pythonの設定を行う  
展開したPythonのフォルダの何もないところでShiftを押しながら右クリックをし、「PowerShellウィンドウをここで開く」を選択します。  
![obs_tweet04](https://github.com/tazu-yyy/obs-tweet/assets/2570904/fb372b33-24c8-4f9d-a26a-d53fbca169bb)

以下のコマンドを実行します。
```shell
.\python.exe .\get-pip.py install -r .\requirements.txt
```
### Twitter Developer Portalの設定

### OBSの設定
