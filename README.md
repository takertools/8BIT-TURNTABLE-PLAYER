# 8BIT TURNTABLE PLAYER

8-bit 像素风的先锋 PLX 形态黑胶唱机音乐播放器。单文件 HTML，可直接在浏览器打开；也提供 Electron 打包的 Windows 便携版 EXE。

## 玩法
- 音乐加入播放列表（唱片箱 / 方形唱片套）→ 双击上盘（自动落针续播）
- 拖唱臂落针播放，拖推子变速（33/45）
- 鼠标直接在唱片上 scratch 刮擦，实时影响播放（Web Audio 波形级引擎）
- 像素手型光标：悬停两帧循环（0.5s），单击切换握紧

## 文件
- `plx1000-8bit-player.html` — 唯一源码，单文件自包含（含内嵌 Base64 光标）
- `cursor-hands/` — 40x40 像素手型光标素材（悬停第 1/2 帧、单击握紧）
- Release 附件：`8BIT-TURNTABLE-PLAYER-1.0.0-portable.exe`（免安装便携版）、`8BIT-TURNTABLE-PLAYER-1.0.0-win64.zip`（解包目录版）

## 界面尺寸
窗口固定 300x510，无边框透明；唱机 280px，播放列表与底部按钮严格等宽对齐。