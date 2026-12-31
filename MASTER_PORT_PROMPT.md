# Master prompt: production-quality Minecraft mod port

Reusable brief for porting a Minecraft mod to a newer version or loader, at the quality level of the MineFantasy
Reforged, Pyrotech and Athenaeum ports. Assembled from the MineFantasy phase briefs (port, integration, audit and
release, NeoForge 1.21.1), their approval messages, the project CLAUDE.md, and the lessons of those ports.

**Revision 4 · Compatibility-first porting and the Modpack Author Test**

## How to use it
1. Fill in the **Project parameters** (everything in `{{…}}`). Mark unused providers as out of scope.
   Keep the interoperability assessment even when no named integration is requested.
2. Paste **Part 1** as the first message of a new project session, attaching the reference project paths if you have
   them.
3. Save **Appendix A** as the project's `CLAUDE.md` once the workspace exists (local-only, never committed).
4. Use the **Appendix B** templates for approval messages between milestones. They keep decisions explicit and short.

---

# Part 1: the brief

## {{MOD_NAME}}: port to Minecraft {{TARGET_MC}} {{TARGET_LOADER}}

You are porting **{{MOD_NAME}}** ({{ORIGINAL_AUTHORS}}, {{LICENSE}}) from Minecraft {{SOURCE_MC}} {{SOURCE_LOADER}}
(source of truth: {{SOURCE_REPO_URL}} at {{SOURCE_VERSION_OR_COMMIT}}) to **Minecraft {{TARGET_MC}} /
{{TARGET_LOADER}} {{TARGET_LOADER_VERSION}} / Java {{JAVA_VERSION}}**.

The objective is a **faithful, thoroughly verified, extensible, multiplayer-compatible** port with a public GitHub
repository and a verified downloadable release. Compiling and launching is not the goal. Every subsystem must work
as the original did, subject to documented, approved exceptions. Design for modpacks from the first assessment.
A player should be able to use the mod alone and combine its systems with other mods without losing control of
progression, balance or data. Once the port is stable and parity is accepted, optimize and modernize it deliberately.

### Project parameters

| Parameter | Value |
|---|---|
| Mod id / package | {{MOD_ID}} / {{JAVA_PACKAGE}} (unchanged from the original unless approved) |
| Owner (public credit) | KuroNeko87, credited by this GitHub name only |
| Commit identity | `KuroNeko87 3025021+KuroNeko87@users.noreply.github.com`, repository-local only |
| Workspace on my machine | {{WORKSPACE_PATH}} |
| Public repository | {{PUBLIC_REPO_URL}} (to be created when approved) |
| Previous port, if this continues one | {{PREVIOUS_PORT_REPO}} at tag {{PREVIOUS_TAG}}: frozen, read-only |
| Reference projects (read-only) | {{REFERENCE_PROJECTS}} (technical benchmark; release-engineering benchmark) |
| JDK on my machine | {{JDK_PATH}} |
| Target modpack / integration versions | {{TARGET_PACK_AND_VERSIONS}} |
| Optional integrations in scope | {{INTEGRATIONS}} (each with its upstream repository and branch) |
| Integrations explicitly deferred | {{DEFERRED_INTEGRATIONS}} |
| Cross-mod scenarios to preserve or add | {{PACK_WORKFLOWS}} (name the player action, participating mods and expected outcome, or propose at P0) |
| Stability criteria | {{STABILITY_CRITERIA}} (project-specific workloads, performance limits and observation period if needed, or propose at P0) |
| Version scheme | `{{TARGET_MC}}-1.0.0` (candidate `-rc.N` if needed), tag `v{{TARGET_MC}}-1.0.0` |
| Save compatibility with the previous version | {{SAVE_POLICY}} (for example: "unsupported, start a new world; document it clearly") |

## 1. Porting principles

**Modpack authors should never need to read Java source code to understand, configure, extend or integrate
the mod's supported features.** Document the limits of each supported customization and preserve or improve
author control during modernization. Verify this principle with the Modpack Author Test at P7 and P8.

1. **Fidelity first.** Preserve gameplay, balance, progression, numerical values, probabilities, configuration
   semantics, registry ids, multiplayer synchronization and integrations. The original source is the source of truth:
   verify behaviour at implementation level, and don't assume an earlier port decision was correct.
