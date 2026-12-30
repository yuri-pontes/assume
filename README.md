# assume

A skill for Claude Code that takes a request and carries it through to a verified delivery.

You type `/assume` and the task. The agent settles what counts as done and how to check it before it starts, makes the small reversible decisions on its own, tests the result and comes back with one short report.

## When to use it

Use it when you know the result you want and would rather not approve every step.

```
/assume the contact form stopped sending emails, find out why and fix it
```

Type `/assume` alone and it picks up the open task in the conversation, if it's clear which one that is.

It only runs when you call it by name.

## What it won't do

It doesn't get any extra permissions. Sending messages, publishing, spending money, deleting data and making commitments still need your approval, unless you already gave it. If you ask for a diagnosis, you get a diagnosis, with no changes applied.

When a decision is yours, it asks one short question with a recommendation and keeps working on whatever doesn't depend on the answer.

## Install

For all your projects:

```bash
git clone https://github.com/yuri-pontes/assume.git ~/.claude/skills/assume
```

For a single project, run this from its root:

```bash
git clone https://github.com/yuri-pontes/assume.git .claude/skills/assume
```

It also answers to `$assume`, for agents that call skills that way.

The whole skill is [SKILL.md](SKILL.md), one page of plain text. It's written in Brazilian Portuguese, because that's the language I work in.

## License

[MIT](LICENSE)
