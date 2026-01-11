The purpose of this project is to build a CLI to assist me in AI-enhanced software engineering.

I'd like it to lean heavily on following tools:
- git worktrees
- devcontainers
- AI coding agents such as Claude Code, Gemini CLI and Open AI Codex (must be interchangeable)

The primary goals are:
- go from issue to isolated environment to prompt as fast as possible
- isolated environment means that we have relative safety from the AI coding agent doing the wrong thing
- parallelism; we want to spin up many agents at once; this will always happen in different terminal tabs though, so we do not need to build any kind of switching into the tool
- organization; we should be able to tell what's being worked on, what the status is, and when worktrees or branches are dead or done and can be pruned

Notes
- I develop exclusively on Mac OS
- I'd like this to be built with Rust
- The CLI should be extensible as we may add functionality later