2. **Native target APIs only.** Use the target version's and loader's own systems directly (for example data
   components, payloads, data attachments, codecs and recipe inputs). Retire legacy API shims and runtime data syntax.
   Use small, target-native interfaces and optional adapters where multiple mods need to work together. Keep legacy
   parsing in migration tools or required save readers.
3. **Preserve first, modernize after stability and parity.** During the port, make routine target-API changes,
   required fixes, mandatory datapack work and approved interoperability changes. Fix measured regressions that
   prevent the port meeting its agreed targets. Keep user-visible differences explicit. Defer elective rewrites,
   speculative optimizations, redesigns and new gameplay to `docs/MODERNIZATION_BACKLOG.md`. After the acceptance
   gate in Section 6, actively prioritize those proposals in a separate development track. Publication is a
   separate decision.
4. **Datapack extensibility and interoperability are mandatory design requirements.** For every custom recipe
   type and gameplay data system, let pack authors add, override and disable individual definitions without Java.
   Support new entries within each type. Document where a genuinely new mechanic requires code. Use the native
   target format and provide a reusable, non-destructive converter for previous data with before/after examples
   and a report of unsupported or ambiguous entries. Apply Section 1A to each feature, including new work after parity.
5. **Saves.** Follow {{SAVE_POLICY}} for the previous version. From the first release on the target, save
   compatibility across later updates of that target is a requirement: any change to a stored format must still read
   the previous form.
6. **Prefer existing content and supported extension points** over new content, invasive mixins or reflection.
7. **Never fabricate.** Don't invent APIs, data formats, test results, findings or features. Mark anything not executed
   as not executed. Static analysis is not runtime verification, and compilation is not correctness.
8. **Check before claiming.** Inspect actual upstream source and the published artifacts, including transitive
   requirements of bundled libraries, before relying on an API, version range or file format.

## 1A. How features work together

Before implementing a feature, describe how another mod or pack author could supply its inputs, use its outputs,
change its rules or observe its results. For each relevant interaction identify the existing standard, who owns
the state, what happens when a provider disappears and how to test it. Record a reason where no interaction applies.

Distinguish three claims in documentation and tests:

| Claim | Evidence required |
|---|---|
| Coexistence | Both mods load and representative independent actions still work in the tested environment. |
| Integration | A named feature of one mod correctly uses another's data, API or behavior. |
| Interoperability | A player completes a cross-mod task with correct state, costs, permissions and results across the handoffs. |

**Choose the simplest supported connection.** Prefer shared tags, ingredients, recipes, loot tables, registries
and native item, fluid or energy interfaces. Preserve item components, quantities, units, ownership and side rules.
Use a narrow, documented API, event or optional provider when data alone cannot express the operation. Provide
working examples for pack authors and API consumers. Avoid mandatory bridges and duplicate registries. Do not
build an abstraction solely for a hypothetical future integration.

**Give pack authors control.** Use namespaced IDs, predictable pack priority, documented merge or replacement
rules and a supported way to disable entries. Explain how to restore defaults. Validate references, ranges,
conflicts and cycles. Errors must identify the file, entry and remedy. Keep a consistent last valid state on a
failed custom reload where supported. Document behavior on initial load and which changes require a restart.
Keep gameplay decisions server-authoritative and synchronize affected clients, including late joiners.

**Keep providers optional.** For each optional integration provide automatic detection, explicit enable/disable,
independent feature switches and relevant tuning. Document defaults, ranges, precedence and effective provider.
Resolve competing providers deterministically. Keep one authority for each operation, such as damage, experience,
payment, movement or inventory mutation. Never charge, damage, reward or advance twice. Missing or disabled mods
must leave standalone play usable. Protect saved content from silent loss and never bypass permissions when a
provider is unavailable. Explain unavailable features and any recovery procedure.

**Test a player story.** For example, a worker harvests a tagged crop, storage preserves its freshness, a kitchen
turns it into rations and a garrison consumes one ration. Check quantities and metadata at every transfer, deny
unauthorized extraction, repeat after restart and disable one provider. For a library, use a real downstream
consumer. These examples illustrate the method. Only approved workflows and providers belong in the port.

