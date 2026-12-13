[English](README.md) | [简体中文](README.zh-CN.md)

# TokenSavingPlugin

> SillyTavern exclusive · real-token trigger · n+m segmented growth strategy context compression plugin  
> Ultimate cache hit optimization · automatic sliding window · smart parameter presets

**Tags**: `<SillyTavern>` `<sillytavern>` `<plugin>` `<cache hit>` `<roleplay>` `<context>` `<prompt>` `<caching mechanism>` `<SillyTavern plugin>` `<save money>` `<API>` `<LLM>` `<summary>` `<abstract>` `<Token>` `<Big Fat Fish>`

---

## Table of Contents

- [Project Introduction](#project-introduction)
- [Why TokenSavingPlugin?](#why-tokensavingplugin)
- [Solution](#solution)
- [Measured Cache Hit Results](#measured-cache-hit-results)
- [Core Features](#core-features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Measured Cost Data](#measured-cost-data)
- [How It Works](#how-it-works)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Author](#author)
- [License](#license)

---

## Project Introduction

TokenSavingPlugin is a context compression and cache hit optimization plugin for SillyTavern. It can raise the cache hit rate from about 50% to 90% or even 94%.

Powered by the **n+m segmented growth strategy + real-token window budget**, when the compressible history fills the budget trigger line, the plugin automatically compresses distant conversation content into summaries and appends them to the **FCC (Frozen Compression Codex)** block. While fully preserving narrative coherence, it greatly reduces Token consumption.

---

## Raise Cache Hit Rate from 45% to 90%+

If you have long conversations in SillyTavern, API bills often rise quickly due to a low cache hit rate. By default, the cache hit rate is usually only **45%–55%**, and monthly API costs may reach **30 CNY or more**.

TokenSavingPlugin can raise the cache hit rate from **45% to at least 90%**, avoiding API rejections due to insufficient balance, and no longer frequently seeing:

> Insufficient balance, please log in to the platform to check balance information.

**Typical usage flow:**

1. Open SillyTavern and install `TokenSavingPlugin`.
2. In SillyTavern's response settings, set the context length to `8192` or higher.
3. Click "Auto" in the plugin panel; the plugin automatically fills in recommended parameters, with no manual calculation needed.
4. Chat normally for hundreds or even thousands of turns.
5. In long conversations, bills can drop from about **30 CNY/month** to **10 CNY or less**.

It improves the chat experience while significantly reducing API costs.

![Main panel preview](https://raw.githubusercontent.com/cloudfox-open/TokenSavingPlugin/main/assets/Panel.png)

---

## Why TokenSavingPlugin?

In long conversation scenarios, SillyTavern's default mechanism usually has the following pain points:

- **Token explosion**: After dozens of turns, history quickly fills the context window.
- **Truncation amnesia**: Native logic directly discards the earliest messages, causing character memory loss.
- **Runaway costs**: Each request carries the full conversation history, and API costs rise linearly.
- **Cache invalidation**: The conversation context keeps changing, the API cache prefix is frequently invalidated, and cache cannot be reused.

---

## Solution

| Pain Point | Solution |
| :--- | :--- |
| Token explosion | Compress history sliding out of the window into summaries, with a compression ratio up to 80%+ |
| Truncation memory loss | Summaries extract key plot, character relationships, and emotions, so AI can retain long-term memory |
| High API cost | Build a stable prefix, fully utilize API cache, and reduce single-call cost by 30%–50% |
| Poor cache hit | FCC block is append-only and never modified, forming a fixed stable prefix that continuously hits cache |

<img src="https://raw.githubusercontent.com/cloudfox-open/TokenSavingPlugin/main/assets/dafeiyu.jpg" alt="Big Fat Fish" width="200">

### Bill Explosion and Cache Miss

When you call an API in SillyTavern for long conversations, have you encountered sudden bill spikes? Have you switched time zones or tried optimization, yet still found many prompts completely missing cache?

As shown below:

![Cost](https://raw.githubusercontent.com/cloudfox-open/TokenSavingPlugin/main/assets/CostConsumption.png)

After using this plugin, cache hit and cost performance will be significantly improved.

---

## Measured Cache Hit Results

Native SillyTavern dynamic context continuously trims history. Once old messages are truncated, the cache prefix directly breaks, and subsequent content cannot reuse cache.

This plugin compresses history overflowing the window into 200–300 Token summaries and injects them before the conversation. The continuously appended stable prefix can reliably hit API cache.

> Below are real online cache hit rate statistics by time period:

| Time Period | Hit Input | Miss Input | Output | Total Input | Hit Rate |
| ---- | -------: | --------: | ---: | -----: | -----: |
| 22:00–23:00 | 568,957 | 109,999 | – | 678,956 | 83.80% |
| 23:00–24:00 | 305,663 | 43,012 | 13,438 | 348,675 | 87.67% |
| 00:00–01:00 | 280,191 | 26,568 | 5,960 | 306,759 | 91.34% |
| 00:00–01:00 | 335,743 | 29,831 | 6,932 | 365,574 | 91.84% |
| 00:00–01:00 | 1,110,143 | 77,190 | 20,631 | 1,187,333 | 93.50% |
| 01:00–02:00 | 524,288 | 56,079 | 13,719 | 580,367 | 90.34% |
| 02:00–03:00 | 7,282,680 | 387,842 | 161,945 | 7,670,522 | 94.94% |

---

## Core Features

- **Real-token trigger + n+m segmented growth**: counts the actual tokens of visible history; window budget = available context (output reserve already deducted) − fixed prefix − retained n rounds. Compression starts when compressible history reaches 88% of the budget.
- **Read-only m indicator**: m no longer participates in triggering; it only shows an estimate of "rounds left" on the panel.
- **Retained-window guard**: if prefix + retained n rounds already consume the whole window, auto compression pauses with a warning to avoid repeated compression.
- **Frozen Compression Codex (FCC)**: Summaries are append-only and do not modify existing content, maximizing API prefix cache hit rate.
- **Smart presets**: Automatically recommends optimal parameters based on model context window size, based on extensive measured cost data.
- **Triple explosion-proof protection**: Prompt length validation + low-level code hard truncation + FCC budget folding multi-layer fallback.
- **Single-pass-first compression**: compresses the whole history in as few as 1 API call (block cap 49152 tokens), greatly reducing the number of calls per compression.
- **API circuit breaker**: halts the whole compression round on fatal errors (insufficient balance / invalid key / forbidden) and pauses auto-compression for 5 minutes to avoid burning money on repeated failures.
- **Compression lock mechanism**: Locks the input box during compression, avoiding concurrent message conflicts; supports manual termination of the compression task.
- **Native minimal UI**: follows SillyTavern theme variables and adapts to dark/light themes.

---

## Installation

### Method 1: Git Installation (Recommended)

Open the SillyTavern extensions panel and paste the repository URL:

```text
https://github.com/cloudfox-open/TokenSavingPlugin
```

Click `Install Extension` to complete installation.

### Method 2: Manual Installation

1. Download this repository's source code.
2. Rename the folder to `TokenSavingPlugin`.
3. Place it into the directory: `SillyTavern/public/scripts/extensions/third-party/`.
4. Refresh the browser page (F5).

> **Tip**: In manual installation mode, auto-update will prompt `not a Git repository`; this error does not affect any plugin functionality. Git installation mode does not have this prompt.

---

## Quick Start

1. Load a character card and start chatting normally.
2. Open the extensions panel and find `TokenSavingPlugin`.
3. In "Smart Presets", click **Auto**; the plugin automatically configures parameters according to context.
4. Chat normally; when the conversation reaches the threshold, compression triggers automatically, and the status card shows progress in real time.
5. If you need to compress immediately, click **Compress Now** to trigger it manually.

### Parameter Details

| Parameter | Description | Default | Recommended Range |
| ---- | :--- | -----: | :------ |
| Enable auto compression | Plugin master switch | On | — |
| n (preserved original turns) | Permanently keep the latest n turns of dialogue as original text, not compressed | 5 | 3~6 |
| m (sliding window increment) | **Display only**: estimates how many rounds are left from the window budget and recent average message size. Read-only | Auto | — |
| **Window fill target** | Compression starts when compressible history (visible history − retained n rounds) reaches this ratio of the window budget. Window budget = available context (output reserve already deducted) − fixed prefix − retained n rounds. **Editable**; editing switches to "Custom", the Auto preset restores 88% | **88%** | 85~90% |
| Single summary limit | Maximum Token count of the summary produced by one compression | 210 | 150~400 |
| FCC total budget | Maximum Token limit of the FCC block; folding triggers when exceeded | 525 | 400~2000 |
| Block size | Text block size per compression request, derived from the compress context cap | Auto | — |
| Compress context cap | Context limit temporarily raised during compression, restored after | 64000 | 32000~128000 |
| Max API calls | Max AI calls per compression (auto-raised for large content, hard cap 30) | 4 | 3~8 |
| Prefix usage | Fixed overhead: main prompt + persona + world info + retained n rounds of raw chat. **Auto-measured, read-only** | Auto | — |

> Triggering is based only on real tokens; the old "visible turns > n+m" and "Token fallback threshold" rules are no longer used.

### Trigger Condition: Real Tokens (m is Display-Only)

Since v1.1.0, triggering no longer depends on turns or m; it compares real tokens directly:

```
C  = available context (getMaxPromptTokens; SillyTavern already deducted the output reserve)
P  = fixed prefix (main prompt + persona + world info + character card/FCC/other)
R  = tokens of the retained latest n rounds
B  = C − P − R                 // window budget
Hc = visible history tokens − R // compressible history
Trigger: Hc ≥ B × window fill target (default 88%)
```

- Old messages are counted no matter how far they slide back, so large messages can no longer "disappear" outside an averaging sample.
- After compression only the latest n rounds remain, `Hc` drops to near 0, and compression will not immediately retrigger.
- The m input is **read-only** and only shows an estimate of "rounds left"; it does not participate in triggering.
- If prefix + retained n rounds already consume the whole window (budget < 256 tokens), auto compression pauses with a hint to reduce n or use a larger context, avoiding one compression per round.

Example with 8k context, 768 output reserve, 2881-token prefix and 900 tokens for 5 retained rounds:

```
C = 8192 − 768 = 7424
B = 7424 − 2881 − 900 = 3643
Trigger line = 3643 × 88% ≈ 3206 tokens (compressible history)
```

### Smart Presets Panel

The panel includes 1 one-click preset; click to apply the optimal parameters for the current model context tier:

| Preset | Applicable Scenario | Features |
| ---- | :--- | :--- |
| Auto | Default recommendation (only preset) | Auto-selects n / summary cap / FCC budget / block size per context length; m is display-only |

> After manually modifying any parameter, the plugin automatically switches to "Custom Configuration", and the preset button is deselected.
> When the context tier changes (e.g. switching to a model with a larger context), the "Auto" preset re-applies that tier's parameters.

---

## Measured Cost Data

> Data based on real DeepSeek API stress tests.
>
> The table below was measured under the v1.0.x m-based trigger and is kept as a reference for context tiers and cost. Since v1.1.0 the trigger uses real tokens; the conclusions still apply.

| Context | m Value (legacy) | Calls | Total Cost (CNY) | Unit Price (CNY/call) | Conclusion |
| ---- | -------: | -------: | -------: | -------: | :--- |
| 4096 | 3 | 56 | 0.06 | 0.00107 | Compression triggers too frequently |
| 4096 | 12 | 118 | 0.10 | 0.00085 | Performance clearly improved |
| 8192 | 28 | 106 | 0.05 | 0.00047 | Optimal sweet spot configuration |
| 8192 | 60 | 329 | 0.18 | 0.00055 | Single compression cost rises |

**Core conclusion**: In 8192 context window scenarios, the single request cost is about half of 4096, thanks to a longer and more stable cache prefix. Since v1.1.0 the window budget is computed from real tokens, making triggering more stable and independent of a 60-message average.

---

## How It Works

### Data Flow

1. AI reply completes.
2. Count the real tokens of visible history (including each message's speaker prefix) and separately count the retained n rounds.
3. Compute the window budget = available context (output reserve already deducted) − fixed prefix − retained n rounds; trigger when compressible history ≥ budget × fill target.
4. Temporarily raise the context to the "compress context cap", sized by the actual content to compress.
5. Lock the input box + hide messages to be compressed.
6. Submit in chunks to AI for compression (whole history first; block cap 49152 tokens).
7. Append summary to FCC + persist save + inject into Prompt; fold or hard-truncate when the FCC budget is exceeded.
8. Restore the context and unlock the input box.

---

## FAQ

<details>
<summary><b>Q1: Why doesn't the plugin trigger compression at the beginning of a chat?</b></summary>

Compression starts only when the real-token condition is met: compressible history (visible history − retained n rounds) ≥ window budget × window fill target (default 88%). The first few turns are the "growth stage"; just continue chatting normally.

</details>

<details>
<summary><b>Q2: Compression triggers too frequently / doesn't trigger for a long time?</b></summary>

- **Compression too frequent**: raise the "Window fill target" (e.g. 88% → 92%) so more compressible tokens are needed before triggering; you can also reduce n to compress more content per run.
- **Compression not triggered for a long time**: lower the "Window fill target" (e.g. 88% → 85%) or increase n; also check whether "Prefix usage" is so large that the window budget becomes tiny. Click the window badge to inspect the live `Hc / trigger line` diagnostics.

</details>

<details>
<summary><b>Q3: Will compression lose plot memory?</b></summary>

**No**. The plugin provides three layers of safety protection:

1. If the compression call fails or is manually aborted, the original dialogue is restored.
2. FCC only appends writes; historical summaries are permanently saved.
3. Single-pass-first compression: the whole history is compressed in one call where possible, reducing information loss between chunked summaries.

Worst case: the compression task fails, the dialogue remains as is, and messages are not hidden or lost.

</details>

<details>
<summary><b>Q4: Which API providers are supported?</b></summary>

Supports all APIs that SillyTavern can connect to: DeepSeek / OpenAI / Claude / Gemini / local large models, etc.

> APIs that do not support JSON Schema will automatically degrade to normal compression mode.

</details>

<details>
<summary><b>Q5: Why does the input box turn gray and cannot send during compression?</b></summary>

This is a **protection mechanism** to prevent users from sending messages while a compression task is running, which would cause conflicts between dialogue generation and compression tasks.

If you need to interrupt compression, click the red **Stop Compression** button, and the plugin will restore the original dialogue. Compression usually takes only 1–2 seconds, so there is no need to worry.

</details>

<details>
<summary><b>Q6: Will many APIs return UnprocessableEntity errors?</b></summary>

No. The plugin does not rely on OpenAI's newer `response_format={"type":"json_schema", ...}` structured output; compression results are parsed as plain text (with field-by-field fallback extraction), so it also works on providers that only support `/chat/completions`.

</details>

<details>
<summary><b>Q7: Why does SyntaxError: Expected ',' or '}' after property value in JSON at position 416 (line 14 column 33) appear during installation?</b></summary>

This was due to plugin code; it has now been fixed.

</details>

---

## Changelog

Full changelog is available in `CHANGELOG.md`.

### v1.1.0

- Compression trigger now uses real tokens: compressible history ≥ (available context − fixed prefix − retained n rounds) × fill target.
- m is now a read-only display and no longer participates in triggering; the panel shows the window budget, used compressible history and estimated rounds left.
- Prefix usage now includes main prompt + persona + world info + retained n rounds, with a visible category breakdown.
- Added a retained-window guard: when the window budget is below 256 tokens, auto compression pauses with a hint to avoid repeated compression.
- The progress bar now reflects real context usage, with its red threshold derived from the real trigger point.
- Fixed the edge case where 2n+1 messages could be misjudged as having nothing to compress.

### v1.0.3

- Removed the Feynman quality self-check; each compression now saves exactly 1 API call.
- Removed the "Token fallback threshold": the adaptive m already allocates the window by token volume, and a percentage backstop conflicts with it.
- Added single-pass-first compression: the whole history compresses in as few as 1 API call (block cap 49152 tokens).
- Added an editable "Window fill target" parameter (default 88%, managed by the Auto preset).
- Adaptive m: allocated from the last 30 rounds' average, with the prefix (world info + character card + system prompt) deducted.
- Fixed the context expansion never taking effect, and a double deduction of the output reserve in the window budget.

### v1.0.2

- Lock input box and send button during compression.
- Added "Stop Compression" button, supporting interruption at any time.

---

## Author

cloudfox-open

- GitHub: [@cloudfox-open](https://github.com/cloudfox-open)
- Project Homepage: [TokenSavingPlugin](https://github.com/cloudfox-open/TokenSavingPlugin)

---

## License

MIT License

---

<div align="center">

If this project helps you, welcome to light up a Star ⭐

Made with ❤️ by cloudfox-open

</div>
