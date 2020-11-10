# 今回のテーマ

- サンプルゲームで使っている機能について知る

## プロジェクトの準備

1. インポートしていない場合は以下のアセットをプロジェクトにインポートする
   - 3D キャラクターモデルのアセット [Martial Arts Low Poly Free Models Pack](https://assetstore.unity.com/packages/3d/characters/humanoids/humans/martial-arts-low-poly-free-models-pack-131893)
   - 攻撃アニメーションのアセット [Warrior Pack Bundle 1 FREE](https://assetstore.unity.com/packages/3d/animations/warrior-pack-bundle-1-free-36405)
2. 3D キャラクターモデルのアセット [Lowpoly ninja](https://assetstore.unity.com/packages/3d/characters/humanoids/lowpoly-ninja-157942) をプロジェクトにインポートする
3. [3rd_term_6th_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/3rd_term_6th_week.unitypackage) をプロジェクトにインポートする
4. /Assets/_GrapplingHookGame/GrapplingHook シーンを開く
5. 操作方法は画面上に説明されているので、それに従って操作してみる

## 準備したプロジェクトで攻撃が当たらない時は

プレイヤーが攻撃をしても他のキャラクターに当たらない、あるいはエラーが出る場合は、前回やったように攻撃アニメーションにアニメーション イベントを追加して、BeginAttack と EndAttack を呼び出すように設定する。

# プロジェクトの解説

このプロジェクトでは、今まで出てきていない以下が使われている。

- ラグドール
- Joint コンポーネント (ConfigurableJoint コンポーネント)
- RenderTexture  アセット
- Transform.LookAt 関数
- LINQ

## ラグドール

ラグドールとは: [参照: wikipedia](https://ja.wikipedia.org/wiki/%E3%83%A9%E3%82%B0%E3%83%89%E3%83%BC%E3%83%AB%E7%89%A9%E7%90%86)

GrapplingHook シーンでは、ラグドールを作ってプレハブ化し、敵がやられた時にラグドールを生成して敵オブジェクトを破棄している。

### 作り方

- [Unityのラグドールを使って敵が制御を失って倒れる様子を作成する](https://gametukurikata.com/basic/ragdoll)
- [ラグドールウィザード](https://docs.unity3d.com/ja/2019.4/Manual/wizard-RagdollWizard.html)

## Joint コンポーネント

Joint とは、Rigidbody と Rigidbody を鎖のようにつないで動かすことができるコンポーネントである。様々な種類があるが、GrapplingHook シーンでは ConfigurableJoint コンポーネントを使ってフック/ワイヤーを表現している。

### 参考

- [ジョイント（Joint）の種類と使い方](https://unity-guide.moon-bear.com/joint/)
- [Character Joint](https://docs.unity3d.com/ja/2018.4/Manual/class-CharacterJoint.html)
- [Configurable Joint](https://docs.unity3d.com/ja/2018.4/Manual/class-ConfigurableJoint.html)

## RenderTexture アセット

RenderTexture は、カメラの映像をテクスチャに焼き付けるためのアセットである。Camera コンポーネントの Target Texture プロパティに RenderTexture アセットをアサインすることで、そのカメラに映った映像をアセットに焼き付けることができる。

映像を焼き付けた RenderTexture はマテリアルにテクスチャとして設定することができる。これを利用して鏡や監視カメラ、テレビのような映像を作ったり、ミニマップを作ったりできる。

### 参考

- [Unity 2019逆引き大全](https://www.shuwasystem.co.jp/book/9784798058702.html) 第20章 Render Textureの極意
- [レンダーテクスチャを使ってカメラに映る映像をリアルタイムに描写する](https://gametukurikata.com/camera/rendertexture)

## Transform.LookAt 関数

引数には Vector3 で座標を指定する。対象のオブジェクトを引数で指定した座標に向けることができる。Transform.Forward が指定した座標に向くので、意図せず上下を向いてしまったりする場合はスクリプトで制御する必要がある。また、見た目の Forward と実際の Forward が食い違っている場合は実際の Forward が指定した座標を向くので、キャラクター等を作る場合は「向き」に注意すること。

### 参考

- [Transform.LookAt](https://www.google.com/search?q=Transform.LookAt+Unity&oq=Transform.LookAt+Unity)

## LINQ

LINQ は Unity ではなく C# (.NET Framework) の機能であるため、ここでは扱わないが、かなりよく使う機能である。

### 参考

- 独習 C# 10.2 LINQ

