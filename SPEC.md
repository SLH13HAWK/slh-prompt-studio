# SPEC — SLH Prompt Studio (working name, changeable)
Version 1.4 · 2026-12-08 · supersedes 1.3, adds the 17:47 copyright + publishing approval

## 1. Goal
A free, installable web app (PWA). The Coach types his idea in 2-3 WORDS ONLY.
The app outputs a complete, professional prompt built on AI-prompting best practices:
Role, Mission/Goal, Context, Constraints, Output format, Quality checks — in Arabic or French.
He then pastes that prompt to SARA (his Instinct assistant, the "general manager"),
who understands, executes and reports back as usual.

## 2. The AI is Sara, not the app
No AI model runs inside the app (no paid API, no keys, no secrets). The app is a
TEMPLATE ENGINE: it detects the field from the idea's keywords and fills a rigorous
structure with sensible professional defaults, plus a few optional one-tap quick
questions (tone, format, length, answer language, domain override, extra details).

## 3. Honesty rule (shown inside the app and in the report)
The app does NOT think and does NOT understand like a real model. It:
- CAN: recognize the field from keywords, apply the company-standard structure,
  pick professional defaults, produce consistent prompts in seconds, work offline.
- CANNOT: judge ambiguous ideas, invent missing facts correctly, or adapt beyond
  its templates. When the idea is unclear, the prompt asks Sara one clarifying
  question instead of guessing. A short "How it works" note states this in the app.

## 4. Differentiators vs existing prompt-generator apps
1. Tunisian-first: Darija-aware keyword detection (كورة، ماتش، كوتش، تمارين، بوبلي…)
   plus French; prompt output in AR or FR. In-app Arabic uses برشا, never بزاف.
2. Ready domain packs for football coaching and club management: training plans,
   match analysis, match reports, parents communication, video scripts — one tap.
3. Every generated prompt ends with a "quality check" AND a "what I will return"
   section, so Sara's answer shape is fixed by the prompt itself.
4. Team standards: saved prompts export as a shared pack file (JSON) that members
   import into their app — everyone generates from the same structures. No server
   needed; the pack travels over WhatsApp.
5. Universal fields: built-in domains cover football, marketing, sales, management,
   HR, IT/internet, education, design, finance/legal, MEDICAL/health, statistics,
   engineering, social/associative — and a GENERAL fallback domain detects nothing
   yet still produces the full professional structure, so ANY new field works.
   Packs are plain data lists: new packs are added without touching the engine,
   and imported team packs can introduce fields the app never heard of.
6. Medical safety: every medical-domain prompt carries an explicit line that the
   information is general, is NOT medical advice, and that a doctor or qualified
   professional must be consulted before any health decision.

## 5. Flow
1. Home: one input ("your idea in 2-3 words") + Generate.
2. Detection: keyword sets (AR + FR + Tunisian latin variants) pick the domain
   (10 fields) and the task type (8). Fallback: general field; the generated prompt
   then asks Sara to confirm the angle.
3. Result: the complete structured prompt, a quality/completeness gauge, and
   optional quick refinements (one tap, prompt updates live).
4. Actions: Copy · Share (to WhatsApp → Sara) · Open ChatGPT/Claude/Gemini.
5. Extras: 6 ready templates as one-tap starters; local history (device only).

## 5b. Branding & publishing (approved 17:47, this app only)
- Copyright notice in the same style as the Coach's other apps: "© 2026 SH · v1.0"
  in the footer.
- Published as a permanent project under the SLH GitHub account: public repo
  slh-prompt-studio + GitHub Pages link, so the Coach can reuse it and share it
  with friends. Static PWA needs no release artifacts; the Pages link is the
  deliverable.

## 6. Prompt skeleton (company standard)
Role → Mission (task directive + the idea as objective) → Context → Constraints
(domain defaults, e.g. safety for youth sport) → Output format (format/length/
tone/language) → Quality criteria → What I will return (structured answer + summary + assumptions) (accuracy, examples, one clarifying question if
something essential is missing).

## 7. Scope / non-goals
FR+AR UI, RTL, dark mode, offline PWA, no accounts, no server, no network calls
(except the AI-site buttons the user taps), no data leaves the device. No public
publishing and no repo without the Coach's approval.

## 8. Tech
Static PWA: index.html + manifest.webmanifest + sw.js + icons. Vanilla JS, no
dependencies. localStorage for history/settings.

## 9. Success criterion (the Coach's restated goal)
The prompts pull the MAXIMUM out of the AI that receives them. Concretely: every
generated prompt carries the complete best-practice skeleton with no empty core
section (specific expert role, directive + objective, context slot, constraints,
precise output format, quality checks, and the "what I will return" contract),
in clean AR or FR, so Sara or any model has everything needed for a top-quality
answer on the first pass.

## 10. Acceptance checks (verified in Chrome before delivery)
- 2-3 words produce a complete structured prompt for several fields (sport,
  marketing, HR, IT) in AR and FR.
- Misdetection is fixable with one tap (domain override), prompt updates live.
- Copy and Share work; history saves/reopens; RTL + dark mode correct.
- The in-app "How it works" note states the template-engine limits honestly.
