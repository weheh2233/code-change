# Code Change

**Your AI knows how to write code. Teach it when not to.**

English · [简体中文](README.zh-CN.md) · [Read the skill](SKILL.md)

You ask for one field on an order. The pull request gives you a second way to calculate a refund.

**Code Change** is a lightweight skill for AI coding agents working in existing codebases. It asks the agent to look for the code that already owns a decision before writing another version of it.

## Install

```sh
npx skills add weheh2233/code-change
```

Or copy [SKILL.md](SKILL.md) into a `code-change/` folder in your agent's skills directory. The skill is plain Markdown. No hooks, scripts, or runtime dependencies.

Try it on your next change:

> Use code-change to add `netPaid` to the order details API. Show me the diff, what you tested, and what you couldn't verify.

## One field, two sources of truth

The receipt already uses `payments.netPaid(order)`. Now the order details API needs the same number.

```diff
  return {
    id: order.id,
-   netPaid: order.captured - order.refunded,
+   netPaid: payments.netPaid(order),
  };
```

Both lines can pass today's tests. When the team changes how pending refunds count, only one version picks up the fix automatically.

## A shorter diff can still be wrong

The user service throws `UserNotFound`, and the application's error handler maps it to HTTP 404. A fallback in the route can turn a database outage into a missing user:

```diff
- const user = await users.getById(id).catch(() => null);
- if (!user) return res.sendStatus(404);
+ const user = await users.getById(id);
  return res.json(user);
```

Let the existing handler distinguish the two failures. If this layer can actually recover, keep the catch.

*Both examples illustrate review decisions, not measured model outputs.*

## What the skill asks

| Before adding... | Ask... |
| --- | --- |
| A helper | Who already owns this behavior? |
| Another validation check | Which boundary guarantees this input? |
| A factory or strategy | What varies in the code today? |
| A retry | What happens if the first attempt already succeeded? |
| A default value | Is it a valid business value, or does it hide missing configuration? |

The goal is a change a teammate can follow, not the lowest line count. A regression test, a necessary guard, or a clear error can be worth every extra line.

[Read the full skill](SKILL.md) · [MIT License](LICENSE)
