<p align="center">
  <a href="https://sefra.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/lockup-white.svg">
      <img src=".github/assets/lockup-black.svg" alt="Sefra" height="48">
    </picture>
  </a>
</p>

<h1 align="center">Sefra skills</h1>

<p align="center">
  Skills for coding agents that install, configure and troubleshoot <a href="https://sefra.io">Sefra</a>, and hand every write to a person.
</p>

<p align="center">
  <a href="https://sefra.io">Website</a> ·
  <a href="https://docs.sefra.io/">Documentation</a> ·
  <a href="https://sefra.io/blog">Blog</a> ·
  <a href="https://incidents.sefra.io">Incident register</a> ·
  <a href="https://www.linkedin.com/company/sefragate/">LinkedIn</a> ·
  <a href="https://www.youtube.com/@SefraGovernance">YouTube</a> ·
  <a href="https://docs.sefra.io/get-started/quickstart/">Try it free for 30 days</a>
</p>

**These files are a copy.** They are the skills and the `AGENTS.md` that `sefra kit` writes into the deployment kit of **Sefra 0.3.0** (tag `v0.3.0`), copied here unchanged when that release was published. They are written and tested with the product, and never edited in this repository. Each release has its tag; the default branch is the latest release.

If you have the kit, use its own copy: it is already in the directory you unpacked the kit into, and it always matches the release you run. Take the files from here when your agent works somewhere else, such as the repository where you keep your bundles.

## What is here

| Path | For |
|---|---|
| `skills/sefra-install-upgrade/` | Installing the kit, checking it with `sefra doctor`, preparing an upgrade |
| `skills/sefra-write-bundle/` | Writing or changing intents and rules, and testing them with `sefra bundle test` |
| `skills/sefra-troubleshoot/` | Why a call was refused or an execution waits, and an unhealthy deployment |
| `skills/sefra-adopt-recipe/` | Adopting a pack from [sefra-recipes](https://github.com/sefragovernance/sefra-recipes) |
| `AGENTS.md` | What Sefra is, where the skills are, the token to give an agent, the limits |

Every skill ends with the same section, **Limits**: the agent reads, diagnoses, drafts and tests, and hands every write (approving, kill switches, interventions, activating a bundle, an upgrade) to a person as a printed command. Give it a `sefra_viewer` token, so that the rule holds even where a skill is skipped.

## Install them

Check out the tag of the Sefra release you run: the commands, flags and links in each skill are that release's.

```sh
git clone --depth 1 --branch v0.3.0 https://github.com/sefragovernance/sefra-skills.git
mkdir -p .agents/skills .claude/skills
cp -R sefra-skills/skills/. .agents/skills/    # Codex and OpenCode
cp -R sefra-skills/skills/. .claude/skills/    # Claude Code and OpenCode
```

[Working with AI coding agents](https://docs.sefra.io/0.3/get-started/coding-agents/) explains what to give an agent and how each agent finds the skills.

## Report a problem

A skill that names a wrong command, a dead link or a step that does not work: open an [issue](https://github.com/sefragovernance/sefra-skills/issues) with the release and the skill. The fix is made in the product and reaches this repository with the next release; pull requests here cannot be merged, because the files are a copy. A security problem goes to security@sefra.io instead.

## Licence

The skills and `AGENTS.md` are under the [Apache License 2.0](LICENSE). Sefra itself is not: running it is under its own terms.

## More from Sefra

- [Sefra recipes](https://github.com/sefragovernance/sefra-recipes): ready-made bundles that govern how AI agents write to Stripe, GitHub and Jira, under Apache-2.0
- [Agent write-safety checklist](https://github.com/sefragovernance/agent-write-checklist): what to require before an AI agent writes to a system of record, under CC BY 4.0
- [Agent Incident Register](https://github.com/sefragovernance/agent-incidents): public incidents of AI agents changing real systems, sourced and graded, under CC BY 4.0
- [All our repositories](https://github.com/sefragovernance)

[Website](https://sefra.io) · [Documentation](https://docs.sefra.io/) · [Blog](https://sefra.io/blog) · [Incident register](https://incidents.sefra.io) · [LinkedIn](https://www.linkedin.com/company/sefragate/) · [YouTube](https://www.youtube.com/@SefraGovernance) · [Try it free for 30 days](https://docs.sefra.io/get-started/quickstart/)
