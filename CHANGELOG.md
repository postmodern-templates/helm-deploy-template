# Changelog

## 0.4.4 (2026-12-31)

### Features

- update versions that renovate: comments mark in src/'s YAML (#221)

## 0.4.3 (2026-12-25)

### Features

- let Standard projects skip release tooling ([postmodern-templates/repo-template#1399](https://github.com/postmodern-templates/repo-template/issues/1399))
- let CI read secrets from Azure Key Vault ([postmodern-templates/repo-template#1400](https://github.com/postmodern-templates/repo-template/issues/1400))
- add a None choice to zensical_target ([postmodern-templates/repo-template#1403](https://github.com/postmodern-templates/repo-template/issues/1403))
- let descendant templates turn on Ruff for their projects ([postmodern-templates/repo-template#1424](https://github.com/postmodern-templates/repo-template/issues/1424))
- hold Renovate updates until releases are a week old ([postmodern-templates/repo-template#1427](https://github.com/postmodern-templates/repo-template/issues/1427))
- open Renovate PRs for vulnerable pins via OSV ([postmodern-templates/repo-template#1428](https://github.com/postmodern-templates/repo-template/issues/1428))
- turn on Dependabot alerts for GitHub projects ([postmodern-templates/repo-template#1430](https://github.com/postmodern-templates/repo-template/issues/1430))
- add malware alerts to the GitHub setup checklist ([postmodern-templates/repo-template#1433](https://github.com/postmodern-templates/repo-template/issues/1433))
- replace actionlint with jactionlint ([postmodern-templates/repo-template#1435](https://github.com/postmodern-templates/repo-template/issues/1435))
- flag abandoned dependencies in Monthly Maintenance ([postmodern-templates/repo-template#1437](https://github.com/postmodern-templates/repo-template/issues/1437))
- run jactionlint's default profile ([postmodern-templates/repo-template#1438](https://github.com/postmodern-templates/repo-template/issues/1438))
- credit the author in All Contributors on first copy ([postmodern-templates/repo-template#1439](https://github.com/postmodern-templates/repo-template/issues/1439))
- run every prek hook when a tool pin or config changes ([postmodern-templates/repo-template#1443](https://github.com/postmodern-templates/repo-template/issues/1443))
- group Renovate's Actions, linter, and test dependency updates ([postmodern-templates/repo-template#1448](https://github.com/postmodern-templates/repo-template/issues/1448))
- lock mise tools and install them --locked in CI ([postmodern-templates/repo-template#1466](https://github.com/postmodern-templates/repo-template/issues/1466))
- relock mise on Renovate branches ([postmodern-templates/repo-template#1467](https://github.com/postmodern-templates/repo-template/issues/1467))
- self-host the docs site's Google Fonts ([postmodern-templates/repo-template#1476](https://github.com/postmodern-templates/repo-template/issues/1476))
- pin Renovate's Dependency Dashboard issue on GitHub ([postmodern-templates/repo-template#1477](https://github.com/postmodern-templates/repo-template/issues/1477))
- audit pinned tool versions in the Repo Health Check ([postmodern-templates/repo-template#1478](https://github.com/postmodern-templates/repo-template/issues/1478))
- stage formatter fixes in the commit that triggers them ([postmodern-templates/repo-template#1479](https://github.com/postmodern-templates/repo-template/issues/1479))
- add prek's shebang and executable-bit hooks ([postmodern-templates/repo-template#1482](https://github.com/postmodern-templates/repo-template/issues/1482))
- make template update alerts optional ([postmodern-templates/repo-template#1483](https://github.com/postmodern-templates/repo-template/issues/1483))
- add GitHub topics to Template projects ([postmodern-templates/repo-template#1484](https://github.com/postmodern-templates/repo-template/issues/1484))
- scan commits for secrets with betterleaks ([postmodern-templates/repo-template#1493](https://github.com/postmodern-templates/repo-template/issues/1493))
- release fixes from release/<major>.x maintenance branches ([postmodern-templates/repo-template#1494](https://github.com/postmodern-templates/repo-template/issues/1494))
- add a start-release-line task that starts a maintenance line ([postmodern-templates/repo-template#1503](https://github.com/postmodern-templates/repo-template/issues/1503))
- let copier-update stay within the parent template's major ([postmodern-templates/repo-template#1504](https://github.com/postmodern-templates/repo-template/issues/1504))
- separate a new parent major from same-major update notices ([postmodern-templates/repo-template#1506](https://github.com/postmodern-templates/repo-template/issues/1506))
- let a template drop Azure DevOps with template_offers_azdo ([postmodern-templates/repo-template#1507](https://github.com/postmodern-templates/repo-template/issues/1507))

### Fixes

- list mise's python package name in the parent-dependencies rule ([postmodern-templates/repo-template#1396](https://github.com/postmodern-templates/repo-template/issues/1396))
- pass Key Vault settings into the Azure Pipelines steps template ([postmodern-templates/repo-template#1407](https://github.com/postmodern-templates/repo-template/issues/1407))
- pin integration test runs to the commit they start at ([postmodern-templates/repo-template#1408](https://github.com/postmodern-templates/repo-template/issues/1408))
- map Key Vault secrets to pipeline names with job variables ([postmodern-templates/repo-template#1409](https://github.com/postmodern-templates/repo-template/issues/1409))
- leave the setup checklist out of the Key Vault test summary ([postmodern-templates/repo-template#1411](https://github.com/postmodern-templates/repo-template/issues/1411))
- group pytest's two Renovate dependency names ([postmodern-templates/repo-template#1418](https://github.com/postmodern-templates/repo-template/issues/1418))
- run Python tools on mise's pinned Python ([postmodern-templates/repo-template#1419](https://github.com/postmodern-templates/repo-template/issues/1419))
- skip Python x.y.0 releases for the mise pin ([postmodern-templates/repo-template#1421](https://github.com/postmodern-templates/repo-template/issues/1421))
- rebase Renovate PRs only on conflict ([postmodern-templates/repo-template#1422](https://github.com/postmodern-templates/repo-template/issues/1422))
- give the mise Python pin its own Renovate branch ([postmodern-templates/repo-template#1425](https://github.com/postmodern-templates/repo-template/issues/1425))
- drop redundant dependencyDashboard setting ([postmodern-templates/repo-template#1426](https://github.com/postmodern-templates/repo-template/issues/1426))
- show the full version in Renovate major-update titles ([postmodern-templates/repo-template#1429](https://github.com/postmodern-templates/repo-template/issues/1429))
- stop Renovate raising mise's min_version to each release ([postmodern-templates/repo-template#1440](https://github.com/postmodern-templates/repo-template/issues/1440))
- skip the PR title check on Renovate PRs ([postmodern-templates/repo-template#1446](https://github.com/postmodern-templates/repo-template/issues/1446))
- upload the Pages artifact in its own job before deploying ([postmodern-templates/repo-template#1447](https://github.com/postmodern-templates/repo-template/issues/1447))
- give each grouped Renovate update its own Dependency-Update footer ([postmodern-templates/repo-template#1451](https://github.com/postmodern-templates/repo-template/issues/1451))
- feed grep a here-string in the release version checks ([postmodern-templates/repo-template#1452](https://github.com/postmodern-templates/repo-template/issues/1452))
- skip the project's own Pages site in lychee ([postmodern-templates/repo-template#1454](https://github.com/postmodern-templates/repo-template/issues/1454))
- skip changes a prerelease shipped in template-update changesets ([postmodern-templates/repo-template#1455](https://github.com/postmodern-templates/repo-template/issues/1455))
- let Abandoned Dependencies find the issues it opened ([postmodern-templates/repo-template#1462](https://github.com/postmodern-templates/repo-template/issues/1462))
- let lychee ride out rate limits and brief server errors ([postmodern-templates/repo-template#1469](https://github.com/postmodern-templates/repo-template/issues/1469))
- relock mise after an update instead of merging its lockfiles ([postmodern-templates/repo-template#1471](https://github.com/postmodern-templates/repo-template/issues/1471))
- approve PR Validation's held run after relocking instead of dispatching ([postmodern-templates/repo-template#1472](https://github.com/postmodern-templates/repo-template/issues/1472))
- have each prek hook install only its own tool ([postmodern-templates/repo-template#1480](https://github.com/postmodern-templates/repo-template/issues/1480))
- install and run mike only for versioned GitHub Pages docs ([postmodern-templates/repo-template#1485](https://github.com/postmodern-templates/repo-template/issues/1485))
- lock zensical's dependency graph apart from mike ([postmodern-templates/repo-template#1486](https://github.com/postmodern-templates/repo-template/issues/1486))
- require mise 2026.12.10, whose lockfiles don't change on install ([postmodern-templates/repo-template#1488](https://github.com/postmodern-templates/repo-template/issues/1488))
- replace archived pytest-azurepipelines with JUnit results ([postmodern-templates/repo-template#1489](https://github.com/postmodern-templates/repo-template/issues/1489))
- sync root renovate.json's zensical group ([postmodern-templates/repo-template#1491](https://github.com/postmodern-templates/repo-template/issues/1491))
- stop flagging jinja2 and its extensions as abandoned ([postmodern-templates/repo-template#1492](https://github.com/postmodern-templates/repo-template/issues/1492))
- let the Repo Health Check integration check pass audit findings ([postmodern-templates/repo-template#1495](https://github.com/postmodern-templates/repo-template/issues/1495))
- move ryl's result cache under .cache ([postmodern-templates/repo-template#1496](https://github.com/postmodern-templates/repo-template/issues/1496))
- run the Dependabot alerts and topics migrations after the update ([postmodern-templates/repo-template#1498](https://github.com/postmodern-templates/repo-template/issues/1498))
- let verify-update rerun after a run that stopped partway ([postmodern-templates/repo-template#1500](https://github.com/postmodern-templates/repo-template/issues/1500))
- protect release/* only in projects that publish releases ([postmodern-templates/repo-template#1502](https://github.com/postmodern-templates/repo-template/issues/1502))
- list only a line's unshipped changes when it updates to a new major ([postmodern-templates/repo-template#1505](https://github.com/postmodern-templates/repo-template/issues/1505))
- keep start_release_line's pipeline name short for long repo names ([postmodern-templates/repo-template#1508](https://github.com/postmodern-templates/repo-template/issues/1508))
- run Prepare Release PR when a push creates a release line ([postmodern-templates/repo-template#1509](https://github.com/postmodern-templates/repo-template/issues/1509))
- let the Azure DevOps integration test see runs still in progress ([postmodern-templates/repo-template#1510](https://github.com/postmodern-templates/repo-template/issues/1510))
- find a release/* branch policy when listing Azure DevOps policies ([postmodern-templates/repo-template#1511](https://github.com/postmodern-templates/repo-template/issues/1511))
- wait for the first PR run before pushing again in the AzDO test ([postmodern-templates/repo-template#1512](https://github.com/postmodern-templates/repo-template/issues/1512))
- find a step's log when GitHub's archive lacks per-step files ([postmodern-templates/repo-template#1513](https://github.com/postmodern-templates/repo-template/issues/1513))
- limit PR link checks to changed files unless lychee changes ([postmodern-templates/repo-template#1514](https://github.com/postmodern-templates/repo-template/issues/1514))
- retry failed az polls in the AzDO integration test ([postmodern-templates/repo-template#1516](https://github.com/postmodern-templates/repo-template/issues/1516))
- keep a project's README images through template updates ([postmodern-templates/repo-template#1520](https://github.com/postmodern-templates/repo-template/issues/1520))
- keep removed README images from coming back on update ([postmodern-templates/repo-template#1523](https://github.com/postmodern-templates/repo-template/issues/1523))
- retry gh and az calls that fail with a transient error ([postmodern-templates/repo-template#1526](https://github.com/postmodern-templates/repo-template/issues/1526))
- requeue PR Validation when a merge to main expires its result ([postmodern-templates/repo-template#1528](https://github.com/postmodern-templates/repo-template/issues/1528))
- let the Key Vault integration test pass a descendant's answers ([postmodern-templates/repo-template#1529](https://github.com/postmodern-templates/repo-template/issues/1529))

## 0.4.2 (2026-12-07)

### Features

- let projects skip Renovate PRs for parent-template dependencies ([postmodern-templates/repo-template#1389](https://github.com/postmodern-templates/repo-template/issues/1389))

### Fixes

- configure rumdl for 0.3's list spacing and pre-Knope changelogs ([postmodern-templates/repo-template#1391](https://github.com/postmodern-templates/repo-template/issues/1391))

## 0.4.1 (2026-12-07)

### Fixes

- sync root copier.yml with the template's question set (#205)
- track helmfile with Renovate (#207)

## 0.4.0 (2026-11-20)

### Breaking Changes

#### Update to parent template 0.8.4

Replaces Trunk, release-please, and the Invoke tasks with mise, prek, and Knope, and restructures the workflows and docs. See the [parent's upgrade guide](https://postmodern-templates.github.io/repo-template/latest/maintaining/upgrading-from-0x/).

`k8s_envs` now lives in `copier.yml`'s `Helm Deploy Questions` region instead of an included `copier-deployment-envs.yml`. A child template moves its environments into that region, and its deploy pipeline is registered as `[<repo>] Deploy (Manual) - Helmfile Sync` on a new copy.

### Features

- apply parent template v0.7.13 (#172)

### Fixes

- add answers-file to update check (#170)
- repair .all-contributorsrc's merged JSON (#179)

## 0.3.13 (2025-09-10)


### Bug Fixes

* Remove duplicate files ([#156](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/156)) ([54da16a](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/54da16a5c33c6e824111164c78286247c98591a6))

## 0.3.12 (2025-09-10)


### Features

* Apply parent template v0.5.25 ([#154](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/154)) ([683827f](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/683827f6001660f870e71d0f0fc6374de4a88062))

## 0.3.11 (2025-09-10)


### Features

* Apply v0.5.24 ([#152](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/152)) ([b9c5bb4](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/b9c5bb4d7ba725fcbc59836d3cd0cddb29a0b84c))

## 0.3.10 (2025-09-10)


### Bug Fixes

* Fix release azdo pipelines ([#150](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/150)) ([622506a](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/622506aed483ace3c6aeeb63d4b3d680a9053c6e))

## 0.3.9 (2025-09-10)


### Features

* Apply parent template v0.5.23 ([#148](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/148)) ([db9e095](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/db9e095af895e88d520d4c9ae4eb4505503d6ce5))

## 0.3.8 (2025-09-08)


### Bug Fixes

* Restore python-slugify dependency ([#145](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/145)) ([078c5ad](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/078c5adb8d426952301ab2103ed39f24c5961878))

## 0.3.7 (2025-09-08)


### Features

* Apply parent template v0.5.22 ([#143](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/143)) ([6a7b5cd](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/6a7b5cd8f8a756ace5f9b80ed038a5a427813ff2))

## 0.3.6 (2025-09-08)


### Features

* Apply parent template v0.5.20 ([#139](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/139)) ([17760e1](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/17760e1490e3157692fa30cbfeb4b30c930a15d6))
* Apply parent template v0.5.21 ([#141](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/141)) ([4c23b78](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/4c23b7899f18cb0d11a0f5648f76cec3f883a653))


### Bug Fixes

* Move helmfile mise install location ([#142](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/142)) ([92b1bb0](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/92b1bb034cf3de369920753e23234607f2727c03))

## 0.3.5 (2025-09-05)


### Features

* Add per-release helm options ([#137](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/137)) ([0babc8f](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/0babc8feed0d76812efb2db18b76a5326bc75c04))

## 0.3.4 (2025-09-03)


### Features

* Apply parent template v0.5.17 ([#135](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/135)) ([29a2583](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/29a2583eeed14386766d3dfc073941bf4a2e5028))


### Bug Fixes

* Fix sample value in per-env values file ([#131](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/131)) ([340164c](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/340164cff3abe7c58f49faa000d3e52e910acab3))

## 0.3.3 (2025-08-29)


### Features

* Add ability to override display name for deployment environments ([#130](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/130)) ([4c96f43](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/4c96f436a344f8b9bee20bb2c7f024be99536c0b))
* Simplify deployment environment definitions ([#128](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/128)) ([1d3aab7](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/1d3aab7808fd0ad33053f5b6e612ba16e98695a6))

## 0.3.2 (2025-08-28)


### Features

* Apply parent remplate v0.5.13 ([#125](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/125)) ([310911f](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/310911fced971c93e82933fc1a8e3fb29343c575))
* Switch to helmfile-based deployment ([#127](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/127)) ([39877d5](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/39877d518c22df9efece456fee7db0b10adc8ce3))

## 0.3.1 (2025-06-02)


### Features

* Add mise config ([a581329](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/a5813292775c44776b04af10ece3153fcdaa747c))
* Apply parent template v0.3.44 ([c793659](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/c793659ff2ddeb219be959fd56c293a3e079c34b))
* Copier update to parent template v0.3.47 ([#114](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/114)) ([62cbcd2](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/62cbcd24e06961b01679a9c093c2f7490dc26f25))


### Miscellaneous

* **deps:** Update dependency rich to v14 ([#112](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/issues/112)) ([5134e5c](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/5134e5c31ea213568a3ec7fbdcfbe84187e7dfb6))

## 0.3.0 (2024-10-23)


### Features

* Apply parent template v0.3.0 ([9a4ecd8](https://github.com/natescherer/postmodern-helm-deploy-copiertemplate/commit/9a4ecd8a3cfd742f5b11c7f769c10aed1d4c8d54))
