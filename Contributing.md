# Contributing

Contributions are welcome. Everything you need is in the repository:

- **[AGENTS.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/main/AGENTS.md):** how the fork is built, tested and merged, and the rules that came from bugs it
  already shipped. Coding agents (Claude Code, Codex, Copilot, Cursor) read it automatically.
- **[CONTRIBUTING.md](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/blob/main/CONTRIBUTING.md):** formatting and code style.
- **[.claude/skills](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass/tree/main/.claude/skills):** deeper rules per area (GPU lifetime, Neural Rendering pipeline,
  native path, API parity), in plain Markdown.

## The short version

1. Branch from and target the current `release/X.Y.Z` branch, not `main`. CI and repository setup go to `main`.
2. One feature or fix per pull request.
3. Fill in the pull request template honestly: what you tested, on which API and GPU, or "not game-run".
4. Every pull request runs a format check, a full Release x64 build (the DLLs are kept for 14 days so testers can try it)
   and the host tests.
5. Claude Code users can run the read-only reviewer agent on their branch first: "use the optiscaler-reviewer agent on my
   branch against origin/release/X.Y.Z".

Never commit NVIDIA, Intel or AMD binaries, or anything derived from their non-public files.
