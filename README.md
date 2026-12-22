# dstack

A second opinion on your pull request, with a check for code you can leave out.

[**dstack-review**](skills/dstack-review/SKILL.md) checks the actual PR, even if you're
working on another branch. It gives you short comments you can paste into GitHub.
It never posts them or changes your checkout.

## Install

You'll need [GitHub CLI](https://cli.github.com/) signed in with access to the repo
and Node.js for the [skills installer](https://github.com/vercel-labs/skills).

```sh
npx skills add zhuy9/dstack -g --skill dstack-review
```

Pick your agents. The `-g` flag makes the skill available across projects.
In T3 Code, run **Restart agent session** from the command palette.

## Review a PR

Use a number in the current repo or paste a full GitHub PR URL.

- **Codex** — `$dstack-review 123`
- **Claude Code** — `/dstack-review 123`
- **Gemini CLI** — `Use dstack-review on PR #123`

The agent checks for bugs and asks what could be simpler without changing behavior.
It checks existing comments so you don't repeat someone else's feedback.

## Choose a reviewer

Your current agent leads the review. If it can delegate, it asks for a second
independent pass. It tells you when only one pass ran.

- `$dstack-review 123 with Gemini as the second reviewer`
- `$dstack-review 123 solo`

Keep your usual model choices in your agent's personal instructions.
You can override them in the prompt. Cross-provider reviews depend on your agent.

## Contributing

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
Keep the subject short, like `feat: add a research skill` or `fix(review): flag stale findings`.

Inspired by [pstack](https://github.com/backnotprop/pstack) and [tstack](https://github.com/t3dotgg/tstack).
