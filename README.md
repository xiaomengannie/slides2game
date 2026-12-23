# slides2game

[English](README.en.md)

用 AI 把课件变成打开网页就能玩的小游戏。

这里有一个完整的例子：把我的 K-means 课件，变成了游戏“汉堡车停哪儿？”。

![汉堡车停哪儿？](example/game/cover.png)

## 例子在哪儿

- **课件：** [`example/slides`](example/slides/)
- **讲解视频（生成游戏时不需要）：**
    - 第一讲 [均方误差 MSE](https://www.bilibili.com/zh-Hans/video/BV1wi4y157Tt)
    - 第二讲 [k-means (一): 是什么](https://www.bilibili.com/zh-Hans/video/BV1k7sB6rErw)
    - 第三讲 [k-means (二): 算法](https://www.bilibili.com/zh-Hans/video/BV1tKy8zdEaa)
- **生成的游戏：** [`example/game/index.html`](example/game/index.html)
- **提示词：** [`prompt.md`](prompt.md)

游戏是 HTML 文件，下载后用浏览器打开就行。不用安装，游戏不联网也能玩。

游戏一共 7 关：6 位顾客在等汉堡，车停在哪儿，大家的平均不满值（MSE）最低？

## 怎么做

这个游戏是这样做出来的，换成你的课件，步骤也一样。

1. **准备材料：** 我用了 [K-means 课件](example/slides/)和参考项目 [Game-Anything](https://github.com/HKUDS/Game-Anything)。你的课件用 AI 能读的格式都行，比如 HTML 或 PDF，最好有带具体数字的例子。
2. **生成游戏：** 复制[提示词](prompt.md)，填好 `<< >>` 里的内容，和课件一起发给 AI。我用的是 GPT-6.3 Astra。
3. **边玩边改：** 哪里看不懂，就让 AI 改哪里。比如我把 MSE 叫作“平均不满值”，重新排了关卡，写清楚每关怎么过。这些经验已经加进提示词。

如果不需要发布到 B站 Toy，可以删掉提示词里 Toy 的那一段。

## 许可

Copyright 2026 小萌Annie

- **游戏、提示词和其他内容：** [Apache 2.0](LICENSE)。可以使用、修改和商用，请保留版权声明和 [NOTICE](NOTICE)。
- **课件：** [CC BY-NC 4.0](example/slides/LICENSE)。可以使用、分享和修改，请注明出处[小萌Annie](https://space.bilibili.com/zh-Hans/470913968)，不得用于商业用途。
- **字体 Lilita One：** [SIL OFL 1.1](example/game/LICENSE-FONT.txt)，已嵌在游戏文件里。

另：提示词里让 AI 参考了开源项目 [Game-Anything](https://github.com/HKUDS/Game-Anything)（MIT 许可）的设计思路。
