# muse-anyone-prompts

A small, text-only skill for AI assistants (built for Muse, usable anywhere skills are plain Markdown): help write or fix an avatar image prompt **only when the user asks** — including when they ask for help after a rejection — while preserving the user's intent within platform safety rules.

## What it does

- Replaces vague words ("stunning", "cooler", "cuter") with concrete description: pose, single clothing/accessory items, scene, lighting, composition.
- Changes one variable at a time when editing an existing avatar, so failures are diagnosable and identity survives.
- When the user asks for help after a rejection, guesses which category of wording likely triggered it — speculation, since platforms rarely state the exact reason — then rewrites that part in neutral, concrete language.
- Works for any avatar subject: animals, mascots, cartoon characters, photorealistic portraits, objects.

## What it deliberately does not do

- **It does not hijack avatar requests.** `include_in_prompt: false` — normal avatar requests proceed untouched. The coach shows up only when called; a rejection by itself doesn't summon it, and the user may not want to retry.
- **It preserves the subject within platform safety rules.** Species, character, style, and identity features are kept exactly — a cat avatar stays a cat — unless the request itself conflicts with platform safety rules, in which case safety wins and it says so plainly.
- **It never adds elements the user didn't ask for** — no imposed body shape, clothing, or sensuality.
- **It does not teach moderation evasion.** No synonym-swapping flagged words for euphemisms. Clarity yes, disguise no; if the underlying request is disallowed, it says so and offers a genuinely different direction.

## Why this exists

This is a ground-up rewrite inspired by an earlier avatar-prompt skill that only served one narrow case — photorealistic glamour portraits — with hard-coded body/clothing requirements and `include_in_prompt: true`, meaning it rewrote *every* avatar request into that mold. Point it at a sunglasses-wearing Christmas cat and it would try to turn the cat into a person.

The underlying method in that skill was sound (be concrete, one variable at a time, don't just retry with synonyms). This version keeps the method, drops the mold, and adds the two guardrails that matter: preserve the user's subject, and stay out of the way until needed.

## Attribution and originality

Inspiration: the method in [thelushtrends/muse-avatar-prompts-that-pass](https://github.com/thelushtrends/muse-avatar-prompts-that-pass) — describe concretely instead of vaguely, and change one variable at a time. All text in this repository is an original rewrite written for this project; no prompt text was copied from that repository. The MIT license in [LICENSE](LICENSE) covers only the original content of this repository, not the earlier project or any third-party material.

## No guarantee of approval

This skill does not guarantee that any avatar request will pass review. It only helps state a legitimate request more concretely. It is not a moderation-evasion tool: it will not swap flagged words for euphemisms, and if a request itself is disallowed, the correct outcome is to change the request, not to disguise it.

## Install

Copy this folder into your assistant's custom skills directory, e.g. for Muse:

```
~/workspace/custom-skills/muse-anyone-prompts/
├── SKILL.md
└── skill.yaml
```

Pure text: no scripts, no network calls, no credentials.

## 中文说明

一个纯文本技能：只在用户开口要求帮忙写头像提示词时才介入——包括被拒后用户主动来问的情况；光被拒不自动冒出来，用户也可能不想重试。平时不插手。

- 把模糊词（"更帅""更酷"）换成具体描述：姿势、单件服装/配饰、场景、光线、构图。
- 改现有头像时一次只改一个变量，新增元素先确认，失败了能定位原因，头像身份不丢。
- 被拒后用户来问时，先猜是哪类词可能触发（只是推测，平台一般不说确切原因），再用中性具体的说法重写那部分。
- 适用于任何主体：动物、吉祥物、卡通、写实真人、物件。
- **在符合平台安全规则的前提下保留用户意图**：不改变用户选定的主体、物种、风格和身份特征——猫就是猫，不会被改写成人；但请求本身违反安全规则时安全优先，会直说并给真正不同的合规方向。
- **不全量接管**：`include_in_prompt: false`，正常头像请求不受影响。
- **不教绕过审核**：不换同义词打擦边球；请求本身不合规就直说，给真正不同的合规方向。

安装：把本文件夹复制到 `~/workspace/custom-skills/muse-anyone-prompts/` 即可。零脚本、零网络、零凭据。

出处：灵感来自 thelushtrends/muse-avatar-prompts-that-pass 的方法（具体化描述、一次只改一个变量）；本仓库全部文字为原创重写，未复制原仓库提示词原文。LICENSE 只覆盖本仓库原创内容。

不保证过审：本技能只是帮把合规需求说具体，不是绕审工具；不换词打擦边球，请求本身不合规就应改请求本身。

## License

MIT. See [LICENSE](LICENSE).

## Keywords

muse skill, avatar prompt, profile picture prompt, AI avatar, prompt engineering, image generation prompt, avatar rejection, prompt rewrite, cat avatar, mascot avatar, cartoon avatar, photorealistic portrait, 头像提示词, AI头像, 提示词优化
