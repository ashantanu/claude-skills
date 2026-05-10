# claude-skills

A growing collection of [Claude Code](https://claude.com/claude-code) skills and subagents I've built and use across my own projects. Each one is a self-contained reference that teaches Claude how to apply a specific technique, playbook, or persona.

## What's a skill?

A skill is a markdown file with YAML frontmatter that gets loaded into Claude's context when its trigger conditions match. See the [Anthropic docs](https://docs.claude.com/en/docs/claude-code/skills) for the full format.

## Install a skill

Drop any folder under `skills/` into your personal Claude Code skills directory:

```bash
# Per-skill
cp -r skills/<skill-name> ~/.claude/skills/

# Or clone and symlink the whole collection
git clone https://github.com/ashantanu/claude-skills.git
ln -s "$PWD/claude-skills/skills/<skill-name>" ~/.claude/skills/<skill-name>
```

Restart Claude Code. The skill activates automatically when its description matches what you're working on.

## Skills

| Skill | What it's for |
|-------|---------------|
| [migrating-replit-to-vercel-supabase](skills/migrating-replit-to-vercel-supabase/SKILL.md) | Playbook for moving a Replit-origin Express + Vite + Drizzle app onto Vercel hosting with Supabase Postgres. Covers the 9 footguns I hit on the real migration. |

## Subagents

| Bundle | What it's for |
|--------|---------------|
| [agents/indie-hackers](agents/indie-hackers/README.md) | 10 indie hacker personas (Pieter Levels, Marc Lou, Yasser Elsaid, Tony Dinh, Danny Postma, Arvid Kahl, Tibo, Daniel Vassallo, Damon Chen, John Rush) you can ask for feedback on product ideas. Personas can consult each other via peer-to-peer agent calls. Includes an `ih-refresher` meta-agent that updates each persona's "Current focus" with recent activity. |

Install subagents by symlinking the bundle folder:

```bash
ln -s "$PWD/agents/indie-hackers" ~/.claude/agents/indie-hackers
```

## Layout

```
skills/
  <skill-name>/
    SKILL.md          # frontmatter + content (required)
    <supporting>.*    # optional: code templates, reference docs

agents/
  <bundle-name>/
    README.md         # what's in the bundle, install, usage
    <agent-name>.md   # subagent: frontmatter + persona/instructions
```

Skill names are kebab-case, verb-first where possible (`migrating-…`, `debugging-…`). Subagent files are kebab-case with a bundle prefix (`ih-` for indie-hackers).

## More from me

[ashantanu.com](https://ashantanu.com) — personal site with my other projects.