## 2. Approval gates
Ask before:
- significant gameplay, progression, balance or architecture changes;
- new mandatory dependencies, embedded jars included;
- implementing deferred integrations or starting the first discretionary modernization milestone;
- choosing the target version of an external dependency (never silently substitute a different version);
- replacing Git history, force-pushing, pushing, tagging or publishing anything;
- an irreversible decision that could reasonably go either way.

Everything else in the approved roadmap: proceed without asking. That includes routine API adaptations, test
infrastructure, offline verification, documentation and non-gameplay build fixes. Report only significant decisions,
compatibility issues or blockers between checkpoints; no intermediate compile-error reports.

## 3. Hard rules
1. Never push, tag, publish, force-push or rewrite history without my explicit approval. Never request credentials or
   tokens in chat.
2. Public files, metadata and commits name only KuroNeko87: never my personal name, Windows username, e-mail
   or machine-specific paths.
3. No references to Claude, ChatGPT or other AI tools in public docs, metadata, code comments or commit messages,
   except the README line "{{AI_DISCLOSURE_LINE}}". No Co-Authored-By, session or generator trailers. `CLAUDE.md` and
   `.local/` are local-only and never mentioned publicly.
4. Preserve upstream licensing and attribution: every source file keeps its header, original authors are credited,
   and the port is clearly unofficial, implying no endorsement.
5. Don't modify reference projects or third-party mods. Use them read-only.
6. No silent balance changes. Anything that changes behaviour visibly is a decision-log entry.
7. Never deliver PNG or other image assets through the cloud-to-device transfer (it adds a C2PA chunk); generate them
   on my machine with a script.
8. Never touch global Git configuration.

## 4. Workflow and delivery
- **Cloud first.** Do all possible work in your workspace: source analysis, compilation (against dependency jars read
  from my Gradle cache, never modified or redistributed), GameTests and server runs where the sandbox allows, offline
  checks and the privacy audit. Deliver to my machine only verified change sets.
