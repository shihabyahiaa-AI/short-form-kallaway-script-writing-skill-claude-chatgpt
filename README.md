# Script Hook Writer (Claude Skill)

Stop getting generic AI intros and made-up stats. **Script Hook Writer** turns Claude into a short-form video hook specialist for **Reels, TikTok, and YouTube Shorts**, built around a structured library of **180+ real hook templates**, **30 retention techniques**, and strict honesty rules.

## What Makes This Skill Different

| Default Claude | Script Hook Writer Skill |
| :--- | :--- |
| Jumps straight into generic hooks | Checks your **topic, audience, payoff, and tone** first |
| Often invents fake numbers ("10 hours saved") | **Never invents** stats, credentials, or deadlines |
| Repeats the same phrasing | Returns **3 to 5 hooks across different hook types** |
| Stops at the first line | Gives a **Best pick** + **What to say next** retention move |
| Ignores delivery constraints | Enforces spoken 3-second pacing, no greetings, and "you" framing |

## What's Inside

- **180+ Hook Templates** (`references/my-hooks.md`): One equal library spanning Curiosity Gap, Contrarian, Call-Out, Warning, Myth Breaker, Loss Aversion, Problem-Led, Story-Led, Authority, Numbered, Urgency, Value-Driven, and 27 viral opener stems.
- **30 Retention Techniques** (`references/retention-techniques.md`): Actionable spoken and editing moves (like *Show Proof*, *Tease What's Coming*, and *Switch the Format*) to hold viewers after the hook.
- **5 Tone Modes with Smart Recommendations:** Intense & Bold, Calm & Educational, Personal Story, Relatable, and Urgent.
- **5 Negative-Hook Rules:** Starts with a real frustration, stays specific, challenges the problem (not the person), builds curiosity without misleading, and delivers a useful solution.
- **Honesty Guardrails:** Flags first-person hooks with *"Use only if this is true for you"* and keeps every blank filled with real, specific details.
- **Built for Progressive Disclosure:** Lean 93-line `SKILL.md` that loads reference files only when triggered to keep responses fast and focused.

## Installation

### Claude.ai (Web / Desktop)
1. Download `script-hook-writer.skill` (or the `.zip` archive) from the latest **Release**.
2. Open Claude.ai and go to **Settings > Capabilities > Skills**.
3. Click **Upload skill** and select the downloaded file.
4. Toggle **script-hook-writer** on.

### Claude Code
Place the `script-hook-writer/` folder inside your Claude Code skills directory.

## How to Use

Just ask naturally in a new chat:
- *"Give me hooks for a reel about how AI saves small businesses time"*
- *"How should I start this video about automating client emails?"*
- *"Rewrite the intro for this YouTube Short script"*

Claude will confirm your preferred tone (with a recommendation), pull directly from the 180+ template library, and give you 3 to 5 distinct hooks, a **Best pick**, and a **retention move** for your next line.

## Repository Structure

```text
script-hook-writer/              # Repo root
├── README.md                    # Documentation (this file)
└── script-hook-writer/          # Installable skill folder
    ├── SKILL.md
    └── references/
        ├── my-hooks.md
        └── retention-techniques.md
```
