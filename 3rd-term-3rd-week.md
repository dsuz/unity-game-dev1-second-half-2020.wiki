# 今回のテーマ

Cinemachine を使ってカメラを制御する。

## プロジェクトの準備

1. [3rd_term_3rd_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/3rd_term_3rd_week.unitypackage) をプロジェクトにインポートする
2. PlayerTest シーン（もしくは、前回の課題で作ったプレイヤーが動くシーン）を開く
3. WASD で移動、スペースでジャンプする

# Cinemachine パッケージ

Cinemachine は Unity のパッケージ（追加機能）であり、「カメラを制御する」機能を持つパッケージである。Package Manager を起動し、最新バージョンの Cinemachine をプロジェクトに追加 (Install) せよ。

# Cinemachine の参考資料

- [Unity 2019逆引き大全](https://www.shuwasystem.co.jp/book/9784798058702.html) - 第34章 Cinemachineの極意
- [Unity デザイナーズ・バイブル](https://www.borndigital.co.jp/book/18319.html) - Part4 実践ツール編 07 Cinemachineによる臨場感のあるシーン作成
- [Unity Cinemachine 入門1 – 自動的にキャラクターを追いかけるカメラを作る (2D/3D)](http://bboydaisuke.wp.xdomain.jp/2020/06/04/post-308/) （動画解説付き）
- [Unity Cinemachine 入門2 – FPS カメラを作る](http://bboydaisuke.wp.xdomain.jp/2020/06/05/post-313/) （動画解説付き）
- [Unity Cinemachine 入門3 – 仮想カメラを切り替える](http://bboydaisuke.wp.xdomain.jp/2020/06/12/post-331/)（動画解説付き）
- [Unity Cinemachine 入門5 – Freelook Camera を使う](http://bboydaisuke.wp.xdomain.jp/2020/06/12/post-339/)（動画解説付き）

# 仮想カメラを追加する

まずは仮想カメラ (Virtual Camera, VCam) を追加する。Cinemachine メニューから Create Virtual Camera を選択し、作られた VCam に対して Inspector から Follow と Look At にプレイヤーのオブジェクトをアサインし、実行して挙動を確認せよ。

ここで、挙動にいくつか問題点がある。どこが問題なのか考えてみましょう。

# 古いスタイルの操作系（ラジコン操作）を試す

OldFashionedPlayerTest シーンを実行し、これが先程の問題点のうちどれを解決しているのか考えてみましょう。

関連するスクリプト: [PlayerControllerOldFashioned](https://github.com/dsuz/unity-game-dev1-second-half-2020/blob/4468a7686078b281b6a08a40c2b8d54e8c3c6c68/Assets/Scripts/PlayerControllerOldFashioned.cs), [CameraSwitcher](https://github.com/dsuz/unity-game-dev1-second-half-2020/blob/4468a7686078b281b6a08a40c2b8d54e8c3c6c68/Assets/Scripts/CameraSwitcher.cs)

# 新しいスタイルの操作系を試す

もう一度 PlayerTest を開き、プレイヤーを CapsulePlayerRbExPrefab プレハブに入れ替え、VCam の Follow と LookAt に入れ替えたオブジェクトをアサインし、実行して挙動を確認せよ。

ここで、どの問題点が解決されているのか考えてみましょう。

関連するスクリプト: [PlayerControllerRbEx](https://github.com/dsuz/unity-game-dev1-second-half-2020/blob/4468a7686078b281b6a08a40c2b8d54e8c3c6c68/Assets/Scripts/PlayerControllerRbEx.cs)

次に、VCam の以下の設定を調整せよ。

- Follow Offset
- Yaw Damping
- Tracket Object Offset （※）この設定を「プレイヤーの Collider からはみ出した位置」に設定すると、Cinemachine Collider が期待した通りに動かなくなるので注意すること

これらを適切に調整すると、よくある「プレイヤーを追跡するカメラ」になる。ただし、これでも問題（になる可能性がある）点があり、「左右を押し続けると、カメラの周囲を周る」という動きになっている。

これはプレイヤーが「カメラの向きに対して相対的に左右に動く」ためである。カメラはその場からあまり動かず、回転してプレイヤーを追うカメラに対して相対的に動くと、結果としてカメラの周りを回転する。

以下の設定も試すとよい。

- Aim に POV を指定し、Follow Offset の X/Z, X/Y/Z Damping に 0 を指定する（FPS)
- Binding Mode に World Space を指定する（カメラは回転せずに、Follow Offset に指定された場所からプレイヤーを追う）

## Lerp と Slerp - 滑らかな動きをさせる

Unity で滑らかな回転（や移動）をさせたい時、「現在の状態からターゲットとなる状態まで少しずつ動かす」という処理が必要になる。このために Unity では Vector2, Vector3, Quaternion に Lerp, Slerp という関数が用意されている。Vector3, Vector2 は移動のために、Quaternion は回転のために使う。Lerp は等速度での滑らかな移動や回転（線形補間）、Slerp は最初と最後は速く、中間地点では遅くなる滑らかな移動や回転（球面線形補間）のために使う。

「Unity 滑らか 回転」などで検索するといろいろと見つかる。ただしオイラー角を理解していない場合は Quaternion.Euler や Quaternion.eulerAngles を使った方法は避けた方がよい。他の方法を使って実装することはできる。

# その他の機能

Cinemachine の以下の機能は知っておくと良いでしょう。

- Cinemachine Collider - カメラが壁を突き抜けたり、壁にキャラクターが隠れないように制御する Virtual Camera の拡張機能 (Extension)
- Freelook Camera - マウスや右アナログスティックでカメラを操作できる種類の Virtural Camera

# 課題

[無料の 3D 環境アセット](https://assetstore.unity.com/?category=3d%2Fenvironments&free=true&orderBy=1) から好きなマップをプロジェクトにインポートし、そのマップ（大抵はサンプルシーンがアセットに含まれている）に以下の編集をして動作させよ。

1. CapsulePlayerRbExPrefab （プレイヤー）を配置する
2. 仮想カメラを追加する
3. 仮想カメラにプレイヤーを追尾させる