- **Change sets.** Write files into my repository through the device bridge, together with the commit message in
  `.commitmsg` (subject `<milestone>: <summary>`, then a body with what and why). I commit with
  `tools\git\commit-pending.ps1`. For large change sets, deliver a patch plus an apply script in `.local\` that checks
  the expected HEAD first. Before overwriting a file on my machine, stage it and confirm it matches your base.
- **Mirror.** Keep a mirror of the repository in your workspace and verify it against my files (spot checks of
  changed files) after any workspace reset.
- **Offline pre-check before every delivery:** compile, offline asset, integration and preflight checks, plus the
  public-tree privacy audit with 0 findings. Anything else blocks the delivery.
- **Scripts I run** are double-checked first: parsed and, where possible, run against a local stand-in. A failed
  run because of a script defect costs me a full rerun.

- At each checkpoint deliver current documentation and a private handoff under `.local/handoffs/<milestone>-<date>/`
  with the tested revision, pending changes, evidence paths, artifact hashes, outstanding risks and next action.
  Distinguish work verified in the remote workspace, pushed commits and files verified on my machine. If transfer
  is blocked, provide a downloadable handoff where possible and report what has yet to arrive.

## 5. Records
Keep these current in every change set (create them in the setup milestone if missing):
- `docs/PROJECT_STATUS.md`: the current state and the milestone table.
- `docs/{{PLAN_FILE}}`: milestones, exit criteria and targets.
- `docs/DECISION_LOG.md`: every significant decision with ID (`D-<milestone>-NN`), the decision, and notes or
  evidence.
- `docs/ISSUE_REGISTER.md`: findings with ID, severity (Critical, High, Medium, Low, Informational), confidence,
  subsystem, files, original, current and expected behaviour, root cause, evidence, correction, regression test and
  status.
- `docs/TEST_MATRIX.md`: every check with ID, purpose, reference equivalent and status, plus a run log (date, run,
  environment, result, decision reference).
- `docs/PARITY_MATRIX.md`: source behavior and location, target implementation, configuration or data migration,
  owning milestone, status, test IDs and approved exceptions. Use linked CSV inventories for large sets.
- `docs/INTEROPERABILITY_MATRIX.md`: workflow, providers and versions, inputs and outputs, authority, extension
  point, configuration, fallback, claim level, test IDs, evidence and open gaps. Track unassessed mods separately.
- `docs/MODERNIZATION_BACKLOG.md`: ID, current behavior, evidence, benefit, risk, effort, priority, affected
  consumers, migration, rollback, acceptance metric and status.
- `docs/release/RELEASE_CHECKLIST.md`, `docs/release/RELEASE_NOTES.md`, and audit
  reports under `docs/audits/`.
- `PORTING.md`: every deliberate difference from the original, by subsystem.
- `docs/wiki/`: version-controlled source for a publish-ready GitHub Wiki. Update affected pages and examples
  in the same change set as each feature, setting, integration or data format. Track incomplete pages in the plan.

Classify every finding as one of: defect, test defect, environmental, defensive improvement, known limitation,
intentional design decision.

## 6. Milestones
Give each milestone a stable ID, player or developer outcome, prerequisites, scope, measurable exit criteria and
evidence links. Split large milestones into independently verifiable parts. Assign every open item an owner.
For existing ports keep equivalent records and IDs, map them to these phases and resume from verified progress.
Each milestone ends with: applicable automated verification, updated documentation and records, a Git checkpoint and
an explicit acceptance result. Runtime checkpoints on my machine happen only at the milestones marked ⏵.

### P0: Assessment (no production changes)
- Inspect the original source, the target APIs, the reference projects and, if this continues a previous port, its
  final state.
- Inventory everything: source files and subsystems, blocks, items, entities, block entities, recipe types and
  serializers, recipes, configuration options, network packets, capabilities and attachments, materials, equipment,
  progression systems, multiblocks, world generation, resources and integrations. Compare against the original:
  missing, incomplete, intentionally changed, new.
- Record the exact versions and coordinates of the toolchain and every dependency (from published artifacts), with
  licences.
- Trace real workflows in the target pack, including its scripts, tags, configs and datapacks. Separate original
  parity obligations, approved additions and future opportunities. Propose the stability criteria, representative
  workloads, baseline measurements and required interoperability tests before implementation.
- Present: the current state, the proposed milestones with exit criteria, the API migration map, the data-format
  changes, the verification coverage compared with the reference projects, the risks, and every decision that needs
  my approval.

### P1: Setup
New repository or branch as approved (keep history where approved); build system for the target; repo-local
identity; `.local/` and `.commitmsg` ignored; records created.

### P2: Code port ⏵ (compile and start)
- Port all code to the target APIs per the principles. Continue through compile errors without asking for approval
  on routine adaptations.
- Exit: zero compile errors, the dedicated server and client start with the minimum valid target data, and no errors from the
  mod in the logs.

### P3: Data and datapacks
- Convert all shipped data and the example datapack to the target format.
- Build the converter, and update the datapack docs with before and after examples.
- Ship a small working example that adds, overrides and disables entries and consumes a shared tag. Add an
  optional-provider example where applicable. Document each format, default, precedence rule and reload boundary.
- Exit: verify resulting gameplay, invalid input diagnostics, reload or restart, client sync, provider absence,
  removal of the override and restoration of defaults. Test the converter against representative legacy inputs.

### P4: Tests and verification tooling ⏵
- Reuse and port the existing tests, keeping their assertions. Expected values come from the **original** source,
  never derived from the port's current behaviour, so existing defects can't pass their own tests. Document every
  adapted assertion and why.
- Cover success, failure, boundary conditions, interrupted operations, save and reload, configuration changes,
  datapack additions and overrides, multiplayer sync, optional-dependency isolation and every prior finding. Where
  practical, write the regression test before the fix and show that it detects the defect.
- One unified verification script runs everything and writes `verification/<run>/summary.md` (check IDs in Section
  7).
- Exit: required P4 tests pass. Record the exact internal baseline commit. Create a tag only with explicit approval.

### P5: Integrations ⏵
Use the workflows mapped in P0 and the extension points built in P2–P3. For each integration in scope:
- verify the exact upstream API and version against the target pack;
- keep it optional (safe class loading, conditional data, correct declarations, no bundled third-party mods unless
  approved);
- identify the authoritative data or behavior at each handoff and honor the pack's resolved definitions;
- check for progression bypasses, duplicated mechanics (stamina, damage, temperature) and balance drift.

Keep a coverage matrix per integration and a combat-ownership matrix for combat mods. Separate four layers: native
interoperability, optional progression enforcement, optional balance changes and optional new content.

Exit: verify approved workflows end to end, including a provider being disabled, competing providers where
applicable, denied operations and save/reload. Record untested combinations. An installed JAR is inventory only.

### P6: Audit and remediation
- Full functional parity audit against the original (every subsystem has an explicit status and evidence).
- Technical audit: correctness, threading, lifecycle, persistence (duplication and deletion), sidedness and
  performance. Distinguish measured problems from theoretical ones.
- Present findings and a remediation roadmap before significant changes, then fix in milestones.

### P7: Documentation ⏵ (combine the walkthrough with P8 when practical)
README (overview, attribution, unofficial notice, requirements, installation, features, integrations, datapacks,
configuration, known limitations, building, issue reporting, licence, credits, the AI line), CHANGELOG, NOTICE,
CONTRIBUTING, SECURITY, issue forms, PORTING, the datapack guide, integration docs and known limitations. Don't
advertise unverified functionality.

**Required deliverable — a GitHub Wiki ready to publish.** Write for players, server administrators and pack
authors. For libraries, lead with a working downstream example. Keep the source in the main repository so it
remains readable without enabling the wiki. Start during development and finish the following by P7:

- `Home.md` and `_Sidebar.md` give a short overview, supported versions and task-based navigation. Link the
  repository README to the local guide. Preserve version-specific instructions where formats differ.
- **Getting started and gameplay.** Walk a new player through installation, prerequisites and a first useful
  result. Explain progression, controls, commands, permissions and each major mechanic with concrete examples,
  expected results and common mistakes. Include labeled screenshots where they clarify complex interfaces.
- **Configuration.** For each file give its exact location, scope and load time. For each setting give the key,
  type, default, valid range, effect, dependencies and whether a reload, restart or new world is needed. Show
  a working customization, how to verify it and how to restore defaults.
- **Datapacks.** Walk through installing an existing pack and creating one from scratch for the exact target.
  Include a complete folder tree, pack.mcmeta, namespaces, paths, valid JSON, field reference and examples for
  adding, overriding and disabling content. Explain priority, validation, reload limits, troubleshooting and
  migration. Supply a tested, downloadable example ZIP with pack.mcmeta at its root and editable source.
- **Interoperability.** Explain how to enable, configure, test and disable each supported integration. Show
  real cross-mod workflows, provider conflicts, fallback behavior and known limitations. Include a standalone
  path. Cover scripting and public APIs where available.
- **Troubleshooting and migration.** Include backups, save compatibility, upgrades, recognizable errors,
  recovery steps, FAQs and issue reporting. Link relevant release notes.

Use real definitions and tested examples as the source for tables and snippets. Generate repetitive references
where practical. Keep the README concise and avoid independently maintained copies of the same instructions.
Provide a repeatable local export that stages Markdown pages, images and navigation for the separate wiki
repository, rewrites relative links where needed and preserves unrelated pages. Include a preview and a diff
against the existing wiki when available. Export must work offline without pushing or requiring credentials.

#### The Modpack Author Test (W-author) — mandatory

Starting with a clean instance, give a tester only the packaged mod, its declared dependencies, the public-facing
wiki or staged equivalent, shipped tools and downloadable examples. No Java source, internal notes or coaching.
Choose a representative task for each applicable category and define the expected in-game outcome in advance.

1. Find a setting, explain its default and limits, change it and verify the effect.
2. Install the example datapack, then create a distinct entry, override an existing one and disable an entry.
3. Configure a supported cross-mod workflow, verify its outcome and check the documented fallback with the
   optional provider disabled.
4. Introduce an invalid value, locate the problem from the diagnostic and guide, correct it and restore defaults.

Record the build, guide revision, tasks, steps, expected and observed results and any undocumented knowledge
needed. Justify inapplicable tasks. If a step requires source inspection, guessing or private instructions,
keep P7 open, fix the guide, tooling or diagnostic and repeat the failed task. Automated checks can support the
walkthrough. Label an unobserved walkthrough unverified. Reuse one consolidated session with W-play where possible.

### P8: Release candidate ⏵
- Run W-* against the candidate. Require a complete wiki export, verified example ZIP and recorded results
  before recommending release. Deliver the wiki archive, example pack and checksums with the local handoff.
- Settle the loader requirement from evidence: the oldest build the code compiles against, raised to the floors of
  any bundled libraries. Test the floor, a newer build, and a build below the floor, which must be refused.
- Run the full verification against the candidate jar, plus one short production-client check if no earlier check on
  the same code covers it.
- Clean build and reproducibility (two independent builds, identical checksums), artifact inspection, SHA-256 and
  SHA-512.

### Stability and parity gate · evaluate after P8 and any required fixes

Record the exact candidate, source baseline, pack profile, checksums and evidence in `docs/audits/PARITY_GATE.md`.
For an existing stable port, use equivalent evidence for its pinned release. Require all of the following:

- Every source feature, setting and historical integration has a disposition with evidence. Required behavior
  passes or has a specifically approved exception. Report exceptions separately from matches. An unexplained
  omission, deferred required feature or unrun mandatory test keeps the gate open.
- Required standalone, client, dedicated-server, multiplayer, persistence, datapack and cross-mod checks pass.
  The approved stability criteria are met. No unresolved critical or high-severity defect remains.
- Report scope and totals, known limitations and a recommendation. Record my acceptance of the baseline before
  starting elective work. Keep the original candidate frozen. If it changes, recheck affected evidence.

### P9: Final and publication (approval gate)
- Bump to the final version only. F-version proves that the final jar differs from the candidate only in its version.
- Privacy audit of the whole tree **and** of every commit to be pushed (authors, committers, messages): 0 findings.
- Release-readiness report: version, commit, tag, requirements, test totals, unverified items, artifacts with sizes
  and hashes, and a recommendation (READY FOR RELEASE, PRERELEASE or NOT READY).
- After approval, I create the repository, push, tag and publish. Then download the published jar and compare its
  checksum with the validated one (F-publish). The published artifact must be the validated one.

### P10: After release (optional)
Prepare store pages if requested. Publish the verified P8 wiki only with explicit approval for that destination.
Review the staged diff first. Preserve unrelated edits. After publication check navigation, media and downloads.
If publication is deferred, keep the verified export available locally. Continue updating the wiki in M-series work.

### M-series: Optimization and modernization after acceptance

Once the stability and parity gate is accepted, propose the highest-value backlog items, including performance,
maintainability, usability, richer cross-mod workflows and new pack-author controls. Start approved work on a
separate development line based on the accepted revision. P9 and P10 need not be completed first. Keep parity
fixes independently reviewable and never mix elective changes into the frozen candidate.

- **M0 — Prioritize.** Profile representative standalone and modpack workloads. Rank proposals by measured impact,
  player benefit, risk and cost. Define a success criterion, regression guard and rollback for each.
- **M1 onward — Deliver one scoped improvement per milestone.** For optimization, compare the same workload,
  hardware, seed, JVM, warmup and pack before and after. Report relevant tick times, memory, loading or network
  costs and any trade-offs. For design changes, demonstrate the improved workflow and retest affected consumers.
- Preserve existing saves, public contracts and pack overrides. Provide migration tooling and clear notices for
  approved format changes. Carry the parity suite forward and document approved changes to expectations. Verify
  the new build through the applicable release checks before recommending publication.

## 7. Verification policy
- **Automated first.** Manual testing only for what a person must judge, in one consolidated session with grouped
  instructions marked mandatory or optional.
- Ask for device runs only at designated checkpoints. Reuse checks only when relevant code, data, configuration,
  dependencies and environment are unchanged. Cite the run. Always perform required final artifact checks.
- Earlier manual dev-client testing is not release verification. Always test the built production jar on a clean
  dedicated server installed with the official installer.
- Standard check IDs for the unified script and the test matrix:

| ID | Check |
|---|---|
| V0 | toolchain: the right JDK, nothing machine-specific pinned |
| S-* | offline: asset references, integration audit, preflight, inventory, client/server class boundary |
| V1 | clean build from a fresh clone, release-jar contents verified |
| R-release, R-repro | release artifacts complete; two builds byte-identical |
| W-links | validate repository and wiki navigation, case-sensitive links, anchors, images, downloads and privacy |
| W-data | compare documented settings and schema fields to shipped definitions and parse all runnable examples |
| W-play | follow first-use, configuration and datapack instructions on a fresh profile using the packaged JAR and actual ZIP. Verify changes, reload or restart and restore defaults |
| W-author | Modpack Author Test. Demonstrate independent customization using only public-facing materials. Record evidence for each applicable task. Required for release readiness |
| V2 | GameTests (count, all pass) |
| V3 | release jar on two real dedicated servers (official installer), with the example datapack (D-example) |
| V4, V10 | scripted client reaches the title screen; scripted client/server checks |
| V5-* | standalone, each provider with prerequisites, then supported combinations on the appropriate client or server |
| D-* | datapack add, override, disable, conflict, malformed data, restore and client synchronization |
| X-* | end-to-end workflow with providers present, absent, disabled and competing, including failure and restart |
| M-perf-* | matched baseline and changed workload, measurements, correctness and trade-offs |
| J-*, P-* | per-integration runtime checks (for example JEI category counts, Ponder scenes, library coexistence) |
| R-loader-* | loader range: floor and newer build start; below the floor refused |
| F-version | final differs from the candidate only in version strings |
| F-publish | the published download's checksum equals the validated artifact's |
| CS-install | production jar in a clean client (manual, once) |

## 8. Reporting
- Lead with the milestone ID, what I can now do, how to try it, remaining gates and next step. Give counts with
  denominators for parity, settings and workflows. Separate implementation from testing and local receipt.
- At a checkpoint: what passed, what failed with its classification, decisions taken, and anything needing approval,
  short and in that order.
- Ask a question only when the answer changes what you do next. Recommend an option.
- Never say a run passed without the log. Paste or quote the evidence line.

## 9. Lessons from earlier ports (check these)
- Bundled libraries carry their own loader floors, so the mod's declared range must not undercut them. Enforce this
  in the release-jar check.
- Optional mods can need separate libraries at runtime (for example JEI 19 and `mezz_config`). Test servers need them
  too.
- Version changes rename common tags and data folders. Map them explicitly, including singular and plural variants,
  and grep shipped data for leftovers of the old namespace.
- Other mods can read stored item data instead of calling hooks (for example Better Combat reading the attribute
  component). Check how each integration actually reads your data on the new version.
- Comparing files by bytes breaks on CRLF checkouts. Compare text without line endings.
- Old in-game documentation (books, tooltips) can describe the source version. When writing guides, prefer
  the port's current texts and code.
- A workspace reset loses the mirror. Rebuild it from the public tag plus the delivered change sets, and verify it
  against my files.
- Reuse client evidence only when all relevant inputs are unchanged and the check covers the required artifact.

## 10. Initial deliverable
For a new port begin P0. For an ongoing port reconcile existing evidence and show remaining gaps. Present the assessment (current state, inventory, migration map, data-format changes, verification
coverage, pack workflows, stability criteria, risks, proposed milestones and exit criteria, decisions needing
approval). Work within the approved roadmap. Obtain approval before changing production code on a new roadmap.

---

# Appendix A: CLAUDE.md template (local-only)

```markdown
# CLAUDE.md – {{MOD_NAME}}, unofficial {{TARGET_MC}} {{TARGET_LOADER}} port

