# NoirRain Lite

A free pixel rain scene maker for OBS. Turn a moonlit skyline into a starting screen, break card or stream ending. For gameplay, switch to transparent rain and layer it above your own video.

**[Open the free editor](https://mmmmmmc258-oss.github.io/noirrain/)** · [Download the offline files](https://github.com/mmmmmmc258-oss/noirrain/releases/latest/download/NoirRain-Lite.zip)

![Skyline preview with light rain, a moon, rooftop wires and a tower](skyline.gif)

## Setup

1. Open the editor or extract the ZIP and open `index.html` in a current desktop Chrome or Edge browser.
2. Choose a preset first. It resets the fields. Adjust the rain, dimming, title, font, accent and optional countdown. Enter 0 minutes to hide the timer.
3. Select **Save OBS scene**. Keep the downloaded HTML file in a permanent folder.
4. Add a **Browser** source to OBS, check **Local file**, and select the HTML. Use a viewport of 1920 × 1080. To restart a countdown on each switch, turn on **Refresh browser source when scene becomes active**.
5. Use **Save PNG** for a still. For a custom video, record your scene in OBS.

The offline ZIP also includes two ready-made players. Load `skyline.html` for a clean background or `rain-overlay.html` for transparent rain. The editor's checkerboard indicates transparency. Each player is silent and self-contained.

## How the animation works

A seeded city is drawn once on a 480 × 270 canvas. Three rain layers move at different speeds. Each drop crosses the frame a whole number of times in 12 seconds, so the rain repeats cleanly. Window lights use the same period. The output canvas scales each source pixel to a 4 × 4 block, then draws the title and timer at 1080p.

The countdown runs independently from the 12-second background. It stops at 00:00. Reload the local player to restart it. The editor runs locally, without a server, analytics or a font service. Your export includes the text you enter.

## Use and credits

Free for personal and commercial games, streams and videos. Credit is optional. Please share this repository link instead of redistributing the templates. [Usage terms](LICENSE.txt)

Created with generative AI assistance for the code, procedural pixel art and writing. Independent of OBS. [OBS Browser Source guide](https://obsproject.com/kb/browser-source)

For four additional locations, premade MP4 and WebM loops, local image import and a Ren’Py 8 starter file, see [NoirRain Studio on Ko-fi · $6](https://ko-fi.com/s/71b87e1034).

---

**中文使用说明**　打开[免费编辑器](https://mmmmmmc258-oss.github.io/noirrain/)，先选预设，再改标题、雨量和倒计时。用 **Save OBS scene** 导出单个 HTML 文件。在 OBS 中添加「浏览器」来源，勾选「本地文件」，选择该文件，尺寸填 1920 × 1080。要在摄像头或游戏上叠加雨丝，勾选 **Transparent rain overlay**。可商用于游戏、直播与视频，请勿单独转售或分发素材。

