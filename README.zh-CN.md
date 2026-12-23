# 海底星钟

![三只水母在黄铜舷窗中点亮七颗星](preview.gif)

[有声正片](demo.mp4) · [星图单帧](example.png) · [双语提示词](prompts.md)

下载 [index.html](index.html) 原文件，用浏览器离线打开。点 **Still tide** 回到起点，打开 **Sound**，按任意顺序点 **Reef、Drift、Bloom**。每个键会点亮一只水母和下方的一颗宝石。三颗都亮时，星线连起来。

再点 **Still tide** 清空，按 **Play** 听十秒编曲。点画面暂停，时间条逐帧定位。**Star tide** 跳到星图，**Save PNG** 保存 960 × 960 图片。

把[初始帧](before.png)与[亮星帧](after.png)放进 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=lunarium&utm_campaign=before-after-studio&utm_content=before-after-studio)，选 **Side by side**，展开 **Adjust individual images** 并完整容纳两图，导出 1920 × 1080 PNG。主站负责静态排版，动画和铃声在本地运行。

创作练习取材于 [Kimi K3.2 Flash 官方介绍](https://www.kimi.com/en/blog/kimi-k3-2-flash)中用程序生成场景、用交互改变光效的思路。[Kimi Code 更新记录](https://www.kimi.com/code/docs/en/kimi-code/whats-new.html)列出了模型标识。画面和声音由原创 Canvas 与 Web Audio 代码完成，未调用上游模型。[MIT 许可](LICENSE)。