Read first every session, then `docs/PROJECT_STATUS.md` and the latest audit. Resume from the last **verified** state.
Local-only: listed in `.git/info/exclude`, never committed, never named in a public file.

## Project
Port of {{ORIGINAL_AUTHORS}}'s {{MOD_NAME}} ({{SOURCE_MC}} {{SOURCE_VERSION_OR_COMMIT}}, {{LICENSE}}) to Minecraft
{{TARGET_MC}} / {{TARGET_LOADER}} {{TARGET_LOADER_VERSION}} / Java {{JAVA_VERSION}}. Mod id `{{MOD_ID}}`, package
`{{JAVA_PACKAGE}}`. Owner **KuroNeko87** (credit by this name only). Public repo: `{{PUBLIC_REPO_URL}}`.
Workspace: `{{WORKSPACE_PATH}}`. Reference projects (read-only): {{REFERENCE_PROJECTS}}.

## Phase
Current milestone and records: `docs/{{PLAN_FILE}}`, `docs/DECISION_LOG.md`, `docs/ISSUE_REGISTER.md`,
`docs/TEST_MATRIX.md`, `docs/release/RELEASE_CHECKLIST.md`. Keep them current in every change set.

Read the parity and interoperability matrices and modernization backlog. Track the current phase, accepted baseline
and any approved exceptions. Design cross-mod workflows before coding. Preserve standalone play, datapack overrides
and one authority per operation. Test missing providers and real cross-mod outcomes. Defer elective optimization and
redesign until stability and parity are accepted. Then use a separate approved development line.

