これまでは 2D で作っていたが、今回からは 3D を扱っていきます。

# 今回のテーマ

1. 3D のゲームテンプレートである 3D Game Kit (Lite) をセットアップし、使い方を学ぶ
2. 2D 開発と 3D 開発の違いを知る

# 準備

1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
   2. プロジェクト名は適切な名前を付けること
      - 適切な名前が思いつかない時は gamedev1-3d にするとよいでしょう

# 2D/3D の違い

## 主な違い

2D/3D では以下のような違いがある。

1. 2D ではスプライト（絵）を（キャラクターとして）動かしていたが、3D ではモデル（模型）を（キャラクターとして）動かす
   1. 3D では、モデルの表面にテクスチャ（絵）を貼り付けて表現する
2. 3D では光が必要になる (Lighting)
3. 遠近法を出すためにカメラは Perspective にすることが多い
   1. 3D でも Orthographic にすることはある
4. 以下のコンポーネントやそれに関連するクラスなど、2D と 3D で別々のコンポーネント（クラス）を使うケースがある
   - Rigidbody
   - Collider
   - Physics
   - Raycast
   - Effector
   - Joint
   - Texture

## プロジェクト テンプレートの違い

プロジェクト テンプレートの 2D/3D は Project Settings > Editor から Default Behavior Mode を変更することで切り替えることができる。2D と 3D では以下のような違いがある。

### 2D モード

- 画像をインポートすると自動的に Sprite として設定される
- Scene ウィンドウのデフォルト編集モードが 2D になる
- 新しいシーンを作った時には Camera のみが設定される
- Camera を作ると既定で Orthographic モードになる

### 3D モード

- 画像をインポートした後、Sprite にするか Texture にするか設定しなければならない
- Scene ウィンドウのデフォルト編集モードが 3D になる
- 新しいシーンを作ると Camera と Directional Light が設定されている
- Camera を作ると既定で Perspective になる

## 参考

