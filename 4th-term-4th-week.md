# 今回のテーマ

- Timeline を使って演出を作る

# 何ができるのか

Timeline を使うと、カットシーン、ゲーム開始時の演出  、ゲームクリア時の演出などを作ることができる。プログラミングはさほど必要ない。

Timeline は、事前に決めたタイミングで以下のことができる。

- アニメーションを再生する
  - この時、ブレンドすることができる
- 音を鳴らす
- Cinemachine の Virtual Camera を切り替える
  - ブレンドして切り替えることもできる
- オブジェクトをアクティブ化/非アクティブ化することができる

他にもいろいろな事ができるが、これらを組み合わせてカットシーンを作ることができる。

# 参考資料

1. [現場ですぐに使える！ Unity 2019逆引き大全319の極意](https://www.shuwasystem.co.jp/book/9784798058702.html) - 第33章 Timelineの極意
2. [Unity デザイナーズ・バイブル](https://www.borndigital.co.jp/book/18319.html) - Part3 基本コンポーネント編 03 Timelineによるカットインアニメーションの作成
3. [Unityのタイムラインの基本的な使い方を総まとめ！最短でTimelineを使いこなす](http://light11.hatenadiary.com/entry/2018/09/18/235615)
4. [テラシュールブログの Timeline カテゴリの記事](http://tsubakit1.hateblo.jp/archive/category/Timeline)
   - 内容的に高度ですが、こんなことができるということを知って自分の作っているものに取り込めるなら参照するとよいでしょう
5. [Virtual CameraのTracked Dollyでパスに沿ってカメラを動かす](http://light11.hatenadiary.com/entry/2019/07/16/210124)
   - Timeline でカメラワークに凝りたい人は必須の内容です

# プロジェクトの準備

1. 以下のパッケージ及びアセットを使うので、入ってなければインポート・インストールする
   - Timeline パッケージ
   - ProBuilder パッケージ
   - Cinemachine パッケージ
   - [Lowpoly ninja](https://assetstore.unity.com/packages/3d/characters/humanoids/lowpoly-ninja-157942) アセット
2. [4th_term_4th_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/4th_term_4th_week.unitypackage) をプロジェクトにインポートする

Assets/_Timeline/Sample シーンを実行して、オープニングのカットシーンが流れてからゲームが始まることを確認すること。

# Timeline とは

Timeline とは、各々のオブジェクトの挙動を記録しておき、それを指定したタイミングで再生できる機能を持つパッケージです。以下のような挙動を記録することができます。

- オブジェクトの Transform の変化（位置、向き、大きさ）
- キャラクターなどのアニメーションの再生
- 音を鳴らす
- オブジェクトを表示したり、消したりする
- カメラを制御する

StartingCutScene シーンを開き、Window メニュー > Sequencing > Timeline を選択して Timeline ウィンドウを表示して、シーン内の StartingCutScenePrefab オブジェクトを選択すると、以下のウィンドウが表示される。

![](https://user-images.githubusercontent.com/4126881/104340041-a1263800-553b-11eb-8057-379ebdb87ce8.png)

以下の点に注目すること。これらは Animator, Animator Controller などと似ていることに留意すること。

1. Timeline ウィンドウには各 **トラック** の情報が表示されている
2. オブジェクトには **Playable Director コンポーネント** が追加され、Playable に StartingTimeline という **Timeline アセット** がアサインされている
   - Timeline アセットには Timeline ウィンドウに表示されているトラックと **シーケンス** が記録されている
3. Playable Director コンポーネントの Play On Awake がチェックされている
   - つまりこれを外しておけば、スクリプトから [PlayableDirector.Play()](https://docs.unity3d.com/ScriptReference/Playables.PlayableDirector.Play.html) を呼ぶことで再生できる
   - Sample シーンでは NinjaGameManager スクリプトコンポーネントから PlayableDirector.Play() を呼んで再生しており、Play On Awake のチェックも外してある

# 実際に作ってみる

## Transform をアニメーションさせる

新しいシーンを作り（一度保存して）、基本の操作を学びます。

1. シーン内に空の GameObject を作り、名前を Director に変える
   - 名前はなんでもよいが、Timeline の Playable Director であることを示す名前にする
2. Director オブジェクトに Playable Director コンポーネントを追加する
3. Window メニュー > Sequencing > Timeline を選んで Timeline ウインドウを表示する
4. Hierarchy で Director を選んだ状態にして、Timeline ウインドウ内の Create ボタンをクリックする
   - Timeline アセットが作られるので、名前を付けて保存する
   - アセットの名前はなんでもよい
   - 作られた Timeline アセットは、自動的に Playable Director にアサインされる
   - 手動で Timeline アセットを作り、自分で Playable としてアサインすることもできる
5. 以下の画像のように、既に一つトラックがあるので、右クリックして削除する
   - ![](https://user-images.githubusercontent.com/4126881/72831233-c3d59600-3cc5-11ea-97ef-2128030672d9.png)
   - Director オブジェクトに勝手に Animator コンポーネントが追加されている場合は、これも削除してよい
6. Add ボタンをクリックして、Animation トラックを追加する
7. Cube を作り、原点に置く（カメラに映るようにすること）
8. 作った Cube をトラックにドラッグ＆ドロップする
   - ![](https://user-images.githubusercontent.com/4126881/72831405-23cc3c80-3cc6-11ea-989e-4a911ef8b42d.png)
   - Create Animator On Cube という選択肢がでるのでそれを選ぶ
     - これは Cube に現時点で Animator が追加されていないために出る。既に追加されている場合は出ない。
9. 再生ヘッドが 0 フレームにあることを確認して Rec ボタンを押す
   - ![](https://user-images.githubusercontent.com/4126881/72831783-e4522000-3cc6-11ea-88b0-59c230e21fb9.png)
10. Cube オブジェクトを選び、Inspector の Transform - Rotation 上で右クリックして Add Key する
11. 録画を停止する
    - ![](https://user-images.githubusercontent.com/4126881/72831993-4579f380-3cc7-11ea-97cd-d3eecfa65e76.png)
12. 再生ヘッドを適当な位置（300 フレームあたり）に移動して、もう一度再生ボタンを押す
13. Cube の Transform - Rotation - Y に 360 を入力して、録画を停止する
14. Timeline ウインドウで再生ヘッドをフレーム 0 に戻して、プレビュー再生ボタンをクリックする

流れとしては以下のようになる。

1. アニメーションを設定したいオブジェクトを Animation Track として追加する
2. キーを設定したい再生位置にヘッドを移動し、Rec を開始する
3. その位置で操作したい項目に対して Add Key して値を設定する
4. Rec を停止する
5. ヘッドを移動 > Rec 開始（> 必要ならば Add Key）> 値を設定 > Rec 停止、を繰り返す

### 課題

Cube の Position と Scale をアニメーションさせ、回転しながら動いたり大きさが変わるアニメーションを作成せよ。

**ヒント:** Timeline ウィンドウのカーブはとても操作しにくい。トラックを右クリックして Edit In Animation Window を選ぶと、Animation ウィンドウでカーブを編集することができる。

## キャラクターをアニメーションさせる

1. 適当なモデル（のプレハブ）をシーンに置く

   - 位置や角度を適当に修正する

2. Timeline ウインドウから Add > Animation Track を選ぶ

3. トラック上の None (Animator) にモデルのオブジェクトをアサインする

4. 適当な Animation を Project ウインドウからトラックにドラッグ＆ドロップする

   - ![](https://user-images.githubusercontent.com/4126881/104342415-27437e00-553e-11eb-9e35-f54c2e843610.png)

5. トラック上のアニメーションの再生位置や長さを調整し、プレビューを再生する

   - トラックを重ねるとブレンドすることができる

6. ルートモーションによりキャラクターが移動して、その後に元の位置に戻ってしまう場合は、以下のようにトラック上のアニメーションを右クリックして前のアニメーションに合わせるか、次のアニメーションに合わせるかを選ぶ

   - ![](https://user-images.githubusercontent.com/4126881/104342622-5e199400-553e-11eb-84a6-84c1006a7fb6.png)

   

7. もう一度プレビューを再生し、アニメーションが適切に再生されることを確認する

### ルートモーションを使わない場合

Timeline などカットシーンではキャラクターの移動はルートモーションによって行われるのが一般的であるが、ルートモーションのないアニメーションを使っている場合などは、キャラクターのアニメーションの他に移動のアニメーションを作る必要がある。

その場合、別々のトラックに同じオブジェクトを指定して Animation Clip の再生と移動をさせることはできない（下にあるトラックのみが再生される）。同じオブジェクトに対して Animation Clip の再生と Transform のアニメーションを同時にさせるには、トラックを右クリックして Add Override Track を選び、オーバーライド トラックを作ってそこに Transform のアニメーションを設定する。

![](https://user-images.githubusercontent.com/4126881/72833788-def6d480-3cca-11ea-9bb9-ed97a6fe7b2a.png)

## カメラを制御する

Cinemachine トラックを使うことで、Cinemachine の Virtual Camera を切り替えたり、ブレンドしながら切り替えることができる。

1. Timeline ウインドウの Add ボタンをクリックして Cinemachine Track を追加する
2. Cinemachine メニューから Create Virtual Camera を選ぶ
3. Main Camera をトラックにアサインする
4. とりあえず Virtual Camera (CM vcam1) を以下のように設定しておく
   - ![](https://user-images.githubusercontent.com/4126881/104344120-1d227f00-5540-11eb-8590-0b2e5a648755.png)
5. CM vcam1 を Duplicate して名前を CM vcam2 に変更し、設定を大幅に変える
   - CM vcam1 は前から撮っていたので、後ろから撮るとか、被写体との距離を近づけたり離すのもよい
6. CM vcam1, CM vcam2 を Cinemachine トラックにドラッグ＆ドロップする
   - ![](https://user-images.githubusercontent.com/4126881/72835230-b15f5a80-3ccd-11ea-9bc9-b00d2e9c3f79.png)
7. プレビューを再生して、カメラが滑らかに切り替わることを確認する

## オブジェクトの有効・無効を制御する

1. Timeline ウインドウから Add > Activation Track を選ぶ
2. トラック上の None （Game Object) に対して適当な GameObject をアサインする
3. シーケンス上の "Active" の範囲を変更し、プレビューを確認する

## 音を鳴らす

1. Timeline ウインドウから Add > Audio Track を選ぶ
2. 適当なオブジェクトに Audio Source を追加する
3. Audio Source を追加したオブジェクトをトラックにドラッグ＆ドロップする
4. AudioClip アセットをトラック上にドラッグ＆ドロップする
5. トラック上の AudioClip の再生位置や長さを調整し、プレビューを再生する

# まとめ

以下を知って理解することが重要です。

1. Timeline は Windows メニューでは Sequencing に分類されている
2. Timeline を作るには以下が必要である
   - Playable Director コンポーネント - Timeline の再生を制御する。スクリプトから Timeline を制御する時はこのコンポーネントを操作する。
   - Timeline アセット (TimelineAsset) -トラックの情報が記録されている。Playable Director にアサインして使う。
     - Playable 云々という名前は、Timeline の元となっている機能に由来する
3. トラックにはいくつかの種類があり、それぞれ制御できる内容が異なる
   - トラックで制御できる内容は拡張できる。例えば [Default Playables](https://assetstore.unity.com/packages/essentials/default-playables-95266) というアセットを追加すれば、字幕・ライト・フェードなどを簡単に制御できるトラックのタイプが追加される。

# 課題

今回学んだことを活用して 5~10 秒程度のカットシーンを作成せよ。作ることができたら gif アニメーションとして Slack 上のチャンネルに送信せよ。