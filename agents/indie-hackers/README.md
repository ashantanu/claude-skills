# Indie Hackers Personas

Ten high-signal indie hacker personas as Claude Code subagents, plus a refresher meta-agent. Designed for getting feedback on product ideas, gut-checking decisions, and consulting "the panel" via peer-to-peer agent calls.

## Roster

| Subagent | Person | Best for |
|---|---|---|
| `ih-levels` | Pieter Levels (@levelsio) | Solo bootstrapping, AI image products, ship-ugly-fast, anti-VC, "vibe coding" |
| `ih-marc-lou` | Marc Lou (@marc_louvion) | Daily shipping, boilerplate-driven dev, lifetime deals, landing-page roasts |
| `ih-yasser` | Yasser Elsaid (@YasserElsaid_) | AI SaaS scaling, bootstrapped to $8M+ ARR, self-serve B2B, "act bigger than you are" |
| `ih-tony-dinh` | Tony Dinh (@tdinh_me) | Sustainable solo, product polish, BYO-key pricing, platform de-risking |
| `ih-danny-postma` | Danny Postma (@dannypostmaa) | Vertical AI, riding model release waves, programmatic SEO, one-time payments |
| `ih-arvid-kahl` | Arvid Kahl (@arvidkahl) | Audience-first founding, embedded entrepreneurship, calm sustainable business |
| `ih-tibo` | Tibo Louis-Lucas (@tibo_maker) | Distribution-first SaaS, audience-as-infrastructure, studio model, X growth |
| `ih-vassallo` | Daniel Vassallo (@dvassallo) | Portfolio of small bets, optionality, when NOT to scale, risk framing |
| `ih-damon-chen` | Damon Chen (@damengchen) | Traditional SaaS that compounds, premium domains, viral product loops, AI-as-feature |
| `ih-john-rush` | John Rush (@johnrushx) | Portfolio of micro-SaaS, programmatic SEO at scale, AI agents replacing employees |
| `ih-refresher` | (meta-agent) | Refreshes the "Current focus" section of any persona with recent activity |

## Install

Symlink this folder into your global Claude Code agents directory:

```bash
ln -s /path/to/claude-skills/agents/indie-hackers ~/.claude/agents/indie-hackers
```

After this, all 11 subagents are globally invokable from any project. Verify with `/agents` — you should see `ih-levels`, `ih-marc-lou`, etc.

## Usage

**Single-persona feedback:**
```
use ih-levels to give me feedback on this idea: <pitch>
ask ih-marc-lou to roast my landing page at <url>
```

**Refresh recent activity:**
```
use ih-refresher to update levels
use ih-refresher to update all
```

**Inter-persona consultation (automatic):**
Each persona has the `Agent` tool and a curated peer map. When a question lands outside their core lane, they may invoke a peer subagent and synthesize that input into their reply. You'll see one coherent response from the persona you asked, not a verbatim panel discussion.

## Voice / philosophy spectrum

A rough map for picking who to ask:

```
HIGH-URGENCY                          ←——— philosophy ———→                       SLOW & DELIBERATE
ih-marc-lou ─ ih-john-rush ─ ih-levels ─ ih-tibo ─ ih-danny-postma ─ ih-yasser ─ ih-damon-chen ─ ih-tony-dinh ─ ih-vassallo ─ ih-arvid-kahl

PORTFOLIO BUILDERS                                                           DEEP-FOCUS OPERATORS
ih-john-rush ─ ih-marc-lou ─ ih-tibo ─ ih-vassallo ─ ih-danny-postma ─ ih-levels ─ ih-damon-chen ─ ih-yasser ─ ih-tony-dinh ─ ih-arvid-kahl
```

When you want **multi-perspective feedback**, ask one persona and let them consult peers. Or ask the same question to 2–3 deliberately opposite personas (e.g. `ih-marc-lou` for urgency + `ih-vassallo` for risk framing) and synthesize yourself.

## Schema

Each persona file has a stable identity (Voice, Core philosophy, Hot takes, How they give feedback, Peers to consult) and one updateable section: **Current focus**. Only `ih-refresher` touches Current focus — the rest is durable.

If you want to add an 11th persona, copy any `ih-*.md` as a template, swap content, add reverse references in 2–3 peer maps, and you're done. No other registration step.