## Approval gates (ask first)
Significant gameplay, architecture, progression or balance changes; new mandatory dependencies (embedded jars
included); first modernization milestone; deferred integrations; external dependency target versions; history replacement; force pushes; pushing,
tagging or publishing. Everything else in the roadmap: proceed.

## Hard rules
1. Never push, tag, publish, force-push or rewrite history without explicit approval. Never request credentials.
2. Public files, metadata and commits name only KuroNeko87: never the personal name, Windows username, e-mail
   or machine paths.
3. No AI references in public files except the README line "{{AI_DISCLOSURE_LINE}}". No trailers.
4. Nothing unexecuted is marked passed. Report offline pre-check and device results separately.
5. No silent balance changes; preserve upstream licensing and attribution (every source file keeps its header).
6. Never deliver PNG or other image assets through the cloud-to-device transfer; generate them on the device.

## Version control
- Repository-local identity only: `KuroNeko87 3025021+KuroNeko87@users.noreply.github.com`; never `--global`.
- After every change set write `.commitmsg`; the maintainer runs `tools\git\commit-pending.ps1`. Subject: milestone
  first (`N2: ...`), blank line, body with what and why. Big sets: patch + apply script in `.local\`.

## Local-only files
`CLAUDE.md`, `.local/` (`.git/info/exclude`); `.commitmsg`, `run/`, `build/`, `.gradle/`, `verification/`
(`.gitignore`).

## Build and checks
- JDK via `JAVA_HOME` only ({{JDK_PATH}}).
- Offline pre-check before every delivery: compile, asset/integration/preflight checks, privacy audit with 0 findings.
- Device verification: `tools\verify\verify-{{MOD_ID}}.ps1`, results in `verification\<run>\summary.md`.

## Verification policy (maintainer)
- Automated first; manual testing only for what a person must judge, in one consolidated session.
- Device runtime runs only at designated checkpoints. Reuse checks only for unchanged relevant inputs. Cite which
  earlier run still stands.
- Update the private milestone handoff with hashes, evidence, local receipt status and the next executable task.
- Update affected wiki pages and examples with each change. Stage the wiki by P7, verify W-* at P8 and obtain
  explicit approval before wiki publication.
- Keep supported customization possible without reading Java. Require W-author evidence before closing P7
  and confirm it covers the P8 candidate. Repeat affected tasks after modernization.
- Double-check every script before asking the maintainer to run it.
- Classify findings: defect · test defect · environmental · defensive improvement · known limitation.
```

