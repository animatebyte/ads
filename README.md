# Ads Production Studio Suite (`agent-vids` + `agent-flow` + Behavioral Buying Psychology)

A complete, conversion-engineered video advertising production system inspired by `movie-producer`, where **`SKILL.md` acts as both Creative Director and Ad Pipeline Engineer** — guiding you from a plain-English strategy kickoff (including choosing **`agent-vids`**, **`agent-flow`**, or **Hybrid**) all the way to finished, A/B-ready video ads inside `production/<campaign>/finished/`. Works across **Antigravity**, **Claude Code**, **OpenAI Codex**, and other browser-capable agents.

Supports **three ad focus modes**:
1. **Emotional-First Ads** — 10 research-backed emotional storytelling categories designed to bypass System 2 skepticism, build mental availability, and create brand preference (Binet & Field Brand Building).
2. **Purchase-First Ads (Direct Response / Product-First)** — 10 high-converting direct-response categories built to capture in-market buyers with proof, value stacking, and frictionless CTAs (Binet & Field Sales Activation).
3. **Hybrid Phased-Scope Ads (Emotional Opening → Buying-Behavior Injection)** — Split-scope ads where the opening window (e.g., first 5s or first 15s) runs an **Emotional Scope** to drop defenses and hook identity/pain, and the remaining runtime executes a **Buying-Behavior Enforcement Scope** powered by behavioral economics (Loss Aversion, Cialdini's 7 Principles, Fogg `B = MAP`, Hormozi Value Equation, Risk Reversal, and Google ABCDs).

---

## Complete Folder Structure

```text
ads-producer/
├── README.md                                        # Usage guide, taxonomy overview, & prompt samples
├── SKILL.md                                         # MASTER SKILL: Creative Director & Ad Pipeline Engineer
├── agents/                                          # 10 Dedicated Ad Crew Agent Specs + agent-vids & agent-flow
│   ├── 00-creative-director-engineer.md
│   ├── 01-ad-strategist-and-scriptwriter.md
│   ├── 02-emotional-and-buying-psychologist.md
│   ├── 03-brand-bible-supervisor.md
│   ├── 04-hook-and-product-choreographer.md
│   ├── 05-commercial-cinematographer.md
│   ├── 06-vids-and-flow-operator.md
│   ├── 07-ad-editor-and-pacing-colorist.md
│   ├── 08-commercial-sound-designer.md
│   ├── 09-campaign-packaging-producer.md
│   ├── agent-flow/                                  # Cross-agent Google Flow (flow.google.com) bundle
│   │   ├── plugin.json
│   │   ├── README.md
│   │   ├── assets/logo.svg
│   │   ├── rules/AGENTS.md
│   │   └── skills/
│   │       ├── flow-director/SKILL.md
│   │       ├── flow-ingredients/SKILL.md
│   │       ├── flow-generate/SKILL.md
│   │       ├── flow-scene-builder/SKILL.md
│   │       ├── flow-tools/SKILL.md
│   │       └── flow-sync/SKILL.md
│   └── agent-vids/                                  # Cross-agent Google Vids (vids.google.com) bundle
│       ├── plugin.json
│       ├── README.md
│       ├── assets/logo.svg
│       ├── rules/AGENTS.md
│       └── skills/
│           ├── vids-director/SKILL.md
│           ├── vids-create/SKILL.md
│           ├── vids-media-and-veo/SKILL.md
│           ├── vids-voiceover-and-audio/SKILL.md
│           ├── vids-timeline-and-export/SKILL.md
│           └── vids-sync/SKILL.md
├── skills/                                          # 9 Deep-Dive Advertising Craft Skills
│   ├── 01-ad-taxonomy-and-scriptwriting/SKILL.md
│   ├── 02-emotional-scope-and-buying-psychology/SKILL.md
│   ├── 03-brand-bible-and-product-continuity/SKILL.md
│   ├── 04-hook-and-demo-choreography/SKILL.md
│   ├── 05-commercial-storyboard-and-cinematography/SKILL.md
│   ├── 06-google-vids-production/SKILL.md
│   ├── 07-commercial-sound-and-voiceover/SKILL.md
│   ├── 08-ad-editing-and-kinetic-captions/SKILL.md
│   └── 09-ad-packaging-and-ab-variants/SKILL.md
└── production/
    └── <campaign>/
        ├── studio/                                  # ALL active production files (brief, scripts, psychology, drafts)
        └── finished/                                # FINAL QA-verified ads, hook variants (A/B/C), aspect ratios
```

---

## How It Works (Start to Finish)

1. **Step 0 — Plain-English Ad Brief & Strategy Verification:**
   Before creating folders or spending credits, `SKILL.md` runs a 7-question Strategy Verification Check (Ad Focus Mode, Ad Category, Scope Split & Intensity Curve, Product & Irresistible Offer, Audience & Awareness Stage, Visual & Brand Vibe, Platform & Aspect Ratio).
2. **Active Studio Pipeline (`production/<campaign>/studio/`):**
   Routes work through crew agents (`agents/`) and craft skills (`skills/`), locking approval gates in `project.json`:
   - `brief_verified` → `script_locked` → `psychology_scope_passed` → `brand_bible_locked` → `storyboard_locked` → `vids_drafts_approved` → `master_qa_passed`.
3. **Final Campaign Delivery (`production/<campaign>/finished/`):**
   Exports only QA-verified deliverables (`<campaign>_master_16x9.mp4`, `<campaign>_vertical_9x16.mp4`, `<campaign>_square_1x1.mp4`, Hook Variants `A/B/C`, `captions.srt`, `thumbnails/`, and `campaign_launch_kit.md`).

---

## Behavioral Science & Ad Craft Built Into the Skills

- **20 Ad Categories (10 Emotional + 10 Purchase-First)** + **Hybrid Phased-Scope Engine**: Precisely splits runtime (e.g., `0–15s Emotional Scope` → `15–30s Buying-Behavior Injection`) with a second-by-second `1–10` intensity curve.
- **Deep Buying Psychology Injection**: Synthesizes Kahneman's System 1 → System 2 handoff, Binet & Field's 60:40 effectiveness law, Prospect Theory Loss Aversion (2x pain asymmetry), Cialdini's 7 Principles of Persuasion, Fogg's Behavior Model (`B = MAP`), Hormozi's Value Equation, Eugene Schwartz's 5 Stages of Awareness, and Google's ABCD framework (+30% short-term sales lift).
- **Cross-Agent Google Vids (`agent-vids`) & Google Flow (`agent-flow`) Production**: Operates `https://vids.google.com` and `https://flow.google.com` natively through your host agent's browser runtime (Antigravity `browser` subagent, Claude Code, Codex, or Chrome DevTools / Playwright MCP) — choose `agent-vids`, `agent-flow`, or Hybrid at Step 0.

---

## Prompt Samples

### 1. Start a Hybrid Phased-Scope Ad (15s Emotional → 15s Buying Behavior)
> "Use `ads-producer/SKILL.md` to create a 30-second Hybrid ad for **GlowPulse LED Mask**. Run the first 15 seconds as an Empathy & Relatable Pain emotional scope, then inject Loss Aversion, Social Proof, and Risk Reversal in the final 15 seconds. Start with Step 0 Verification."

### 2. Run the Buying-Behavior & Emotional Scope Doctor (Phase 02)
> "Using `agents/02-emotional-and-buying-psychologist.md` and `skills/02-emotional-scope-and-buying-psychology/SKILL.md`, audit `production/glowpulse/studio/01_script/ad_script.md`. Map the 1–10 emotional-to-purchase intensity curve and inject missing Fogg B=MAP and Loss Aversion triggers."

### 3. Produce the Ad with `agent-vids` (or Hybrid with `agent-flow`)
> "Using `agents/06-vids-and-flow-operator.md` and `agents/agent-vids/`, open `https://vids.google.com/`, build the scenes from `storyboard.md`, generate the AI voiceover and Veo hero clips (or import cinema clips from `agents/agent-flow/`), time the CTA end-card, and pause before final MP4 export."