- [2D/3D モード設定](https://docs.unity3d.com/ja/2018.1/Manual/2DAnd3DModeSettings.html)

# 3D のシーンウィンドウ上でオブジェクトを配置する

3D 空間に以下のようにオブジェクトを配置してみましょう。

![](https://user-images.githubusercontent.com/4126881/65942155-ac994100-e467-11e9-9e74-3b19b2fa00b0.png)

## 手順

1. 新しいシーンを作る
2. メニューの GameObject > Plane を選び、Position (0, -3, 3) に配置する
3. メニューの GameObject > Cube を選び、Position (2, 0, 2) に配置する
4. Cube をもう一つ作り、Position (-2, 0.5, -1) に配置する
5. Cube をもう一つ作り、Position (-1, 0.5, 5) に配置する
6. メニューの GameObject > Sphere を選び、Position (1, -1, 0) に配置する
   - ここで、3D オブジェクトにはどんなものがあるか、またその作り方について把握しましょう

上記のように配置できたら、シーンを実行して、「何も起こらない」ことを確認しましょう。次に、Cube, Sphere に Rigidbody コンポーネントを追加してシーンを実行し、何が起こるか確認しましょう。

## シーンウィンドウを操作する

1. W キーを押して Move Tool を有効にしておく
2. この状態でオブジェクトを選ぶと次のようになる
   - ![](https://user-images.githubusercontent.com/4126881/65944853-94c4bb80-e46d-11e9-93a3-84c797cfeb0a.png)
   - どこをドラッグしたらどのようにオブジェクトを動かせるのか把握しましょう
3. その他、シーンウィンドウでは以下の操作を主に使います
   - オブジェクトをクリックすることで選択する
   - 左ドラッグすることで範囲指定でオブジェクトを選択する
   - 右ドラッグすることで視点を回すことができる
   - マウスホイールでズームを調節できる

## 課題

ここまでに学んだ操作を使って以下のような「ダルマ落とし」を作れ。上記以外の操作でも知っているものは使ってよい。

![](https://user-images.githubusercontent.com/4126881/65945601-49aba800-e46f-11e9-9811-91e9d2b1882b.gif)

# 3D 固有の操作

## Lighting

シーンウィンドウのスイッチでシーンウィンドウのライティングの有効/無効を切り替えられる

![](https://user-images.githubusercontent.com/4126881/65946295-d0ad5000-e470-11e9-9151-b8761498a693.png)

Directional Light オブジェクトを無効にするか、Directional Light オブジェクトの Light コンポーネントを無効にすることで、シーン/Game ウィンドウのライティングを切ることができる

Light コンポーネントの Type を変更するといろいろなタイプのライティングを使える

## Skybox

Camera コンポーネントの Clear Flags が既定で Skybox になっているが、これを変更すると背景が変わる

# 参考資料
- Unity の教科書: 1-4 Unity の画面構成を知ろう, 1-5 Unity に触れて慣れよう

# 3D Game Kit Lite

## 準備
1. 新たに Unity のプロジェクトを作る
   1. テンプレートは 3D を選ぶ
   2. プロジェクトの名前を適切につける
      - 適切な名前が思いつかない時は 3d gamekit lite でよいでしょう
2. Asset Store から [3D Game Kit Lite](https://assetstore.unity.com/packages/templates/tutorials/3d-game-kit-lite-135162) をプロジェクトにインポートする

## サンプルシーンを動かす

- ExampleScene シーンを開いて実行し、遊びながらどのような機能があるのかを確認する

## 動く床 (Moving Platform) を設置する

1. メニューの Kit Tools > Create New Scene... を選んで新しいシーンを作る
2. MovingPlatform アセットをシーンに配置する
3. まずは実行してみる
   - このままでは動かない
4. MovingPlatform オブジェクトに追加されている Simple Translator コンポーネントの設定 Activate にチェックを入れると動き出す
   - ![image](https://user-images.githubusercontent.com/4126881/61893702-ae1b2a00-af49-11e9-9895-d092a347f150.png)
5. 実行を停止して、どこからどこまで動くかを設定する
   - Gizmo の [Start] [End] を移動させると、どこからどこに移動するかを設定することができる
   - 床の初期位置と [Start] [End] の場所は関係ない
   - Simple Translator コンポーネントの設定 Preview Position のスライダーを動かすと、どこからどこへ移動するかを実行しなくてもプレビューすることができる
6. その他、Simple Translator コンポーネントの主な設定は以下の通り
   - Loop Type
     - Once で一度だけ移動する
     - Ping Poing で往復する
     - Repeat で Start → End → Start → End を繰り返す
   - Accel Curve: easing を設定できる

## 床のスイッチ (Pressure Pad) を設置する

以下の要領で、Pressure Pad を設置し、踏んだら Moving Platform が動き出すように設定する。

1. 先ほど接地した MovingPlatform の Active を解除しておく
2. PressurePad プレハブを画面上に設置し、SendOnTriggerEnter コンポーネントを以下のように設定する
   - Interative Object に先ほど接地した MovingPlatform をアサインする
     - ![image](https://user-images.githubusercontent.com/4126881/61893890-21bd3700-af4a-11e9-885b-17fbf7d06759.png)
3. シーンを実行して PressurePad に乗り、MovingPlatform が動き出すことを確認する

## 課題

1. プロジェクト内に DoorSmall というプレハブがある。これをシーンに配置して、Pressure Pad を踏んだら<u>右（左）に開く</u>ように設定せよ。
   - DoorSmall に追加された Simple Translator の Interaction Type は Open であることに注意すること
2. Switch というプレハブがある。これをシーンに配置して、Switch に接触したら Moving Platform が動き出すように設定せよ。

## メッセージを表示する

以下のようにして、画面にメッセージを表示したり、消したりできる。

1. DialogueCanvas プレハブを Hierarchy に配置する
2. InfoZone プレハブを Scene に配置する
   - そのままだと当たり判定の範囲が大きすぎるので Radius を小さくするとよい
   - 見えないオブジェクトなので、子オブジェクトを何か置くとよい
3. InfoZone の Interact On Trigger コンポーネントを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62299862-be368a80-b4b0-11e9-982f-7f18330b056c.png)
4. シーンを実行して InfoZone のトリガーに触れると、設定したテキストが表示されることを確認する
5. トリガーから出ると、テキストが消えることを確認する

## クリスタルの色を変える

以下の要領で、プロジェクト内で定義されている GameCommand を Send/Receive する。

1. Switch プレハブを Scene に配置する
2. Crystal プレハブを Scene に配置する
3. Switch プレハブを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62300267-6f3d2500-b4b1-11e9-9cff-bb3d481d634c.png)
4. 上記の設定をすることで、シーン上に Sender と Receiver の関係を示す Gizmo が描かれることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/62300420-b9bea180-b4b1-11e9-8e1a-1da348db524d.png)
   - この Gizmo は SendGameCommandEditor で描画している
5. また、Receiver に Sender の情報が追加されることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/62300668-29cd2780-b4b2-11e9-9e0d-c6cdae2181ef.png)
   - これは CommandReceiverEditor で操作されている
6. シーンを実行し、スイッチに触れたら Crystal の色が変わることを確認する

## 複数のスイッチを押したらドアを開く

Counter プレハブを使って、一定回数のコマンド送信が行われるとアクションを起こすように設定する。

1. DoorSmall プレハブを Scene に配置する
2. Counter プレハブを画面に配置する
   - Counter は見えないオブジェクトなので、ラベルを設定するとよい
   - ![image](https://user-images.githubusercontent.com/4126881/62302883-158b2980-b4b6-11e9-93bf-f8c92a67573f.png)
3. Switch プレハブを Scene に <u>３つ</u> 配置する
4. 以下のように、Switch オブジェクトの Send On Trigger コンポーネントを設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62303195-a7933200-b4b6-11e9-89ca-587991ba2207.png)
5. Scene 上に配置した３つの Switch プレハブを元にしたオブジェクトを全て上のように設定する
6. 設定すると、以下のように Switch と Counter を関連付ける Gizmo が描かれることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/62303387-fccf4380-b4b6-11e9-90d8-141dc9c208f6.png)
7. Counter オブジェクトと DoorSmall オブジェクトを以下のように関連付ける
   - ![image](https://user-images.githubusercontent.com/4126881/62303568-5c2d5380-b4b7-11e9-95cb-ef364da0e2e0.png)
8. これで、以下のようにオブジェクト間の関連性が Gizmo として描かれる
   - ![image](https://user-images.githubusercontent.com/4126881/62303779-b3cbbf00-b4b7-11e9-991c-88a936a60cff.png)
9. シーンを実行して、３つすべての Switch に触れたらドアが開くことを確認する

## 課題

３つの Switch プレハブと MovingPlatform プレハブを Scene 上に置き、３つの Switch の内、任意の２つの Switch に触れたら MovingPlatform が動き出すように設定せよ。

また、その傍らに２つの Crystal プレハブを置き、任意の一つの Switch に触れると一つが点灯し、２つめの Switch に触れるともう一つも点灯するように設定せよ。

## 敵を配置する その１：Spitter

1. Spitter プレハブを Scene に配置する
2. Spitter Behaviour コンポーネントの Player Scanner を適当に設定し、索敵範囲を設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62304431-e9bd7300-b4b8-11e9-9172-6c8cadb7fb1f.png)
   - View Blocker Layer Mask を使うと、「このレイヤーに所属しているオブジェクトの影に隠れると見つからない」ようにできる
3. シーンを実行し、Spitter の索敵範囲に入ると攻撃が始まり、攻撃に当たるとダメージを受けることを確認する

## 回復アイテムを置く

1. HealthCrate プレハブを Scene に配置する
2. HealthCrate オブジェクトの InteractOnTrigger コンポーネントを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62305082-305f9d00-b4ba-11e9-8511-c1952a387c80.png)
3. シーンを実行し、ダメージを受けてから HealthCrate に触れるとライフが回復することを確認する

## 敵を配置する その２：Chomper

1. Chomper プレハブを Scene に配置し、Chomper Behaviour の Player Scanner を適当に設定する
2. シーンを実行し、Chomper の索敵範囲に侵入すると挙動が変化することを確認する
   - ただし以下のエラーが Console に記録され、Chomper は近づいてこない
   - ```"SetDestination" can only be called on an active agent that has been placed on a NavMesh.```
3. Plane オブジェクト（地面となるオブジェクト）に NavMeshSurface コンポーネントを追加し、以下のように Agent Type を Chomper に変更して Bake ボタンを押す
   - ![image](https://user-images.githubusercontent.com/4126881/62305694-65b8ba80-b4bb-11e9-80d6-4fd7f42de39e.png)
   - これで Chomper 用の NavMesh が Bake される
4. 再びシーンを実行し、Chomper の索敵範囲に侵入すると追いかけてくることを確認する

## CheckPoint を配置する

1. Checkpoint プレハブを Scene に配置する
   - Collider のサイズが大きいので適宜調整する
   - ![image](https://user-images.githubusercontent.com/4126881/62306757-64888d00-b4bd-11e9-9540-dbab301a51a3.png)
2. シーンを実行し、以下を行うことで Checkpoint が機能していることを確認する
   1. Checkpoint に触れずに足場から飛び降りてスタート地点から再スタートする
   2. Checkpoint に触れてから足場から飛び降りると、Checkpoint から再スタートする

## シーン内をテレポートする

1. TransitionStart プレハブを<u>２つ</u> Scene に配置し、片方を TransitionEnd にリネームする
2. TransitionStart オブジェクトを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62309186-eda1c300-b4c1-11e9-8be7-ff7339c6af1a.png)

## 課題

これで実行しても TransitionStart から TransitionEnd へテレポートしない。3D Game Kit Lite には問題があり、この機能が期待通りに機能しない。どこに問題があるのかを突き止め、シーン内をテレポートするように修正せよ。

上記の問題を解決し、シーン内をテレポートできたら、別のシーンへ遷移するように設定せよ。プレハブは TransitionStart と TransitionDestination を使う。TransitionStart を以下のように設定し、それに応じて TransitionDestination を設定する。

![image](https://user-images.githubusercontent.com/4126881/62309801-21c9b380-b4c3-11e9-8a61-5ec81347a2fb.png)

## 地形を作り、毒の沼 (Acid pool) を作る

### 準備 (Probuilder, Polybrush)

以下の要領で、Probuilder で作ったモデルの表面に凹凸をつけるためのアセット Polybrush をセットアップする。

1. メニューから Edit > Project Settings... を選び、Player の設定から Scripting Runtime Version を .NET 4.0 に設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61893193-752e8580-af48-11e9-9d98-0bb5e22011b0.png)
2. メニューから Window > Package Manager を選び Probuilder (Version 4 以上) をインストールする
   - Version 4 未満の場合は 4 以上に Update する
3. NewSceneCreato.cs の 60 行目でコンパイルエラーが出た場合はその行をコメントアウトする
4. [Asset Store から Polybrush](https://assetstore.unity.com/packages/tools/modeling/polybrush-beta-111427) をインポートする

### 地面を凹ませる

1. メニューから Kit Tools > Create New Scene... を選び、新しいシーンを作る
2. メニューから Tool > Polybrush > Polybrush Window を選び、Polybrush ウィンドウを表示する
3. Polybrush ウィンドウのツールから一番左の Push and pull vertex positions を選ぶ
   - ![image](https://user-images.githubusercontent.com/4126881/61893321-c474b600-af48-11e9-9211-1695bfa3b815.png)
   - この状態で Probuilder で作ったモデルの表面をドラッグする（小さい円を描くようにドラッグする）と、表面を盛り上げることができる
   - Crtrl + 左ドラッグすることで表面を凹ませることができる
   - 沼を作るので、ここでは凹ませる
   - Y 座標が -1.7 位になるとプレイヤーは死ぬ（仕様）ので、あまり凹ませすぎないこと
4. Plane を凹ませたら、メニューから Tool > Polybrush > Bake Vertex Streams を選んで Apply ボタンをクリックして、メッシュの変更を Collider に反映させる
   - ![image](https://user-images.githubusercontent.com/4126881/61893602-73b18d00-af49-11e9-9e37-d61416f9c382.png)
5. シーンを実行して、凹凸の通りに歩くことができることを確認する

### 毒の沼を作る

Acid という Prefab を凹みに合わせて設置し、落ちたら CheckPoint から再スタートすることを確認する

### 説明：Polybrush について

Polybrush は Probuilder と組み合わせて動くが、Package Manager からインストールできる Polybrush 1.0.0 はどのバージョンの Probuilder とも一緒に動かなかった。まだバグがあるようなので注意する必要がある。

# 参考

今回使った 3D Game Kit Lite について、説明動画などの学習資料が以下にまとまっている。

- [Unity Learn - Project - 3D Game Kit Lite](https://learn.unity.com/project/3d-game-kit-lite)

# 3D Game Kit について

Lite ではない 3D Game Kit については以下のページに解説がある。

- [Unity Learn - Project - 3D Game Kit](https://learn.unity.com/project/3d-game-kit)

3D Game Kit では岩をペイントするなど見た目の機能が充実しているが、処理が重く容量も大きい (2.2 GB) のでストレージ容量、スペック共に十分な PC で作業しましょう。

