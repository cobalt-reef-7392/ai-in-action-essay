## I Stopped Asking One AI. Now I Make Four of Them Compete.

I'm not a programmer. I run a small Douyin (Chinese TikTok) account about food safety for everyday consumers — no face on camera, AI voiceover, one short video every other day. For weeks my workflow was simple: ask one AI assistant to draft a script, edit it, publish. It worked, but every script sounded the same, and I had no way to know if I was getting the best version or just the first version.

So this week I ran an experiment. I gave the exact same task to four different AIs and made them compete.

### The setup: one orchestrator, three contestants

My main assistant is Muse (Meta's personal AI agent). It has access to my computer's Chrome browser, so instead of me copy-pasting prompts between tabs, Muse opens the other AIs' web versions, types the task, waits for the reply, and brings the result back to me. I only had to scan a QR code twice to log in.

The contestants were Doubao (ByteDance), Yuanbao (Tencent), and ChatGPT. All free web versions. No APIs, no extra subscriptions.

The task, identical for all three:

> "Write a 50-second Douyin voiceover script titled 'New Year gatherings: be careful with these 3 types of dishes.' Speak to ordinary consumers about food-safety pitfalls, in plain, down-to-earth language. Hook viewers in the first 3 seconds, end with one reminder. Do not invent specific data or regulations."

### What happened

**Doubao** returned the tidiest structure and the emptiest content. Three categories, clean timestamps, but every reason was generic: "easily spoils," "might upset your stomach." Nothing a viewer could actually act on.

**Yuanbao** had the best hook by far: "At a New Year gathering, don't just order anything — there are 3 kinds of dishes that people who know food quietly avoid." It sounded like a real person talking. But it missed raw seafood entirely, one of the most important categories, and its third category ("suspiciously cheap, brightly colored dishes") was vague.

**ChatGPT** was the most rigorous: raw and semi-raw dishes, cold dressed dishes, and long-sitting cooked food — a complete, logical set. But it read like a training manual, ran well over 50 seconds when read aloud, and added shooting directions I never asked for.

**Muse's own draft**, prepared the night before, was the only one grounded in official sources: I require every claim on my account to trace back to a government food-safety notice or national standard, and each category came with an action viewers can take (check whether cold dishes are refrigerated and covered; send back anything slimy; keep the receipt and call the 12315 consumer hotline).

### The result: a script no single AI would have written

The final version uses Yuanbao's hook, Muse's source-backed categories and actions, and ChatGPT's completeness check. Doubao contributed nothing except a lesson.

That is the real workflow I discovered: **don't ask which AI is best. Assign each one the job it's actually good at, and keep a human — me — as the final editor with veto power.**

### My full setup now

1. **One orchestrator with memory.** Muse remembers my rules (authoritative sources only, no invented numbers, nothing gets published without my confirmation) and enforces them on every draft, including drafts written by other AIs.
2. **Free web versions as idea generators.** Doubao, Yuanbao and ChatGPT cost me nothing and are great for hooks, angles and first drafts. I never send them anything private — only public-facing topics.
3. **A visual control room.** I had Muse build me a 3D "headquarters building" web page where each floor is a work area (content, research, materials, bounty tasks) with little staff avatars showing what's in progress. It sounds like a toy; it actually replaced my scattered to-do lists, because I can see everything at a glance and assign tasks by clicking a desk.
4. **Boring automation that runs itself.** Every Monday morning, Muse tidies my computer desktop into my existing folder system — no deletions, no overwriting, scripts and installers left untouched and reported. I also get a weekly scan of free bounty tasks worth doing, and a weekly review of my Douyin numbers and next topics.
5. **Approval gates everywhere.** AI drafts, I decide. Publishing a video, replying to a comment, submitting anything externally — all wait for my explicit yes. The agents do the legwork; the accountability stays with me.

### Lessons I'd pass on

- **Same prompt, multiple models** is the cheapest quality check there is. Ten minutes, zero dollars, and the weaknesses of each model become obvious.
- **Grounding beats fluency.** The most polished-sounding draft (Doubao's) was the least trustworthy. Require sources before you admire style.
- **Login friction is the real cost** of the free-web-version approach. QR scans and dropped sessions, not money, are what slow you down. APIs would fix that, but only pay for them after the workflow proves its value.
- **Give your main assistant standing rules, not one-off instructions.** "Never publish without my confirmation" written once saves a hundred corrections.

I'm still a beginner, and my account is small. But the shift from "ask one AI, accept the answer" to "run a small team of AIs with clear roles and a human editor" changed both the quality of what I publish and how much time it takes. That, to me, is AI in action.

### Tools used

- Muse (Meta's personal AI agent, my orchestrator): https://muse.ai
- Doubao (ByteDance): https://www.doubao.com
- Tencent Yuanbao: https://yuanbao.tencent.com
- ChatGPT: https://chatgpt.com

*Submitted for Superteam Ukraine's "AI in Action" bounty — tagging Superteam Ukraine as requested.*
