# 今回のテーマ

- ProBuilder パッケージの簡易モデリング機能を使ってマップを作る

# 何ができるのか

[課題](#課題)のマップのような3Dオブジェクトを作ることができる。マップは多くの3Dオブジェクトを組み合わせて作られている。ProBuilder では複雑なものを作るのはできないが、シンプルな3Dオブジェクトを簡易的に作ることができる。複雑なものや、アニメーションする人型のキャラクター（ボーンの入ったメッシュ）は、Maya や Blender など別のツールで作る必要があり、これらは扱わない。

# 参考資料

1. [現場ですぐに使える！ Unity 2019逆引き大全319の極意](https://www.shuwasystem.co.jp/book/9784798058702.html) - 第23章 ProBuilderの極意
2. [Unity デザイナーズ・バイブル](https://www.borndigital.co.jp/book/18319.html) - 05 : ProBuilderによるモデル制作とレベルデザインでの活用
3. [ProBuilderでモデリング入門](https://www.youtube.com/watch?v=IeUNvMAA84k) - Unity Japan による動画
4. [誰でも簡単にプロ並みのワールドを。ProBuilderでワールド制作](https://creator.cluster.mu/2020/05/04/howtocreate-probuilder-world/)

その他、[ProBuilder で検索](https://www.google.com/search?q=probuilder)すれば入門レベルの記事はたくさん見つかります。

# プロジェクトの準備
今回学ぶことについてはインポートしなければならないものはありませんが、課題で「マップを作った後に"キャラクターを動かす"」際には必要に応じてこれまでにインポートしたアセットを使います。

# ProBuilder を使う

## インポート（インストール）する

以下のようにして ProBuilder をインポート（インストール）してください。

- メニューの Window > Packaga Manager を選んで Package Manager を起動し、以下のように操作してプロジェクトに ProBuilder をインポートする
  - ![](https://user-images.githubusercontent.com/4126881/72354918-dc740800-3729-11ea-9499-e01231c03764.png)

## ProBuilder ウインドウを起動する

- ProBuilder をプロジェクトにインポートすると、ProBuilder 用の新しいメニューが Tools > ProBuilder に追加されるので、これを選んで ProBuilder Window を起動する
- ProBuilder Window 上で右クリックすると以下の設定を変更できる
  - アイコンモード/テキストモード
  - ウィンドウをドッキングするか、しないか

## オブジェクトを作る: Shape Tool

ProBuilder ウインドウの New Shape の右にある + を選んで Shape Tool を起動し、Cube, Stair, Door などのいろいろな Shape を作ってみましょう。なお、New Shape と書かれている所をクリックすると、Cube が作られます。ProBuilder 全体の決まりとして、ボタンに + がある場合、+ をクリックすると設定画面が開きます。+ がついているボタンの文字列（またはアイコン）をクリックすると、命令が既定の設定で実行されます。

## 頂点(Vertex)・辺(Edge)・面(face)を編集する

ProBuilder ウインドウを表示すると、シーンビューに ProBuilder 用ツールボックスが表示される。左から「オブジェクト全体/頂点/辺/面」を編集することを意味する。それぞれを選択して編集してみましょう。
  - ![](https://user-images.githubusercontent.com/4126881/72359541-c9fdcc80-3731-11ea-931f-b24a4e060cef.png)

面や辺を選択して動かす時に、Shift を押しながら操作すると、「押し出す (exclude)」ことができます。これは多用するので覚えておきましょう。

1. Shift を押さないで操作した場合
   - ![](https://user-images.githubusercontent.com/4126881/101500904-6c5e1880-39b2-11eb-92f2-75832598260e.gif)
2. Shift を押しながら操作した場合
   - ![](https://user-images.githubusercontent.com/4126881/101500843-5a7c7580-39b2-11eb-999b-d91a457237fe.gif)

## ProBuilder のさまざまな機能を使う

ProBuilder 用のツールボックスからオブジェクト・頂点・辺・面を選ぶと、ProBuilder ウインドウに表示される機能（メニュー・ボタン）が変わる。これはそれぞれに対して使える機能が変わるためである。特によく使う機能をいくつか挙げておくので、試してみましょう。

1. オブジェクト
   1. Flip Normals - メッシュを裏返すことができる。大きい Cube を Build してこれを行うだけで、部屋を作ることができる。
   2. Subdivide Object - 全ての面を4つに分割するように頂点と辺が作られる。Cube を作った後に編集して形を作りたい時などに使う。
   3. Mirror Objects - 選択しているオブジェクトを反転させる
   4. Export - ProBuilder で作ったオブジェクトは、通常のオブジェクトのようにドラッグ＆ドロップでプレハブ化することができないのでここからプレハブ化する
   5. ProBuilderize - ProBuilder で作ったものではないメッシュを ProBuilder で編集できるように変換する
   6. Merge Objects - 複数のメッシュを一つにまとめる。しかし、これをやると編集できなくなることが多いので要注意。
2. 頂点
   1. Set Pivot - 選択した頂点をオブジェクトの Pivot にする
   2. Weld Vertices - 選択している複数の頂点が近くにある時、一つにまとめる
   3. Connect Vertices - 選択している２つの頂点を繋ぐように辺を作る
3. 辺
   1. Subdivide Edges - 選択している辺を分割するように頂点を作る
   2. Bevel - 選択している辺を削るように面を作る
4. 面
   1. Delete Faces - 選択している面を削除して穴をあける
   2. Flip Face Normals - 選択している面を裏返す
   3. Set Pivot - 選択している面の中央をオブジェクトの Pivot に設定する
   4. Bevel - 選択している面の周囲を面取りする
   5. Subdivide Faces - 選択している面を4分割するように頂点と辺を作る

# ProGrids を使う

ProGrids パッケージを使うと、「ドラッグした時にオブジェクトを1mごとに動かす」など、指定した単位でしかオブジェクト（や頂点・辺・面）を動かせないようにすることができる。これをうまく使うと、シーンにオブジェクトを効率的に並べることができる。

## インポート（インストール）する

ProGrids (Preview Package) はパッケージなので Package Manager からインストールする。preview package であるため、通常は Package Manager に表示されないが、以下のように "Show preview package" にチェックを入れると表示される。

![](https://user-images.githubusercontent.com/4126881/101510809-b8628a80-39bd-11eb-941d-635b42ef592b.png)

## ProGrids を使う

ProGrids をインストールすると以下のようにシーンビュー左上に ProGrids ウインドウが表示される。表示されない場合はメニューから Tools > ProGrids > ProGrids Window を選ぶと表示される。

![](https://user-images.githubusercontent.com/4126881/101512769-b8af5580-39be-11eb-9235-66bf2243050e.png)

使い方としては、一番上（上の画像で「1」と表示されている所）のボタンをクリックして Snap Value（単位はメートル）を設定し、上から３番目のトグルスイッチを ON にした状態でオブジェクトをドラッグで移動させると、設定した Snap Value ごとに動くようになる。

# その他の使い方

ProBuilder の使い方として、他に以下のようなことができる。

1. Poly Shape を作る - 頂点を自分で打つことで自由な形を作ることができる。[ProBuilderで超適当に超適当なステージを作る](http://tsubakit1.hateblo.jp/entry/2018/02/22/232426) のような「研究所のような閉鎖空間を簡単に作る」といった使い方もできる。
2. Bezier Shape を作る - ベジェ曲線を使って筒を作ることができる。Flip Normals と組み合わせて通路のようなものを作れる。
3. 色を着ける - Vertex Color という機能を使うと、作ったモデルに色を塗ることができる。面に対して色を着けると面を一色で塗れる。頂点に対して使うと頂点を中心に周囲をぼかした色が付けられる。ただし、Vertex Color を使う場合は Shader に ProBuilder の Shader を指定したマテリアルを指定しなければならない。もっと細かく色を塗りたい場合は [Polybrush](https://unity3d.com/jp/unity/features/worldbuilding/polybrush) パッケージを使う。Polybrush にはモデルの表面を整えたりする機能もある。

# 課題

1. ProBuilder を使って「螺旋階段を上って頂上に辿り着く」マップを作り、キャラクターを動かせ。
   - 例
     ![](https://user-images.githubusercontent.com/4126881/101490265-7594b880-39a5-11eb-8c83-acaa25bd178b.gif)
   - この例には [Yughues Free Ground Materials](https://assetstore.unity.com/packages/2d/textures-materials/floors/yughues-free-ground-materials-13001) と [Fantasy Skybox FREE](https://assetstore.unity.com/packages/2d/textures-materials/sky/fantasy-skybox-free-18353) アセットを使っている
2. ProBuilder を使って「閉鎖空間」に「Door」と「何らかの坂道」があるマップを作り、キャラクターを動かせ。
   - 例
     ![](https://user-images.githubusercontent.com/4126881/101486197-9f4ae100-399f-11eb-8cbf-3777b0ad9b1f.gif)
   - この例には [Yughues Free Metal Materials](https://assetstore.unity.com/packages/2d/textures-materials/metals/yughues-free-metal-materials-12949) アセットを使っている
