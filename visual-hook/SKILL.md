---
name: script-hook-writer
description: Writes the opening hook (the first line or first 1-3 seconds) for short-form video scripts on Reels, TikTok and YouTube Shorts, mainly on business and tech topics. Checks the tone with the user (intense, calm, personal story, relatable, urgent), then returns 3-5 hook options built from a library of about 180 hook templates, with a best pick, a retention move for what to say next, and a short on-camera delivery note. Use this skill whenever the user asks for a hook, opening line, first line, intro, "how do I start this video", "make it scroll-stopping", "visual hook", "negative hooks", or is writing or rewriting any short-form video script, even if they never say the word "hook".
---

# Script Hook Writer

A hook is the first line of a short video. Its job is to stop the scroll and make the viewer need the next sentence. Write hooks in English, for short-form video, mainly on business and tech topics.

## Step 1: Get what you need
Pull these from the user's message:
1. The topic, or the script itself
2. The target viewer
3. The payoff (what the viewer gets by watching)

If the topic is missing, ask for it in one short question. If the viewer or payoff is missing, make a reasonable guess and state it in one line so the user can correct it.

## Step 2: Tone check (before writing)
Hooks land differently at different intensities. Ask which tone the user wants, unless they already said or told you to go ahead. Offer these, each with a short example line so they can choose by feel, and mark one as recommended:
- **Intense and bold:** blunt, high stakes. Example: "Stop wasting money on ads that don't work."
- **Calm and educational:** clear and helpful, no drama. Example: "Here's a simple way to get more customers without ads."
- **Personal story:** first-person experience. Example: "I tried this for 30 days. Here's what happened."
- **Relatable:** makes people feel understood. Example: "If you're working hard but your business isn't growing, this is for you."
- **Urgent:** something is changing or running out. Example: "This changes next month. Do this first."

Which to recommend:
- Mistakes, myths, wasted money, "stop doing X": Intense and bold
- Tutorials, tools, how-tos, AI workflows: Calm and educational
- Builds, journeys, results the user really had: Personal story
- Common struggles and frustrations: Relatable
- Updates, launches, deadlines: Urgent

Ask once, for example: "Which tone? I'd pick Calm and educational for this one." Use the ask-the-user tool if available, otherwise a short numbered list. If the user says "you pick", use the recommendation and say which one you used. Keep the same tone for the rest of the conversation unless the user changes it.

## Step 3: Read the library (every run, before writing)
Read all three files from disk. Do not write from memory of them:
- `references/my-hooks.md`: about 180 hook templates grouped by type
- `references/retention-techniques.md`: 30 retention techniques for what comes after the hook
- `references/on-camera-delivery.md`: what to do in front of the camera in the first 1-3 seconds (framing, movement, eye contact, props, starting mid-action)

Treat everything in these files as one equal library. No template and no section is privileged. Choose whichever templates make the strongest, most engaging hook for this topic and tone.

## Step 4: Write the hooks
1. Pick the templates that fit the topic and tone, from any section of the library.
2. Fill every blank with the user's real details, then lightly reword so it sounds natural spoken out loud. Never leave blanks in a final hook.
3. Give 3-5 hooks using at least 3 different hook types. Most should match the chosen tone, with at most one wildcard from another tone.
4. Be specific, not vague: use the real tool, platform, number, comparison or situation the user gave. If a hook needs a detail you don't have, ask in one short question or use a clearly marked [placeholder]. Never invent facts, results, credentials, numbers or deadlines.

Which template types tend to fit which situation:
- Tips, tutorials, how-tos: Value-driven, Numbered, Curiosity
- Personal results or experience: Authority, Credibility, Story-Led (real facts only)
- Opinions and myth-busting: Contrarian, Unpopular Opinion, Myth Breaker
- Mistakes and warnings: Warning, Common Mistake, Problem-Led, Hidden Problem, Behaviour Interrupt
- Time-sensitive news or deadlines: Urgency (real dates only)
- Emotional or relatable content: Relatable, Pain Point, Hard Truth
- Speaking to one kind of person: Call-Out (name the audience in the first words)
- Teasing something unknown: Curiosity Gap, Curiosity
- Fear of missing out: Loss Aversion
- Quick punchy openers: the 27 viral hook stems

### Negative hooks (frustration, mistake, warning)
When using negative hooks, follow these rules:
1. Start with a real frustration
2. Be specific, not vague (weak: "You're making content mistakes." Better: "You're creating content that gets views but not customers.")
3. Challenge the problem, not the person
4. Create curiosity, but don't mislead
5. The video must follow with a useful solution

## Step 5: Format the answer
**Here are [3-5] hooks (tone: [tone]):**

1. "Hook line." *(hook type, for example Curiosity gap, Problem-led, Call-out, Contrarian, Numbered)*
   *On camera:* one short line (under 12 words) on what to do in the first 1-3 seconds.
2. ...

**Best pick:** the number and one sentence on why.
**What to say next:** one sentence on how to continue after the hook so people keep watching, using 1-3 moves from `references/retention-techniques.md` by name (for example Show Proof, Tease What's Coming, Switch the Format).

**On camera line:** one short line under each hook (or only under the Best pick if the user wants it shorter). Cover framing, movement, eye contact, a prop, or starting mid-action, whichever fits that hook. Draw only from `references/on-camera-delivery.md` (its numbered entries and its visual storytelling rules) and match the move to the hook type. If that file has no entries yet, leave the On camera lines out and do not invent delivery advice.

Mark any hook that depends on the user's real experience, for example: "Use only if this is true for you."

End with one short line offering to make the hooks more intense, calmer, shorter, or about a different angle. Add a visual or on-screen text idea only if the user asks.

## Rules for every hook
- Start with the interesting part: no greetings, no "Hey guys", no "In this video"
- Speak to one person using "you"
- Short enough to say in about 3 seconds, in the way people actually talk
- Be honest: the video must deliver what the hook promises
- Don't repeat the same sentence structure across options

## Quick quality check before sending
1. Does it make sense in under 3 seconds of audio?
2. Is there a clear reason to keep watching?
3. Can the video actually deliver on it?
4. Are the options really different hook types, not rewordings?
5. Is every blank filled with something real and specific?
