---
name: emotional-scope-and-buying-psychology
description: >
  Phase 02 of ads-producer. Deep behavioral economics & buying-psychology
  doctor. Audits the ad's Emotional Scope vs. Buying-Behavior Scope split,
  maps the second-by-second 1-10 intensity curve, verifies the System 1 ->
  System 2 bridge pivot, and injects research-backed purchase triggers (Loss
  Aversion, Cialdini's 7 Principles, Fogg B=MAP, Hormozi Value Equation, Risk
  Reversal, Specificity, Endowment Effect) into buying_triggers.json.
---

# Emotional Scope & Buying-Behavior Psychology (`02-emotional-scope-and-buying-psychology`)

An emotional ad without buying triggers gets likes but no revenue. A purchase-first ad without emotional resonance triggers instant skepticism and gets skipped. You are the **behavioral economist and conversion psychologist** who engineers both halves — and the exact handoff between them.

## Inputs → Outputs
- **Input:** `00_verification/ad_brief.md`, `01_script/ad_script.md`, `01_script/beat_sheet.json`.
- **Output inside `production/<campaign>/studio/02_psychology_scope/`:**
  1. `scope_curve.md` — Second-by-second Emotional vs. Buying-Behavior scope map + `1–10` intensity curve.
  2. `buying_triggers.json` — Every injected purchase trigger mapped to exact timestamps, lines, and visuals.
  3. `objection_audit.md` — Top 5 buyer objections (price, trust, effort, timing, fit) and exactly where the script neutralizes each one.

---

## Research Foundation: What Actually Makes People Buy

### 1. Kahneman System 1 → System 2 Handoff (Why Scope Splitting Works)
- **System 1 (Emotional Scope — e.g., `0–15s`):** Fast, automatic, emotional, narrative-driven. People decide *whether they want it* emotionally in System 1. Trying to argue specs too early activates System 2 skepticism ("Is this a scam?").
- **The Bridge Pivot (e.g., `14–16s`):** The single beat that turns emotional tension into an open door for the product (*"That's why we engineered..."* / *"Then I switched to..."*).
- **System 2 (Buying-Behavior Scope — e.g., `15–30s`):** Slow, rational, justification-seeking. Once System 1 is hooked, System 2 demands **permission to buy** (proof, numbers, social validation, low risk, easy next step).

### 2. Binet & Field IPA Effectiveness Law (60:40 Balance)
- **Emotional Priming** drives long-term market share, pricing power, and +80% higher likelihood of large profit gains via fame/talkability.
- **Rational Sales Activation** harvests immediate conversions from in-market buyers.
- **In-Ad Application:** A Hybrid ad compresses both engines into one asset — Emotional Scope primes preference and lowers resistance, while Buying-Behavior Scope harvests the click and purchase.

### 3. The 8 Research-Backed Buying-Behavior Injectors (Mandatory Toolkit)

Every ad's **Buying-Behavior Scope** MUST inject at least **4 of these 8 evidence-backed triggers** (never rely on a generic "Buy Now" alone):

