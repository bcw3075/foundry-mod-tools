# Code review of the mod build tools (2026-12-11)

Rhea, 2026-12-11: "look for bugs, poorly written code, ways to improve each project... Make these notes that the projects can see and act on." This file is that review for `foundry-mod-tools`: `guide`, `gate`, `doccheck`, `scan`, the `pre-push` hook, the templates and the tools' own tests.

**How to use this file.** It is a working list, not a release record. Each finding has an id (MT-1, MT-2...), a severity, where it is, what is wrong, why it matters, a suggested fix, and how it was checked. Nothing here has been fixed: the review changed no code and no other file. When a thread fixes a finding, it changes that finding's **Status** line in place (for example `fixed 2026-12-14, commit abc1234`), and adds a test for it in `tests/test_tools.py` in the same commit.

**State reviewed:** `main` at `b6d80a0`, in a cloud sandbox with Python 3.13 and git 2.43. Line numbers are those of that commit.

**How it was done.** One reviewer read every line of `modtools/` (2,176 lines), the entry scripts, both hooks, the templates, the README and the tests (1,171 lines). Then the tools' own tests were run, with line and branch coverage measured. Then each suspected fault was tried on the tests' own fixture repo (built by `tests/fixture.py` in a temporary folder, with a bare remote), using small scripts kept outside every repo. Last, three read-only runs were made against the real mod repos (`doccheck`, the feature map, and `finish`'s stale-doc check against the private plan repo). No gate was run in a real mod repo, because a gate run edits the change record and rebuilds the zip.

**Checked** on each finding says which of these it rests on:

- **proved**: reproduced on the fixture repo with the real tools; the finding says what was done and what came back;
- **read**: the cited lines were read and the fault is plain from the code;
- **live, read-only**: seen by running a tool's read-only part on the real repos;
- **reasoned, not run**: follows from the code, but could not be run here (the finding says why).

**Security and privacy notes are kept privately.** Notes about what the privacy scan can miss, what the hook does not look at, and what this public repo holds are not in this file. They are in the private plan repo; its docs index names the file. A thread fixing things from this list should read that file too.

**How serious, in one line.** The tools do what the README says on the ordinary path, and all 76 tests pass. The findings are about the edges: places where the gate says yes without the thing it promises having happened. Two of those (MT-1, MT-2) can happen in an ordinary release with nobody skipping a step, which is why they are High.

## Test results (what ran, and what it showed)

| Check | Result |
|---|---|
| The tools' own tests, `python3 -m unittest discover -s tests` | all 76 pass, in 38 to 42 seconds. Python prints 3 "unclosed file" warnings from `modtools/guide.py:344` (MT-25). The repo uses no packages, so there was nothing of its own to install |
| How much code the tests run (coverage.py 7, lines and branches, counting the tools as the tests start them) | 89% overall: `scan.py` 95%, `gate.py` 92%, `doccheck.py` 91%, `guide.py` 89%, `common.py` 88% |
| Lint (pyflakes) | 1 warning: `common.py:335`, a variable set and never used (MT-25) |
| The faults in this file, tried on the fixture repo | 20 of the 27 findings were reproduced: 19 on the fixture and MT-10 on the real repos. Six rest on reading the code (MT-5, MT-21, MT-24, MT-25, MT-26, MT-27). MT-22 could not be run (no Windows here) |
| `doccheck` on the five real repos that use the tools, read-only | all clean: Encounter Builder 38 features and 2,611 names in 3.3 s; Conditions Manager 21 and 778; Recall Knowledge 4 and 156; Map Generator 13 and 386; the Angel bot 9 and 468 |
| The hook file each of those five repos carries | byte for byte the same as `githooks/pre-push` here |
| `finish`'s stale-doc check, run read-only against the private plan repo for each of the five | it never looks at the docs index or the version baseline, and flags 4 to 11 docs per module, most of them other modules' docs (MT-10) |

## The short list

| Id | Severity | What |
|---|---|---|
| MT-1 | High | A check result written before a code change still counts after it: the gate passes new code on old results |
| MT-2 | High | `guide finish` says "nothing left" while every live check is still `pending live test` and the review is still pending |
| MT-3 | Medium | After `guide start` for a new version, a forgotten version bump makes the gate use the last release's record |
| MT-4 | Medium | The zip that Foundry installs is not compared with the source: the hook reads only its version number |
| MT-5 | Medium | `main` is the release channel, the hook is switched on per clone, and test builds go out on it |
| MT-6 | Medium | In a function-owned file, code outside the functions touches the wrong feature, or none |
| MT-7 | Medium | An owned file that is not `.js` or `.mjs` never touches its feature |
| MT-8 | Medium | Deleting an owned code file, or a whole feature, cannot get through the gate |
| MT-9 | Medium | The doc name check is satisfied by other docs and old change records |
| MT-10 | Medium | `finish`'s stale-doc check looks for the index and the baseline where they no longer are, and its other hits are mostly noise |
| MT-11 | Medium | `--keep` with an empty or short name waives every stale doc at once |
| MT-12 | Medium | A file whose name has a non-English letter is invisible to the tools, and then blocks the push |
| MT-13 | Medium | A `unit` check is counted as "by unit tests" on its tag alone |
| MT-14 | Medium | The build lock's token lives only in the clone, so the same thread in a rebuilt sandbox is "another chat" |
| MT-15 | Low | `gate --check` edits the record, and a misspelt flag runs the real gate |
| MT-16 | Low | `pass` needs no note |
| MT-17 | Low | The gate and `finish` disagree about a doc-only release |
| MT-18 | Low | The doc name check gives false alarms on long code spans and code blocks, and can miss a real one beside them |
| MT-19 | Low | Feature docs are parsed loosely: checks from anywhere in the body, unknown tags, two docs with one name, `files:` without brackets |
| MT-20 | Low | Version checks: "bumped" means "different", a missing base fails late, a record without `base` hides the newest version |
| MT-21 | Low | Dates and times are the computer's clock with no zone |
| MT-22 | Low | On Windows the path separators would not match git's |
| MT-23 | Low | Command line rough edges: a crash, a flag read as a version, help that needs a mod repo, exit code 0 on unowned code |
| MT-24 | Low | The "generic" tools carry this project's names, and the template is one module's config |
| MT-25 | Low | Code quality: four copies of one helper, two 100-line functions, an unused variable, an unclosed file, a shallow config merge |
| MT-26 | Low | The tools' own safety net: no automatic test run, a hand-switched hook, tests tied to the live traps doc |
| MT-27 | Low | The README and the code have drifted in a few places |

## Findings

### MT-1 (High): a result written before a code change still counts after it

- **Status:** open.
- **Where:** `modtools/gate.py:108-136` (step 7 reads results from the record); `modtools/common.py:443-456` (`record_results`); `README.md:56-59` (the two-gate flow, "a second test build under the same version is fine").
- **What is wrong:** the gate checks that every required check id has a `pass` or a `not run` line in the record. It never checks that the line was written after the code it speaks for. So once a record holds `- al-1 pass: ...`, any later code change under the same version passes the gate on that old line.
- **Why it matters:** this is the ordinary flow, not a bypass. A test build goes out, live testing finds a bug, the results are written, the bug is fixed, the gate runs again. Every check that passed before the fix still reads `pass`, and the gate cannot tell. Rhea's rule is "recheck everything a fix touched"; the tool that exists so nothing is skipped does not hold that rule.
- **Suggested fix:** have the gate write a short hash of the code under `reviewPaths` into the record's frontmatter each time it passes (for example `codeAt: 3f2a91c`). On the next run, if that hash has changed and the Checks section's text has not, refuse with: "the code changed since these results were written: re-run what the fix touches and update each line, or add `- results-stand: <why they still hold>`". The Review section needs the same test (a review of the old diff is not a review of the new one).
- **Checked:** proved. A full 0.2.0 release was made on the fixture (gate passed, pushed). Then `scripts/alpha.mjs` was changed to return 2 instead of 1, with no other edit. The gate passed, the report said "features touched: alpha", and the push to `main` was accepted.

### MT-2 (High): `guide finish` passes while the live checks and the review are still pending

- **Status:** open.
- **Where:** `modtools/guide.py:429-433` (`finish_state` only asks whether each section is non-empty); `modtools/guide.py:546-612` (`cmd_handoff` then prints "gate passed, committed and pushed").
- **What is wrong:** the first gate of a release is meant to pass with every live check recorded as `not run: pending live test (test build)` and the Review as `- pending (test build): ...`. That is right for a test build. But `finish` uses the same looseness: it accepts any non-empty Checks and Review section. So a release can be finished, its lock cleared, its recheck recorded and its handoff printed, with no live check ever run and no review done.
- **Why it matters:** `finish` is the step that "refuses while anything is unsaved or owed". Pending live checks are the largest thing a release can owe. A chat that runs short after the test build can close out cleanly, and the next chat reads a handoff that says the gate passed.
- **Suggested fix:** in `finish_state`, read the results with `record_results` and refuse while any note starts with `pending`, and while the Review section still holds a `pending` line. The gate should also say plainly which kind of pass it gave: print `TEST BUILD: 3 live checks still pending` instead of the same "passed" lines, and write `"testBuild": true` in the stamp so `handoff` can say so too.
- **Checked:** proved. On the fixture, all three live checks were recorded as `not run: pending live test (test build)` and the Review as `- pending (test build)`. The gate passed (correct), the push was accepted, and `guide finish --rechecked "..."` printed "In the repo: nothing left" and exited 0.

### MT-3 (Medium): a forgotten version bump makes the gate use the last release's record

- **Status:** open.
- **Where:** `modtools/gate.py:49-58` (the gate takes the version from the manifest and loads that version's record).
- **What is wrong:** `guide start 0.3.0` creates the 0.3.0 record but does not touch the manifest. If the code is then changed and the manifest still says 0.2.0, the gate loads the finished 0.2.0 record, finds its old results, and passes. The new 0.3.0 record is never looked at.
- **Why it matters:** new code ships under the old version number, on the old release's test results, and Foundry sees no new version to offer.
- **Suggested fix:** in step 1, list the change records. If one exists with a higher version than the manifest's, refuse: "a record for 0.3.0 was started but the manifest still says 0.2.0: bump it". `guide start` could also offer to write the new version into the manifest itself.
- **Checked:** proved. After a full 0.2.0 release on the fixture: `guide start 0.3.0`, one code change, no bump. The gate passed with "version 0.2.0; features touched: alpha".

### MT-4 (Medium): the zip that Foundry installs is not compared with the source

- **Status:** open.
- **Where:** `modtools/gate.py:353-362` (the hook reads `module.json` from the committed zip and compares the version only); `modtools/common.py:486-510` (both tree hashes leave the zip out, on purpose).
- **What is wrong:** the stamp proves the source tree is the one the gate checked. The zip is left out of that hash, and the hook's only test of it is the version inside. A zip with the right version and any other contents is accepted.
- **Why it matters:** the zip is what gets installed. The likely way to get a wrong one is not a hand-built zip but a rebase or merge: two test builds under one version, a binary conflict on `dist/<id>.zip`, and the older side kept. The version matches, the source tree matches the stamp, and the old code ships.
- **Suggested fix:** in `run_hook`, after the version test, walk the zip's members and compare each with the same path in the pushed commit (`git show <sha>:<path>`), and compare the list of members with what `zip.include` expands to in that commit. Refuse on any difference, naming the first file. This needs no stamp change.
- **Checked:** proved. After a gate pass on the fixture, the committed zip was replaced by one with the right version and a different `scripts/alpha.mjs`, committed, and pushed to `main`: accepted. The test `test_hook_refuses_zip_version_mismatch` says in its own comment that the version check is the only thing that looks at the zip.

### MT-5 (Medium): `main` is the release channel, the hook is per clone, and test builds go out on it

- **Status:** open. The module reviews point here: EB-16 (Encounter Builder), RK-21 (Recall Knowledge), and the Map Generator review's note on test builds. The README (line 172) records that GitHub branch protection and an Actions check are "Deferred by Rhea's decision", so the stronger fix below is hers to weigh, not a thread's to build.
- **Where:** `modtools/guide.py:40-46` (`hook_on`, called only by `guide start`); `githooks/pre-push`; `README.md:56-66` and `:172`.
- **What is wrong:** three things add up.
  1. Each module's manifest and download point at raw files on `main`, so every push to `main` is a release.
  2. The only guard is the `pre-push` hook, and `core.hooksPath` is set by `guide start`. A fresh clone that has not run it has no hook. Two of the 2026-12-11 reviews (EB-16, RK-21) found the hook off in their own clones.
  3. By design, a test build is pushed to `main` with its live checks pending. Any world that updates before the second gate gets untested code under the new version number.
- **Why it matters:** the gate is strong, but it runs only where someone switched it on, and "installed" does not mean "tested".
- **Suggested fix:** two small steps that need no decision: (a) make every entry script (`guide`, `gate`, `doccheck`, `scan`) switch the hook on when it finds it off, not only `guide start`, and say so; (b) have the first gate write `"testBuild": true` to the stamp when live checks are pending (see MT-2). One larger step for Rhea: point each manifest's `download` at a tagged release zip, so `main` can carry a test build without shipping it, or revisit the deferred Actions check now that five repos release through these scripts.
- **Checked:** read; the hook's absence in fresh clones was seen by the other reviews and matches `test_start_creates_record_and_hook`, which shows `guide start` is what sets it.

### MT-6 (Medium): in a function-owned file, code outside the functions touches the wrong feature, or none

- **Status:** open.
- **Where:** `modtools/common.py:135-141` (`FUNC_RE`); `:320-329` (`_func_bodies` splits the file at each declaration it sees).
- **What is wrong:** a function-owned file is cut into pieces at each top-level function or class the pattern recognises. Two kinds of code fall outside that:
  1. everything before the first function (imports, constants, hook registrations) belongs to no piece, so a change there touches no feature;
  2. a top-level statement the pattern does not see (a constant table, an object of methods, `const x = wrap(() => ...)`, an arrow function whose default argument holds brackets) is counted as part of the function above it, so a change there touches that function's feature, whichever it is.
- **Why it matters:** in the Encounter Builder today, `scripts/fight.mjs` has 64 such top-level statements and `scripts/turn.mjs` has 29, among them the tables `COSTS`, `SAVE_MULT` and `RENAMED`; `turn.mjs` has 16 lines of non-import code before its first function. A change to one of those tables changes behaviour across features, and the gate asks for the checks of one unrelated feature or of none.
- **Suggested fix:** make these visible instead of guessing. (a) Treat the text before the first declaration as its own piece named `<file>:(top)`, and require a feature to own it like a function (`functions: [fight.mjs:(top)]`). (b) Widen `FUNC_RE` to every column-0 `const`, `let`, `var` and `export const` name, so a constant is its own owned piece. (c) Until then, have `guide --diff` print "changed outside any function: lines 12-14 of fight.mjs" so the chat knows to add features by hand.
- **Checked:** proved. Adding an import and a `Hooks.on(...)` line above the first function of the fixture's `big.mjs`: `guide --diff` printed "No feature is touched." Adding a top-level statement after the last declaration touched `gamma`, the owner of the class above it. The pattern was also run on 27 declaration shapes; it missed the four named above. The counts for the real files were made by running the pattern over them.

### MT-7 (Medium): an owned file that is not `.js` or `.mjs` never touches its feature

- **Status:** open.
- **Where:** `modtools/common.py:331-346` (`map_changes` only looks at `.mjs` and `.js` files under `scripts`).
- **What is wrong:** a feature doc may list any file under `files:`, and `doccheck` checks that it exists. But when the gate maps a diff to features, it skips every path that is not JavaScript under the `scripts` folders. A changed template, stylesheet, language file, or the manifest touches no feature, needs no checks, no review and no traps line.
- **Why it matters:** these files change what players see. Today's feature docs own `module.json` (Conditions Manager, Recall Knowledge, Map Generator), a test fixture and a build script, and the Angel bot's three `.cmd` files, which ship in its zip. A change to any of them passes the gate with "features touched: none".
- **Suggested fix:** in `map_changes`, a changed path that some feature lists under `files:` touches that feature, whatever its extension. Two details: leave the manifest's own `version` line out of it (compare the manifest at the base and now with `version` removed), or every release would touch the manifest's owner; and count a changed file under `zip.include` that no feature owns as unowned, the same as code.
- **Checked:** proved. On the fixture a template was added, owned by `alpha` and included in the zip. After changing it, `guide --diff` printed "No feature is touched", and the gate passed with empty Checks, empty Review and no traps line. The list of real owned files was read from the five repos' feature docs.

### MT-8 (Medium): deleting an owned code file, or a whole feature, cannot get through the gate

- **Status:** open.
- **Where:** `modtools/common.py:331-346` (a deleted file is in the diff, and nothing owns it any more); `modtools/gate.py:100` and `modtools/guide.py:269` (`feats[n]` for a feature that no longer exists).
- **What is wrong:** two dead ends.
  1. Delete a whole-owned code file. If its feature doc still lists it, `doccheck` refuses ("does not exist"). If the doc no longer lists it, the gate refuses ("changed code that no feature owns"). There is no third way.
  2. Delete a feature doc together with its functions. The removed functions are mapped to the feature that owned them at the base, which is gone, and both `guide --diff` and `gate` stop with a Python `KeyError` traceback.
- **Why it matters:** removing dead code is ordinary work. A chat that meets a dead end at the gate is tempted to work round the gate.
- **Suggested fix:** for a deleted path, ask who owned it at the base (the same idea `base_function_owners` already uses for removed functions) and touch that feature. Where the base owner no longer exists, do not look it up in `feats`: report "feature `gamma` was removed in this release" as a line, and require the record to say so (`- feature-removed gamma: <why>`).
- **Checked:** proved, all three paths: file deleted and still listed (doccheck refuses); `git rm` with the doc cleaned and the index rebuilt (gate: "unowned changes: scripts/alpha.mjs"); feature doc deleted with its two functions (`KeyError: 'gamma'` from `guide --diff`, and from `gate` once the index was rebuilt).

### MT-9 (Medium): the doc name check is satisfied by other docs and old change records

- **Status:** open.
- **Where:** `modtools/doccheck.py:35-62` (`missing_names`).
- **What is wrong:** a backticked name in a doc counts as found when the letters appear anywhere in the repo's text files. That includes every other feature doc, every old change record, `docs/unverified.md`, the tests and the tools. It is also a letters-inside test (`name not in corpus`), so `open` is found inside `reopen`. A function that was removed stays "found" as long as any record or second doc still mentions it.
- **Why it matters:** the check exists so the docs still match the code. After a rename, the usual state is exactly the one it cannot see: the old name is gone from the code and still written in two docs and in the record of the release that added it. In the Map Generator the corpus also holds the 541 KB vendored `three.mjs`, where most short names occur by chance.
- **Suggested fix:** build two sets. Names found in code (the `scripts` folders, minus any vendored folder named in config) and in file paths are fine. Names found only in other text are checked against a short allow-list of kinds: a feature name, a check id, a config key, an `externalNames` entry. Anything else is reported as "named in the docs, no longer in the code". Match whole identifiers (`\bname\b`), not letters inside. Expect a one-time cleanup: a read-only count on the Encounter Builder found 60 of its 2,444 documented names in no code file or path, among them `planEncounter`, `yearFrac` and `canSelect`; some will be test or tool names that belong on the allow-list.
- **Checked:** proved. On the fixture, two names that exist nowhere were added to `alpha.md`: `doccheck` reported both. The same two names were then written into `beta.md` and into an old change record: `doccheck` reported "0 problems". The Encounter Builder count was made read-only with the tool's own splitting rules.

### MT-10 (Medium): `finish`'s stale-doc check looks in the wrong place, and its other hits are mostly noise

- **Status:** open.
- **Where:** `modtools/common.py:53-54` (the defaults: `mirror/docs-index.md`, `mirror/foundry-version-baseline.md`, and the `ignore` list); `modtools/guide.py:329-360` (`stale_docs`); no module's `.modtools.json` sets `staleCheck`.
- **What is wrong:** three faults in one check.
  1. The two special files are looked for under `mirror/`. Since the private repo's 2026-11-21 cut-over they live under `docs/`. No module overrides the default, so the index-row test and the baseline-row test never run.
  2. If the paths are corrected, the baseline test flags a row that is right. It wants the version cell to be exactly the version (`fullmatch`), and real cells carry a date or a note after the version.
  3. The plain test ("a doc names the previous version and not the new one") runs over every `.md` in the private repo. Modules share version numbers, and the `ignore` list predates the private repo's log, snapshot and backup folders, so most hits are other modules' docs and dated logs.
- **Why it matters:** this check was added after four stale docs slipped through one chat. Today it misses the two docs it was written for, and what it does flag teaches a chat to answer every line with `--keep` (see MT-11).
- **Suggested fix:** set the defaults to the `docs/` paths and add the log, snapshot and backup folders to `ignore` (the private notes name them). For the baseline cell, test that it starts with the version (`C.match`), not that it equals it. For the plain test, only count a doc that also names the module (its id, its title, or a `staleCheck.names` list), so another module's 0.1.1 is not this module's. Fail loudly when a configured index or baseline file does not exist, instead of skipping it.
- **Checked:** live, read-only. `stale_docs` was called with each module's real config, its last two record versions and the private repo. With the defaults, no index or baseline line came back for any module. Pointed at `docs/`, the baseline row for the Conditions Manager was flagged although its cell names the current 0.13.3. The plain test flagged 4 docs for the Encounter Builder, 4 for the Conditions Manager, 6 for Recall Knowledge, 11 for the Map Generator and 10 for the Angel bot; for Recall Knowledge, three of the six were another module's log, design and plan, and none was a Recall Knowledge doc.

### MT-11 (Medium): `--keep` with an empty or short name waives every stale doc at once

- **Status:** open.
- **Where:** `modtools/guide.py:492-502` (`key.startswith(k[0].strip())`).
- **What is wrong:** each `--keep "<doc> -- <why>"` is matched by "the stale doc's name starts with the kept name". An empty name matches everything, and `docs` matches every doc under `docs/`. The reason only has to be three words.
- **Why it matters:** one flag turns the whole stale check off, and the plan's Last recheck line then reads as if each doc had been looked at.
- **Suggested fix:** require the kept name to equal a flagged key exactly, refuse a `--keep` that matches nothing ("not a stale doc: check the name"), and refuse an empty name.
- **Checked:** proved. With three docs in the fixture's plan repo still naming the previous version, `finish` refused with three `stale:` lines. With `--keep " -- nothing to see here"` it passed, cleared the lock, and wrote "Kept as they were: (nothing to see here); (nothing to see here); (nothing to see here)." into the plan.

### MT-12 (Medium): a file whose name has a non-English letter is invisible, and then blocks the push

- **Status:** open. Its privacy side is in the private notes.
- **Where:** `modtools/common.py:77-88` (`tracked_files` and `worktree_files` call `git ls-files` without `-z`).
- **What is wrong:** git prints a path with any non-ASCII letter in quotes with escape codes (`"scripts/na\303\257ve.mjs"`). The tools take that text as the path, find no such file, and drop it. So the file is not in the zip, not seen as changed code, not checked by `doccheck`, and not in the worktree hash. `tree_hash_commit` reads the same file from `git ls-tree`, where it is present, so the two hashes can never agree.
- **Why it matters:** a map or art file named with an accent is easy to add. The gate passes, the zip is built without the file, and every push to `main` is then refused with "its tree is not the one the gate stamped; run `gate` again". Running it again cannot help, and nothing names the file.
- **Suggested fix:** call `git ls-files -z` (and `ls-tree -r -z`) and split on the NUL byte, in every place a file list is read: `common.py:77-88`, `:498-510`, `:294-304`, and `guide.py:341`. Add a fixture file with an accent in its name so the tests hold it.
- **Checked:** proved. A new `scripts/naïve.mjs`, owned by `alpha`, on the fixture: the gate passed with "features touched: none" and "no code change under reviewPaths"; the built zip held 3 files, without it; after the commit, the push was refused by the hook. None of the five real repos has such a file today.

### MT-13 (Medium): a `unit` check is counted as "by unit tests" on its tag alone

- **Status:** open.
- **Where:** `modtools/gate.py:75-83` (the tests run only when `tests` is set; otherwise a note); `:113-115` (a `unit`-tagged check with no result line is counted and skipped).
- **What is wrong:** a check tagged `{unit}` needs no line in the record. The gate adds it to "N by unit tests" whether or not a `tests` command is configured, and without any link between the check id and a test that ran.
- **Why it matters:** the gate's summary line is what the report to Rhea is built from. "1 by unit tests" can be printed in a repo where no test ran, or where the test for that id was deleted. The Angel bot's review asked for the same link from its side (its `{unit}` ids with no matching test title).
- **Suggested fix:** refuse a `unit` tag when `tests` is unset ("al-2 is tagged unit but no tests command is configured"). Then close the loop: have the `tests` command print the ids it covered (one `covered: al-2` line each, or the ids in the test titles) and have the gate require every touched `unit` id to appear in that output.
- **Checked:** proved. With `tests` set to an empty string in the fixture's config, the gate printed "note no `tests` command configured" and then "checks: 2 pass, 1 by unit tests, 1 not run".

### MT-14 (Medium): the build lock's token lives only in the clone

- **Status:** open.
- **Where:** `modtools/guide.py:48-55` (`lock_token` keeps a random token in the clone's own git config); `:56-78` (`plan_home`).
- **What is wrong:** two things.
  1. The lock in the plan names a token, and "this chat" is whoever has that token in `.git/config`. A cloud sandbox can be rebuilt between turns. The same thread, in a fresh clone, is then told "another chat is building ... Stop and tell Rhea", and only `--take-over` with her words clears it.
  2. `plan_home` calls the plan saved when the checked-out branch is level with its upstream. A plan committed and pushed to a side branch (the default for cloud threads is a `claude/...` branch) passes, though no other chat reading `main` can see the lock.
- **Why it matters:** the first stops honest work and sends a false alarm to Rhea. The second is the opposite: two chats can each hold "the" lock on different branches.
- **Suggested fix:** let `guide start` accept an optional `--chat <name>` (the thread's title or id) and write it in the lock line; the same name in a new clone re-takes its own lock and writes a new token. In `plan_home`, compare with `origin/<mainBranch>` of the plan's repo, not with `@{u}`.
- **Checked:** proved. `guide start 0.2.0` on the fixture, record pushed, repo cloned afresh, `guide start 0.2.0` again in the clone: "another chat is building fixmod (0.2.0, started ...)". With the plan committed and pushed only to a branch named `claude/side`, `plan_home` reported no problem.

### MT-15 (Low): `gate --check` edits the record, and a misspelt flag runs the real gate

- **Status:** open.
- **Where:** `modtools/gate.py:93` (`write_features_touched` runs inside `run_checks`); `:371-391` (`main` tests only for the exact strings `--hook` and `--check`).
- **What is wrong:** the "dry run" adds the `- <feature> (from the diff)` lines to the change record. And any unknown argument is ignored, so `gate --chek` is a full gate: it builds the zip and writes the stamp.
- **Why it matters:** a dry run that changes a tracked file leaves the tree dirty for the next step; a typo doing the real thing is a surprise at the worst moment.
- **Suggested fix:** pass a `dry` flag into `run_checks` and skip the write; refuse unknown arguments with the usage text.
- **Checked:** proved. The record gained "- alpha (from the diff)" after `gate --check`; `gate --chek` exited 0 and left a stamp file.

### MT-16 (Low): `pass` needs no note

- **Status:** open.
- **Where:** `modtools/common.py:443` (`RESULT_RE`); `modtools/gate.py:119-127` (only `not run` is tested for an empty note).
- **What is wrong:** `- al-1 pass` and `- al-1 pass:` are accepted. The README and the record template ask for "pass: what was seen".
- **Why it matters:** "what was seen" is the evidence a reviewer reads against the chat. A bare `pass` is a tick with nothing behind it.
- **Suggested fix:** treat an empty note on `pass` like an empty reason on `not run`, and ask for a few words.
- **Checked:** proved. Three bare `pass` lines: the gate printed "checks: 3 pass" and passed.

### MT-17 (Low): the gate and `finish` disagree about a doc-only release

- **Status:** open.
- **Where:** `modtools/gate.py:138-149` (no code change: review not required); `modtools/guide.py:429-433` (`finish` requires non-empty Features touched, Checks and Review).
- **What is wrong:** a release that changes only docs passes the gate with those three sections empty. `finish` then refuses the same record for those three sections.
- **Why it matters:** the chat has to write filler lines into a pushed record after the gate, then gate and push again.
- **Suggested fix:** have `finish` ask the same question the gate asked (did code change under `reviewPaths`, was any feature touched), or have the gate require `- none` in each section so both agree.
- **Checked:** proved. A wording-only change to a feature doc: gate passed; `finish` listed "section `Features touched` is empty", "`Checks` is empty", "`Review` is empty".

### MT-18 (Low): the doc name check gives false alarms, and can miss a real one beside them

- **Status:** open.
- **Where:** `modtools/doccheck.py:52` (the pattern `` `([^`\n]{2,80})` `` over the whole doc).
- **What is wrong:** backticks are paired from the left with no idea of where a span starts. A code span longer than 80 characters is skipped, and its closing backtick then opens a "span" made of the prose that follows. Fenced code blocks are scanned too, so a JavaScript template literal inside one does the same.
- **Why it matters:** the check reports ordinary words as missing names (the README already warns about the 80-character case), and while the pairing is shifted it does not look at the real names on that line.
- **Suggested fix:** remove fenced blocks before scanning (` ```...``` `), and pair backticks properly: match `` `[^`\n]+` `` first, then ignore spans over 80 characters instead of letting them shift the rest.
- **Checked:** proved. A 90-character span followed by two real spans: `doccheck` reported `prose`, `realName` and `again` as missing and did not report the name that was really missing. A fenced block holding a template literal: reported `total` and `${noSuchFn`.

### MT-19 (Low): feature docs are parsed loosely

- **Status:** open. None of these bites in the five real repos today (their docs were checked for each).
- **Where:** `modtools/common.py:102-131` (`parse_frontmatter`); `:165-207` (`Feature`, `load_features`); `modtools/doccheck.py:64-85` (`check_ids`).
- **What is wrong:**
  1. Any line anywhere in a doc shaped `- (word) text` is a check. A dated bullet under Decisions, `- (2026-11-09) ...`, becomes a required check with the id `2026-11-09`.
  2. Tags are free text. `{livee,plyer}` is accepted, and a misspelt `unit` silently turns a unit check into one that needs a recorded result (or the reverse).
  3. Two docs with the same `feature:` name: the second replaces the first with no message.
  4. `files: scripts/alpha.mjs` without brackets is read as a list of single letters, and the errors name files called `s`, `c`, `r`.
- **Suggested fix:** read checks only from the `## Checks` section; keep a list of known tags (`live`, `unit`, `player`, `shared:<feature>` are the only ones in use) and refuse others; refuse a duplicate feature name; accept a bare value in the frontmatter as a one-item list.
- **Checked:** proved, each on the fixture. The real docs' tags and check lines were counted read-only: 812 checks, tags `live`, `shared`, `unit`, `player` only, no check-shaped line outside a Checks section.

### MT-20 (Low): version checks

- **Status:** open.
- **Where:** `modtools/gate.py:56` (`== version` is the only test); `modtools/gate.py:58` then `common.py:294-304` (the base is first used by `git diff` several steps later); `modtools/guide.py:294-317` (`latest_record_version`).
- **What is wrong:**
  1. "Bumped" means "not the same string". A manifest that goes from 0.2.0 to 0.1.9 passes.
  2. When the record's `base` commit is not in the clone (a shallow clone), the gate prints "ok ... bumped since", runs doccheck, the scan and the unit tests, and only then stops with "git diff ... bad object".
  3. `latest_record_version` returns nothing when the newest record has no `base` line, so `finish` with no version checks no record at all.
- **Suggested fix:** compare versions as numbers and refuse a lower one; test `git cat-file -e <base>` first and print the cure ("run `git fetch --unshallow`"); let `latest_record_version` use `record_versions` (see MT-25).
- **Checked:** 1 and 3 read; 2 proved (a record whose base was set to an unknown commit).

### MT-21 (Low): dates and times are the computer's clock with no zone

- **Status:** open.
- **Where:** `modtools/gate.py:310` (the stamp); `modtools/guide.py:138` (the lock's `started`), `:162` (the record's `started`), `:514` (the recheck date).
- **What is wrong:** all four use `datetime.now()` or `date.today()` on whatever machine runs the tool. A cloud sandbox runs in UTC; Rhea's rule is US Eastern. Nothing marks which it is.
- **Why it matters:** a lock "started 2026-12-11T14:54" was written at 9:54 AM her time. After 7 PM Eastern, a record's `started` date is tomorrow's.
- **Suggested fix:** one helper in `common.py` that returns the time in `America/New_York` (`zoneinfo`, in the standard library) and writes the zone into the text, used in all four places.
- **Checked:** read; the lock line above was printed during this review's own runs.

### MT-22 (Low): on Windows the path separators would not match git's

- **Status:** open.
- **Where:** `modtools/common.py:201` (`rel = os.path.join(cfg["features"], fn)`) and `:410` (`record_path`), compared with git's output in `modtools/gate.py:100` (`feats[n].path in changed`).
- **What is wrong:** on Windows `os.path.join` gives `docs/features\alpha.md`; git always prints `docs/features/alpha.md`. Step 6 ("every touched feature's doc changed") would then fail for every feature, and the feature index would be written with backslashes.
- **Why it matters:** the tools are run in cloud sandboxes today, where this cannot show. A thread on one of Rhea's Windows PCs would hit it at the first gate.
- **Suggested fix:** build repo-relative paths with `"/".join(...)` (or `posixpath.join`), and keep `os.path.join` only for opening files.
- **Checked:** reasoned, not run: there is no Windows machine in this sandbox.

### MT-23 (Low): command line rough edges

- **Status:** open.
- **Where:** `modtools/guide.py:711-760` (`opt`, `main`); `:258-279` (`report`).
- **What is wrong:**
  1. `--keep` as the last word, with no value, stops `finish` with a Python traceback (`'NoneType' object has no attribute 'split'`).
  2. A misspelt flag is read as a version: `guide finish --recheked "..."` answers "no change record at docs/changes/--recheked.md; run `guide start --recheked` first".
  3. `guide -h` only works inside a mod repo ("no .modtools.json found"), though `guide traps` works anywhere.
  4. `guide --diff` exits 0 when it found unowned code, if any feature was touched as well. A script chaining on the exit code would carry on.
- **Suggested fix:** move to `argparse` with sub-commands (it is in the standard library): unknown flags, missing values and `-h` are then handled once for every command. Return 1 from `report` whenever `unowned` is non-empty.
- **Checked:** proved, each of the four.

### MT-24 (Low): the "generic" tools carry this project's names, and the template is one module's config

- **Status:** open.
- **Where:** `modtools/guide.py:464-471` (`RECHECK_LIST` names `docs/mod-roadmap.md` and `docs/docs-index.md`); `:573` (every handoff says "Read memory preferences.md first."); `templates/modtools.json`.
- **What is wrong:**
  1. The README says a module's `.modtools.json` holds what is particular to it. But the recheck list and the handoff's first line are fixed text in the code, naming this project's private docs and a memory file. Whether "Read memory preferences.md first." is still right is worth a look: the working rules now tell threads in the coordinator project to read the project instructions instead.
  2. The template is the Encounter Builder's config: `functionOwned` names `fight.mjs` and `turn.mjs`, and `setupChecks` asks for the Survey Sheet repo and its test data. A new module that copies it gets two files it does not have marked function-owned.
  3. The template has no `protocol2From` or `lessonScopeFrom`. Without `protocol2From`, deleting the `protocol: 2` line from a record switches rules 10 to 14 off (the code comment at `common.py:617` says the key exists to stop exactly that). All five repos set both today; the next new module would not.
- **Suggested fix:** move the recheck list and the handoff's opening line into config (`handoff.first`, `recheckList`), with today's text as each module's value. Make the template neutral (`functionOwned: []`, one example `setupChecks` line marked as an example) and add `protocol2From` and `lessonScopeFrom` set to `0.1.0`.
- **Checked:** read.

### MT-25 (Low): code quality

- **Status:** open.
- **What was found:**
  1. **Four copies of one helper.** `record_versions` (`common.py:604`), `latest_record_base` (`guide.py:294`), `latest_record_version` (`:311`) and `prev_record_version` (`:320`) each list the change records and sort them by version, each a little differently (MT-20.3 comes from one of them). One function in `common.py` returning the sorted versions would serve all four.
  2. **Two functions do too much.** `Gate.run_checks` is 117 lines and `Gate.protocol2` 86 (`gate.py:46`, `:164`); `cmd_start` is 99 and `cmd_finish` 70 (`guide.py:123`, `:474`). Each gate rule as its own small method, run from a list, would make MT-1 to MT-3 easier to fix and to test one at a time.
  3. **An unused variable**, `base_sha`, at `common.py:335`; `map_changes` also takes `root` and never uses it.
  4. **An unclosed file** at `guide.py:344` (`open(...).read()` with no `with`): the three warnings in the test run.
  5. **A shallow config merge.** `load_config` (`common.py:58-67`) copies the defaults one level deep. A module that sets `"staleCheck": {"index": "docs/docs-index.md"}` loses the default `ignore` list and `baseline`, and the same goes for `zip` and `handoff`. Line 66 can also write into the shared default `zip` dict.
  6. **One git process per file** in `tree_hash_worktree` (`common.py:493`). It is fast enough today (0.4 s for the Encounter Builder's 170 files); `git hash-object --stdin-paths` does it in one call if it ever matters.
- **Checked:** read; item 3 by pyflakes, item 4 by the test run, item 6 timed on two real repos.

### MT-26 (Low): the tools' own safety net

- **Status:** open.
- **Where:** `selfhooks/pre-push`; `tests/`; no `.github/` folder.
- **What is wrong:**
  1. Nothing runs the tests automatically. The repo's own hook must be switched on by hand in each clone (`git config core.hooksPath selfhooks`), and it was off in this review's clone. Five repos release through these scripts.
  2. The self-hook writes its log to the fixed path `/tmp/modtools-selftest.log`.
  3. Some tests assert exact sentences from the live `docs/foundry-traps.md`. A traps edit already broke the suite once (commit `82e98ec`). Traps are added by every mod chat, so this will recur.
  4. One test's name claims more than is true: `test_no_verify_is_the_only_way_round`. MT-1, MT-3 and MT-4 are ways round that need no `--no-verify`.
  5. The suite takes about 40 seconds because each of the 76 tests builds a fresh repo and bare remote.
- **Suggested fix:** for 1, a 15-line GitHub Action that runs the unit tests on every push would cost nothing and touches no module; the README records that Actions were deferred by Rhea, so ask her first. Failing that, have `guide` and `gate` warn when run from a tools checkout whose self-hook is off. For 3, point those tests at a small traps file inside `tests/`. For 5, build the fixture once per test class and copy it.
- **Checked:** read; the test run and its timing are in the table above.

### MT-27 (Low): the README and the code have drifted in a few places

- **Status:** open.
- **What was found:**
  1. `README.md:184` says the tests cover "the seven protocol-2 rules"; the gate's own list (`gate.py:17-26`) has five protocol-2 conditions, 10 to 14. The "seven" are the seven changes agreed on 2026-11-08.
  2. The config key `externalNames` is never named in the README (step 5 of the setup names the file, not the key that moves it).
  3. `gate.py:9-26` lists rule 14 last, but the code checks it before rules 11 to 13.
- **Suggested fix:** correct the three lines. Longer term, generate the README's rule list from the gate's rule table once MT-25.2 is done, so they cannot drift.
- **Checked:** read.

## Ways to improve (not faults)

- **A lint step in the gate.** The Encounter Builder review asked for one: the modules have no build step, so a typo in a rarely run branch is found only when that branch runs live. A config key `lint` (a command, like `tests`) run at step 4 would serve every module. `node --check` on each script is a free first version with no packages.
- **Write the tools' commit into the stamp.** The stamp says which tree passed, not which version of the gate judged it. One more field (`git rev-parse HEAD` of the tools checkout) makes "this passed before the rule was tightened" answerable.
- **A `guide doctor` command.** One read-only command that prints: hook on or off, word list present and its age, config keys missing compared with the template, the plan's lock, the tools checkout's commit and whether it is behind its remote. Most "the gate refused and I don't know why" moments are one of these.
- **Say what was skipped.** `doccheck` and the tree hash silently leave out files they cannot read. A closing line such as "3 files skipped: a.zip, b.pdf, c.webp" costs nothing and would have exposed MT-12 at once.
- **The traps doc's size.** `docs/foundry-traps.md` is 97 KB; section 8 alone is 151 bullets and 73 KB, and `guide traps --section 8` prints all of it. Splitting section 8 by subject (combat, canvas, documents, dialogs...) would keep a whole-section read affordable. `guide traps` could also print the size before a whole-section print.

## What was checked

- Every line of `modtools/common.py` (815), `guide.py` (759), `gate.py` (391), `doccheck.py` (132) and `scan.py` (79), the four entry scripts, `githooks/pre-push`, `selfhooks/pre-push`, `.gitignore`, the three templates, `README.md` (185 lines), `tests/fixture.py` (149) and `tests/test_tools.py` (1,022).
- The tools' tests, with coverage; pyflakes.
- The experiments named under each finding, on the fixture repo.
- Read-only on the five real repos that use the tools: `doccheck`, the feature docs' checks and tags, their `.modtools.json` against the defaults, their hook file against this one.
- Read-only against the private plan repo: `stale_docs` for each module.
- This file itself: scanned with the private word list before it was pushed.

## What was not checked

- **No gate was run in a real mod repo**, and nothing was pushed to one. Every gate and hook result above is from the fixture.
- **`docs/foundry-traps.md` was not reviewed as content.** Its structure and size were looked at; whether each of its Foundry and PF2e facts is still true was not, and cannot be without a live server.
- **Windows** (MT-22), and Python versions other than 3.13.
- **Nothing live:** no Foundry server, world or browser was touched or read.
- **The Survey Sheet and the bridge** do not use these tools (no `.modtools.json`), so nothing here was tried against them.
- **Whether a finding is already known or planned.** The README's own "Lessons" were read and are not repeated here; the private plan docs were not searched for each finding.
