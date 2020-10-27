# 今回のテーマ

Animator コンポーネント, Animator Controller アセット、AnimationClip アセットを使って、人間型 (Humanoid) のモデルをアニメーションさせる。この仕組みを Mecanim という。

## プロジェクトの準備

1. 3D モデルのアセット [Martial Arts Low Poly Free Models Pack](https://assetstore.unity.com/packages/3d/characters/humanoids/humans/martial-arts-low-poly-free-models-pack-131893) をプロジェクトにインポートする
2. アニメーションのアセット [Basic Motions FREE Pack](https://assetstore.unity.com/packages/3d/animations/basic-motions-free-pack-154271) をプロジェクトにインポートする
3. [3rd_term_4th_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/3rd_term_4th_week.unitypackage) をプロジェクトにインポートする
4. HumanoidPlayerTest シーンを開く
5. WASD で移動、スペースでジャンプする

# アニメーション (Mecanim) の参考資料

Mecanim や人型モデル (Humanoid) のアニメーションについては以下の参考資料も参照せよ。

- [Unity 2019逆引き大全](https://www.shuwasystem.co.jp/book/9784798058702.html) 
  - 第7章 モデルを動かす極意
  - 第9章 AnimationとAnimatorの極意
  - 第24章 Humanoidの極意
- [Unityゲーム プログラミング・バイブル](https://www.borndigital.co.jp/book/6633.html)
  - 03：メガネっ娘の街散歩

# HumanoidPlayerTest シーン

HumanoidPlayerTest シーンのポイントは、人型のキャラクターが動きに合わせてアニメーションしていることである。これは、HumanoidPlayer オブジェクトを起点として以下のように制御している。

1. Animator コンポーネントをアタッチしている
   - Animator Controller に State, Transition, Parameter を設定している（Parameter, Transition は初出）
   - Avatar でモデルのどのオブジェクトが体のどの部位（例: 左腕、右足など）なのかを設定している
2. Animator Controller を作成している
   - State, Parameter, Transition を設定し、各 State に AnimationClip (Motion) をアサインしている
3. HumanoidController スクリプト コンポーネントから、Animator コンポーネントを通じて Animator Controller にパラメーターをセットしている

# 実際に作ってみる

同じものを実際に作ってみましょう。モデルに対してコンポーネントを追加し、Animator Controller を設定します。

## モデルを配置・構成する

1. シーンを用意する
   - 前回・前々回でダウンロードしたアセットのシーンでもよい（動作確認済みのものを使うこと）し、用意している /Assets/Scenes/Test シーンでもよい
2. モデルを配置する
   - /Assets/Martial Arts Assets Free/Models/ma をシーンに配置する
3. 配置した ma オブジェクトに以下のコンポーネントをアタッチ・設定する
   - Animator の Apply Root Motion のチェックを外す
   - Humanoid Controller
     - Is Grounded Length を 0.1 にする
     - その他のパラメーターは適当でよい
   - Rigidbody の Freeze Rotation すべてにチェックを入れる
   - Capsule Collider 
     - Center, Radius, Height 等を適切に設定する
     - Material に Smooth をアサインする

この時点で実行し、アニメーションはしないがキャラクターが動くことをチェックする。

## Animator Controller を設定する

1. 新しい Animator Controller アセットを作り、名前を Player にする
2. Animator コンポーネントに Player アセットをアサインする
3. Animator ウインドウを開き、Hierarchy から ma オブジェクトを選択して以下の Parameters を追加する
   - Float 型の "Speed"
   - Trigger 型の "Jump"
4. この状態で一度実行し、実行中に Parameters の状態（値）が変わることを確認する
5. 続いて以下のように State, Transition を設定する
   - <img src="https://user-images.githubusercontent.com/4126881/97338269-a244b300-18c4-11eb-9e74-36c7d72e0f21.png" width="60%" height="60%">
   - ①パラメーター Speed
     - Float
   - ②パラメーター Jump
      - Trigger
   - ③ステート Idle
      - Motion: BasicMotions@Idle01
   - ④ステート Run
      - Motion: BasicMotions@Run01
   - ⑤ステート Jump
      - Motion: BasicMotions@JumpMidAir01
   - ⑥トランジション Idle -> Run
      - Has Exit Time: false
      - Conditions: Speed Greater 0.1
   - ⑦トランジション Run -> Idle
      - Has Exit Time: false
      - Conditions: Speed Less 0.1
      - ここまで設定した時点で一度実行し、移動している時と静止している時にアニメーションが再生されることを確認するとよい
   - ⑧トランジション Any State -> Jump
      - Has Exit Time: false
      - Conditions: Jump
   - ⑨トランジション Jump -> Idle
      - Has Exit Time: true

シーンを実行し、歩き回ったりジャンプしたらそれに応じたアニメーションが再生されることを確認しましょう。

# 知っておきたいこと

1. Transition の設定 "Has Exit Time" の意味
2. Transition の設定 Blend の意味
3. 実行中に Animator Controller の State や Parameters の状態を調べる
   - Animator ウインドウを使う
4. 実行中に Animator ウィンドウから直接 Parameters を操作する
5. (Apply) Root Motion とは何か
   - Root Motion とは、Motion の中にキャラクターそのものの Position や Rotation を動かす情報を入れて動かすことである
   - ただし、コンポーネント（Rigidbody やスクリプト コンポーネント）からキャラクターそのものを動かす場合は、その挙動が Root Motion と衝突してしまう
   - 従って、プレイヤーが操作するようなオブジェクトは基本的に Root Motion を Apply しない
6. 3D アニメーション (Motion) のプレビューの見方
7. Animator Controller の State で Motion の再生速度を変える
8. Animation Type には Humanoid と Generic がある
9. fbx ファイルに含まれる Motion は編集不可である（Motion を Duplicate することで編集可能になる）
10. fbx ファイルから Animation の一部を切り取ることができる

# 課題

[使いやすい（よく使う）アセット一覧](http://bboydaisuke.wp.xdomain.jp/2020/10/02/%e4%bd%bf%e3%81%84%e3%82%84%e3%81%99%e3%81%84%ef%bc%88%e3%82%88%e3%81%8f%e4%bd%bf%e3%81%86%ef%bc%89%e3%82%a2%e3%82%bb%e3%83%83%e3%83%88%e4%b8%80%e8%a6%a7/) を参考にモデルやアニメーションをダウンロードし、別のモデルを動かしたり、アニメーションを差し替えて動作させてみよ。

# FPS の作り方

Assets/Scenes/FPSPlayerTest に FPS のサンプルがある。ポイントは以下の通り。

1. プレイヤーは前回の PlayerControllerRbEx コンポーネントで動き、カメラの動きは Cinemachine で制御している
2. 攻撃した時の挙動は FpsController コンポーネントに実装されている
3. ターゲットとなる対象や撃った時の当たり判定は RayCast で検出している
4. 撃った時のレーザーは Line Renderer コンポーネントで表現している

このようなことをする理由は、「弾を高速で飛ばすと、弾がコライダーやトリガーをすり抜けるから」である。