# ci-workflows

<!-- agent-infra:shared:start -->
## Zentrale Agent-Regeln (agent-infra)

Verwalteter Block aus [fits-ki/agent-infra](https://github.com/fits-ki/agent-infra) (`rollout/agents-shared.md`).
**Nicht von Hand aendern** — Aenderungen nur in agent-infra, dann `scripts/rollout-agents.sh`.
Details: `~/.agents/rules/tickets-defaults.md`.

| | |
| --- | --- |
| GitHub | `fits-ki/ci-workflows` |
| Ticket-ID | `#<nr>` im Repo (repoübergreifend `fits-ki/ci-workflows#<nr>`) |
| Board | Paseo-Kanban (`paseo-workflow`, Labels `status:*` / `priority:*`) |

### Tickets (GitHub Issues + Paseo)

**GitHub Issues** ist das einzige relevante Ticketsystem für Quellcode-Änderungen (inkl. GlitchTip-Fehler); das Kanban-Board läuft direkt in **Paseo** (`paseo-workflow`). GitHub Projects („Tickets“) und Linear werden nicht verwendet; **It's a Plan** (`https://tickets.feigel.org`) bleibt ausschließlich für den **Kundensupport** bestehen.

1. **GitHub Issues sind fuehrend.** Ticket = Issue im Repo `fits-ki/ci-workflows`. Anlegen, kommentieren, schliessen mit `gh issue …`. Fehlt `gh` oder der Token-Scope `repo`: abbrechen und melden.
2. **Status & Priorität über Paseo-Kanban-Labels (keine GitHub Projects).** Labels `status:backlog`, `status:todo`, `status:in-progress`, `status:in-review`, `status:done` sowie `priority:urgent`, `priority:high`, `priority:medium`, `priority:low`. Jedes neue Issue mit `status:backlog` und `priority:low` anlegen (sofern die Labels im Repo existieren; sonst anlegen oder über Paseo setzen). `status:todo` setzt nur Tobias (Freigabe). Von Tobias gesetzte Priorität nie ueberschreiben.
3. **Assignee** immer Tobias (GitHub-Konto `fits-ki`).
4. **Unter-Tickets** als GitHub-Sub-Issues (`gh api -X POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<issue-id>`), nicht nur als Markdown-Liste.
5. **Start und Branch über Paseo:** Ausführung über Paseo (Worktree und Branch `<nr>-<kurztitel>` von `develop`).
6. **PR** gegen `develop`, PR-Body enthaelt `Closes #<nr>` (anderes Repo: `Closes <owner>/<repo>#<nr>`). Das Issue schliesst beim Merge.
7. **Lean:** ausser `status:*`, `priority:*` und `factory*` keine Gate-/Workflow-/Triage-Labels, keine Worklogs. Kommentare nur fuer Ergebnisse, Blocker und Entscheidungen.

### Git

- Arbeitsbranch `develop`; `main` nur Release (explizite Freigabe). Feature-Branches von `develop`; PRs gegen `develop`.
- Kein Force-Push, keine Hook-Umgehung, keine direkten Pushes auf `main`/`develop` ohne Auftrag.
- Commits/Pushes/externe Schreibaktionen nur im freigegebenen Umfang. Fremde lokale Arbeit erhalten.
- Secrets nur referenzieren, nie lesen, ausgeben oder einchecken.

### SSH / srv-development

- Coding und alle Repo-Arbeit auf **srv-development** (`developer@152.53.114.23`) per SSH. Cursor Cloud Agents sind verboten.
- Checkouts auf srv-development / srv-paseo; Container mit UID/GID des Users in Worktrees schreiben; root-pflichtige DBs in benannte Volumes.
- LLM-Wiki: auf dem Server `~/shared/llm-wiki`; vom OpenBot-Server nur ueber bare-clone-Relay (nie Force-Push, nie Cloud Agent).

### Bypass-Defaults

Permission-Mode ist Bypass (keine Rueckfragen), konsistent mit `~/.config/agent-cli-defaults.env`:
cursor unrestricted / `--force`, grok always-approve, opencode `permission: allow`,
devin `DEVIN_PERMISSION_MODE=dangerous`, claude `bypassPermissions`.

### Antwortstil (Caveman)

Ab 11.11.2026 (Auftrag Tobias): Antworten so knapp wie moeglich. Skill `caveman` (`~/.agents/skills/caveman`) nutzen. Details: `~/.agents/rules/reply-style.md`.

1. Ergebnis zuerst. Keine Floskeln, Einleitungen, Wiederholungen, Zusammenfassungen.
2. Kurze Saetze. Nur Entscheidungs- und Handlungsrelevantes.
3. Fakten, IDs, Links, Befehle und Warnungen exakt. Kuerze nie auf Kosten der Richtigkeit oder Sicherheit.
4. Sprache gegenueber Tobias: Deutsch.
5. Ausfuehrlich nur auf ausdrueckliche Bitte („ausfuehrlich“, „erklaer genau“, „Details“), und nur fuer diese Antwort.
6. Inhalte fuer Dritte (E-Mails, Nachrichten an andere Personen, kundensichtbare oder veroeffentlichte Texte) in normaler Sprache, nicht im Caveman-Stil.

OpenBot-Agents lesen agent-infra nicht automatisch; dort gilt dieselbe Regel ueber den Skill `caveman` und Shared Memory.

### Token sparen / Betrieb

Ab 13.11.2026, Regel 2 aktualisiert am 09.12.2026 (Entscheidung Tobias: **Option B + KI-Auto-Repair**). Details: `~/.agents/rules/token-saving.md`.

1. Wiederkehrende Checks und Routinen bevorzugt als Python-Skripte ohne LLM-Tokens.
2. **Dependency- und Security-Fixes (Stand 09.12.2026):**
   - **Dependency-Updates (seit 10.12.2026):** Renovate und Dependabot sind vollstaendig rueckgebaut; Updates laufen ueber den Paseo AI-Workflow bzw. manuelle Wartungs-PRs gegen `develop`, Security-Scans ueber Trivy. Majors, `0.x`-Minors sowie jeder Merge nach `main`, Tags/Releases und Produktions-Deploys brauchen ausdrueckliche Freigabe von Tobias.
   - **Runner-Pflicht (0 GitHub Action Minutes):** CI-Workflows in privaten Org-Repos laufen auf den self-hosted Runnern von `vps-dev-runner` (`runs-on: [self-hosted, linux, generic]`).
3. Nichts loeschen ohne vorherige Freigabe von Tobias.

### Domain-Docs & Repo LLM-Wiki (Karpathy + OKF v0.2)

- **Dokumentation nur im `.wiki/`-Ordner** (keine `docs/`-Ordner in Repositories), einheitlich nach **Karpathy LLM-Wiki + OKF v0.2** (Schema: `~/.agents/rules/repo-wiki-schema.md` + `.wiki/SCHEMA.md`, OpenViking-ready):
  - **Einstieg (L0):** `.wiki/wiki/index.md` zuerst lesen; Chronologie in `.wiki/wiki/log.md`.
  - **Fachordner (L1/L2):** `.wiki/wiki/overview/`, `.wiki/wiki/domain/` (`glossary.md`), `.wiki/wiki/architecture/`, `.wiki/wiki/decisions/` (ADRs), `.wiki/wiki/development/`, `.wiki/wiki/quality/`, `.wiki/wiki/release/`, `.wiki/wiki/product/`, `.wiki/wiki/references/`, `.wiki/wiki/meta/`.
  - **Raw Sources (immutable):** `.wiki/raw/` — nie vom LLM umschreiben (Evidence, Snapshots, Archive, Assets).
  - **Factory-Specs:** `.wiki/specs/*.md`.
  - **Lint (ohne LLM-Tokens):** `python3 ~/.agents/scripts/wiki_lint.py .`
- **Workflow-Skills (`mattpocock/skills`):**
  - Klärung & Planung: `grill-with-docs` / `grilling` → `to-spec` → `to-tickets` (oder `wayfinder` bei großen Vorhaben), `domain-modeling`, `research`, `triage`.
  - Umsetzung & Abschluss: `implement` / `implement-spec` + `tdd` + `codebase-design` + `diagnosing-bugs` → `code-review` + `pr` + `retro`.
  - Pointer-Dateien (sofern im Repo vorhanden): `.wiki/wiki/meta/agent-workflows/domain.md`, `.wiki/wiki/meta/agent-workflows/issue-tracker.md`.

### CI / GitHub Actions (sparsam, ohne Branch-Schutz)

Free-Plaene, kein Branch-Schutz/Rulesets/Required Checks. Durchsetzung nur ueber diese Regeln. Details: `~/.agents/rules/ci-workflows.md`, Vorlagen: [fits-ki/ci-workflows](https://github.com/fits-ki/ci-workflows).

| Ereignis | Branch | Was laeuft |
| --- | --- | --- |
| lokal vor Push | Feature-Branch | Lint, Typecheck, Unit-Tests auf srv-development (Pflicht) |
| `pull_request` | → `develop` | Schnellcheck (`quick-check`), nur ubuntu, nicht bei Draft |
| `push` | `develop` | nichts |
| `pull_request` | `develop` → `main` (Release-PR) | volle Pipeline (`full-check`), nur ubuntu |
| `push` Tag `v*` | `main` | Release: Images, Deploy Produktion, Windows/macOS (`release-desktop`) |
| `workflow_dispatch` | beliebig | Staging-Deploy (nur so), manuelle Laeufe |
| `schedule` | – | keine Crons ohne schriftliche Begruendung im Workflow |
| `issues` / `issue_comment` | – | keine Workflows (Kanban-Status direkt über Labels in Paseo) |

1. **Verify vor PR/Merge ist Pflicht** (Lint, Tests, Diff-Review auf srv-development). Ausnahme: Quick Fix (Tippfehler, reine Docs ohne Verhaltensänderung), im PR vermerken.
2. **Merge nur bei gruenem Check und festem Head:** vor jedem Merge `gh pr checks <nr>`; nur wenn alle Checks `pass` (oder bewusst keiner, z. B. reine Docs). Merge mit `gh pr merge --match-head-commit <head-sha>`. Kein Direkt-Push auf `develop`/`main`.
3. **`main` nur ueber Release-PR `develop` → `main` + Tag `v*`**, beides erst nach OK von Tobias.
4. **Pflicht in jedem Workflow:** `concurrency` mit `cancel-in-progress: true`, `timeout-minutes`, Cache, `runs-on: ubuntu-latest` (Windows/macOS nur bei Tag `v*`), keine Doppellaeufe push+PR.
5. **`paths-ignore`:** `**/*.md`, `.wiki/**`, `.agents/**`. Commits nur mit Docs/Meta: `[skip ci]` in der Commit-Message.
### Software Factory (`fits-ki/software-factory`)

Autonome 3-Stufen-Pipeline (Triage → TDD-Build → unabhängige Abnahme/PR) auf Basis von Antigravity CLI (`agy`) und Git-Worktrees (`factory/issue-<nr>`). Details: [fits-ki/software-factory](https://github.com/fits-ki/software-factory) (`README.md`, `playbooks/factory.md`; noch keine eigene LLM-Wiki-Seite).

1. **Auslöser:** GitHub-Issue mit Label `factory` (Autor in `allowedUsers`, Standard `fits-ki`). Vorbereitung über Skills `grill-with-docs` → `to-spec` (`.wiki/specs/<name>.md`) → `to-factory`.
2. **Repo-Voraussetzung:** `.factory/setup.json` definiert `install`, `lint`, `typecheck`, `test`, `build`.
3. **Abgrenzung & Ablauf:** Factory-Statuslabels (`factory:in-progress`, `factory:needs-info`, `factory:review`, `factory:failed`) gelten **nur** für Factory-Issues. Stage-Agents mergen nie selbst; der Factory-Runner (`fits-ki/software-factory`) auto-mergt abgenommene, grüne PRs nach `develop` (nie nach `main`) und steuert sequenzielle Slices über `Depends on #<nr>` im Issue-Body.
<!-- agent-infra:shared:end -->

