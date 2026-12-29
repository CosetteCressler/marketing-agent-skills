# Marketing agent skills

The skills and workflows I use to run marketing as a team of one at [Agno](https://agno.com).

I'm a content and product marketer, not an engineer. Coding agents write most of the code here. I write the instructions and decide what ships. This repo is where those instructions live, so my agents can read them and I can see what changed when a draft suddenly sounds off.

## What's inside

| Folder | What it does |
| --- | --- |
| [`skills/writing-style`](skills/writing-style/SKILL.md) | My voice as a set of rules an agent can follow, including a hard ban on the usual AI tells (em dashes, "delve," and friends). Every draft my agents write goes through it. |
| [`workflows/launch-videos.md`](workflows/launch-videos.md) | How a changelog entry becomes a 40-second branded launch video in Remotion, without me opening a video editor. |
| [`workflows/code-snippet-images.md`](workflows/code-snippet-images.md) | How I turn a code sample into an on-brand image in about 30 seconds with a ray.so fork. |

## How to use the writing-style skill

The skill is a single `SKILL.md` file, so it works anywhere that reads agent skills (Claude and other agents that support the format).

1. Copy `skills/writing-style` into your own skills folder.
2. Replace my voice samples at the bottom with three to six pieces of your own writing.
3. Keep the "Remove AI tells" section. It's the part people ask me about most.

Then ask your agent for a draft and watch how much less editing it needs.

## Why this is public

A few people asked how I keep AI drafts from reading like AI drafts. This is the honest answer: a long list of rules, a lot of real examples, and a human edit at the end. Take what's useful.

## License

MIT. Fork it, change it, make it sound like you.
