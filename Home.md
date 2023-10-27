# 配信のーと
## 概要
OBS（Open Broadcaster Software）の配信開始を検知して自動ツイートを行うスクリプトです。  
デフォルト設定では配信開始時、および1時間経過するごとにツイートされます。

## 必要なもの
* Python 3.11系（3.12で動かない可能性あり）
* pip

## Python 3.11のインストールとスクリプトのダウンロード
1. Python 3.11.xのインストール  （**3.12.0など、3.11系以外では動かない可能性があります**）  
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
.\python.exe .\get-pip.py install tweepy datetime
```
## Twitter Developer Portalの設定
1. Twitter開発者プラットフォームにアクセス、ログインします。  
https://developer.twitter.com/ja

2. 無料アカウントを作成を選びます。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/3096b2f9-d719-41fa-badb-2462ec12a502" width="592px">

3. APIの使用用途を記述します。  
英語で記述する必要がありますが、DeepLなどの翻訳ツールを使った英語で問題ありません。
250文字以上必要なためかさ増しした日本語が必要です。 <br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/556624ed-8885-43d2-9823-99e600d27109" width="50%"> 

**例**
```
私はTwitter APIを使って定期的に自分のストリーミングを宣伝するスクリプトを作成しようと考えています。
OBSではPythonを使ったスクリプトを読み込むことができるため、OBSの配信開始イベントにフックしてPythonスクリプトを実行し、
1時間毎に自動でツイートを行います。また、配信終了も自動で検知してスクリプトを自動で終了します。
```
**DeepL翻訳**
```
I'm thinking of using the Twitter API to create a script that periodically advertises my streaming, 
and since OBS can load scripts using Python, I can hook into OBS's start of streaming event and run the Python script,
automatically every hour. tweets. It also automatically detects the end of distribution and automatically terminates the script.
```

4. ダッシュボードまで進んでCreate Projectをクリックします。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/a7929f79-2e45-492f-b3a8-a1bf9cecdf34" width="592px">

5. 以下適当にアプリ名などを決めていきます。適当で問題ありません。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/2bb08a28-a1c1-4376-a472-900d32a14b23" width="40%"><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/07023bb1-b7a6-432f-9269-1023466ed162" width="40%"><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/fe3de9ef-9b23-43e2-ab49-5db04f786fb4" width="40%"><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/ac1ef89c-5a5d-45f5-97f1-1afe96618d71" width="40%">

6. APIキーとAPIシークレットキーが表示されるのでメモ帳などに保存しておきます。紛失した場合再生成はできますが、再生成するたびに違うキーに変更されます。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/b94a218e-a977-43dd-9090-6ec7c40ccd51" width="50%">

7. 作成したアプリのUser Authentication Settingsをクリックします。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/cee0fe1b-a4df-4da9-a86e-14c533022fae" width="592px">

8. デフォルトでは読み込み権限のみになっているので書き込み権限も付与します。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/3323b1f2-bc37-43a7-b08d-bf0bf91e39d9">

9. 以下webページなどが要求されますがないのでlocalhostとexample.comを入れておきます。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/1366b45c-daa2-47d8-b495-6f065c16ec8f" width="50%">

10. クライアントIDとクライアントシークレットキーが表示されますが、今回は使用しません。

11. Access TokenとシークレットトークンをGenerateし、保存します。<br><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/b1da6320-90a5-4de0-872a-d01495b18aac" width="50%"><img src="https://github.com/tazu-yyy/obs-tweet/assets/2570904/4498ed03-7f8d-42e3-9551-2aed30083683" width="50%">

## OBSの設定
1. ツールからスクリプトを選びます。  
![obs_tweet17](https://github.com/tazu-yyy/obs-tweet/assets/2570904/41d89bdf-9fbf-4d3f-ac69-e345983dc95a)

1. Pythonの設定タブを選択し、上でインストールしたPythonのフォルダを選択します  
![python](https://github.com/tazu-yyy/obs-tweet/assets/2570904/fc29f011-8492-42d1-8064-f77e1d6f209f)

1. obs_tweet.pyを追加し、右側のフォームに「配信タイトル」「保存しておいたキー」を入力します。  
![obs_tweet21](https://github.com/tazu-yyy/obs-tweet/assets/2570904/fa95482a-78e3-42e8-9f1e-78d13fbbc0bb)

1. Twitchのように配信前からURLがわかる場合、「宣伝したいURL」を入力します。配信開始と同時に自動でツイート機能を実行したい場合は「配信開始時に自動実行」にチェックを入れます。

1. 配信を開始します。

1. Youtube Liveなどの配信後に宣伝URLがわかる場合、「宣伝したいURL」を入力し、**ツイート開始ボタンをクリック**します。  
※配信開始後に宣伝URLがわかる場合は「配信開始時に自動実行」機能は使えませんのでチェックを入れないでください。

※正しく動作しない場合スクリプトログをクリックしてエラーが表示されてないか確認してください。