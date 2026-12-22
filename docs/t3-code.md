# Using dstack with T3 Code

Pick one thread as your coordinator. Paste these prompts there.

- Use a **separate thread** for work you'll want to revisit.
- Use a **subagent** for a quick check that reports back to the coordinator.

## Review multiple PRs

```text
List open PRs in this repo awaiting my review. Wait for me to choose.
For each PR I pick, reuse its review thread or open a new T3 thread.
Run dstack-review in each one. When the reviews finish, summarize
the findings here and link to each thread.
```

Each review asks for a second reviewer by default. Start with two or three PRs.
To catch up later, ask `Check the review threads and summarize what's finished.`

## Develop in a separate worktree

```text
Open a new T3 worktree thread from main.
Use dstack-develop there to fix the duplicate receipt bug.
Keep changes local.
```

Uncommitted changes in your current checkout won't carry over.

## Run parallel research

```text
Use dstack-research to investigate why our API is slow.
Suggest up to three independent studies and wait for me to choose.
Start a separate T3 thread for each study I pick.
Compare the findings here and recommend a next step.
```
