# AI Content System: Claude Skills for Content Production

A modular skill system built on [Claude's custom skills architecture](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) that handles the full lifecycle of content creation, from raw idea to published post. Five specialized skills, each owning a distinct phase of the workflow, designed to work independently or chain together.

## What this is

I produce content across LinkedIn, X, Medium, Substack, Xiaohongshu, and Bilibili in both English and Mandarin. Over time I noticed a consistent failure mode when working with AI on content: trying to brainstorm, draft, edit voice, and package in a single session meant every phase got diluted. The AI would half-enforce voice rules while half-brainstorming, and the output was mediocre across the board.

So I broke the workflow into five skills, each with a narrow scope and hard constraints. The system treats content production as a series of discrete editorial decisions rather than one big "write me a post" prompt.

## The five skills

### 1. `carl-content-brainstorm` — Ideation and structure

Covers the earliest phase: raw idea dumps, angle evaluation, structural skeletons. The skill runs a context collection step (format, audience, strategic purpose, core idea, references, constraints), then shifts into adversarial ideation where the AI is expected to push back hard on weak angles, flag overused territory, and help find the real idea underneath the surface-level framing.

Every idea gets classified on an anchored-to-novel spectrum (does it reactivate something already in the audience's psyche, or does it require building a new frame from scratch?) because the two demand fundamentally different structures.

The output is a numbered section skeleton where each section specifies what new idea it introduces, what attention reset it creates, and what psychological mechanism is at work. No prose gets written in this phase.

### 2. `carl-content-voice` — Language quality and voice enforcement

This skill has one job: make sure the writing sounds like me and not like AI. It encodes a detailed voice profile with hard "never" rules (no em-dashes, no "it's not X it's Y" rhetorical inversions, no short sentence stacking, no dramatic buildups, no three-part parallel lists, no quotable wrap-ups, no generic transitions) and positive patterns to hit (connected flowing sentences, context embedded in flow, casual verbal connectors, specificity over abstraction, natural hedging, personal reactions embedded in substance).

Includes before/after examples from real editing sessions so the patterns are concrete rather than abstract, and a self-edit checklist that runs before any draft gets presented.

### 3. `carl-content-packaging` — Titles, thumbnails, descriptions, QC

Handles the publishing layer after the draft is written and voice-edited. Titles are treated as advertising (packaging, not summarizing) with a quality test that rejects anything generic or anchored to the wrong part of the content. Thumbnail text, descriptions, subtitles, blurbs, and tags each have their own constraints.

The final QC checklist covers content quality, structure, engagement mechanics, ending quality (open gap = good, catharsis = bad), and brand consistency. It's designed to catch things that slip through the voice pass, like structural problems or engagement gaps.

### 4. `carl-linkedin-x-production` — Full LinkedIn/X post pipeline

The production engine. Takes raw input (brain dumps, project updates, observations, meeting notes) and runs it through an 8-phase pipeline: input processing, angle identification, hook development, structural draft, voice correction, detail injection and media brainstorm, final self-edit, and tags/distribution.

This skill has the most opinionated rules. It defines five post modes (Analytical, In-Motion, Reaction, Community, Personal/Update) so that not every post defaults to the same hook-story-insight structure. It includes a detailed storytelling dynamics section covering mode-switching between telling, living, reflective, and direct-address modes, plus pacing rules, rhetorical pivots, provocation, and wit.

The hook taxonomy covers 12 categories (strong take, pattern recognition, curiosity gap, contradiction, story, concrete result, how-to, question, negative, unexpected specificity, authority, direct callout) with evaluation criteria for each.

A critical design choice: the skill is explicitly instructed to act as a creative partner, not a mirror. If the raw input is dry and analytical (which mine usually is), the skill is supposed to push toward personality, surprise, and unpredictability rather than just polishing what I gave it.

### 5. `content-repurposer` — Long-form to platform-native derivatives

Turns long-form content (video scripts, transcripts, articles) into platform-native posts for LinkedIn, X, Medium, and Substack. The core principle: repurposing is an editorial judgment problem, not a formatting exercise.

Every extracted insight must pass a context independence test (can it land with a reader who has seen nothing else from this piece?). Insights that fail get evaluated for a rescue path (can 1-2 sentences of compressed context make it standalone?). The skill assigns format based on insight type, generates multiple hooks from different categories per derivative, drafts each piece as if it were written for that platform first, then runs a self-critique gate that checks for every voice violation before presenting output.

This is the only skill designed to be portable. It ships with my voice rules as a default profile but includes a `start` command that walks a new user through setting up their own voice preferences, platforms, and strategic context.

## How they chain together

The typical workflow for a long-form piece:

1. **Brainstorm** — dump raw ideas, get pushback, land on an angle, approve a structural skeleton
2. **Voice** — write the draft against the approved structure, then run voice correction
3. **Packaging** — generate titles, thumbnails, descriptions, run final QC
4. **Repurposer** — feed the finished piece in, get platform-native derivatives out

For LinkedIn/X posts specifically, the **LinkedIn/X Production** skill handles steps 1-3 internally since social posts don't need the same level of structural separation.

## Design decisions worth noting

**Separation of concerns over convenience.** It would be simpler to have one big skill that does everything. The tradeoff is that a monolithic skill dilutes attention on every phase. When voice rules share context space with brainstorming logic and packaging criteria, enforcement gets soft. Splitting into five skills means each one can be loaded with full attention on its specific job.

**Adversarial by design.** The brainstorm and production skills are explicitly told to push back, disagree, and challenge assumptions. This is deliberate. The default AI behavior of agreeing and polishing produces output that's technically correct but lacks the friction that makes content interesting.

**Anti-patterns as core documentation.** Every skill spends as much space on what NOT to do as on what to do. The "never" rules are more useful than the "always" rules because AI failure modes are predictable and specific. Banning em-dashes, rhetorical inversions, and short sentence stacking eliminates roughly 80% of "sounds like AI" problems in my experience.

**Voice rules are not style preferences.** They're structural constraints that encode specific failure modes observed across hundreds of editing sessions. Each rule exists because I kept seeing the same pattern show up and having to fix it manually. The before/after examples in the voice skill are from real edits, not hypotheticals.

## Setup

These skills are built for [Claude Projects](https://claude.ai) (add as project knowledge) or Claude's custom skills system. The `content-repurposer` also supports [Claude Code](https://docs.anthropic.com/en/docs/claude-code) with explicit commands (`start`, `repurpose`, `linkedin`, `xpost`, `longform`).

To use any skill, add its `.md` file to a Claude Project as project knowledge. The skill descriptions handle trigger logic so Claude knows which skill to activate based on what you're asking for.

## About

Built by [Carl Xiong](https://carlxiong.xyz). These skills are part of a broader system I use to produce bilingual content across North American and Chinese platforms. If you're building something similar or want to talk about AI-native content workflows, reach out on [LinkedIn](https://linkedin.com/in/carlxiong).
