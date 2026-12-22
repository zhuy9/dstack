# dstack

Three small skills for coding agents. Use them separately or take a question
from research to a reviewed change.

| Skill | What it does |
| --- | --- |
| [dstack-review](skills/dstack-review/SKILL.md) | Checks a GitHub PR for bugs and unnecessary complexity. Gives you comments to paste. |
| [dstack-develop](skills/dstack-develop/SKILL.md) | Turns a task into small, tested changes and reviews the result. |
| [dstack-research](skills/dstack-research/SKILL.md) | Checks competing explanations against the evidence and recommends a next step. |

## Install

You'll need Node.js for the [skills installer](https://github.com/vercel-labs/skills).
For GitHub work, sign in with [GitHub CLI](https://cli.github.com/).

```sh
npx skills add zhuy9/dstack -g
```

Pick the skills and agents you want. The `-g` flag installs them across projects.
In T3 Code, run **Restart agent session** from the command palette.
See [Using dstack with T3 Code](docs/t3-code.md) for examples of coordinating work across threads.

## Try it

- **Review** — `$dstack-review 123` in the current repo, or use a full PR URL.
  The review stays private. It never posts or changes your checkout.
- **Develop** — `$dstack-develop Fix the duplicate receipt bug. Keep it local.`
  If you want a draft PR, say so and name the base branch.
- **Research** — `$dstack-research Would caching help? Check our logs first.`
  You get a recommendation before anyone changes the code.

These examples use Codex. In Claude Code, use `/dstack-review 123`.
In Gemini CLI, try `Use dstack-review on PR #123`.

## Choose who helps

Your current agent leads. When it can delegate, it can bring in a second
reviewer or split independent research questions across agents.

- `$dstack-review 123 with Gemini as the second reviewer`
- `$dstack-develop Fix the import timeout. Use Claude to implement and Codex to review.`
- `$dstack-review 123 solo`

Keep your usual model choices in your agent's personal instructions.
Override them in the prompt. Cross-provider work depends on your agent.

## Contributing

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
Keep the subject short, like `feat: add a research skill` or `fix(review): flag stale findings`.

Inspired by [pstack](https://github.com/backnotprop/pstack) and [tstack](https://github.com/t3dotgg/tstack).
