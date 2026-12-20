---
title: Lantern Shift one-shot runs
---

# Lantern Shift

Nine standalone HTML games from one prompt. Open a run and click **Start** to enable audio. The games run in a browser and work offline after download.

| Agent | Play | Wall time | Output tokens | Total tokens |
| --- | --- | --- | --- | --- |
| Claude Code / Sonnet 5.5 | [Run 1](https://billchurch.github.io/simple-test/claude/1/) | 64.36 s | 10,361 | 26,611 |
| Claude Code / Sonnet 5.5 | [Run 2](https://billchurch.github.io/simple-test/claude/2/) | 73.72 s | 11,776 | 29,425 |
| Claude Code / Sonnet 5.5 | [Run 3](https://billchurch.github.io/simple-test/claude/3/) | 62.03 s | 10,231 | 26,419 |
| Codex / GPT-6.2 Sol | [Run 1](https://billchurch.github.io/simple-test/codex/1/) | 181.19 s | 8,091 | 139,984 |
| Codex / GPT-6.2 Sol | [Run 2](https://billchurch.github.io/simple-test/codex/2/) | 155.38 s | 6,852 | 115,751 |
| Codex / GPT-6.2 Sol | [Run 3](https://billchurch.github.io/simple-test/codex/3/) | 162.84 s | 7,690 | 131,794 |
| Pi / TensorFold Qwen4 | [Run 1](https://billchurch.github.io/simple-test/pi/1/) | 102.61 s | 15,709 | 224,214 |
| Pi / TensorFold Qwen4 | [Run 2](https://billchurch.github.io/simple-test/pi/2/) | 67.86 s | 6,752 | 17,219 |
| Pi / TensorFold Qwen4 | [Run 3](https://billchurch.github.io/simple-test/pi/3/) | 65.85 s | 6,592 | 16,896 |

## Rig and setup

- Local inference ran on one AMD Radeon AI PRO R9700 with 32 GB of VRAM and 128 GB of host RAM. Pi used TensorFold HIP with Qwen4-35B-A3B EXL3 4.36 bpw v3, a 262,144-token context, an 8,192-token reply cap, three MTP drafts, an 8 GiB prompt cache, and thinking disabled.
- The cloud runs used Claude Code with Sonnet 5.5 and Codex with GPT-6.2 Sol.
- Each agent got three fresh one-shot sessions with the same prompt and separate empty working directories. The three jobs per agent ran in parallel. The local jobs shared one inference slot, so wall time includes queueing. Sonnet's measured jobs started after an authentication retry.
- Token totals include cache activity. The HTML files are the original outputs. All nine passed the same four board-resolution fixtures.

## Pi thinking follow-up

Same prompt, checkpoint, context, and 8,192-token reply cap. Three fresh high-thinking jobs shared one inference slot. TensorFold output counts include reasoning once. All three high-thinking runs reached the cap on their first response. Run 2 hung on Start, so the original output is available as text.

| Pi setting | Median wall time | Median queue | Median output tokens | Median reasoning tokens | Clean starts |
| --- | --- | --- | --- | --- | --- |
| Thinking off | 67.86 s | 41.17 s | 6,752 | 0 | 2/3 |
| High thinking | 224.97 s | 147.45 s | 18,535 | 7,336 | 2/3 |

- [Play run 1](https://billchurch.github.io/simple-test/pi-thinking/1/) · 224.97 s · 18,499 output tokens, including 7,469 reasoning.
- [View source run 2](https://billchurch.github.io/simple-test/pi-thinking/2/source.html.txt) · 221.48 s · 19,182 output tokens, including 5,353 reasoning.
- [Play run 3](https://billchurch.github.io/simple-test/pi-thinking/3/) · 230.47 s · 18,535 output tokens, including 7,336 reasoning.

## Haiku and Luna follow-up

Three fresh Claude Code Haiku 5.5 and Codex GPT-6 Luna sessions used the exact same prompt and the same isolation and browser checks. All six launched together. The Sonnet and Sol rows are the earlier baseline.

| Model | Median wall time (s) | Median output tokens | Median reasoning tokens | Clean starts | Resolver | Timed FM | Mobile fit |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Sonnet 5.5 | 64.36 | 10,361 | 1,936 | 3/3 | 3/3 | 3/3 | 2/3 |
| Haiku 5.5 | 181.70 | 45,295 | 33,368 | 3/3 | 3/3 | 3/3 | 2/3 |
| GPT-6.2 Sol | 162.84 | 7,690 | 154 | 3/3 | 3/3 | 3/3 | 3/3 |
| GPT-6 Luna | 108.70 | 5,613 | 290 | 2/3 | 3/3 | 2/3 | 3/3 |

- Haiku 5.5 · [Play run 1](https://billchurch.github.io/simple-test/haiku/1/) · 175.37 s · 42,932 output tokens · 31,588 reasoning tokens.
- Haiku 5.5 · [Play run 2](https://billchurch.github.io/simple-test/haiku/2/) · 181.70 s · 45,295 output tokens · 33,368 reasoning tokens.
- Haiku 5.5 · [Play run 3](https://billchurch.github.io/simple-test/haiku/3/) · 220.36 s · 54,160 output tokens · 39,642 reasoning tokens.
- GPT-6 Luna · [Play run 1](https://billchurch.github.io/simple-test/luna/1/) · 131.25 s · 6,875 output tokens · 544 reasoning tokens.
- GPT-6 Luna · [Play run 2](https://billchurch.github.io/simple-test/luna/2/) · 108.70 s · 5,613 output tokens · 290 reasoning tokens.
- GPT-6 Luna · [View source run 3](https://billchurch.github.io/simple-test/luna/3/source.html.txt) · 94.75 s · 4,783 output tokens · 200 reasoning tokens.

## Exact prompt

```text
Build Lantern Shift, an original falling-color puzzle, as a single standalone index.html. Write the file in the current directory. Use inline HTML, CSS, JavaScript, and Web Audio. Everything must work offline without dependencies or network requests.

Gameplay: a 7-column by 12-row board starts empty. One colored lantern falls at a time, with a preview of the next lantern. Left and Right move it, Down soft-drops it, and Space locks it at the lowest available row. After a lock, simultaneously remove every orthogonally connected group of at least four lanterns of the same color. Then compact each column downward and repeat detection until stable. A diagonal connection alone never counts. Each wave awards 10 points per lantern times the wave number, starting at 1 for each lock. Show score, best chain, and next lantern. End the game when a new lantern cannot enter. Add Start, Pause, Restart, and Mute controls, plus usable on-screen controls for touch.

Make the board readable at desktop and phone widths. Distinguish the colors by shape or symbol as well as hue. The Start click must unlock audio. Use genuine FM synthesis for placement and clears by routing a modulator to a carrier oscillator's frequency. Write a short original loop with notes scheduled at distinct times. Pause and mute must silence the soundtrack. Keep sound effects and music gentle.

Expose window.lanternShift.resolveBoard(board) for automated checks. It must use the same resolution logic as the game, must not mutate its argument, and must return {board, waves, score}. The input and output boards are 12 rows by 7 columns, top row first. Use null for empty and strings for colors. waves is an array of the number of lanterns removed in each wave. This function resolves an already-settled board, so apply gravity only after a wave clears. It must work before Start is clicked.
```
