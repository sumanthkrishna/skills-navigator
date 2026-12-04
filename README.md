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

| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Marketing | SEO, copywriting, conversion and analytics | Claude Code, Codex, Cursor, Windsurf |
| [Humanizer](https://github.com/blader/humanizer) | Writing | Improve natural prose while preserving meaning | Claude Code, Codex, Skills CLI-compatible agents |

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

**Marketing Skills**
```sh
npx skills add coreyhaines31/marketingskills
```
For selective installation: `npx skills add coreyhaines31/marketingskills --skill seo-audit copywriting`.

**Humanizer (Codex, project scope)**
```sh
npx skills add blader/humanizer --agent codex
```
For Claude Code, select `--agent claude-code` instead. Review edits for factual accuracy; this is not an AI-detector bypass tool.

## Individual skill index

These are capabilities within the packages above, not additional packages to install twice. Invocation syntax varies by agent.

| Skill | Upstream source | Purpose |
| --- | --- | --- |
| grill-me | [Matt Pocock](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) | Challenge assumptions and resolve design decisions |
| tdd | [Matt Pocock](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md) | Red-green-refactor development |
| code-review | [Matt Pocock](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) | Review implementation against standards and specification |
| seo-audit | [Marketing Skills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit) | Diagnose SEO problems |
| copywriting | [Marketing Skills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting) | Improve website and landing-page copy |
| humanizer | [Humanizer](https://github.com/blader/humanizer) | Edit unnatural prose for human readers |

ECC also offers overlapping engineering capabilities. Choose one workflow where possible.

## AI SDLC lifecycle map

| Stage | Suggested packages or skills |
| --- | --- |
| Discovery and requirements | grill-me, Matt Pocock Skills |
| Architecture and design | Hallmark, Anatomy, Impeccable |
| Implementation | Ponytail, ECC |
| Testing | tdd, ECC |
| Review and governance | code-review, Cloudflare Security Audit |
| Content and launch | copywriting, humanizer, seo-audit |
| Growth and optimization | Marketing Skills (analytics, conversion, AI SEO) |

## Deferred candidates

- apple-design: exact upstream identity not verified; overlaps existing design packages.
- lemo-opuscar: upstream identified; see expanded catalog below.

## Suggested adoption order

1. Hallmark or Impeccable for website design (start with one).
2. Anatomy for educational and architecture illustrations.
3. Matt Pocock Skills for engineering workflows.
4. Ponytail for code simplicity.
5. Cloudflare Security Audit for authorized security reviews.
6. ECC for broader agent configuration after evaluating overlap with the other packages.
7. Marketing Skills for SEO and launch readiness.
8. Humanizer for editorial review.

## Safety and maintenance

- Review SKILL.md, scripts, dependencies, hooks, permissions and license before installation.
- Use a sandbox or disposable project for initial evaluation; avoid production credentials.
- Pin reviewed versions or commits where supported and review updates before adopting them.
- Do not automatically enable hooks or run installers from this catalog.
- Upstream links and commands are documentation, not a guarantee of safety or compatibility.
- Keep upstream attribution and follow each project's license if redistributing files.

## Expanded agent ecosystem catalog

Source repositories below were checked for README availability. Use upstream installation documentation; these integrations are not installed or tested. The screenshot's free label does not guarantee free model usage, hosting or third-party services.

| Entry | Type | Purpose | Setup |
| --- | --- | --- | --- |
| [Playwright](https://github.com/microsoft/playwright-mcp) | MCP | Browser automation and end-to-end checks | [Upstream README](https://github.com/microsoft/playwright-mcp#readme) |
| [Unslop](https://github.com/heydamir/unslop) | Skill | UI critique and redesign | [Upstream README](https://github.com/heydamir/unslop#readme) |
| [Elephant-Goldfish](https://github.com/google/elephant-goldfish-model) | Plugin | Specification drafting and independent review | [Upstream README](https://github.com/google/elephant-goldfish-model#readme) |
| [Superpowers](https://github.com/obra/superpowers) | Skill suite | Planning, testing and debugging | [Upstream README](https://github.com/obra/superpowers#readme) |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Skill suite | Design-system guidance | [Upstream README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill#readme) |
| [gstack](https://github.com/garrytan/gstack) | Skill suite | Engineering review and delivery workflows | [Upstream README](https://github.com/garrytan/gstack#readme) |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Plugin | Concise agent output | [Upstream README](https://github.com/JuliusBrussee/caveman#readme) |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | Integration | Web research integrations | [Upstream README](https://github.com/Panniantong/Agent-Reach#readme) |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Infrastructure | Context compression | [Upstream README](https://github.com/headroomlabs-ai/headroom#readme) |
| [Context7](https://github.com/upstash/context7) | MCP | Library documentation retrieval | [Upstream README](https://github.com/upstash/context7#readme) |
| [Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp) | MCP | Browser inspection and debugging | [Upstream README](https://github.com/ChromeDevTools/chrome-devtools-mcp#readme) |
| [agents](https://github.com/wshobson/agents) | Plugin suite | Specialized agents and workflows | [Upstream README](https://github.com/wshobson/agents#readme) |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scanner | Security checks for agent skills | [Upstream README](https://github.com/NVIDIA/SkillSpector#readme) |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Skill/plugin | Code-based film creation | [Upstream README](https://github.com/lemomo-ai/lemo-opuscar#readme) |
| [Claude official plugins](https://github.com/anthropics/claude-plugins-official) | Marketplace | Official plugin discovery | [Upstream README](https://github.com/anthropics/claude-plugins-official#readme) |

### Official plugin candidates

Frontend Design, Code Review, Security Guidance and Hookify are grouped under the official Claude plugin marketplace; confirm availability and exact plugin identifiers there before installation. Code Review is also indexed under Matt Pocock Skills; avoid duplicate workflows.

### Already cataloged

Humanizer, Matt Pocock Skills, Ponytail and Marketing Skills are already listed above.

### Infrastructure candidates requiring further validation

- [OmniRoute](https://github.com/cheaper-inference/OmniRoute): candidate model-routing infrastructure; exact screenshot match and configuration not confirmed.
- [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi): candidate repository; exact screenshot match, provider terms and data handling not confirmed.
- Claude Code Setup: generic label; exact plugin identity not confirmed. Consult the official marketplace rather than installing an unknown package.

### Evaluation priorities

Start with SkillSpector before adopting third-party skills, then Playwright, Context7 and Chrome DevTools for browser testing and documentation. Evaluate Superpowers, gstack and Elephant-Goldfish separately to avoid overlapping orchestration. Review network access, credentials, browser profiles, hooks and data retention before enabling integrations. Never route confidential or employer data through unapproved services.

## Data Acquisition Agent Toolkit

[12 original agent skills](skills/data-acquisition/README.md) covering compliant discovery, APIs, bulk downloads, browser scraping, repository harvesting, PDF/OCR extraction, incremental crawling, deduplication, validation and Markdown conversion. These are procedural skills, not installed or tested executables.
