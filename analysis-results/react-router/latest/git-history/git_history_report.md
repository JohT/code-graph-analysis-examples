---
title: "Git History Report"
generated: "2026-12-01"
model_version: "v6.0.0"
dataset: "react-router-7.18.7"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 📜 Git History Report

## 1. Overview

This report analyses the **git commit history** of the codebase. It covers:

- **Directory commit statistics** — which directories change most frequently and by how many authors
- **Co-changed files** — files that are frequently committed together (coupling signals)
- **File change distribution** — how many files are changed per commit
- **Pairwise changed files** — direct co-change relationships between specific file pairs
- **Data quality** — ambiguous or unresolved file references in the git log
- **Git author wordcloud** — visual overview of contributor activity

> High commit frequency in a directory = refactoring hotspot. Files that always change together = co-location or module consolidation candidates.

## 📚 Table of Contents

1. [Overview](#1-overview)
1. [Directory Commit Statistics](#2-directory-commit-statistics)
1. [Co-Changed Files](#3-co-changed-files)
1. [File Change Distribution](#4-file-change-distribution)
1. [Pairwise Changed Files](#5-pairwise-changed-files)
1. [Files by Author](#6-files-by-author)
1. [Data Quality](#7-data-quality)
1. [Git Author Wordcloud](#8-git-author-wordcloud)
1. [Glossary and Column Definitions](#9-glossary-and-column-definitions)

---

## 2. Directory Commit Statistics

Commit frequency and author count per directory. High values = active, potentially complex.

### 2.1 Directory Commit Statistics (Table)

| directoryPath | directoryName | directoryParentPath | directoryParentName | mainAuthor | secondAuthor | thirdAuthor | authorCount | fileCount | commitCount | lastCreationDate | lastModificationDate | lastCommitDate | daysSinceLastCommit | daysSinceLastCreation | daysSinceLastModification | maxCommitSha | maxFileRelativePath | directoryPathLength | combinedDirectoriesCount |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router-7.18.7 | react-router-7.18.7 |  |  | Matt Brophy | github-actions[bot] | Remix Run Bot | 604 | 1197 | 4948 | 2026-11-24 | 2026-11-24 | 2026-11-24 | 7 | 7 | 6 | fff84b5f20f35c347c9d6313dfc603db0eac6e19 | react-router-7.18.7/typedoc.mjs | 1 | 1 |
| react-router-7.18.7/.agents/skills | .agents/skills | react-router-7.18.7 | react-router-7.18.7 | Matt Brophy | Brooks Lybrand | null | 2 | 7 | 12 | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | fadd6c490cc84abc560a2413ee6fa0f2617d098d | react-router-7.18.7/.agents/skills/react-router/references/rsc.md | 3 | 2 |
| react-router-7.18.7/.agents/skills/fix-bug | fix-bug | react-router-7.18.7/.agents/skills | skills | Matt Brophy | Brooks Lybrand | null | 2 | 1 | 8 | 2026-03-18 | 2026-06-04 | 2026-06-04 | 180 | 257 | 180 | d6f3a05d4124ae9c1f2f74c599f80d091268ce0c | react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | 4 | 1 |
| react-router-7.18.7/.agents/skills/implement-rfc | implement-rfc | react-router-7.18.7/.agents/skills | skills | Matt Brophy | null | null | 1 | 1 | 4 | 2026-05-07 | 2026-06-04 | 2026-06-04 | 180 | 208 | 180 | fadd6c490cc84abc560a2413ee6fa0f2617d098d | react-router-7.18.7/.agents/skills/implement-rfc/SKILL.md | 4 | 1 |
| react-router-7.18.7/.agents/skills/react-router | react-router | react-router-7.18.7/.agents/skills | skills | Brooks Lybrand | null | null | 1 | 5 | 1 | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 | react-router-7.18.7/.agents/skills/react-router/references/rsc.md | 4 | 1 |
| react-router-7.18.7/.agents/skills/react-router/references | references | react-router-7.18.7/.agents/skills/react-router | react-router | Brooks Lybrand | null | null | 1 | 4 | 1 | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 | react-router-7.18.7/.agents/skills/react-router/references/rsc.md | 5 | 1 |
| react-router-7.18.7/.github | .github | react-router-7.18.7 | react-router-7.18.7 | Matt Brophy | Michael Jackson | Michaël De Boey | 22 | 19 | 222 | 2026-05-26 | 2026-11-20 | 2026-11-20 | 11 | 189 | 10 | ff67b74a33c9f13fac28afc4923d0bf5628998ec | react-router-7.18.7/.github/workflows/test.yml | 2 | 1 |
| react-router-7.18.7/.github/ISSUE_TEMPLATE | ISSUE_TEMPLATE | react-router-7.18.7/.github | .github | Matt Brophy | Pedro Cattori | Tim Dorr | 13 | 3 | 51 | 2023-01-11 | 2026-06-04 | 2026-06-04 | 180 | 1419 | 180 | ff67b74a33c9f13fac28afc4923d0bf5628998ec | react-router-7.18.7/.github/ISSUE_TEMPLATE/documentation_isse.yml | 3 | 1 |
| react-router-7.18.7/.github/workflows | workflows | react-router-7.18.7/.github | .github | Matt Brophy | dependabot[bot] | Michael Jackson | 16 | 14 | 183 | 2026-05-26 | 2026-11-20 | 2026-11-20 | 11 | 189 | 10 | ff4c0712f7b24d38f51f7b967d7c31aeac531bed | react-router-7.18.7/.github/workflows/test.yml | 3 | 1 |
| react-router-7.18.7/decisions | decisions | react-router-7.18.7 | react-router-7.18.7 | Matt Brophy | Pedro Cattori | Michael Jackson | 10 | 20 | 69 | 2026-02-19 | 2026-06-04 | 2026-06-04 | 180 | 285 | 180 | ff67b74a33c9f13fac28afc4923d0bf5628998ec | react-router-7.18.7/decisions/template.md | 2 | 1 |

[Full data](./List_git_file_directories_with_commit_statistics.csv)

### 2.2 Directory Commit Statistics (Charts)



---

## 3. Co-Changed Files

Files committed together = logical coupling signal. May belong to the same conceptual unit or share a concern.

### 3.1 Co-Changed File Pairs

| firstFile | secondFile | commitCount |
| --- | --- | --- |
| react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | react-router-7.18.7/AGENTS.md | 3 |
| react-router-7.18.7/packages/react-router/__tests__/server-runtime/actions-test.ts | react-router-7.18.7/packages/react-router/lib/actions.ts | 3 |
| react-router-7.18.7/AGENTS.md | react-router-7.18.7/docs/community/contributing.md | 3 |
| react-router-7.18.7/docs/start/declarative/routing.md | react-router-7.18.7/docs/start/declarative/navigating.md | 3 |
| react-router-7.18.7/playground/rsc-vite/src/entry.rsc.tsx | react-router-7.18.7/playground/rsc-vite/src/entry.browser.tsx | 3 |
| react-router-7.18.7/packages/react-router/__tests__/Routes-location-test.tsx | react-router-7.18.7/packages/react-router/__tests__/route-matching-test.tsx | 4 |
| react-router-7.18.7/docs/api/utils/RouterContextProvider.md | react-router-7.18.7/docs/api/utils/createContext.md | 4 |
| react-router-7.18.7/integration/helpers/rsc-vite/src/entry.browser.tsx | react-router-7.18.7/playground/rsc-vite/src/entry.browser.tsx | 4 |
| react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | react-router-7.18.7/docs/community/contributing.md | 3 |
| react-router-7.18.7/packages/react-router/__tests__/Router-test.tsx | react-router-7.18.7/packages/react-router/__tests__/descendant-routes-warning-test.tsx | 3 |

### 3.2 Co-Changed File Pairs (All in One Commit)

Files changed together in a single large commit.

| firstFile | secondFile | commitCount |
| --- | --- | --- |
| react-router-7.18.7/packages/react-router-dom/package.json | react-router-7.18.7/packages/react-router/package.json | 607 |
| react-router-7.18.7/packages/react-router/CHANGELOG.md | react-router-7.18.7/packages/react-router/package.json | 433 |
| react-router-7.18.7/packages/react-router-dom/package.json | react-router-7.18.7/packages/react-router/CHANGELOG.md | 430 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | react-router-7.18.7/packages/react-router-node/CHANGELOG.md | 244 |
| react-router-7.18.7/packages/react-router-node/CHANGELOG.md | react-router-7.18.7/packages/react-router-serve/CHANGELOG.md | 244 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | react-router-7.18.7/packages/react-router-serve/CHANGELOG.md | 242 |
| react-router-7.18.7/packages/react-router-express/CHANGELOG.md | react-router-7.18.7/packages/react-router-node/CHANGELOG.md | 238 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | react-router-7.18.7/packages/react-router-express/CHANGELOG.md | 237 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | react-router-7.18.7/packages/react-router/CHANGELOG.md | 236 |
| react-router-7.18.7/packages/react-router-express/CHANGELOG.md | react-router-7.18.7/packages/react-router-serve/CHANGELOG.md | 236 |

### 3.3 Co-Changed With a Specific File

Shows all files that were changed together with another particular file.

| filePath | commitCount | coChangeRate | maxLift | avgLift |
| --- | --- | --- | --- | --- |
| react-router-7.18.7/packages/react-router-architect/CHANGELOG.md | 458 | 0.1009700176366843 | 2.5418083900226756 | 1.1153832920031839 |
| react-router-7.18.7/packages/react-router-dom/package.json | 440 | 0.04656084656084656 | 1.3968298368298369 | 0.3729376381160267 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | 415 | 0.10082604470359573 | 2.7287060657596367 | 1.0571947405908915 |
| react-router-7.18.7/packages/react-router/lib/router/router.ts | 413 | 0.034327986036073475 | 5.975456261799873 | 2.511089827344564 |
| react-router-7.18.7/packages/react-router-cloudflare/CHANGELOG.md | 393 | 0.0974702380952381 | 2.2554074446680077 | 1.0497684592392094 |
| react-router-7.18.7/packages/react-router/lib/dom/lib.tsx | 312 | 0.05782060785767235 | 9.552313883299798 | 2.5458297684428373 |
| react-router-7.18.7/packages/react-router/lib/components.tsx | 303 | 0.0407258064516129 | 3.828629032258065 | 1.6954512698906612 |
| react-router-7.18.7/packages/react-router-express/CHANGELOG.md | 301 | 0.09807754969045292 | 2.639075567502987 | 1.0479362280471638 |
| react-router-7.18.7/packages/create-react-router/package.json | 286 | 0.06163793103448276 | 0.9051724137931034 | 0.7027544583340375 |
| react-router-7.18.7/packages/react-router-architect/package.json | 283 | 0.0625829279080053 | 1.1175058258597557 | 0.705896855150409 |

[Full data](./List_git_files_that_were_changed_together_with_another_file.csv)

### 3.4 Co-Changed With a Specific File (All in One)

| filePath | commitCount |
| --- | --- |
| react-router-7.18.7/packages/react-router/package.json | 642 |
| react-router-7.18.7/packages/react-router-dom/package.json | 613 |
| react-router-7.18.7/packages/react-router/CHANGELOG.md | 496 |
| react-router-7.18.7/contributors.yml | 438 |
| react-router-7.18.7/packages/react-router-dev/package.json | 262 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | 251 |
| react-router-7.18.7/packages/react-router-node/CHANGELOG.md | 247 |
| react-router-7.18.7/packages/react-router-serve/CHANGELOG.md | 244 |
| react-router-7.18.7/packages/react-router-express/CHANGELOG.md | 239 |
| react-router-7.18.7/packages/react-router-architect/CHANGELOG.md | 215 |

### 3.5 Co-Changed Files (Charts)



---

## 4. File Change Distribution

Files changed per commit. High proportion of large commits = low commit granularity.

### 4.1 Files per Commit Distribution

| filesPerCommit | commitCount |
| --- | --- |
| 1 | 4668 |
| 2 | 1807 |
| 3 | 928 |
| 4 | 578 |
| 5 | 480 |
| 6 | 291 |
| 7 | 198 |
| 8 | 165 |
| 9 | 104 |
| 10 | 134 |

[Full data](./List_git_files_per_commit_distribution.csv)

### 4.2 Files per Commit Chart



---

## 5. Pairwise Changed Files

Commit overlap counts and dependency info between file pairs.

### 5.1 Pairwise Changed Files

| firstFileName | secondFileName | filePairLineBreak | filePairWithRelativePathLineBreak | filePair | filePairWithRelativePath | firstFileExtension | secondFileExtension | fileExtensionPair | updateCommitCount | updateCommitMinConfidence | updateCommitSupport | updateCommitLift | updateCommitJaccardSimilarity |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .agents/skills/fix-bug/SKILL.md | AGENTS.md | SKILL<br>AGENTS | .agents/skills/fix-bug/SKILL.md<br>AGENTS.md | SKILL↔AGENTS | .agents/skills/fix-bug/SKILL.md↔AGENTS.md | md | md | md↔md | 3 | 0.75 | 0.0009478672985781991 | 474.75 | 0.5 |
| packages/react-router/__tests__/server-runtime/actions-test.ts | packages/react-router/lib/actions.ts | actions-test<br>actions | packages/react-router/__tests__/server-runtime/actions-test.ts<br>packages/react-router/lib/actions.ts | actions-test↔actions | packages/react-router/__tests__/server-runtime/actions-test.ts↔packages/react-router/lib/actions.ts | ts | ts | ts↔ts | 3 | 0.5 | 0.0009478672985781991 | 175.83333333333334 | 0.25 |
| AGENTS.md | docs/community/contributing.md | AGENTS<br>contributing | AGENTS.md<br>docs/community/contributing.md | AGENTS↔contributing | AGENTS.md↔docs/community/contributing.md | md | md | md↔md | 3 | 0.75 | 0.0009478672985781991 | 131.875 | 0.15789473684210525 |
| docs/start/declarative/routing.md | docs/start/declarative/navigating.md | routing<br>navigating | docs/start/declarative/routing.md<br>docs/start/declarative/navigating.md | routing↔navigating | docs/start/declarative/routing.md↔docs/start/declarative/navigating.md | md | md | md↔md | 3 | 0.42857142857142855 | 0.0009478672985781991 | 123.31168831168829 | 0.2 |
| playground/rsc-vite/src/entry.rsc.tsx | playground/rsc-vite/src/entry.browser.tsx | entry.rsc<br>entry.browser | playground/rsc-vite/src/entry.rsc.tsx<br>playground/rsc-vite/src/entry.browser.tsx | entry.rsc↔entry.browser | playground/rsc-vite/src/entry.rsc.tsx↔playground/rsc-vite/src/entry.browser.tsx | tsx | tsx | tsx↔tsx | 3 | 0.375 | 0.0009478672985781991 | 118.6875 | 0.2 |
| docs/api/utils/RouterContextProvider.md | docs/api/utils/createContext.md | RouterContextProvider<br>createContext | docs/api/utils/RouterContextProvider.md<br>docs/api/utils/createContext.md | RouterContextProvider↔createContext | docs/api/utils/RouterContextProvider.md↔docs/api/utils/createContext.md | md | md | md↔md | 4 | 0.4444444444444444 | 0.001263823064770932 | 117.22222222222223 | 0.23529411764705882 |
| packages/react-router/__tests__/Routes-location-test.tsx | packages/react-router/__tests__/route-matching-test.tsx | Routes-location-test<br>route-matching-test | packages/react-router/__tests__/Routes-location-test.tsx<br>packages/react-router/__tests__/route-matching-test.tsx | Routes-location-test↔route-matching-test | packages/react-router/__tests__/Routes-location-test.tsx↔packages/react-router/__tests__/route-matching-test.tsx | tsx | tsx | tsx↔tsx | 4 | 0.4444444444444444 | 0.001263823064770932 | 117.22222222222223 | 0.23529411764705882 |
| integration/helpers/rsc-vite/src/entry.browser.tsx | playground/rsc-vite/src/entry.browser.tsx | entry.browser<br>entry.browser | integration/helpers/rsc-vite/src/entry.browser.tsx<br>playground/rsc-vite/src/entry.browser.tsx | entry.browser↔entry.browser | integration/helpers/rsc-vite/src/entry.browser.tsx↔playground/rsc-vite/src/entry.browser.tsx | tsx | tsx | tsx↔tsx | 4 | 0.5 | 0.001263823064770932 | 113.0357142857143 | 0.2222222222222222 |
| packages/react-router/__tests__/Router-test.tsx | packages/react-router/__tests__/descendant-routes-warning-test.tsx | Router-test<br>descendant-routes-warning-test | packages/react-router/__tests__/Router-test.tsx<br>packages/react-router/__tests__/descendant-routes-warning-test.tsx | Router-test↔descendant-routes-warning-test | packages/react-router/__tests__/Router-test.tsx↔packages/react-router/__tests__/descendant-routes-warning-test.tsx | tsx | tsx | tsx↔tsx | 3 | 0.3333333333333333 | 0.0009478672985781991 | 105.5 | 0.1875 |
| .agents/skills/fix-bug/SKILL.md | docs/community/contributing.md | SKILL<br>contributing | .agents/skills/fix-bug/SKILL.md<br>docs/community/contributing.md | SKILL↔contributing | .agents/skills/fix-bug/SKILL.md↔docs/community/contributing.md | md | md | md↔md | 3 | 0.6 | 0.0009478672985781991 | 105.5 | 0.15 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ts↔ts | actions-test | actions | 3 | 0.5 | 175.83333333333334 | 0.25 | 0.0009478672985781991 | packages/react-router/__tests__/server-runtime/actions-test.ts | packages/react-router/lib/actions.ts |
| ts↔ts | routes | routes | 3 | 0.75 | 81.85344827586206 | 0.1 | 0.0009478672985781991 | packages/react-router-dev/config/routes.ts | packages/react-router-dev/routes.ts |
| ts↔ts | remove-exports-test | remove-exports | 3 | 0.2727272727272727 | 78.47107438016529 | 0.15789473684210525 | 0.0009478672985781991 | packages/react-router-dev/vite/remove-exports-test.ts | packages/react-router-dev/vite/remove-exports.ts |
| ts↔ts | href-test | href | 3 | 0.2727272727272727 | 50.77540106951872 | 0.12 | 0.0009478672985781991 | packages/react-router/__tests__/href-test.ts | packages/react-router/lib/href.ts |
| ts↔ts | vite.config | vite.config | 4 | 0.3333333333333333 | 47.95454545454545 | 0.13333333333333333 | 0.001263823064770932 | integration/helpers/rsc-vite-framework/vite.config.ts | playground/rsc-vite-framework/vite.config.ts |
| ts↔ts | turbo-stream-test | unflatten | 3 | 0.3 | 47.475 | 0.1111111111111111 | 0.0009478672985781991 | packages/react-router/__tests__/vendor/turbo-stream-test.ts | packages/react-router/vendor/turbo-stream-v2/unflatten.ts |
| ts↔ts | vite-server-bundles-test | vite-node-env-test | 3 | 0.6 | 45.21428571428572 | 0.06818181818181818 | 0.0009478672985781991 | integration/vite-server-bundles-test.ts | integration/vite-node-env-test.ts |
| ts↔ts | vite-dot-server-test | vite-node-env-test | 3 | 0.6 | 44.16279069767442 | 0.06666666666666667 | 0.0009478672985781991 | integration/vite-dot-server-test.ts | integration/vite-node-env-test.ts |
| ts↔ts | vite-manifests-test | vite-dev-custom-entry-test | 4 | 0.26666666666666666 | 42.199999999999996 | 0.12903225806451613 | 0.001263823064770932 | integration/vite-manifests-test.ts | integration/vite-dev-custom-entry-test.ts |
| ts↔ts | turbo-stream-test | flatten | 4 | 0.26666666666666666 | 42.199999999999996 | 0.12903225806451613 | 0.001263823064770932 | packages/react-router/__tests__/vendor/turbo-stream-test.ts | packages/react-router/vendor/turbo-stream-v2/flatten.ts |

[Full data](./List_pairwise_changed_files_top_lift.csv)

### 5.3 Pairwise Changed Files With Dependencies

Files that are co-changed and also have a structural dependency relationship between them.

| dependencyWeight | fileDistance | commitCount | updateCommitMinConfidence | updateCommitSupport | updateCommitLift | updateCommitJaccardSimilarity |
| --- | --- | --- | --- | --- | --- | --- |
| 11 | 4 | 3 | 0.12 | 0.0009478672985781991 | 1.6657894736842107 | 0.012 |
| 22 | 5 | 3 | 0.07317073170731707 | 0.0009478672985781991 | 1.0157252888318358 | 0.011278195488721804 |
| 22 | 5 | 6 | 0.09375 | 0.0018957345971563982 | 1.3013980263157898 | 0.02097902097902098 |
| 28 | 0 | 3 | 0.13043478260869565 | 0.0009478672985781991 | 9.600606673407484 | 0.047619047619047616 |
| 28 | 0 | 3 | 0.2727272727272727 | 0.0009478672985781991 | 14.150521609538005 | 0.043478260869565216 |
| 28 | 0 | 4 | 0.16 | 0.001263823064770932 | 1.9476923076923076 | 0.014234875444839857 |
| 33 | 4 | 5 | 0.038461538461538464 | 0.001579778830963665 | 0.5339068825910931 | 0.014164305949008499 |
| 56 | 3 | 3 | 0.75 | 0.0009478672985781991 | 81.85344827586206 | 0.1 |
| 56 | 4 | 3 | 0.07692307692307693 | 0.0009478672985781991 | 5.072115384615383 | 0.03571428571428571 |
| 56 | 4 | 3 | 0.23076923076923078 | 0.0009478672985781991 | 7.231530845392231 | 0.02702702702702703 |

[Full data](./List_pairwise_changed_files_with_dependencies.csv)

### 5.4 Pairwise Changed Files (Charts)



---

## 6. Files by Author

Per-author file commit stats. Useful for knowledge boundaries and bus-factor risk.

### 6.1 Files with Commit Statistics by Author

| filePath | author | commitCount | commitHashes | lastCommitDate | lastCreationDate | lastModificationDate | daysSinceLastCommit | daysSinceLastCreation | daysSinceLastModification | maxCommitSha |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | Matt Brophy | 7 | ["06c1149bc0b4f50db0cc6fc10471b4ad963b8969","2469dd6621fbcaec689571c3f003af5711bc54de","a842fca719e81505f454a8e6a8c728cdaed22067","46321cf2767cb820c1be8bbea3bafbc32c6c4ffd","1497c6ba52e55158e4f12b54617b1255935c75d5","963affeb924f2256bd20c0c5c87e4c4b4fcbd188","d6f3a05d4124ae9c1f2f74c599f80d091268ce0c"] | 2026-06-04 | 2026-03-18 | 2026-06-04 | 180 | 257 | 180 | d6f3a05d4124ae9c1f2f74c599f80d091268ce0c |
| react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | Brooks Lybrand | 1 | ["4f8fff6cdb31c549fd011ac516fad5ad2e641b5f"] | 2026-05-29 | 2026-03-18 | 2026-06-04 | 186 | 257 | 180 | 4f8fff6cdb31c549fd011ac516fad5ad2e641b5f |
| react-router-7.18.7/.agents/skills/implement-rfc/SKILL.md | Matt Brophy | 4 | ["a6ab746a43675332ec3c190b1390724bf5c833db","fadd6c490cc84abc560a2413ee6fa0f2617d098d","522bc1b8cd0d7b3565bf9193789f2b7d5503856b","d6f3a05d4124ae9c1f2f74c599f80d091268ce0c"] | 2026-06-04 | 2026-05-07 | 2026-06-04 | 180 | 208 | 180 | fadd6c490cc84abc560a2413ee6fa0f2617d098d |
| react-router-7.18.7/.agents/skills/react-router/SKILL.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/data-mode.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/declarative-mode.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/framework-mode.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/rsc.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 168 | 167 | 167 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.browserslistrc | Michael Jackson | 3 | ["82c500c4a1a5d53a608faee25f8322c661b242a1","b3f728487ae6fe7d5ef4ddc759fb2a4ca0df712e","f6df0697e1b2064a2b3a12e8b39577326fdd945b"] | 2021-09-09 | 2018-10-30 | 2021-09-09 | 1909 | 2953 | 1908 | f6df0697e1b2064a2b3a12e8b39577326fdd945b |
| react-router-7.18.7/.browserslistrc | Matt Brophy | 1 | ["4fa24c1b12c7c2ff8f32bb611b8b5b3ac4678c61"] | 2024-03-27 | 2018-10-30 | 2021-09-09 | 979 | 2953 | 1908 | 4fa24c1b12c7c2ff8f32bb611b8b5b3ac4678c61 |

[Full data](./List_git_files_with_commit_statistics_by_author.csv)

---

## 7. Data Quality

Files in git log that are unresolved (not found in codebase) or ambiguous (multiple matches). Affects reliability of co-change metrics.

### 7.1 File Resolution Summary

Resolved vs. ambiguous vs. unresolved files by extension.

| resolved | extension | gitFileCount | fileLabels | gitFileExamples |
| --- | --- | --- | --- | --- |
| false | md | 1906 | ["File","Git"] | ["CHANGELOG.md","packages/create-react-router/CHANGELOG.md","packages/react-router-architect/CHANGELOG.md","packages/react-router-cloudflare/CHANGELOG.md","packages/react-router-dev/.changes/unstable.prerender-server-bundle-manifest.md","packages/react-router-dev/CHANGELOG.md","packages/react-router-dom/CHANGELOG.md","packages/react-router-express/CHANGELOG.md","packages/react-router-fs-routes/CHANGELOG.md"] |
| false | js | 1745 | ["File","Git"] | ["packages/react-router-cloudflare/jest.config.js","examples/multi-app/inbox/messages.js","examples/multi-app/server.js","examples/multi-app/vite.config.js","examples/notes/src/notes.js","examples/ssr-data-router/server.js","examples/ssr-data-router/vite.config.js","examples/ssr/server.js","examples/ssr/vite.config.js"] |
| false | ts | 1140 | ["File","Git"] | ["integration/rsc-csrf-action-test.ts","integration/rsc-request-validation-test.ts","packages/react-router/__tests__/rsc/server-test.ts","integration/error-sanitization-test.ts","integration/middleware-test.ts","integration/passthrough-requests-test.ts","integration/request-test.ts","integration/scroll-test.ts","integration/vite-plugin-cloudflare-test.ts"] |
| false | tsx | 490 | ["File","Git"] | ["packages/react-router/__tests__/matchPath-test.tsx","packages/react-router/lib/rsc/browser.tsx","packages/react-router/__tests__/external-navigation-test.tsx","packages/react-router/__tests__/generatePath-test.tsx","packages/react-router/__tests__/native-navigation-test.tsx","packages/react-router/lib/dom/lib.tsx","packages/react-router/lib/dom-export/hydrated-router.tsx","packages/react-router/lib/rsc/server.ssr.tsx","packages/react-router/__tests__/useNavigate-test.tsx"] |
| false | json | 272 | ["File","Git"] | ["examples/auth-router-provider/package-lock.json","examples/auth-router-provider/package.json","examples/auth-router-provider/tsconfig.json","examples/auth/package-lock.json","examples/auth/package.json","examples/auth/tsconfig.json","examples/basic-data-router/package-lock.json","examples/basic-data-router/package.json","examples/basic-data-router/tsconfig.json"] |
| false | css | 85 | ["File","Git"] | ["examples/auth-router-provider/src/index.css","examples/auth/src/index.css","examples/basic-data-router/src/index.css","examples/basic/src/index.css","examples/custom-filter-link/src/index.css","examples/custom-link/src/index.css","examples/custom-query-parsing/src/index.css","examples/data-router/src/index.css","examples/error-boundaries/src/index.css"] |
| false | gitignore | 83 | ["File","Git"] | [".gitignore","examples/auth-router-provider/.gitignore","examples/auth/.gitignore","examples/basic-data-router/.gitignore","examples/basic/.gitignore","examples/custom-filter-link/.gitignore","examples/custom-link/.gitignore","examples/custom-query-parsing/.gitignore","examples/data-router/.gitignore"] |
| false | html | 64 | ["File","Git"] | ["examples/auth-router-provider/index.html","examples/auth/index.html","examples/basic-data-router/index.html","examples/basic/index.html","examples/custom-filter-link/index.html","examples/custom-link/index.html","examples/custom-query-parsing/index.html","examples/data-router/index.html","examples/error-boundaries/index.html"] |
| false | ico | 50 | ["File","Git"] | ["playground/performance/public/favicon.ico","integration/helpers/vite-rolldown-template/public/favicon.ico","integration/helpers/vite-8-template/public/favicon.ico","playground/framework-rolldown-vite/public/favicon.ico","playground/framework/public/favicon.ico","playground/framework-vite-6/public/favicon.ico","playground/rsc-vite-7-framework/public/favicon.ico","integration/helpers/rsc-parcel/public/favicon.ico","integration/helpers/rsc-parcel-framework/public/favicon.ico"] |
| false | yml | 44 | ["File","Git"] | [".github/workflows/integration-full.yml",".github/workflows/test.yml",".github/workflows/release.yml","contributors.yml",".github/workflows/format.yml",".github/ISSUE_TEMPLATE/bug_report.yml",".github/workflows/deduplicate-lock-file.yml",".github/workflows/docs.yml",".github/workflows/preview.yml"] |

[Full data](./List_git_files_by_resolved_label_and_extension.csv)

### 7.2 Ambiguous Git Files

Match multiple codebase files — excluded from co-change analysis.

⚠️ _No data available — git history not imported for this codebase._

### 7.3 Unresolved Git Files

Not found in scanned codebase. May indicate deleted files, renames, or out-of-scope paths.

| codeFileExtension | firstThreeCodeFileLabels | codeFileCount | codeFileExamples |
| --- | --- | --- | --- |
| json | ["File","NPM"] | 1 | ["./package.json"] |
| tsx | ["File","NPM"] | 3 | ["./dist/config/default-rsc-entries/entry.rsc.tsx","./dist/config/default-rsc-entries/entry.ssr.tsx","./dist/config/default-rsc-entries/entry.client.tsx"] |
| ts | ["File","NPM"] | 1 | ["./rsc-types.d.ts"] |
| json | ["File","TS"] | 13 | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-cloudflare/.reports/jqa/ts-output.json","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router/.reports/jqa/ts-output.json","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router/__tests__/fixtures/blank/.reports/jqa/ts-output.json","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router/__tests__/fixtures/with-ignored-dir/.reports/jqa/ts-output.json","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-node/.reports/jqa/ts-output.json","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-express/.reports/jqa/ts-output.json"] |

[Full data](./List_unresolved_git_files.csv)

---

## 8. Git Author Wordcloud

Visual overview of contributor names by commit frequency. Larger text = more commits.


![Git Author Wordcloud](./GitAuthorWordcloud.svg)


---

## 9. Glossary and Column Definitions

| Term | Definition |
|------|------------|
| `commits` | Number of git commits touching this file or directory. |
| `authors` | Number of distinct author identities contributing to this file or directory. |
| `coChanges` | Number of commits in which two files were changed together. |
| `coupling` | Ratio of co-changes to total commits (0–1). Higher = tighter logical coupling. |
| `coChangedWith` | The other file in a co-change pair. |
| `ambiguous` | A git file path that matches more than one node in the scanned codebase. |
| `unresolved` | A git file path that matches no node in the scanned codebase. |
| `filesPerCommit` | How many files were changed in a single commit. |
| `frequency` | Relative share of commits at a specific `filesPerCommit` count. |
