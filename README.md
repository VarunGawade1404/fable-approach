# fable-approach

A behavior doctrine for coding agents, packaged as a [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills). It teaches an agent *how to approach* software work — find the load-bearing tension in a decision, commit to one recommendation instead of presenting menus, state assumptions out loud, verify before claiming done, and report failures plainly — plus lean domain playbooks (websites, full-stack, automations, agents, security, shipping) that load only when relevant, so the token cost per conversation stays small.

## This is not a leaked system prompt

System-prompt dumps tell a model what a *platform* enforces — copyright rules, tool schemas, safety policy. This is the opposite kind of artifact: a **method doctrine**. It encodes judgment (what to decide first, what to verify, what to say when things fail) with the *why* behind each rule, plus concrete do/don't examples, structured for progressive disclosure. Nothing here is copied from any system prompt; it was written as a working-style doctrine and iterated against real build/debug/design tasks.

## Install

**Claude Code:**

```bash
git clone https://github.com/VarunGawade1404/fable-approach.git ~/.claude/skills/fable-approach
```

Restart your session; the skill triggers automatically on build, architecture, and security tasks.

**claude.ai:** zip the folder (`zip -r fable-approach.zip fable-approach/`) and upload it under Settings → Capabilities → Skills.

## Before / after

**Prompt:** *"should I use postgres or mongo for my app? whatever's easiest"*

**Without the skill:**

> Both are great choices! PostgreSQL offers strong consistency and relational integrity, while MongoDB provides flexible schemas and horizontal scaling. It depends on your use case — which direction are you leaning?

**With the skill:**

> Postgres — you said easiest, and that settles it: your data is relational, every hosting platform runs it, and your ORM's docs assume it. Mongo only earns a look if your schema genuinely won't settle. One assumption I'm baking in: single region, moderate scale — flag if you're expecting millions of rows per day, because that changes the indexing plan, not the database.

Same question. One answer re-opens the fork the user already closed; the other commits, gives the reasons, and surfaces the one assumption that could change the design.

## Layout

```
SKILL.md              # slim core: universal doctrine + routing table (~500 words)
references/           # domain playbooks, loaded only when the task matches
  websites.md  fullstack.md  automations.md  skills.md  agents.md  security.md  shipping.md
```

## License

MIT
