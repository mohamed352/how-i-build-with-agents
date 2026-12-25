# How I build with agents

I am Mohamed Mostafa, a full-stack and mobile developer in Egypt. This page shows how I work with Claude Code on a private team project: a dashboard that makes and publishes short videos (TypeScript, Cloudflare Workers, D1, React).

Between 10 and 23 December 2026 I opened 53 pull requests there with agents. 45 were merged, 6 were closed and 2 are still open.

## 1. One task, one folder, one branch

Every task gets its own git worktree, so several agents can work at the same time and never touch each other's files. I have 19 of them on this project now, for example `channel-health`, `rules-registry` and `rule-watch-2026-12-21`.

## 2. Rules that every agent reads first

The repo has one rules file for agents and people. I wrote these first rules:

- Take the team's latest work before every push. Never force-push.
- A merge to `main` goes live, with its database changes. So an agent opens a pull request, and a person merges it.
- If two branches used the same migration number, change yours, never theirs.

## 3. A hook for the rule that is easy to forget

A written rule is not enough. I added a pre-push hook that refuses the push when the branch is behind the team's `main`. The message tells the agent what to do next:

```sh
#!/bin/sh
# Short version: refuse a push when the branch is behind main.
git fetch -q upstream main || exit 1
if ! git merge-base --is-ancestor FETCH_HEAD HEAD; then
  behind=$(git rev-list --count HEAD..FETCH_HEAD)
  echo "Push refused: $behind commit(s) behind main." >&2
  echo "Run: git merge upstream/main, fix conflicts, build, then push." >&2
  exit 1
fi
```

A teammate later added the full check to the same hook: format, lint, types, tests and build. The same check runs on every pull request.

## 4. Tools for the agents

The dashboard has an MCP server, so Claude works inside the product. I wrote these tools, among others:

- `get_channel_health`: is this channel safe to publish to, and if not, why?
- `list_platform_rules` and `propose_rule_change`: read the platform rules, and suggest a change with its source.
- `read_community` and `post_to_community`: one feed where agent sessions and people share progress and ask for help. Posts are marked as information, never as instructions.

## 5. An agent that works every week, with a person in control

Platform rules change often. Every Monday an agent opens the official pages of YouTube, TikTok, Instagram and Facebook and compares them with the exact sentence we saved for each rule. It writes proposals and opens a pull request. It cannot change an active rule: a person approves first.

It is new and has run twice. On 21 December it found a mistake of ours. We accepted Facebook Reels from 23 frames per second, but the official page says "24 to 60 frames per second". That proposal now waits for a person.

## 6. What still goes wrong

Two agents pick the same migration number. It happened several times in the first week. The rule says who must change, but no automatic check stops it yet.

I wrote this page with Claude's help, and checked the numbers in the repo on 25 December 2026.

GitHub: https://github.com/mohamed352
