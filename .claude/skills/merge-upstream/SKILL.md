---
name: merge-upstream
description: Merge new upstream SonarSource sonarlint-vscode release tags into Riverside OpenEdge-<major>.<minor> branches, set the language server version and the extension version to <major>.<minor>.99001, then list what to test. Use when asked to merge, integrate or upgrade to an upstream sonarlint-vscode tag or release.
argument-hint: "[upstream-tag]"
---

# Merging new upstream releases

Upstream tag to merge: `$ARGUMENTS`

If a tag is given, merge only that one. If empty, merge every upstream release tag newer than the latest `OpenEdge-x.y` branch, oldest first, each one on its own branch created from the previous one. **Never push** unless explicitly asked.

1. `git fetch upstream --tags`, then list release tags with `git tag --sort=v:refname | grep -E '^[0-9]+\.[0-9]+\.[0-9]+\+[0-9]+$'`.
   - Upstream release tags look like `5.3.0+80328` (`x.y.z+build`). Only these are merged.
   - Only one branch per `x.y`: when several patch tags exist (`5.2.0+…`, `5.2.1+…`, `5.2.3+…`), merge only the latest one.
2. Create the branch from the previous OpenEdge branch:
   `git checkout -b OpenEdge-x.y OpenEdge-<previous>`
