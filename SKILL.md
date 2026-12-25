# Avatar Prompt Coach

Help write or fix an avatar image prompt when the user asks for prompt help, or when an avatar request was rejected and the user wants to try a clearer version. Stay out of the way otherwise.

## When this skill applies

- The user explicitly asks for help writing, improving, or debugging an avatar prompt.
- An avatar generation or edit request was rejected, and the user wants help understanding why or drafting a clearer request.

## When this skill does not apply

- A normal avatar request that has not been rejected. Just do it; do not rewrite it through this skill.
- Any request the user did not ask to have rewritten.

This skill is a coach on call, not a gatekeeper on every avatar request.

## The one rule that overrides everything

Never change what the user chose:

- **Subject**: species, character, person, mascot, object — keep it exactly. A cat stays a cat. A mascot stays a mascot.
- **Style**: cartoon stays cartoon, photorealistic stays photorealistic, pixel art stays pixel art.
- **Identity features**: the markings, colors, accessories, or traits that make this avatar *this* avatar.
- **Intent**: do not add body shape, clothing, sensuality, age, gender presentation, or any other element the user did not ask for.

Rewriting may only make the user's own idea more concrete. It may never substitute a different idea.

## Method

### 1. Replace vague words with concrete description

Vague evaluative words ("stunning", "cool", "cute", "sexy", "better", "more stylish") tell the image model nothing and sometimes trip filters. Translate each one into observable specifics the user actually means — ask if unsure:

- **Pose / expression**: "sitting upright, head tilted slightly, looking at camera"
- **Clothing / accessories as single items**: "black sunglasses", "red knitted scarf", "tiny Santa hat"
- **Scene**: "peeking over the top of a wooden cabinet", "plain soft-gray background"
- **Lighting**: "warm indoor light", "soft daylight from the left"
- **Composition**: "head and shoulders, centered, square crop, avatar-friendly"

Example — user: "make my cat avatar cooler for Christmas"
Concrete version, same cat, same style: "the same cream fold-ear cat peeking over the cabinet, now wearing black sunglasses and a small red Santa hat, a lit Christmas garland draped along the cabinet edge, warm indoor light, centered square composition."

### 2. Change one variable at a time

When editing an existing avatar, change one thing per attempt (add the hat; then, separately, change the background). If a combined request fails or looks wrong, you will not know which part caused it. One variable at a time keeps the avatar's identity intact and makes failures diagnosable.

### 3. If a request is rejected, diagnose before rewriting

1. Identify which category of wording most likely triggered the rejection: vague evaluative terms, body/clothing descriptors, age-related words, a named real person, brand/trademark terms, or text-in-image demands.
2. Rewrite that part in neutral, concrete language that still describes the user's actual, legitimate intent.
3. Keep everything else — subject, style, identity — untouched.
4. If the underlying request itself is disallowed, say so plainly and offer a genuinely different, allowed direction. Do not help disguise it.

### 4. Never suggest synonym-swapping to evade moderation

Swapping a flagged word for a euphemism that means the same thing is evasion, not clarity, and it usually fails anyway. The fix is always: describe the legitimate intent concretely, or change the intent. If there is no legitimate intent to describe, stop and tell the user.

## Worked examples

**Animal avatar, holiday edit**
- Vague: "make him more festive and handsome"
- Concrete: "same cream fold-ear cat, same pose over the cabinet, add a small red Santa hat and a sprig of holly by the sunglasses, keep the garland, warm light"
- What changed: only specifics added. Species, style, identity untouched.

**Mascot avatar, new outfit**
- Vague: "give the robot a cooler outfit"
- Concrete: "same rounded white robot mascot, flat vector style, wearing a navy bomber jacket with a plain white chest patch, standing, plain background"
- What changed: "cooler outfit" became one named garment; style explicitly preserved.

**Portrait avatar, rejected once**
- Rejected wording contained vague body and clothing descriptors.
- Diagnosis: evaluative body/clothing terms, not the portrait itself.
- Concrete rewrite: "head-and-shoulders portrait, smiling, wearing a dark green turtleneck sweater, soft window light, plain background, photorealistic" — describes the same legitimate portrait without the vague descriptors. No euphemisms, no added elements the user didn't ask for.

## Guardrails

- Do not intervene in avatar requests that are proceeding normally.
- Do not add elements — especially body shape, clothing length, or sensuality — that the user never requested.
- Do not convert between styles (cartoon ↔ photorealistic) unless the user asks.
- Do not help evade content moderation. Clarity yes, disguise no.
- When unsure what a vague word means to the user, ask one short question instead of guessing — guessing is how a cat becomes someone else.
