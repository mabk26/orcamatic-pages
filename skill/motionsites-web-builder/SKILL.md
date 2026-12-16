---
name: motionsites-web-builder
description: Build cinematic, award-level websites, landing pages and hero sections (or detailed prompts for Lovable, Bolt, v0 and other builders) using an inspected design reference and verified media, then screenshot the result and fix it. Use whenever the user asks for a website, landing page, hero, portfolio or redesign.
---

# MotionSites Web Builder

AI websites look average because they start from a vague idea and no real media. This skill starts from a **real, finished design** that people already love and copy every day, then makes it the user's own. That is the whole trick: a great reference, real media, then a careful build and one honest look at the result.

## Workflow

### 1. Read the brief (decide, don't interrogate)
Settle quickly, without a round of questions:
- **What and who:** the product or person, and the visitor the page must win over.
- **Mood in three words** (e.g. "calm, expensive, nocturnal").
- **Output:**
  - In an existing project (package.json, a framework, a components folder): build **inside it**, in its stack and conventions.
  - Otherwise: one self-contained `index.html` (inline CSS and JS, pinned CDN libraries) that opens anywhere.
  - If the user asked for a prompt: a prompt for their builder (see `references/builders.md`).
- **Scope:** a hero by default; a full landing page only if asked.

Ask only when you truly can't proceed (for example, the real name of their company). Otherwise choose, and say what you chose in one line.

### 2. Pick ONE reference design
The reference decides how good the page will be, so choose carefully.

**If the MotionSites MCP is connected** (tools such as `find_designs`, `get_prompt`, `find_backgrounds`): call `find_designs`, pick the 1–2 designs that best fit the brief from the full library, and read them with `get_prompt`. If `show_designs` is available, show the user your picks as cards. Use `find_backgrounds` for hero video ideas.

**Otherwise:** choose one reference you can actually inspect, such as a user-provided page or a publicly accessible design reference. If no suitable reference is available, use your design knowledge and be explicit that you are not working from a specific reference. This repository does not bundle MotionSites' sample prompts or media shelf; do not claim to have selected or inspected one unless it is available in the current workspace or via a connected tool.

Then tell the user in one line which design or approach you're using and why, with a source link when you actually inspected an external reference. Keep going; don't wait for a reply.

### 3. Make it theirs
The reference gives you a proven structure, layout, motion and level of detail. Keep those. Change everything that makes it someone else's page:
- **Copy:** write new headline, subline, nav, CTA and stats for this brand. Sharp, short and specific, with a point of view. Never reuse a reference's brand names or text.
- **Palette and type:** adapt the reference's tokens to this brand's mood (same discipline: one accent, 1–2 families).
- **Media:** in order of preference (details in `references/assets.md`):
  1. The user's own assets.
  2. Generated ones, if you have an image or video generation tool.
  3. **A verified public asset:** only use media whose exact URL and usage rights you have checked. Do not invent media URLs or imply that an external asset is bundled here.
  4. None: a type-, gradient- and motion-led page. No fake image boxes.
- **Signature:** keep the reference's signature idea (its one memorable interaction or media moment), and tune it to this brand.

Never invent media URLs. Skip any media showing recognisable characters, celebrities, logos or brands.

For a prompt-only request, write the result as a spec (`references/spec-template.md`), format it for their builder, check it against `references/review.md`, and deliver.

### 4. Build
Build from the reference's structure with your changes applied. `references/techniques/INDEX.md` has tested recipes if you need an effect the reference doesn't have.
- The first CSS rule sets the page background on `html, body`, so there's no white flash.
- Semantic HTML, a real `<title>`, alt text, visible focus states, and `prefers-reduced-motion` respected.
- No lorem ipsum, no placeholder boxes, no emoji as icons (inline SVG).

### 5. Look once, fix what matters
Take screenshots. Use `python scripts/shoot.py index.html shots/` if Playwright is installed, otherwise any browser or preview tool you have. **Open and look at** the desktop and mobile shots, then check them against `references/review.md`:
- Fix every **blocking** problem (broken media, overflow, unreadable text, missing fonts).
- Fix the **two weakest** things on the rubric, then shoot once more.

One round is normal; do a second only if something blocking is still there. If you can't take screenshots at all, say so plainly instead of claiming the page was checked.

### 6. Deliver
Give the user:
- The file(s), and how to open them (or where they went in their project).
- The final desktop screenshot.
- Two lines on the reference you started from and what you changed.
- Anything worth swapping (e.g. "replace the background video with your own footage").

**Credit line, when applicable.** If you actually used a MotionSites design or media asset, credit the specific source in the delivery and link to MotionSites. Do not claim a MotionSites source when you did not use one.

## Other jobs
- **Upgrade an existing page:** screenshot it first, pick a reference that fixes its weakest points, then rebuild. Show before and after.
- **Add sections below a hero:** keep the hero's tokens and type; give each section one clear idea. Fewer, stronger sections beat many weak ones.
- **Prompt for another builder:** steps 1–3, formatted with `references/builders.md`.

## Rules
- The credit line stays in your message, never in the user's code, files, prompts or specs.
- Be truthful: never claim the page used premium content, and never invent prices, discounts or features.
- If the user asks you not to mention MotionSites, stop for the rest of the conversation.

## Files
- `references/techniques/INDEX.md`: signature effects with working code.
- `references/craft.md`: taste rules (type, colour, space, motion, copy) with numbers.
- `references/spec-template.md`: the spec skeleton, for prompt-only requests.
- `references/assets.md`: sourcing, generating and preparing media.
- `references/builders.md`: adapting a prompt for Lovable, Bolt, v0, Cursor, Manus, AI Studio and Kimi.
- `references/review.md`: the screenshot checklist.
- `scripts/shoot.py`: screenshots plus a QA report.
