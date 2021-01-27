# 今回のテーマ

- UI (uGUI)
- git
- IK

# 何ができるのか

- uGUI では主に画面に「情報」を表示したり、ユーザーからの入力を受け取ったりする
- git は更新履歴を記録し、インターネット上に自分のプロジェクト等を保存できる
- IK は体の末端の部位（手・足・目）を固定し、固定した点から体の中心部分に向かって関節を曲げさせることができる

# 参考資料

- uGUI
  1. [現場ですぐに使える！ Unity 2019逆引き大全319の極意](https://www.shuwasystem.co.jp/book/9784798058702.html) - 第6章 uGUIボタン処理の極意, 第12章 uGUI処理の極意
  2. [Unity デザイナーズ・バイブル](https://www.borndigital.co.jp/book/18319.html) - Part2 中級編 01 UnityでUI画面を作ってみよう！
  3. [Unityゲーム プログラミング・バイブル](https://www.borndigital.co.jp/book/6633.html) - 13：3Dアクション
- IK
  1. [Unityゲーム プログラミング・バイブル](https://www.borndigital.co.jp/book/6633.html) - 02：3D RUN&射撃ゲーム

git についての参考資料は特にない。[サル先生のGit入門](https://backlog.com/ja/git-tutorial/) などのページがあったりするが、何も知らない状態からこれらのページを見てできるようになることは期待できないので、最初は手伝ってもらいながら人に教えてもらうこと。

# プロジェクトの準備

1. 以下のパッケージ及びアセットを使うので、入っていなければインポート・インストールする
   - Timeline パッケージ
   - ProBuilder パッケージ
   - Cinemachine パッケージ
   - [Lowpoly ninja](https://assetstore.unity.com/packages/3d/characters/humanoids/lowpoly-ninja-157942) アセット
2. [4th_term_6th_week.unitypackage](https://github.com/dsuz/unity-game-dev1-second-half-2020/raw/master/Unitypackages/4th_term_6th_week.unitypackage) をプロジェクトにインポートする
3. _UI_IK/Sample シーンを実行し、エラーなどが出ずに実行できるか確認する

# uGUI

1. Canvas は複数作ることができる。例えば「ゲーム設定用の Canvas」「HUD 用の Canvas」などを作っておき、スクリプトから切り替えて使ったりできる。
2. Canvas は Screen Space に作ることもできるが World Space に作ることもできる。World Space に作った場合はキャラクターなどの GameObject の子オブジェクトとして表示させると、名前や HP ゲージをキャラクターの頭上に表示させたりできる。また、VR アプリケーションを作る時は、Screen Space が存在しないので UI を World Space に配置することになる。
3. Canvas オブジェクトにアタッチされている Canvas Scaler コンポーネントの UI Scale Mode の設定はデフォルトで Constant Pixel Size になっているが、このモードでは UI を比率で配置しなければならず、最初は調整が難しい。UI Scale Mode は慣れるまで Scale With Screen Size に設定し、Referenced Resolution を設定しておくとよい。この設定にしておくと、画面サイズが変わった時でも UI を拡大縮小 (scaling) してくれるので、レイアウトが崩れない。Referenced Resolution は実行時の想定解像度（と同じアスペクト比）にしておく。例えば 16:9 の 720p ならば 1280x720、1080p ならば 1920x1080 に設定する。
   - UI Scale Mode のデフォルト設定 Constant Pixel Size は、「画面の縦横比が変わってもレイアウトを保つ」ようなものを作りたい時に使うとよい。
4. Canvas を Screen Space に配置した時はフォントがぼやけることがある。この時には Dynamic Pixels Per Unit を大きくすることになる。忘れてしまった場合は [unity フォント ぼやけるといったキーワードで検索する](https://www.google.com/search?q=unity+%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88+%E3%81%BC%E3%82%84%E3%81%91%E3%82%8B)と答えを見つけられる。なお Screen Space に Text を配置した場合は Font Size は関係なくなる。
5. UI を Screen Space に配置した際、特にキャラクターの子オブジェクトにした時などは「UI をカメラに正対するように向ける」ことが必要になることが多い。これを[ビルボード](https://www.google.com/search?q=%E3%83%93%E3%83%AB%E3%83%9C%E3%83%BC%E3%83%89+%E3%82%B2%E3%83%BC%E3%83%A0)という。サンプルでは BillboardController にその機能が実装されている。
6. UI オブジェクトで最低限使いこなせる必要があるものは Text, Image, Button, Slider である。Toggle, Dropdown, Input Field はデータを扱うようなものを作る時に必要になってくる。 Scrollbar, Scroll View は「たくさんのデータ」を扱う場合に必要になってくる。
7. UI でどんなことができるかは公式のアセット [Unity Samples: UI](https://assetstore.unity.com/packages/essentials/unity-samples-ui-25468) が参考になる。
8. Button オブジェクトはオブジェクトを指定してコンポーネントの関数を呼べるので、テストにも活用できる
9. EventTrigger コンポーネントを使うと、「マウスカーソルが入った/出た時」「クリック時ではなく、押された時」に関数を呼べる。[ツールチップテキスト](https://ja.wikipedia.org/wiki/%E3%83%84%E3%83%BC%E3%83%AB%E3%83%81%E3%83%83%E3%83%97)を出したい場合や、スマホゲームを作りたい時などに必要になってくる。

# 課題

[github.com](https://github.com/) にアカウントを作り、[SourceTree](https://www.sourcetreeapp.com/) をインストールせよ。

github のアカウントができたらリモート リポジトリを作って、現在自分が作っているゲームのプロジェクトを PUSH し、リポジトリの URL を slack で送信せよ。

なお、github のアカウントは、今後他の人、あるいは会社などに知らせることになるため、「それが自分であることがわかるような」アカウントにするか、あるいはそれがわかるような情報を載せておくことが望ましい。

# IK

IK については [こちら](https://github.com/dsuz/unity-game-dev3-second-half/wiki/4th-term-2nd-week) を参照してください。

# 課題

以下の課題を解決し、解決したことを示す動画を gyazo で撮影して URL を slack に送信せよ。

1. サンプルのシーンでは両手の IK ターゲットが同じ Transform であるため、IK がアクティブになった時に両手が同じ場所にセットされてしまう。これを両手が離れた位置に（自然に物を押すような位置に）なるように設定し、調整せよ。
   - ヒント: Transform を追加して右手用と左手用の IK ターゲットを別々に設定すればよい。
2. サンプルのシーンでは IK のウェイトが固定値であるため、アクティブになると瞬間的に腕の位置が切り替わってしまう。これを滑らかに腕を上げるように修正せよ。
   - ヒント: スクリプトを修正する必要がある。IK がアクティブの時は 0 から 1 へ徐々に値が変化し、非アクティブの時は 1 から 0 へ徐々に値が変化するようにすればよい。
