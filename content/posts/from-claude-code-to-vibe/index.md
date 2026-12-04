---
title: "Migrating from Claude Code to Mistral Vibe"
date: 2026-12-02T13:00:00
draft: false
tags:
  - ai
---

I have been using a terminal coding agent for a while now. I use it for researching things for my personal projects, writing little helper scripts, running experiments in the homelab. None of this is work I could not do myself - that is rather the point of a homelab - but an agent does it faster, and it does the boring parts. I can ask and agent to find a relevant part from a lengthy log or run a tool with several options when I need to compare timings, while I can focus on the big picture.

I used Claude Code before. It was the first terminal-based agentic tool that gained widespread popularity, so a safe default choice. Plus it was used in the company I worked for. But I'm trying to cut down the use of services provided by Big Tech. In particular, I wanted a service from a European company. Mistral is French, and their agent, Vibe, is an almost exact replacement of Claude Code.

I also experimented with self-hosted models in the homelab, and that including some smaller Mistral models. I don't have a hardware capable for running a model large enough to power a usable agent, so for a forseeable future I'll have to use a service.

## The migration

The switch itself was easy. Install Vibe, sign in with a Mistral account, done. I had some projects half done: Code generated some scripts and draft descriptions, full of line starting with "TODO". Vibe just picked them up in the middle.

The only thing I had to do was renaming CLAUDE.md to AGENTS.md and migrating my local skills. I had built up a small collection of custom skills in Claude Code, and Vibe keeps them in a different directory. Rather than moving them by hand, I wanted a small script. I asked Vibe to write it. That was a good first test and it felt appropriately meta: the agent writing the script that migrates me between the agents.

## What is different

Less than you would expect. The two tools clearly occupy the same niche, and most of the concepts map one to one:

- **Instructions files**: `CLAUDE.md` becomes `AGENTS.md`. It works exactly the same, only it has a name that's not tied to one vendor. Recent versions of Code read AGENTS.md too, but only if CLAUDE.md is not present. 
- **Skills**: the file format is the same, they're just in `.vibe` instead of `.code`.
- **Slash commands**: The most needed are exactly the same (`/model`, `/compact`, `/clear`, `/exit`), but a few are different.
- **Subagents**: defined in TOML instead of Markdown, otherwise the same idea.
- **Approvals**: Vibe's *smart approve* mode prompts me for confirmation of unusual commands while automatically approving the common ones - a bit of nuisance compared to *auto approve*, but it feels safer.

Both agents offer 3 models of different sizes. Smaller models are less capable, but work faster and use up your usage credits slower. I like Mistral's naming convention, nothing to remember.

| The job | Claude | Mistral |
| --- | --- | --- |
| Deep refactors, architecture, long multi-step agent runs | Opus | Large |
| Everyday agent work (default choice on both): scripts, research, config, debugging | Sonnet | Medium |
| Quick lookups, bulk edits, anything cheap and fast | Haiku | Small |

There is one more difference: not all of Mistral's models are closed. Some, like Devstral (their agentic coding model), are open-weights. Both Vibe and Code can be powered by any OpenAI-compatible endpoint - Ollama or vLLM on your own hardware included. But you can't get Anthropic's model. You can use Mistral's model with Code though.

Whether self-hosting a model on a spare machine gets you anything close to the hosted flagships is a separate question (spoiler: it's both less capable and more expensive). But sometimes the data cannot leave the organization and then self-hosted option is the only choice.

## Conclusion

Everything works the same as before. Vibe is equally capable for my needs, and I don't miss any Claude's feature. If you are in a similar position - happy with the workflow, less happy with where the service comes from - the migration costs you a few minutes at most. Even better, Mistral has a free tier, which is definitely enough to compare, and possibly enough for your daily needs.