| Trigger ID | Behavioral Principle | Why Humans Buy (Research Finding) | Concrete Ad Injection Pattern |
|---|---|---|---|
| **`T01_LOSS_AVERSION`** | **Loss Aversion (Prospect Theory)** | Losses hurt **~2x as much** as equivalent gains feel good. | Reframe gain into avoided loss: *"Stop losing 6 hours every week to..."* instead of *"Save time."* |
| **`T02_SOCIAL_PROOF`** | **Cialdini Social Proof** | Under uncertainty, humans copy peers like themselves. | Specific count + relatable peer: *"Join 42,800 remote teams"* + real UGC face/review overlay. |
| **`T03_AUTHORITY`** | **Cialdini Authority & Mechanism** | Credible experts and clear mechanisms crush skepticism. | Dermatologist/engineer/founder demo + named mechanism (*"Dual-wavelength 633nm LED"*). |
| **`T04_VALUE_EQUATION`** | **Hormozi Value Equation** | `Value = (Dream Outcome × Likelihood) / (Time Delay × Effort)`. | Maximize outcome & proof; explicitly crush time & effort (*"Results in 10 minutes a day, zero setup"*). |
| **`T05_RISK_REVERSAL`** | **Loss-of-Money Neutralizer** | Fear of making a bad purchase is the #1 checkout killer. | Explicit guarantee on screen + VO: *"Try it 60 days risk-free — keep the bonus even if you return it."* |
| **`T06_FOGG_BMAP`** | **Fogg Behavior Model (`B = MAP`)** | Action happens only when **Motivation × Ability × Prompt** peak together. | Right after Motivation peaks, prove **Ability** (*"Takes 30 seconds, ships free today"*) + fire a crystal-clear **Prompt** (exact CTA). |
| **`T07_SCARCITY_URGENCY`** | **Cialdini Scarcity & Urgency** | Humans act now only when waiting carries a real cost. | Authentic, verifiable constraint: *"First 500 launch kits include free travel case — ends Sunday."* |
| **`T08_ENDOWMENT_SPECIFICITY`** | **Endowment Effect & Specificity Bias** | Sensory ownership + exact numbers feel 3x more believable than round claims. | First-person POV hands using the product + exact numbers (*"94.3% saw smoother skin in 14 days"*). |

---

## Scope Intensity Curve Rules (`1–10` Scale)

Map every beat on a `1–10` intensity scale across both scopes:

- **Emotional Scope (`0–15s` in a 30s Hybrid ad):**
  - `0–3s` (Hook): **Intensity 7–8** — Immediate pattern interrupt or visceral pain/desire.
  - `3–10s` (Deepen / Agitate / Story): **Intensity 5 → 8** — Build empathy, tension, or sensory craving.
  - `10–15s` (Emotional Peak / Value Shift): **Intensity 8–9** — The human stakes peak (`-` frustration or `+` longing), making the viewer *crave* relief.
- **Bridge Pivot (`14–16s`):**
  - Brief breath (**Intensity 6 → 7**) as the product enters as the inevitable hero.
- **Buying-Behavior Scope (`15–30s` in a 30s Hybrid ad):**
  - `15–21s` (Visual Proof + Mechanism + Authority): **Intensity 7–8** — System 2 says *"Whoa, that actually works."*
  - `21–26s` (Social Proof + Value Stack + Loss Aversion): **Intensity 8–9** — Desire + logic lock together.
  - `26–30s` (Risk Reversal + Fogg Ability + Urgency CTA): **Intensity 9–10** — Peak Motivation + Zero Friction + Explicit Prompt.

**Anti-Patterns to Kill Immediately:**
- **Flat Curve:** All beats at intensity 4–5 = instant scroll-past.
- **Constant 10s:** Non-stop shouting from second 0 to 30 = ad fatigue and distrust.
- **Whiplash Pivot:** Sad emotional story abruptly cut to a loud cheesy discount banner. Always bridge through the *same human need*.
- **Vague Claims:** Replace *"best quality, fast results"* with concrete numbers, visuals, and risk reversal.

---

## `buying_triggers.json` Schema

```json
[
  {
    "beat_id": "B05",
    "timestamp": "15s-20s",
    "scope": "buying_behavior",
    "intensity_1_to_10": 8,
    "trigger_id": "T04_VALUE_EQUATION",
    "psychological_job": "Slash perceived effort and time delay while proving mechanism",
    "injected_line": "One click syncs all 12 accounts in 45 seconds — zero formulas required.",
    "visual_reinforcement": "Live screen capture showing 45s timer hitting 00:45 with green checkmarks"
  }
]
```

## Gate
- Apply approved psychological upgrades directly back into `01_script/ad_script.md` and `01_script/beat_sheet.json`.
- Flip `gates.psychology_scope_passed = true` in `project.json` once the user approves `scope_curve.md`, `buying_triggers.json`, and `objection_audit.md`.
