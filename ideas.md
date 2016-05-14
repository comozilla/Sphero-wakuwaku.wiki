## アイデアソン
実際には安全にも気を配る必要があります。

### コモジラで作ろうとしているもの

- ブラウザから制御する
    - Node.jsとWebSocketを使ったものを[作った](https://github.com/shundroid/Sphero-Server/)ので、それをもとに弄る。
        - 使い方は[こちら](https://shundroid.github.io/sphero-server)。
        - ブラウザ用アドオンのほうがいいのか（タイムラグとか）
    - 例えば Flame から制御することもできるようになるので、スマホを振って卓球やホッケーができるはず
- リアルブロック崩し
    - OpenCV 
- 自動操縦大会 / 迷路
    - イメージ的にはルンバ
    - 衝突時に軸のキャリブレーションが必要になりそう
    - タイムだけでなく、ぶつかった回数をカウントさせて競う  
    - [ぶつかると直角に回るだけのサンプル](https://github.com/yammmt/Sphero-Auto-Pilot)
    - [迷路脱出を目指すプログラム](https://github.com/comozilla/Sphero-Maze-Wakuwaku)
        - [ワークショップ実施 (2016/3)](http://co.mozillafactory.org/post/141841558850/%E3%83%9C%E3%83%BC%E3%83%AB%E5%9E%8B%E3%83%A9%E3%82%B8%E3%82%B3%E3%83%B3-sphero-%E3%81%AE%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%83%E3%83%97%E3%82%92%E5%87%BA%E5%B1%95%E3%81%97%E3%81%BE%E3%81%97%E3%81%9F)
- チャリオットの自作 : 3Dデータは[こちら](http://1drv.ms/1TL1Sqy) :star: 
___

### 一旦保留したもの

- 投げたら戻ってくる
- ピタゴラスイッチ
- ARのdemoがyoutube上にあります。[Sphero Augmented Reality: Sharky the Beaver](https://youtu.be/UPn3jVGQw68)  
- Spheroを入力デバイスとして使うアプリ
- [Sphero チャリオット](http://www.sphero.jp/accessories/sphero-chariot/)というのを使うと、Spheroを車っぽくできるそうです。これを3Dプリンタみたいなので自分たちで作って、チャリオットの上にArduinoとかGPSとかも乗せられるし・・
- Twitter とかの通知を Sphero にとばして踊らせる
- ブラウザ用アドオン使って複数人で遊ぶ
    - どの Sphero が動くかわからない状態で何か遊ぶ
    - 多数決で動く方向や色が決まる
    - PC に Bluetooth がなくてもよくなる利点がある
        - Flame から動かせるようになるので FxOS アプリ開発も含められる
- Spherotoon (陣取りゲーム)
    - [すでにあったため却下](http://www.slideshare.net/ke_takahashi/spherotoon)
- 温泉で走らせる
    - 波によって進行方向を変える光るオブジェ
- Sphero をプレイヤーとしてピンポン玉でサッカーする
    - 複数人で一台の Sphero をそれぞれ動かせばチーム戦になる
        - チームメンバー三人の選択した角度の平均を取って動かすとか

### 10台使った時のアイデア

#### アイデアの条件
- 一日で作れる
- 小学生向け
- 自分で改造できる余地がある
- 成果物のバリエーション
- 10台あるのをいかせるアイデア

#### 実際のアイデア
- Spherotoon やりたいな（5 vs 5)
  - 成果物とかってどうするんだろう？
    - ステージを作る？
- Spheroでスマブラ
  - ネーミング募集中
  - Sphero自体にHP、吹っ飛び率をもって、それがぶつかるごとに増えていき、ふっとばされる
  - 爽快系
  - 吹っ飛び率に応じて色を変える
  - 誰と誰がぶつかったかの判定ができないのが難しい
  - 敵の動きをプログラミングする
- 鬼ごっこ
  - 概要
    * それぞれのSpheroがHPを持ち、ぶつかるたびに減っていく
    * 鬼役のSpheroはひたすらぶつける
    * 鬼役以外はHPが減らないようひたすら逃げる（鬼じゃないSpheroとぶつかってもHPが減る）
  - ワークショップでどこをいじらせる？
    * 自動操縦プログラムを作らせる
    * Spheroコントローラーを作らせる

#### AR
- https://www.youtube.com/watch?v=UPn3jVGQw68
- 3DCGとSpheroの融合
- iPadもCanvasにあるらしい

#### ARを使ったアイデア
- ボーリング（Spheroを転がして・・）
  - 面白そう（やりたい）
  - 改造する余地: 数値をいじる
  - 成果物のバリエーション：ARだからいろいろ背景とか変えたりできる

### 問題
 - 結局触ってみないと実現可能性を調べるのが難しい