# AGENTS.md — my-ci-hub

Central reusable GitHub Actions workflow hub (`jgroves7/my-ci-hub`) consumed by Jon Groves' portfolio repositories (pinned by full 40-character commit SHA).

## Phase 1 Hermes 3-Agent Structure

| Agent | Role | Primary Model | Scope & Permissions |
| --- | --- | --- | --- |
| **Alfred** | Director | Gemini (`google/gemini-3.8-flash`) | Triage, GitHub Master Board (`https://github.com/users/jgroves7/projects/2`) coordination, release tagging coordination. |
| **Atlas** | Architect | Claude Opus (`anthropic/claude-opus-4.8`) | Reusable workflow security/permissions review, CI architecture, PR reviews (**strictly read-only on code**). |
| **Forge** | Engineer | GPT (`openai/gpt-5.5`) | Implementing workflow updates & fixtures, opening PRs (**never merges PRs**, never pushes to `main`). |

### Human Merge Authority
- Only `jgroves7` may merge PRs into `main` or publish new semver tags (`v1.x.y`).

## Mandatory Workflow
1. Branch off `main` (`feat/...`, `fix/...`, `chore/...`).
2. Add or update fixture coverage (`fixture/`, `fixture-rust/`, `fixture-node/`) so `Self-Test Hub` validates every reusable workflow change.
3. Open a PR linked to the tracking issue and wait for **`ci-green`** (max 2 auto-fix retries by Forge before escalating).
4. **Atlas** reviews workflow permissions (least-privilege `permissions:` and `env:`-passed inputs to prevent expression injection).
5. Move card on **Master Board** (`Project #2`) to **"Ready to Merge"** for manual merge and tag release.
