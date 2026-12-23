# Prompt

[中文](prompt.md)

Send your slides to the AI, or put them in `example/slides` in place of the K-means ones. Fill in the `<< >>`, then send the prompt.

```text
Turn my slides into a beautiful, fun educational game that teaches << topic >> to << target audience >>. If either is blank, infer it from the slides.

Slides: the files I attach, or those in example/slides. Follow their examples, numbers and conclusions.

Reference: study how https://github.com/HKUDS/Game-Anything turns learning objectives into player decisions and visible consequences. Borrow ideas only; use original code and assets. If you can't open it, tell me and carry on.

Levels
- Make the first level playable right away. Each level adds one new concept and continues from the last level's result.
- Challenge a common misconception in at least one level.
- End with a sandbox where players can change variables and compare outcomes.

Rules
- In every level, state all the conditions for clearing it, then the controls.
- If the screen shows the target, it counts as reached.
- Give immediate feedback on why a choice worked or failed. Players can retry at any time.
- Show each object's own value next to it, so players can see how the total is calculated.

Text
- Keep it simple, clear and concise, with no repetition.
- Give the metric an everyday name with the technical term in parentheses, such as "average unhappiness (MSE)". Use the same names throughout.
- Explain each term when it first appears. Give each formula a small example, such as "Unhappiness is the distance squared: 2 blocks away is 4."
- Name buttons after what they do, such as "Iterate to convergence", not just "Run".

Visuals and controls
- Use one coherent style and purposeful animation. Sound can be turned off.
- Give each color one meaning, with a small legend.
- Keep text and numbers sharp, and never stretch the visuals.
- Support computers and upright phones, with touch, mouse and keyboard.

Languages: support English and Chinese. Use Chinese when navigator.language starts with zh, and English otherwise. Switching languages keeps progress.

Delivery: one index.html with everything embedded, playable offline. Check the license of any third-party asset, and include its source and license.

Bilibili Toy (delete if you won't publish there): read the content checklist in https://github.com/bilibili/toy and follow it. The official Toy SDK is the only external request allowed, and the game must work without it. Don't publish for me.

Checks
- Play from start to finish as a beginner, and fix anything confusing.
- Confirm that every level can be cleared, and that the scoring and numbers are correct.
- Test desktop and phone layouts, every input method, both languages and offline play. Tell me what you didn't test.

Finish with a brief note on how to play and how the gameplay teaches the topic.
```
