# 今回のテーマ

- Particle System を使ってエフェクトを作る

# 何ができるのか

[Particle System](https://ja.wikipedia.org/wiki/%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%82%AF%E3%83%AB%E3%83%BB%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0) とは、粒を放出する仕組みで、以下のようなビジュアルエフェクトを作ることができる。

![](https://user-images.githubusercontent.com/4126881/102228559-2d8a0e80-3f2e-11eb-9fb2-2b2afc864df0.gif) ![](https://user-images.githubusercontent.com/4126881/102228579-3549b300-3f2e-11eb-9edf-ada919b87e46.gif) ![](https://user-images.githubusercontent.com/4126881/102228574-337fef80-3f2e-11eb-8c9c-a138358363a5.gif)  



# 参考資料

1. [Unity ゲームエフェクト入門](https://www.shoeisha.co.jp/book/detail/9784798144122) - 全編 Particle について書かれている。非常に易しく書かれている。
2. [Unity ゲームエフェクト マスターガイド](https://gihyo.jp/dp/ebook/2019/978-4-297-10682-9) - エフェクト全般についての本で、内容は高度です。前半は Particle について書かれている。後半はシェーダーについて書かれている。
3. Unity の教科書 - 7-5 パーティクルを使ってエフェクトを表示しよう

# プロジェクトの準備

以下をプロジェクトにインポートする

- [Standard Assets の Particle System アセット](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/Standard%20Assets%20-%20Particles.unitypackage)
- [4th_term_3rd_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/4th_term_3rd_week.unitypackage)

Assets/_ParticleSystem/Tank を実行して操作できるか確認すること

# Particle Effect を表示させる

1. 新しいシーンを作る
2. /Assets/Standard Assets/ParticleSystems/Prefabs/FireComplex プレハブをシーンに追加する
3. シーンを実行する
4. Main Camera の撮影範囲に入っていれば、Game ウィンドウにエフェクトが表示される
   - ![](https://user-images.githubusercontent.com/4126881/69914277-bf3eef00-1485-11ea-9629-73a4b280063a.png)
5. エフェクトが見えない場合は Main Camera の撮影範囲を確認して、その中にオブジェクトが入るように調整する

# プレビューの見方

1. Scene/Hierarchy で ParticleSystem コンポーネントが追加されたオブジェクトを選択すると、Scene ウィンドウにプレビュー用のダイアログが表示される
   - ![](https://user-images.githubusercontent.com/4126881/69914521-c9aeb800-1488-11ea-843e-1bfbcf6ba3ca.png)
2. Play/Pause, Restart, Stop ボタンでプレビューの再生/停止, 最初から再生, 停止ができる
3. Particle は複数組み合わせて表現することが多く、オブジェクトとして親子関係にあるものは親を選ぶと子もプレビューに表示されるが、親子関係にないものを複数プレビューしたい場合はオブジェクトを複数選択する
   - ![](https://user-images.githubusercontent.com/4126881/69914591-5bb6c080-1489-11ea-8ab5-b291da6935f0.png)
4. デフォルトでは選択しているものの周りに線 (outline) が表示されるが、これを消したい場合は Gizmos の Selection Outline をオフにすれば消せる
   - ![](https://user-images.githubusercontent.com/4126881/69914684-13e46900-148a-11ea-8df7-f069e4113c3f.png)

# どのようなエフェクトがあるか見る

/Assets/Standard Assets/ParticleSystems/Prefabs/ 以下にあるプレハブを表示させてみる。なお、これらのエフェクトは [Standard Assets](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-for-unity-2017-3-32351) に含まれている。Standard Assets にはパーティクルを使って動作するシーンも含まれているので一度は触ってみましょう。

# 設定の基本（Main モジュール）

一旦戻って、Particle の基本を学ぶ。まずはプレーンな Particle を使って、最も基礎となる設定（Main モジュールの設定）を学ぶ。

## Particle System のオブジェクトを作る

Hierarchy ビューでシーンのルートを右クリックして GameObject > Effects > Particle System を選び、Particle System コンポーネントが追加されたオブジェクトを作る。

![](https://user-images.githubusercontent.com/4126881/69914932-f95fbf00-148c-11ea-969e-20d9c3872092.png)

## 各パラメーターの意味

まずはよく使うモジュールのパラメーターを確認していく

### Main モジュールのパラメーターを確認していく

パーティクルの全体的な設定を行う Main モジュールを見ていく。まずはすぐに確認できるものから試していく。

- Looping: エフェクトをループ再生する
- Duration: 再生時間（Delay は含まない）
- Start Delay: 開始時の遅延
- Start Lifetime: パーティクルの生存時間
- Start Speed: 開始時のスピード
- Start Size: 開始時のサイズ
- Start Color: 開始時の色
- Gravity Modifier: 重力の影響を受ける係数
- Simulation Space: Local だと Transform に合わせてパーティクルも動く。World だと動かない
- Simulation Speed: Particle 再生の TimeScale に対する係数を設定する（Delay も含む）
- Delta Time: DeltaTime を使うか、Unscaled Delta を使うかを選ぶ - つまり Time.timeScale に影響されない実時間を使うか、それとも影響された deltaTime を使うか選ぶ
- Scaling Mode: 親の Scale を継承するかどうかを設定する。Hierarchy だと受ける。Local だと受けない。
- Play On Awake: オブジェクト生成時に再生する
- Max Particles: 放出されるパーティクルの最大数
- Stop Action: パーティクルの再生が停止した時に何が起きるかを設定する

※Unity の言語を日本語に切り替えると、日本語訳された Tooltip が表示されるので理解に役立つかもしれません。

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysMainModule.html)

### 既存のパーティクルを編集してみる

- Standard Assets のプレハブを編集してみる

- ExplosionMobile の Start Color を変えてみるのがわかりやすい

- このように「パラメーターの意味を確認する」>「変更した時にどう変わるか確認する」>「既存のものを編集してみる」という順番でやってみると学びやすい


# Emission モジュール

Emission モジュールでは Particle の放出量を決める。

- Rate over Time: 時間当たりの放出数
- Rate over Distance: 移動距離当たりの放出量
- Bursts: Time, Count, Cycles, Interval で「どのタイミングで」「いくつのパーティクルを」「何回」「どれくらいの間隔で」放出するか決める。なお Interval を 0.02 より小さくすると、放出されるパーティクルが少なくなる

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysEmissionModule.html)

## 既存のパーティクルを編集してみる

ExplosionMobile の Sparks を編集してみるとよい

# Shape モジュール

Shape モジュールではパーティクルが放出される形状を設定する（パーティクルそのものの形ではない）。

- Shape: 形状を決める。Shape の設定によってパラメーターが変わる。形状は gizmo として表示される
- Texture: テクスチャを貼る
- Position, Rotation, Scale: パーティクル射出方向を制御する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysShapeModule.html)

# Color over Lifetime モジュール

Color over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルの色を変化させる。

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysColorOverLifeModule.html)

# Size over Lifetime モジュール

Size over Lifetime モジュールでは時間（寿命）経過に伴ってパーティクルのサイズを変化させる設定をする。

- Separate Axes: デフォルトでは x, y, z 軸すべてのサイズが変化するが、これを有効にすると x, y, z 軸それぞれにサイズ変化を設定することができる
- Size: 大きさを設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysSizeOverLifeModule.html)

# Render Mode モジュール

パーティクルの形、マテリアル、表示順などをパーティクルそのものの表示に影響する。

- Render Mode: Billboard ではそのまま表示する。Stretched Billboard では延ばして表示する。
- Material: パーティクルにマテリアルを指定する
- Pivot: パーティクルの位置をずらす軸を設定する

[全てのプロパティ](https://docs.unity3d.com/ja/current/Manual/PartSysRendererModule.html)

# 使えるアセットなど

- [Unity Particle Pack](https://assetstore.unity.com/packages/essentials/tutorial-projects/unity-particle-pack-127325) - 公式のパーティクルセット
- [無料のパーティクルアセット](https://assetstore.unity.com/?category=vfx%2Fparticles&free=true&orderBy=1)
- [ダッシュで移動した際の土煙っぽい表現](http://tsubakit1.hateblo.jp/entry/2017/07/19/213353)
- [タップした位置にエフェクトを表示する](http://tsubakit1.hateblo.jp/entry/2016/04/28/023104)
- [パーティクルで紙ふぶきを散らす](http://tsubakit1.hateblo.jp/entry/2015/09/04/233000)
- [パーティクルで雨を降らせてみんとす](http://tsubakit1.hateblo.jp/entry/2015/12/04/001222)

# 課題

以下のようなものを作成せよ。

![](https://user-images.githubusercontent.com/4126881/69915199-cc60db80-148f-11ea-8b79-e39423fbc027.gif)

## ヒント

1. 上記の例では Explosion プレハブを使っている
2. Sphere が Plane に衝突したら、プレハブを生成して Sphere を破棄している