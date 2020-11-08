# 今回のテーマ

- マテリアルを使って、モデルの色や見た目を変える
- Skybox を使って遠景を描く
- TPS の近接攻撃 (Melee Attack) の実装方法を知る

## プロジェクトの準備

1. 攻撃アニメーションのアセット [Warrior Pack Bundle 1 FREE](https://assetstore.unity.com/packages/3d/animations/warrior-pack-bundle-1-free-36405) をプロジェクトにインポートする
2. マテリアル＆テクスチャのアセット [Five Seamless Tileable Ground Textures](https://assetstore.unity.com/packages/2d/textures-materials/floors/five-seamless-tileable-ground-textures-57060) をプロジェクトにインポートする
3. Skybox のアセット [Skybox](https://assetstore.unity.com/packages/2d/textures-materials/sky/skybox-4183) をプロジェクトにインポートする
4. 新しいプロジェクトを作って作業している場合は [Martial Arts Low Poly Free Models Pack](https://assetstore.unity.com/packages/3d/characters/humanoids/humans/martial-arts-low-poly-free-models-pack-131893) をプロジェクトにインポートする
    - 前回の続きとして同じプロジェクトで作業しており、既にプロジェクトにインポート済みである場合はインポートしなくてよい
5. [3rd_term_5th_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/3rd_term_5th_week.unitypackage) をプロジェクトにインポートする
6. HumanoidPlayerTest シーンを開く
7. WASD で移動、スペースでジャンプ、左 Ctrl または左クリックで攻撃できることを確認する

# 参考資料

- [Unity 3D／2Dゲーム開発実践入門](https://www.socym.co.jp/book/967)
  - 2-4 色と質感を与える
- [Unityゲーム プログラミング・バイブル](https://www.borndigital.co.jp/book/6633.html)
  - 04：昼と夜が流れるオープンワールド（Skybox をスクリプトで変えて、昼と夜を切り替える）

# マテリアル/テクスチャ/シェーダー

マテリアルはアセットです。Mesh Renderer に設定し、そのメッシュが画面にどのように描画されるのかという設定を含んでいます。メッシュとは、そのモデルがどのような形をしているかを設定します。

テクスチャもアセットです。基本的には「絵（画像）」であり、メッシュの表面に絵を貼り付けます。テクスチャをマテリアルに設定することにより、そのテクスチャをメッシュの表面に張り付けることができます。

テクスチャがなくてもマテリアルは設定可能です。その場合、そのマテリアルは基本的に単色となりますが、質感を設定することができます。

シェーダーもアセットです。シェーダーは「描画のプロセスを記述したプログラム」です。よく知られている/わかりやすいものとしては[トゥーンシェーダー](https://ja.wikipedia.org/wiki/トゥーンレンダリング)があります。トゥーンシェーダーは、3D モデルの立体感を消してアウトラインを強調することにより、3D モデルが２次元の絵のように見える効果があります。

マテリアルは、シェーダーとテクスチャから成るアセットです。これを Mesh Renderer コンポーネントを介してメッシュに設定することにより、色や質感を表現したり、表面にテクスチャを貼り付けることができます。

## マテリアルの基礎

以下のようにしてマテリアルを作り、どの設定を変えると見た目がどのように変わるか試す。

1. メニューから Assets > Create > Material を選んでアセットを作り、名前を Red にする
2. マテリアル Red を選択して Inspector から Albedo の色を赤に変更する
   - カラーピッカーを使う
3. シーン内の Cube オブジェクトの Mesh Renderer の設定に Material があるので、そこに Red をアサインする
   - ![](https://user-images.githubusercontent.com/4126881/67284256-3a6cc700-f510-11e9-8af1-f43b03fcb29c.png)
   - マテリアルを Hirarchy の GameObject や、Scene 上のオブジェクトにドラッグ＆ドロップしてもマテリアルを適用できることは知っておくとよい

ここからマテリアルの設定を変えて、見た目がどのように変わるかを試してみる。

![](https://user-images.githubusercontent.com/4126881/67282814-794d4d80-f50d-11e9-9a1a-5a2077ad09c1.png)

### 設定の意味

- Albedo - 反射光比 色と透明度を設定する
- Metallic/Smoothness - 表面がどれくらい金属的/滑らかであるかを設定する
- Rendering Mode
  - Opaque - 不透明/光沢なし
  - Transparent - 透明度設定可
  - Fade - オブジェクトが反射していても透明度を設定できる
  - Cutout - 透明と不透明のみで、半透明がないモード

まずはデフォルトの Opaque モードで Albedo, Metalic/Smoothness を操作して見た目を変えてみる。次に Transparent モードに変えて、透明度を変えてみて、透明だったり半透明になることを確かめる。

### 参考

[Unity マニュアル: マテリアルパラメーター](https://docs.unity3d.com/ja/2019.1/Manual/StandardShaderMaterialParameters.html)

（※）マテリアル/テクスチャについては Unity マニュアルの説明がとても詳しい。

## テクスチャの基礎

マテリアルにテクスチャを貼ってみて、どの設定を変えると見た目がどのように変わるか試す。

1. 新しいマテリアルを作り、Grass（草）という名前にする
2. Floor オブジェクトに Grass マテリアルをアサインする
3. Albedo というラベルの左側にある◎をクリックしてオブジェクト ピッカーを表示する
4. Grass を選ぶ
   - テクスチャを選んだ時点で Scene, Game ウィンドウの見た目が変わる
5. Tiling/Offset の設定を変えて、どのように見た目が変わるかを試す
   - 例: Tiling > X: 2, Y: 2 / Offset > X: 0.5, Y: 0.5

以下のようになる。

![](https://user-images.githubusercontent.com/4126881/97994598-cc4c2700-1e28-11eb-9623-a4cfa6176283.png)

## 課題

シーン内にあるすべてのマップを構成するオブジェクト (Wall, Slope, Stairs の子オブジェクト, Cube, Sphere) になんらかの「テクスチャが設定されたマテリアル」を設定し、マップの見た目をよくしましょう。

## 注意点

シーン実行中であってもマテリアルの設定を変えると、実行を停止してもその変更は戻らない。実行中の変更が戻るのは "Scene" だけであることに注意すること。もし設定を変えてしまって問題がある場合は、それがアセットである場合は（削除して）アセットを再インポートすることで元に戻せる。この意味では、Animation や Animator Controller アセットも（Scene ではないため）実行中に変更しても停止した時に元には戻らない。

# Skybox

以下のようにしてアセットストアの Skybox を試しましょう。

1. メニューの Window > Rendering > Lighting Settings を選び、Lighting ウィンドウを表示する
2. Skybox Material に "sky,startday" を設定する（これがアセットとしてインポートしたマテリアルです）
   - ![](https://user-images.githubusercontent.com/4126881/67289541-be777c80-f519-11e9-991a-eee7c831b17d.png)
3. Scene を実行してカメラを回転させ、Skybox の効果を確かめる

# アセットストアでの探し方

アセットストアでテクスチャ/マテリアル/Skybox を探すときは、以下のカテゴリから探せます。

- 無料のテクスチャ/マテリアル アセットを探す
  - [2D > Textures & Materials](https://assetstore.unity.com/?category=2d%2Ftextures-materials&free=true&orderBy=1)
- 無料の Skybox アセットを探す
  - [2D > Textures & Materials > Sky](https://assetstore.unity.com/?category=2d%2Ftextures-materials%2Fsky&free=true&orderBy=1)

マテリアルや Skybox はテクスチャの品質が高いほど容量が大きいので、ダウンロードサイズが大きくなりがちなことに注意しましょう。

# TPS の近接攻撃の作り方

現在は Fire1 ボタンを押しても、キックのアニメーションが再生されるだけで、何も起こらない。またエラーが出力される。これを「キックしたら攻撃判定が現れる」ようにする。

1. プレイヤーの Animator Controller の State "Attack1" にアサインされているアニメーション Attack1 を Animation ウィンドウでチェックすると、アニメーションイベントが設定されており、"Hit" が設定されている
   - しかし、Hit などという関数はないため、エラーになっている
   - これを削除し、適切なものと置き換えるが、Attack1 のアニメーションは ReadOnly であり編集できないため、以下のように Duplicate してそちらを設定する
2. Attack1 の場所を特定する
3. Attack1 を Duplicate する
4. Duplicate した Attack1 を Animator Controller の State "Attack1" にアサインする
5. アニメーションイベントを２つ設定し、先のイベントに "BeginAttack" を、後のイベントに "EndAttack" を割り当てる
   - ![](https://user-images.githubusercontent.com/4126881/97996884-a8d6ab80-1e2b-11eb-95c0-465df01472ad.png)
6. この状態でキックすると、以下のように当たり判定が出現する
   - ![](https://user-images.githubusercontent.com/4126881/97997107-f7844580-1e2b-11eb-9d07-8bf75e24b95b.gif)
7. この当たり判定は HumanoidController コンポーネントの BeginAttack() 関数によって出現している
   - また、このオブジェクトには Trigger と PlayerAttackController コンポーネントがアタッチされていて、キックしたオブジェクトを跳ね上げる機能が実装されている
8. この状態で Cube などをキックすると跳ね上がることを確認せよ
9. 当たり判定が丸く見えるのが邪魔だが、当たり判定のオブジェクト "AttackRange" の Mesh Renderer を無効にして、当たり判定を見えなくすればよい
   - ![](https://user-images.githubusercontent.com/4126881/97997928-d96b1500-1e2c-11eb-9351-bf08b73d81a3.gif)