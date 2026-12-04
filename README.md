# skills-navigator
Skills are reusable capabilities for AI agents. Install them with a single command to enhance your agents with access to procedural knowledge.

## Curated upstream skill packages

These entries link to independently maintained projects, not vendored copies. Installation is optional and should be performed in the target project after reviewing the upstream source. Commands below were checked against upstream READMEs on 2026-12-04; compatibility is upstream-reported, not locally tested.

| Package | Category | Purpose | Agent support (examples) |
| --- | --- | --- | --- |
| [Hallmark](https://github.com/Nutlope/hallmark) | UI design | Design guidance and visual quality checks | Claude Code, Codex, Cursor, OpenCode |
| [Anatomy](https://github.com/wheresryan22/anatomy) | Visualization | Interactive isometric technical illustrations | Claude Code, Codex, OpenCode |
| [ECC](https://github.com/affaan-m/ECC) | Agent engineering | Planning, testing, review, memory and agent configuration | Claude Code, Codex; adapters vary |
| [Impeccable](https://github.com/pbakaus/impeccable) | UX quality | Design critique, polish and automated UI checks | Claude Code, Codex, Cursor, Copilot |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Code simplicity | Reuse existing functionality and minimize unnecessary code | Claude Code, Codex; other adapters |
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | Software engineering | Requirements, debugging, TDD and review workflows | Claude Code, Codex, Copilot |
| [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | Security | Multi-phase security review and verified findings | Skills CLI-compatible agents; check upstream requirements |

### Installation reference

Run only the command for the package you want. Prefer project scope where supported.

**Hallmark**
```sh
npx skills add nutlope/hallmark
```
Node 18+; rendered checks have additional browser dependencies.

**Anatomy**
```sh
npx skills add wheresryan22/anatomy
```

**ECC**
```sh
npx ecc-universal@2.2.3 install --guided
```
Review the upstream platform support matrix and selected hook profile.

**Impeccable**
```sh
npx impeccable install
```
Review optional hooks and select project scope.

**Ponytail (Codex)**
```sh
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```
For Claude Code and other agents, see the upstream INSTALL.md. Review lifecycle hooks before trusting them.

**Matt Pocock Skills (Codex)**
```sh
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```
Claude Code alternative: `claude plugin install mattpocock-skills@claude-plugins-official`. Run the upstream setup skill for each project. Do not install duplicate plugin and copied-skill versions.

**Cloudflare Security Audit**
```sh
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
```

## Suggested adoption order

1. Hallmark or Impeccable for website design (start with one).
2. Anatomy for educational and architecture illustrations.
3. Matt Pocock Skills for engineering workflows.
4. Ponytail for code simplicity.
5. Cloudflare Security Audit for authorized security reviews.
6. ECC for broader agent configuration after evaluating overlap with the other packages.

## Safety and maintenance

- Review SKILL.md, scripts, dependencies, hooks, permissions and license before installation.
- Use a sandbox or disposable project for initial evaluation; avoid production credentials.
- Pin reviewed versions or commits where supported and review updates before adopting them.
- Do not automatically enable hooks or run installers from this catalog.
- Upstream links and commands are documentation, not a guarantee of safety or compatibility.
- Keep upstream attribution and follow each project's license if redistributing files.
