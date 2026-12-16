## スマートフォン(iPhone) との連携について

>3tene はスマートフォンにインストールした 3teneFT や mocopi アプリと連携可能です。  
>\
><font color="red">3tene との接続にはネットワークの知識が必要になります。</font>
>

### 3tene とスマートフォンの接続について

>3tene とスマートフォンを接続するにはスマートフォンの<font color="blue">通信方法を WiFi に切り替える必要</font>があります。  
>キャリア通信(docomo、au、SoftBank、楽天)のインターネット経由では接続ができません。  
>\
><font color="blue">PC とルーターを接続し、そのルーターの WiFi にスマートフォンを接続してください。</font>  
>※3tene と連携するスマートフォンを PC と同じネットワーク (SSID) に接続する必要があります。  
>\
>![画像](image/network_howto_01.png "")  
>\
>また、 PC のセキュリティソフトのファイアウォールが有効の場合に  
><font color="red">3tene とスマホアプリ(3teneFT, mocopiアプリ)の接続がブロックされる事があります。</font>  
>使用している<font color="blue">セキュリティソフト</font>のファイアウォール設定を変更する事で  
>通信が可能になります。  
>\
>ファイアウォールの設定には<font color="red">完全に無効</font>にする方法と  
><font color="red">指定したアプリのみブロック対象外</font>にする設定が用意されている場合がほとんどです。  
>\
><font color="red">ファイアウォールの完全無効はリスクを伴う</font>ので利用する場合は初回確認時のみとして、  
>3teneFT との接続確認が取れてからは<font color="blue"> 3tene の通信の許可や、ブロック対象外</font>の設定を  
>セキュリティソフトに追加して利用するようにしてください。

### ルーターの設定を確認する

><font color="red">IPv6 (64bit) 専用のネットワーク</font>だと接続できません。  
>\
><font color="red">AP 隔離が有効</font>だと同じネットワーク (SSID) でも接続できない可能性があります。  
><font color="blue">ルーターの設定で、接続端末同士の通信を禁止する機能です。</font>  
>\
>PC → インターネット：可能  
>スマホ → インターネット：可能  
>PC → スマホ：不可  
>スマホ → PC：不可  
>\
>ゲスト用や初期設定の SSID では同じ WiFi に接続した端末同士の通信を禁止している場合もあります。  
><font color="red">※SSID 名が GUEST (ゲスト)等</font>。  
>\
><font color="red">※AP 隔離はメーカーによって機能名称が異なります。</font>  
>・AP Isolation  
>・プライバシーセパレーター  
>・クライアントアイソレーション  
>・無線端末間通信禁止  
>・SSID内通信禁止  
>\
>AP 隔離が無効のネットワーク (SSID) を利用してください。
>

### ファイアウォールの設定を行う手順

><font color="red">ファイアウォールは通信を開始している状態（接続要求含む）で設定を無効にしても  
>即座に無効にはなりません。</font>  
>\
><font color="blue">対象(PCおよびスマートフォン等)が完全に通信を行っていない状態で実行してください。</font>  
>※3tene(PC) およびスマホアプリが起動していない状態をお勧めします。  
>\
>下記の操作手順で試してみてください。  
>\
><font color="blue">1. スマホアプリが起動している場合は完全に終了させる。</font>  
><font color="blue">2. PC を再起動する。</font>  
><font color="blue">3. ファイアウォールの設定を行う。  
>　※3tene がブロックされない個別登録もしくは完全無効。</font>  
><font color="blue">4. 3tene を起動する。IPアドレスを確認する。</font>  
><font color="blue">5. スマホアプリを起動する。PC の IP アドレスを設定する。</font>  
><font color="blue">6. 3tene のフェイストラッキング(iPhone)を開始する。</font>  
><font color="blue">7. スマホアプリの接続を開始する。</font>  
>\
>Windows Defender および ESET のファイアウォール設定は下記ページに記載しています。  
>[セキュリティソフトについて](AboutSecuritySoft.html)

### セキュリティソフト公式サイトへのリンク

>セキュリティソフトによってはファイアウォールの設定を行う場合に  
><font color="blue">IP アドレス、ポート番号やプロトコル(TCP、UDP等)</font>を指定する必要があります。  
>\
>各セキュリティソフトの詳しい情報はそれぞれの公式サイトなどを確認してください。  
>\
>Windows Defender ファイアウォール の設定は<a href="https://support.microsoft.com/ja-jp/help/4028544/windows-10-turn-windows-defender-firewall-on-or-off" target="_blank">こちら</a>  
>アバスト <a href="https://www.avast.co.jp/" target="_blank">公式サイト</a>  
>ウイルスバスター <a href="https://virusbuster.jp/" target="_blank">公式サイト</a>  
>カスペルスキー <a href="https://www.kaspersky.co.jp/" target="_blank">公式サイト</a>  
>ノートン <a href="https://jp.norton.com/" target="_blank">公式サイト</a>  
>マカフィー <a href="https://www.mcafee.com/japan/home/" target="_blank">公式サイト</a>  
>ESET <a href="https://eset-info.canon-its.jp/" target="_blank">公式サイト</a>


### スマホアプリでIPアドレスの設定

><font color="red">※PC を再起動するとIPアドレスの値は変わる場合がありますが</font>  
>　<font color="red">ルーターから割り当てられるIPアドレスを固定化する事で対策が可能です。</font>  
>\
>まずはスマートフォンのアプリに入力するIPアドレスを 3tene から確認します。  
>設定 → 「情報」タブを選択してIPアドレスを表示します。  
>\
><font color="blue">アダプタが複数表示される</font>場合は１つづつ入力して試してみてください。  
><font color="red">※3teneFREE は対応していないのでIPアドレスの項目は表示されません。</font>  
>\
>![画像](image/ft_iphonex_howto_02.png "")  
>

>#### 3tene のIPアドレスが複数ある場合の確認方法(iPhone)

>iPhone にネットワーク検索アプリをインストールします。  
><a href="https://itunes.apple.com/jp/app/inet-network-scanner/id340793353?mt=8" target="_blank">iNet – Network scanner</a>  
><a href="https://itunes.apple.com/jp/app/fing-network-scanner/id430921107?mt=8" target="_blank">Fing</a>  
>\
>上記のアプリでネットワーク検索を行い、3tene 側で表示されているIPアドレスと  
>同一のIPアドレスが検索結果にあれば、その値を 3teneFT に入力します。  
>\
>みつからない場合は iPhone の接続されているネットワークグループに問題があります。  

### スマートフォン(iPhone)との接続ができない場合の確認方法

>iPhone に Ping アプリをインストールします。  
>IPアドレスに Ping を送信して応答があるかを確認してください。  
>\
> → 応答が無い場合はネットワークグループの接続が正しくありません。  
>　　1. WiFi 接続やルーターへの接続、ルーター設定を確認してください。  
>　　2. ルーターが不要なテザリング接続を試してみてください。  
>\
> → 応答がある場合はセキュリティで弾かれている可能性があります。  
>　　1. セキュリティソフトの設定（ファイアウォール等）を確認してください。  
>　　2. ルーターのセキュリティ関連の設定を確認してください。  
>