3. Merge the tag: `git merge --no-ff --no-edit <tag>` (default message: `Merge tag '<tag>' into OpenEdge-x.y`).
4. Resolve conflicts, then `git commit --no-edit`:
   - **Version** — `"version"` in `package.json` and `package-lock.json` (2 places): take the tag's side (`x.y.z`). It is changed in step 7.
   - **`package.json`** — keep the fork side for everything listed in `FORK.md`, and apply upstream's other changes (new settings, commands, views, dependency bumps...) translated to the fork naming:
     - `name: sonarlint-abl`, `displayName: CABL`, ABL description, `publisher: RiversideSoftware`, icon `images/sonarlint_wave_128px.png`, Riverside homepage / repository / bugs URLs
     - `keywords` reduced to `ABL`, `activationEvents: workspaceContains:openedge-project.json`, `extensionDependencies: RiversideSoftware.openedge-abl-lsp`
     - prefixes `sonarlint.` → `sonarlint-abl.` (settings), `SonarLint.` → `SonarLint.ABL.` and `SonarQube.` → `SonarQube.ABL.` (commands), category `CABL`, views `sonarlint-abl.` / `sonarqube-abl.`, language model tools `sonarqube-abl_XXX`
     - no SonarCloud settings/connections, no walkthrough, no languages other than ABL
     - `"jarDependencies": []` — the language server and analyzers are downloaded by the `Jenkinsfile`, ignore upstream analyzer and SLLS version bumps there (but note the upstream SLLS version for step 5)
   - **`package-lock.json`** — regenerate using `npm install`, never modify the file yourself. The root `.npmrc` (SonarSource's private registry) stays deleted.
   - **TypeScript sources (`src/**`, `test/**`, `its/**`, `dogfood/**`)** — apply the upstream change, but keep the fork renames: `sonarlint-abl.` setting keys, `sonarqube-abl.` context keys (`setContext`, instead of `sonarqube.`), `SonarLint.ABL.` / `SonarQube.ABL.` command ids, `sonarlint-abl.` / `sonarqube-abl.` view and webview ids (e.g. `sonarlint-abl.PluginStatuses`), no SonarCloud code paths. New upstream ids/keys introduced by the tag must be renamed the same way, otherwise the extension conflicts with the official one.
   - Fork-only files that must survive (usually merge cleanly): `Jenkinsfile`, `FORK.md`, `README.md`, `AGENTS.md`, `CLAUDE.md`, `.claude/skills/**`, `src/openedge/openedge.ts`, OpenEdge additions in `src/lsp/protocol.ts` / `src/lsp/server.ts` / `src/extension.ts`, `images/sonarlint.svg`, `images/sonarlint_wave_128px.png`.
   - Sanity checks:
     - No conflict markers left: `git grep -n '^<<<<<<<'`.
     - `git grep -n "'sonarlint\.\|\"sonarlint\.\|SonarLint\.[a-z]\|SonarQube\.[a-z]" -- src package.json` should not show new upstream ids that were not renamed. Compare with the same command on the previous branch, which already shows a few.
     - Every context key used in a `when` clause of `package.json` is set with exactly the same name in `src` (`src/contextManager.ts`, `findingsTreeDataProvider.ts`). A mismatch gives no error: the view or menu just never shows up.
     - The file list of `git diff <tag> --name-only` (after the merge commit) should match the one of `git diff <previous-tag> <previous-merge> --name-only`, where `<previous-merge>` is `git log --first-parent --merges --grep='^Merge tag' -1 --format=%h OpenEdge-<previous>`, apart from files added/removed upstream and fork changes committed after `<previous-merge>`. Currently ~70 files.
     - `npm install && npm run compile` must succeed.
5. Commit `SLLS a.b.99001`, where `a.b` is the major.minor of the upstream `sonarlint-language-server` version in the tag's `jarDependencies` (`git show <tag>:package.json | grep -A1 '"sonarlint-language-server"'`, e.g. `5.3.0.78466` → `5.3.99001`; the SLLS version does not always match the extension version, e.g. extension 4.45 used SLLS 4.15). Change exactly one line: `def slintlsVersion` in `Jenkinsfile`.

   First check that `../sonarlint-language-server` has branch `OpenEdge-a.b` whose project version is `a.b.99001` (`git -C ../sonarlint-language-server show OpenEdge-a.b:pom.xml | grep -m2 '<version>'`). If not, stop and ask. Skip this commit if the SLLS version did not change.
6. Only when asked: commit `CABL <version>` to bump `def cablVersion` (and `def prgsRulesVersion` if needed) in `Jenkinsfile`.
7. Commit `Version x.y.99001`: set `"version"` to `x.y.99001` in `package.json` and in both places at the top of `package-lock.json` (also for patch tags: `5.2.3` becomes `5.2.99001`). Later fork releases on the same branch increment the counter (`x.y.99002`, ...).

Commit messages for steps 5 to 7 are only the title (`SLLS 5.3.99001`, `CABL 3.8.1`, `Version 5.3.99001`), plus the attribution trailer.

8. Write the list of items to test in this version (one list per merged tag). Change nothing in the repository: the list goes in the final answer.
   - Collect the upstream changes with `git log --no-merges --oneline <previous-tag>..<tag>` and `git diff --stat <previous-tag> <tag>`. `<previous-tag>` is the upstream tag of the merge before this one: second line of `git log --first-parent --merges --grep='^Merge tag' -2 --format=%s OpenEdge-x.y`. Upstream PR numbers and `SLVSCODE-` ticket ids are in the commit titles.
   - Read the diff of every commit that changes production code: `src/**`, `webview-ui/**`, `styles/**`, and `package.json` (settings, commands, menus, `when` clauses). Commit titles alone are not enough to say what to test.
   - Keep only what can affect the fork: OpenEdge analysis in VSCode, standalone and connected mode with SonarQube Server.
   - Leave out:
     - analyzers and languages that the fork doesn't ship (java, javascript, php, python, iac, C/C++ compilation database, C# / OmniSharp, notebooks...)
     - SonarQube Cloud, walkthrough and Labs features, disabled in the fork. Check that they are still disabled after the merge: new upstream code can bring them back.
     - CI, test-only and build-only changes, `dogfood/**`, `its/**`. Exception: keep `build-sonarlint/**`, `webpack.config.js` and `.vscodeignore` changes, as they affect the content of the VSIX files.
     - Don't guess from the title: check that the feature can be reached in the fork (command or view in `package.json`, registration in `src/extension.ts` and `src/commandsManager.ts`).
   - Dependency updates: group them in one item, with the feature that exercises them. Ignore development dependencies. Give one its own item only if it is a major version or is likely to change behavior (e.g. `vscode-languageclient` → server start, requests and notifications). If `engines.vscode` changes, add an item to test with the minimum VSCode version.
   - SLLS update: when step 5 changes `a.b`, add one item that refers to the test list of the `merge-upstream` skill in `../sonarlint-language-server` for that version (which refers to the one of `../sonarlint-core`). Don't redo these lists here, but do test the code of this repository that was adapted to the new server.
   - Protocol: compare `src/lsp/protocol.ts` and `src/lsp/client.ts` with `SonarLintExtendedLanguageServer` and `SonarLintExtendedLanguageClient` on branch `OpenEdge-a.b` of `../sonarlint-language-server`. List separately any request or notification that exists on one side only, or with different parameters, with the calling file.
   - Give extra attention to code that the fork customizes: files with conflicts in step 4, and the files of `git diff --stat <tag> HEAD -- src package.json build-sonarlint`. Mainly:
     - `src/openedge/openedge.ts`, and its requests in `src/extension.ts` and `src/lsp/protocol.ts`: project configuration and encoding read from the ABL extension (`getOpenEdgeConfig`), wait for the end of the compilation (`waitForOpenEdgeCompilation`)
     - `src/extension.ts`: server initialization options (`productKey`, settings read from `sonarlint-abl`), views registered, Labs disabled
     - `src/lsp/server.ts`: only `sonaroe.jar` and `progress.jar` passed to the server. Also look for new upstream analyzers added to the list.
     - `src/util/commands.ts`, `src/commandsManager.ts`: command ids. The ids sent by the server (`CommandManager` in `../sonarlint-language-server`) must match.
     - `src/contextManager.ts` and the `when` clauses of `package.json`: views, menus and buttons shown or hidden
     - `src/settings/connectionsettings.ts`: SonarCloud connections always empty
     - `src/util/util.ts`, `src/util/requirements.ts`: extension id, Java lookup (`sonarlint-abl.ls.javaHome`)
     - `src/statusbar/statusBar.ts`, `src/help/constants.ts`, `src/util/logging.ts`: CABL name and Riverside links. Also look for new upstream texts and links with `SonarQube for IDE` or SonarCloud.
     - `src/languageModelTools/**`: tool names prefixed with `sonarqube-abl_`, identical in `package.json`
     - `build-sonarlint/constants.mjs`: platforms of the VSIX files
   - For each item, give: what to do, the expected result, and the source (commit or ticket). Sort by risk, highest first.
   - End with these smoke tests, needed for every version, on the VSIX files built by Jenkins:
     - installation of the universal package (with a local Java) and of the Windows and Linux packages (with the bundled JRE), as a new installation and as an upgrade from the previous version: settings, connections and bindings are kept
     - the extension starts when opening a folder with `openedge-project.json`, without error in the `CABL` output, with the expected versions of the server and of the analyzers
     - standalone analysis of an OpenEdge project: issues found on `.p`, `.w`, `.cls` and `.df` files when opening and when saving the file, displayed in the Problems and `CABL Findings` views, rule description displayed
     - analysis of a file with non-ASCII characters in a non-UTF-8 project: issues at the right position
     - quick fix applied on a saved file
     - rule deactivated, then reactivated from the Rules view; automatic analysis disabled, then enabled from the status bar
     - connected mode: create a SonarQube Server connection, bind an OpenEdge project, synchronize, check that issues and quality profile match the server. No SonarQube Cloud option is displayed.
     - every view of the CABL containers is displayed, and their buttons and context menus work (no `command not found` error)
     - official SonarQube extension installed next to this one: both start, with no conflict on commands, views or settings
   - Finally, list in one line the changes that were left out and why, so that the selection can be checked. Say so if a change could not be assessed.
