# 今回のテーマ

入力を受け付けて 3D 空間でプレイヤーを動かす。以下のコンポーネントについて学ぶ。

- Rigidbody コンポーネント
- Character Controller コンポーネント

## プロジェクトの準備

1. [3rd_term_1st_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/3rd_term_1st_week.unitypackage) をプロジェクトにインポートする
2. PlayerTest シーンを開く
3. WASD で移動、スペースでジャンプする

# Rigidbody コンポーネント

2D と同様に 3D にもオブジェクトを動かす機能として Rigidbody コンポーネントがある。CapsulePlayerRbPrefab プレハブにアタッチされている PlayerControllerRb スクリプト コンポーネントで、入力を受け付けて Rigidbody コンポーネントを使ってキャラクターを動かす機能を実現している。

CapsulePlayerRbPrefab プレハブと同じものを、オブジェクトとコンポーネントを組み合わせて作ってみましょう。

## 参考

Unity の教科書 7-4 Physics を使ってイガグリを飛ばそう

# Character Controller コンポーネント

書籍などではあまり扱っていないが、オブジェクトを動かすためのコンポーネントとして Character Controller コンポーネントもある。ネットで検索するとよく出てくるが、使う際には注意が必要である。

CapsulePlayerCcPrefab プレハブにアタッチされている PlayerControllerCC スクリプト コンポーネントで、入力を受け付けて Character Controller コンポーネントを使ってキャラクターを動かす機能を実現している。

PlayerTest シーンから既存のプレイヤープレハブを取り除き、CapsulePlayerCcPrefab プレハブを設置して動きを確認してみましょう。

# Rigidbody vs Character Controller (vs Transform)

オブジェクトを動かす仕組みとして、Rigidbody, Character Controller, Transform コンポーネントがある。以下のような違いがあることを意識しておく必要がある。

|                         | Rigidbody&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Character Controller                                         | Transform                                                    |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 力学的挙動              | 〇                                                           | ×                                                            | ×                                                            |
| 重力の影響              | 影響を受ける                                                 | 影響を受けない                                               | 影響を受けない                                               |
| Rigidbody を押せるか    | 押せる                                                       | 押せない                                                     | 押せない                                                     |
| 移動させる方法          | velocity プロパティ<br />AddForce 関数<br />MovePosition 関数<br />など | Move 関数<br />SimpleMove 関数<br />など                     | position プロパティ（瞬間移動）<br />Translate 関数（移動）  |
| 当たり判定              | Collider を追加する<br /> OnCollisionEnter 関数などを使う    | Character Controller に当たり判定がある<br />OnControllerColliderHit 関数で衝突判定をする<br />OnCollisionStay, OnCollisionExit に相当する機能はない | Collider を追加する<br />OnCollisionEnter 関数などを使う<br />自分か相手のどちらかに Rigidbody が必要<br />position プロパティで瞬間移動させると当たり判定が発生しない |
| 接地判定                | 自分で実装しなければならない                                 | Character Controller に isGrounded プロパティ (bool) があり、それで判定できる | ×                                                            |
| Physics Material の影響 | 影響を受ける                                                 | 影響を受けない                                               | ×                                                            |
| 段差                    | 力学的挙動に従う                                             | Step Offset までの高さなら乗り越えられる                     | ×                                                            |
| 坂道                    | 力学的挙動に従う                                             | Slope Limit までの角度なら登れる                             | ×                                                            |
| ジャンプ処理            | 簡単に作れる                                                 | 面倒                                                         | 面倒                                                         |

どの仕組みを使ってオブジェクトを動かすかは、その時により適切なものを使う必要がある。大まかに以下のような使い分けをする。

- Transform - 瞬間移動させたい時 (position), 当たり判定が必要ない時
- Rigidbody - 慣性の法則など力学的挙動をさせたい時, ジャンプさせたい時, 衝突判定させたい時
- Character Controller - 力学的挙動が必要ない時, ジャンプさせない時

仕組みを理解するまでは、Rigidbody + Collider と Character Controller は同時に使わない方がよい。作り込むにしたがって予期せぬ挙動が発生するためである。ネットなどで調べるとそのような実装をしていることがあるので、流用する場合は注意すること。

# 課題

[無料の 3D 環境アセット](https://assetstore.unity.com/?category=3d%2Fenvironments&free=true&orderBy=1) から好きなマップをプロジェクトにインポートし、そのマップ（大抵はサンプルシーンがアセットに含まれている）上に操作可能なプレイヤーのプレハブを設置して動作させてみよ。

**注意点**

1. アセットをダウンロードする時は、ダウンロードサイズに注意すること
2. カメラの Rotation - Y は 0 にすること
3. マップにコライダーが設定されていないなどで、そのままでは期待通りに動かせないアセットもあるので注意すること

# 問題点

今回のスクリプトには以下の問題点がある。

1. 移動方向 - 移動する方向がカメラの向きを考慮しておらず、ワールド座標系の方向になっているため、カメラの向きが変わるとおかしな方向に進むようになっている
2. 方向転換 - 方向転換が滑らかではない
3. 接地判定 - PlayerControllerRb スクリプト コンポーネントの接地判定に Physics.LineCast() を使っているため、場合によっては外見上は地面に接触しているのに接地していないと判定される

これらの問題のうち、1. 2. は次回解決していく。3. については、接地判定に LineCast の代わりに Physics.BoxCast() や Physics.SphereCast() を使うか、もしくはトリガーの利用を検討すること。