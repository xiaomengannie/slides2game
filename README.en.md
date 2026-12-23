# slides2game

[中文](README.md)

Use AI to turn slides into a game you can play in a browser.

This repo holds one complete example: my K-means slides, turned into the game Burger Blocks.

![Burger Blocks cover, titled in Chinese "Where should the burger truck park?"](example/game/cover.png)

## Where to find the example

- **Slides:** [`example/slides`](example/slides/)
- **The generated game:** [`example/game/index.html`](example/game/index.html)
- **Prompt:** [`prompt.en.md`](prompt.en.md)

The game is an HTML file. Download it and open it in a browser. There is nothing to install, and it works offline.

The game has 7 levels. Six customers are waiting for burgers: where should the truck park so that average unhappiness (MSE) is lowest?

## How to make one

This is how I made the game. The steps are the same with your own slides.

1. **Gather the materials:** I used my [K-means slides](example/slides/) and [Game-Anything](https://github.com/HKUDS/Game-Anything) as a reference. Your slides can be in any format the AI can read, such as HTML or PDF, ideally with an example that has real numbers.
2. **Generate the game:** copy the [prompt](prompt.en.md), fill in the parts in `<< >>`, and send it to an AI with your slides. I used GPT-6.3 Astra.
3. **Play and improve:** wherever something is unclear, ask the AI to fix it. For example, I renamed MSE "average unhappiness", reordered the levels, and made each level say how to clear it. The prompt already includes these lessons.

If you won't publish on Bilibili Toy, delete the Toy part of the prompt.

## License

Copyright 2026 小萌Annie

- **Game, prompts and everything else:** [Apache 2.0](LICENSE). Free to use, change and sell; keep the copyright notice and [NOTICE](NOTICE).
- **Slides:** [CC BY-NC 4.0](example/slides/LICENSE). Free to use, share and adapt with credit to [小萌Annie](https://space.bilibili.com/zh-Hans/470913968); not for commercial use.
- **Lilita One font:** [SIL OFL 1.1](example/game/LICENSE-FONT.txt), embedded in the game file.

Note: The prompt asks the AI to use the open-source project [Game-Anything](https://github.com/HKUDS/Game-Anything) (MIT License) as a design reference.
