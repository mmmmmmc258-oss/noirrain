# NoirRain Lite

**[Open the free editor](https://mmmmmmc258-oss.github.io/noirrain/)** · [Offline ZIP](https://github.com/mmmmmmc258-oss/noirrain/releases/latest/download/NoirRain-Lite.zip) · [中文指南](#zh) · [日本語ガイド](#ja)

Make a pixel art starting screen for OBS with a rainy city skyline, a countdown and your channel name. Or put a transparent rain overlay above a webcam or game. Exports are silent, work offline and have no watermark.

![Animated moonlit skyline with rain, rooftop wires and a broadcast tower](skyline.gif)

## Setup

1. Open the editor or extract the ZIP and open `index.html` in a desktop Chrome or Edge browser.
2. Pick a preset first. This resets the other fields. Set the title, smaller line, font and timer.
3. Select **Save OBS scene**. Keep the downloaded HTML in a permanent folder.
4. In OBS, add a **Browser** source. Check **Local file**, select the exported HTML, and use 1920 × 1080.
5. To restart the countdown on each switch, turn on **Refresh browser source when scene becomes active**.

| Look | Preset | Settings to try |
| --- | --- | --- |
| Five-minute intro | Starting | Put your channel name in Small line. Set Dim to 35%, Rain to 90% and Timer to 5. |
| Break screen | Break | Set the title to “Tea break”, choose Editorial and leave Timer at 0. |
| Rain over gameplay | Overlay | Set Rain to 55%. Place the source above the game. The checkerboard indicates transparency. |
| Offline banner | Ending | Change the title to “Back tomorrow”. Set a return time in Small line and select Save PNG. |

The ZIP also contains two ready-made players, `skyline.html` for a clean background and `rain-overlay.html` for transparent rain. Point OBS at either player to skip editing.

**Seeing the editor in your stream?** Select the exported HTML file or a ready-made player in OBS. The file named `index.html` opens the editor.

**Need a video?** Record the scene in OBS. The free editor exports HTML and still PNGs. For four more locations, local background import, five pre-rendered MP4 and WebM loops and a Ren’Py 8 starter file, see [NoirRain Studio on Ko-fi · $6](https://ko-fi.com/s/71b87e1034).

## How the animation works

A seeded city is drawn once on a 480 × 270 canvas. Three rain layers move at different speeds. Each drop crosses the frame a whole number of times in 12 seconds, so the rain repeats cleanly. Window lights use the same period. The output canvas scales each source pixel to a 4 × 4 block, then draws the title and timer at 1080p.

The countdown runs independently from the repeating background and stops at 00:00. Reload the player to restart it. The editor runs locally, with no analytics or font service. Each export includes the text you enter.

## Use and credits

Free for personal and commercial games, streams and videos. Credit is optional. Please share this repository link instead of redistributing the templates. [Usage terms](LICENSE.txt)

Created with generative AI assistance for the code, procedural pixel art and writing. Independent of OBS. [OBS Browser Source guide](https://obsproject.com/kb/browser-source)

<a name="zh"></a>

## 中文指南 · OBS 像素雨夜开播倒计时

[打开免费编辑器](https://mmmmmmc258-oss.github.io/noirrain/)，或解压[离线包](https://github.com/mmmmmmc258-oss/noirrain/releases/latest/download/NoirRain-Lite.zip)，用桌面版 Chrome 或 Edge 打开 `index.html`。

1. 先点 **Starting**，在 **Title** 输入「马上开播」，在 **Small line** 输入频道名。切换预设会重置文字。
2. **Rain** 调雨量，**Dim** 调暗背景。**Timer** 填 5 就是五分钟，填 0 隐藏计时器。
3. 点 **Save OBS scene**，把下载的 HTML 放在固定目录。打开 OBS，添加「浏览器」来源，勾选「本地文件」，选刚导出的文件，宽高填 1920 和 1080。
4. 想让每次切回场景都重新计时，启用浏览器来源的「场景激活时刷新浏览器」选项。倒计时到 00:00 后停止，背景继续循环。

想给摄像头或游戏画面加雨丝，选 **Overlay**，导出后把浏览器来源拖到画面上层。预览里的棋盘格代表透明，不会出现在直播中。如果直播里看到了编辑按钮，检查是否误选了 `index.html`。

免费版可以导出 HTML 和静态 PNG。另有[完整版](https://ko-fi.com/s/71b87e1034)，含 5 个场景的视频、静帧、本地图片导入和 Ren’Py 8 示例。允许在游戏、直播和视频中商用，可不署名。请勿把素材、模板或编辑器单独转售或分发。代码、像素画与文案使用了生成式 AI 辅助。

<a name="ja"></a>

## 日本語ガイド · OBS 用の雨の配信待機画面

[無料エディター](https://mmmmmmc258-oss.github.io/noirrain/)を開きます。オフラインで使う場合は [ZIP](https://github.com/mmmmmmc258-oss/noirrain/releases/latest/download/NoirRain-Lite.zip) を展開し、パソコンの Chrome または Edge で `index.html` を開いてください。

1. 最初に **Starting** を選びます。**Title** に「まもなく配信開始」、**Small line** にチャンネル名を入力します。プリセットを切り替えると入力内容がリセットされます。
2. **Rain** で雨の量、**Dim** で背景の暗さを調整します。**Timer** を 5 にすると 5 分間のカウントダウンが始まります。0 にすると非表示になります。
3. **Save OBS scene** で書き出した HTML を保存します。OBS のソースに「ブラウザ」を追加し、「ローカルファイル」を選んでその HTML を指定します。幅は 1920、高さは 1080 です。
4. シーンを切り替えるたびにタイマーをリセットしたい場合は、ブラウザソースの「シーンがアクティブになったときにブラウザの表示を更新」を有効にしてください。

ゲーム画面やカメラに雨を重ねるには **Overlay** を選び、書き出したファイルをゲームやカメラのソースより上に配置します。市松模様の部分は透明です。配信に編集ボタンが映る場合は、書き出した HTML を選び直してください。

無料版では HTML と静止画 PNG を保存できます。[製品版](https://ko-fi.com/s/71b87e1034) には 5 種類の動画背景、静止画、手持ちの画像を読み込む機能、Ren’Py 8 用のサンプルが含まれます。ゲーム、配信、動画での商用利用が可能です。クレジット表記は任意です。素材やエディター単体での再配布・転売はできません。コード、ピクセルアート、文章の制作に生成 AI を使用しています。
