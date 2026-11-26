# Personal Codex setup

Skills, shared `AGENTS.md` instructions, CLI setup and MCP configuration synced through [Brownsey/skills](https://github.com/Brownsey/skills).

## Fresh Windows device

Give an agent this request:

> Set up `https://github.com/Brownsey/skills.git` using its README. Reuse a clean clone with the matching `origin`, or clone it into a permanent user-owned folder. Preserve local edits and conflicting skill directories. Install the skills and shared instructions, check the listed CLI tools, configure Vercel MCP, and ask me for browser consent when required. Verify the links, effective personal `AGENTS.md`, Git remote and repository status. Report the installed paths and anything that still needs my action.

Manual setup:

```powershell
git clone https://github.com/Brownsey/skills.git
cd skills
.\setup\install.ps1 -IncludeGlobalInstructions
.\setup\check-tools.ps1
```

The installer supports Windows PowerShell 5.1 and PowerShell 7. It links every skill from `skills/` and `third-party/skills/` into `$env:USERPROFILE\.agents\skills`. Use `-SkillsDirectory <verified-path>` only when the device uses a different Codex skill directory. Keep the clone in place because the installed links point into it.

`-IncludeGlobalInstructions` updates the marked Brownsey/skills block in `$env:CODEX_HOME\AGENTS.md`, or `$env:USERPROFILE\.codex\AGENTS.md` when `CODEX_HOME` is unset. Existing content is preserved and changed files are backed up. The installer stops instead of replacing conflicting links, duplicate skill names or malformed instruction markers.

Complete device-local setup as needed:

```powershell
gh auth status
codex mcp get vercel
codex mcp list
```

Optional: to allow up to 25 Luna readers in each task, add this to the existing `[agents]` table in `$env:USERPROFILE\.codex\config.toml` on every device, then restart Codex. This is a capacity limit, not a target; the efficiency defaults permit only Luna research subagents:

```toml
[agents]
max_concurrent_threads_per_session = 25
```

Follow [CLI setup](cli/README.md) and [MCP setup](mcp/README.md) for missing tools or authentication. Credentials and OAuth consent are not stored in this repository. Restart Codex and test `personal-skill-library` in a fresh task after adding a skill or refreshing the catalogue.

## Sync devices

Before work:

```powershell
git status
git pull --ff-only
.\setup\install.ps1 -IncludeGlobalInstructions
```

Preserve local edits if the pull cannot fast-forward. Do not reset or force-push to resolve device divergence.

After work:

```powershell
git diff
git add <intended-files>
git diff --cached
git commit -m "<conventional-commit>"
git push
```

Existing skill edits are visible through their links immediately. Run the installer again for new or relocated skills and changed global instructions.

## Repository layout

| Path | Contents |
| --- | --- |
| `skills/` | Original personal skills |
| `third-party/skills/` | Unchanged upstream skills |
| `third-party/sources.json` | Upstream URLs, revisions and licences |
| `third-party/licenses/` | Upstream root licence notices |
| `global/AGENTS.md` | Shared personal instructions |
| `setup/install.ps1` | Skill and global-instruction installer |
| `setup/check-tools.ps1` | CLI availability check |
| `cli/` | CLI manifest, setup and utilities |
| `mcp/` | Portable MCP definitions and setup |

Original skills:

- [`efficiency-implementation`](skills/efficiency-implementation/SKILL.md) — default development overlay: all Sol 6.1 code work in the main chat; only Luna research readers use subagents
- [`fullstack-delivery`](skills/fullstack-delivery/SKILL.md) — profiles, contracts, delivery workflow and [launch prompt](skills/fullstack-delivery/references/launch-prompt.md); efficiency defaults override its worker dispatch
- [`fullstack-efficient`](skills/fullstack-efficient/SKILL.md) — token-first context policy with main-chat Sol implementation and Luna-only reader delegation
- [`independent-validation`](skills/independent-validation/SKILL.md) — risk-based checks and review evidence, with an explicit main-chat exception for efficiency mode
- [`tokenomics-audit`](skills/tokenomics-audit/SKILL.md) — explicit or scheduled audits of measured usage, structural waste, rework, and cost per accepted outcome
- [`hexagonal-architecture`](skills/hexagonal-architecture/SKILL.md)
- [`personal-skill-library`](skills/personal-skill-library/SKILL.md)
- [`python-quality`](skills/python-quality/SKILL.md)
- [`defensive-security-audit`](skills/defensive-security-audit/SKILL.md) for pre-release website checks, including [AI and LLM controls](skills/defensive-security-audit/references/AI-AND-LLM.md) and [website and infrastructure controls](skills/defensive-security-audit/references/website-controls.md).

The defensive audit uses coverage planning and evidence-based reporting adapted from [Cloudflare’s security audit skill](https://github.com/cloudflare/security-audit-skill/tree/c1c8a8c1471069fb0e188eeaff69b8e8db6564a8/skills/security-audit).

Archify creates validated, interactive architecture, workflow, sequence, data-flow and lifecycle diagrams from repository evidence or system descriptions. Shared instructions route architecture requests through it while preserving `hexagonal-architecture` for applicable code-boundary decisions.

Shared instructions load `efficiency-implementation` by default across development tasks. `gpt-6.1-sol` performs all planning, architecture, implementation, check execution, validation, and review in the main chat. Only `gpt-6-luna` readers may be subagents; they report sources and uncertainty without editing or running checks. This policy supersedes base worker dispatch and default independent-agent gates while preserving risk-specific evidence. Review is self-review, never claimed independent. A separately mandated independent sign-off is reported as missing rather than bypassing the no-agent policy.

Skill instructions route work; they cannot change the running model. On each device, set `model = "gpt-6.1-sol"` at the top level of the local Codex `config.toml`. Set `default_subagent_model = "gpt-6-luna"` inside its existing `[agents]` table, and still explicitly select Luna for reader packets. The fallback does not authorize code delegation. Preserve other settings and explicit project or task overrides. The skill installer does not edit model configuration.

## Upstream skill sources

Exact revisions and licences are recorded in [third-party/sources.json](third-party/sources.json).

| Skill | Source |
| --- | --- |
| Archify | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| Animate | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| Frontend Design | [anthropics/skills](https://github.com/anthropics/skills) |
| Caveman, Ultracave, Megacave | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| Vercel React Best Practices, Web Design Guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| Vercel CLI | [vercel/vercel](https://github.com/vercel/vercel) |
| Test-Driven Development, Verification Before Completion, Requesting Code Review | [obra/superpowers](https://github.com/obra/superpowers) |
| Playwright Best Practices | [currents-dev/playwright-best-practices-skill](https://github.com/currents-dev/playwright-best-practices-skill) |

## Add or update a skill

Use `skill-creator` for original skills. Store them in `skills/<name>/SKILL.md`, use relative resource paths, validate them, then rerun the installer.

Keep imported skills unchanged in `third-party/skills/<name>/`. Record their exact source revision in `third-party/sources.json` and preserve the upstream root licence in `third-party/licenses/`.

Keep application-specific commands in the application repository. Do not commit credentials, caches, local Codex configuration or session history.

## CLI and MCP

`setup/install.ps1` does not install programs or apply MCP configuration. Use [cli/README.md](cli/README.md), [cli/tools.json](cli/tools.json), [mcp/README.md](mcp/README.md) and [mcp/servers.toml](mcp/servers.toml) on each device.

The Supabase workflow uses hosted projects and remote migrations. Docker and the local Supabase stack are excluded unless explicitly requested.
