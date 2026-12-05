# 🐱 Cat Avatar Mirror（猫のカメラ）

## 👉 [ここを押すと開きます](https://yamanakarobotix.github.io/cat_avatar_mirror/)

**https://yamanakarobotix.github.io/cat_avatar_mirror/** → 開いたら「カメラを許可」。スマホでも PC でも動きます。

カメラで顔・手・体の動きを読んで（MediaPipe）、猫の絵が同じように動きます。
映像はブラウザの中だけで処理し、どこにも送りません。

ほかの作った物：**[作った物の一覧](https://yamanakarobotix.github.io/)**

## 自分の画像（猫ミームなど）を移す

枠に入れた画像は、開いた URL・端末のブラウザの中だけに保存されます（別の URL・スマホでは空）。
前に使っていたページで **💾 画像を書き出す** → 新しいページで **📂 画像を読み込む** で移せます。

## 組み込みの画像

リポジトリに `cat_avatar_images.json`（💾 画像を書き出す で作ったファイル）を置くと、誰が開いても最初からその画像が出ます。
自分で枠に入れた画像のほうが優先されます。

## 認識の設定

- 体のモデルは既定で full。重い端末は `?pose=lite`、速い PC は `?pose=heavy` を URL の後ろに付ける
- 骨格は One Euro フィルターでブレを抑えている（`SMOOTH`：止まっているときは強く、速く動くときは弱く）
- 見えていない関節（画面の外・隠れた腕）は描かない
