# Agent instructions

## Riverside fork

This repository is Riverside Software's fork of SonarSource's sonarlint-vscode (extension `RiversideSoftware.sonarlint-abl`, branded "CABL").

- `origin` = Riverside-Software fork, `upstream` = SonarSource
- One branch per upstream release: `OpenEdge-x.y` (e.g. `OpenEdge-5.3`)
- Depends on the matching fork of sonarlint-language-server (`../sonarlint-language-server`, branches `OpenEdge-a.b`, versions `a.b.99001`)
- Fork rules are listed in `FORK.md` (renamed ids/settings/commands/views, no SonarCloud, ABL only, can be installed next to the official extension)

To merge new upstream releases, use the `merge-upstream` skill (`/merge-upstream [tag]`).

**Never push** unless explicitly asked.