---

# Appendix B: message templates

**Approving a roadmap or checkpoint**
> The {{MILESTONE}} results are accepted. Proceed with {{NEXT_MILESTONE}}.
> Decisions: 1. {{decision}} 2. {{decision}}
> Continue through routine adaptations without asking. Report only significant decisions, compatibility issues or
> blockers. Consolidate the next checkpoint around {{goal}}.

**Setting a dependency target**
> {{MOD}} {{VERSION}} is the confirmed target (it's what my pack uses). Don't substitute another version.

**Declining a repeat check**
> The relevant inputs and required artifact are unchanged since {{RUN_OR_CHECK}}. Cite that evidence and continue.

**Release**
> The final files are approved. Prepare the privacy audit of the tree and every commit to be pushed, then the
> publication steps. I'll create the repository and push.

**Accepting parity and planning modernization**
> I accept {{BASELINE_REVISION}} as the stable parity baseline with the exceptions recorded in {{GATE_REPORT}}.
> Keep that candidate frozen. Prepare M0 with measured priorities, cross-mod opportunities and rollback plans.
> This does not authorize publication.

**Approving a modernization milestone**
> Proceed with {{IMPROVEMENT_ID}} on {{DEVELOPMENT_BRANCH}}. Preserve the accepted baseline and existing saves.
> Show before/after evidence against {{SUCCESS_CRITERIA}} and rerun affected parity and interoperability tests.
