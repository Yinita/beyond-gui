# Beyond GUI

[打开边看边剪](https://yinita.github.io/beyond-gui/#cut) · [看 20 秒操作演示](https://yinita.github.io/beyond-gui/walkthrough.mp4) · [看导出的 12 秒成片](https://yinita.github.io/beyond-gui/highlights.mp4)

看到喜欢的画面时，手往往慢了一拍。Beyond GUI v0.4.0 让你在画面过去后再决定留哪一段。

## 先用样片试一次

1. 从头播放，等极光切成城市灯火。切镜后立刻轻按空格，应用会找回上一镜。想要的是城市灯火时，点提示旁的“改选”。
2. 让画面再走几秒，按住空格或“留下这段”。看着视频倒退，到想要的起点就松手。点“预览成片”或直接导出视频。
3. 想快速看结果时，清空片段后点“先帮我剪一版”。32 秒样片会变成约 12 秒的配乐短片。点任一段可改起止、字幕或倍速。切换竖屏后还能移动取景范围。

## 换成自己的素材

- **导入本机视频**　可直接拖入文件。短镜头按整镜取片，连续镜头取按键附近约 4 秒，也能指定前 3、5、10 或 30 秒。样片有预设切点，导入视频按光色变化估计。闪光、转场和长视频可能造成漏切或错切。
- **屏幕回剪**　先选择共享的窗口或标签页，再做演示。成功后直接用浏览器停止共享，就会取回最后 5、10 或 20 秒。有手动标记时仅将所选片段排进成片。回剪只取画面，无声音，切到其他应用时仍会继续，最长 15 分钟。支持的浏览器可打开悬浮控制。
- **手势和口令**　主动启用手势后，先张开拇指与食指，再捏合。也可说“留刚才那段”或按 `/` 输入“第一段慢放”“最后一段移到最前面”。语音按浏览器报告的开口时刻定位，缺失时使用开始识别的时刻。

建议使用近期桌面版 Chrome 或 Edge。视频解码和导出取决于浏览器与设备。优先导出 MP4，可用时回退到 WebM。剪辑、文件和试测记录停留在当前页面，刷新或关闭前请导出。页脚可下载含样片与演示的单文件离线版。

## 隐私和来源

视频在本机处理。应用不会上传素材、共享画面或手势图像。摄像头和麦克风都由用户主动启用。首次开启手势会从 jsDelivr 和 Google 下载约 18 MB 的 [MediaPipe 手部识别组件](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker/web_js)。语音由浏览器提供，可能向其服务商发送音频。使用共享功能前请检查窗口中是否包含隐私内容。

《在太空看地球》及相关演示使用 [NASA 约翰逊航天中心的空间站延时摄影](https://eol.jsc.nasa.gov/BeyondThePhotography/CrewEarthObservationsVideos/)，有裁切、变速和调色。配乐《轨道》由本项目合成。Video courtesy of the Earth Science and Remote Sensing Unit, NASA Johnson Space Center. NASA 未参与或背书本项目。

视频处理包含未修改的 Mediabunny 1.66.7，作者 Vanilagy。[相应版本源码](https://registry.npmjs.org/mediabunny/-/mediabunny-1.66.7.tgz)按 [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/) 提供。

## 其他实时交互实验

[网页设计](https://yinita.github.io/beyond-gui/#web) · [海报设计](https://yinita.github.io/beyond-gui/#poster) · [节奏创作](https://yinita.github.io/beyond-gui/#music) · [反应实验](https://yinita.github.io/beyond-gui/#study) · [指代实验](https://yinita.github.io/beyond-gui/#reference)

网页设计支持中途打断、区域修改、版本组合和独立 HTML 导出。默认使用模板与本地规则，按需启用 [Qwen3 0.6B](https://huggingface.co/unsloth/Qwen3-0.6B-GGUF) 时再加载约 397 MB 的模型权重与约 11 MB 的 [wllama](https://github.com/ngxson/wllama) 运行组件。模型输出可能有误。实验用于个人探索，尚未得出正式研究结论。
