---
title: "Git History Report"
generated: "2026-11-30"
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
| react-router-7.18.7 | react-router-7.18.7 |  |  | Matt Brophy | github-actions[bot] | Remix Run Bot | 604 | 1197 | 4948 | 2026-11-24 | 2026-11-24 | 2026-11-24 | 6 | 6 | 6 | fff84b5f20f35c347c9d6313dfc603db0eac6e19 | react-router-7.18.7/typedoc.mjs | 1 | 1 |
| react-router-7.18.7/.agents/skills | .agents/skills | react-router-7.18.7 | react-router-7.18.7 | Matt Brophy | Brooks Lybrand | null | 2 | 7 | 12 | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | fadd6c490cc84abc560a2413ee6fa0f2617d098d | react-router-7.18.7/.agents/skills/react-router/references/rsc.md | 3 | 2 |
| react-router-7.18.7/.agents/skills/fix-bug | fix-bug | react-router-7.18.7/.agents/skills | skills | Matt Brophy | Brooks Lybrand | null | 2 | 1 | 8 | 2026-03-18 | 2026-06-04 | 2026-06-04 | 179 | 257 | 179 | d6f3a05d4124ae9c1f2f74c599f80d091268ce0c | react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | 4 | 1 |
| react-router-7.18.7/.agents/skills/implement-rfc | implement-rfc | react-router-7.18.7/.agents/skills | skills | Matt Brophy | null | null | 1 | 1 | 4 | 2026-05-07 | 2026-06-04 | 2026-06-04 | 179 | 207 | 179 | fadd6c490cc84abc560a2413ee6fa0f2617d098d | react-router-7.18.7/.agents/skills/implement-rfc/SKILL.md | 4 | 1 |
| react-router-7.18.7/.agents/skills/react-router | react-router | react-router-7.18.7/.agents/skills | skills | Brooks Lybrand | null | null | 1 | 5 | 1 | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 | react-router-7.18.7/.agents/skills/react-router/references/rsc.md | 4 | 1 |
| react-router-7.18.7/.agents/skills/react-router/references | references | react-router-7.18.7/.agents/skills/react-router | react-router | Brooks Lybrand | null | null | 1 | 4 | 1 | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 | react-router-7.18.7/.agents/skills/react-router/references/rsc.md | 5 | 1 |
| react-router-7.18.7/.github | .github | react-router-7.18.7 | react-router-7.18.7 | Matt Brophy | Michael Jackson | Michaël De Boey | 22 | 19 | 222 | 2026-05-26 | 2026-11-20 | 2026-11-20 | 10 | 188 | 10 | ff67b74a33c9f13fac28afc4923d0bf5628998ec | react-router-7.18.7/.github/workflows/test.yml | 2 | 1 |
| react-router-7.18.7/.github/ISSUE_TEMPLATE | ISSUE_TEMPLATE | react-router-7.18.7/.github | .github | Matt Brophy | Pedro Cattori | Tim Dorr | 13 | 3 | 51 | 2023-01-11 | 2026-06-04 | 2026-06-04 | 179 | 1419 | 179 | ff67b74a33c9f13fac28afc4923d0bf5628998ec | react-router-7.18.7/.github/ISSUE_TEMPLATE/documentation_isse.yml | 3 | 1 |
| react-router-7.18.7/.github/workflows | workflows | react-router-7.18.7/.github | .github | Matt Brophy | dependabot[bot] | Michael Jackson | 16 | 14 | 183 | 2026-05-26 | 2026-11-20 | 2026-11-20 | 10 | 188 | 10 | ff4c0712f7b24d38f51f7b967d7c31aeac531bed | react-router-7.18.7/.github/workflows/test.yml | 3 | 1 |
| react-router-7.18.7/decisions | decisions | react-router-7.18.7 | react-router-7.18.7 | Matt Brophy | Pedro Cattori | Michael Jackson | 10 | 20 | 69 | 2026-02-19 | 2026-06-04 | 2026-06-04 | 179 | 284 | 179 | ff67b74a33c9f13fac28afc4923d0bf5628998ec | react-router-7.18.7/decisions/template.md | 2 | 1 |

[Full data](./List_git_file_directories_with_commit_statistics.csv)

### 2.2 Directory Commit Statistics (Charts)



---

## 3. Co-Changed Files

Files committed together = logical coupling signal. May belong to the same conceptual unit or share a concern.

### 3.1 Co-Changed File Pairs

| firstFile | secondFile | commitCount |
| --- | --- | --- |
| react-router-7.18.7/packages/react-router-dom/package.json | react-router-7.18.7/packages/react-router/package.json | 353 |
| react-router-7.18.7/packages/react-router/CHANGELOG.md | react-router-7.18.7/packages/react-router/package.json | 184 |
| react-router-7.18.7/packages/react-router-dom/package.json | react-router-7.18.7/packages/react-router/CHANGELOG.md | 182 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | react-router-7.18.7/packages/react-router-node/CHANGELOG.md | 91 |
| react-router-7.18.7/packages/react-router/lib/components.tsx | react-router-7.18.7/packages/react-router/lib/hooks.tsx | 91 |
| react-router-7.18.7/contributors.yml | react-router-7.18.7/packages/react-router-dom/package.json | 91 |
| react-router-7.18.7/contributors.yml | react-router-7.18.7/packages/react-router/package.json | 91 |
| react-router-7.18.7/packages/react-router-node/CHANGELOG.md | react-router-7.18.7/packages/react-router-serve/CHANGELOG.md | 91 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | react-router-7.18.7/packages/react-router-serve/CHANGELOG.md | 89 |
| react-router-7.18.7/packages/react-router-express/CHANGELOG.md | react-router-7.18.7/packages/react-router-node/CHANGELOG.md | 85 |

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
| react-router-7.18.7/packages/react-router-dom/package.json | 355 | 0.0005824207374594972 | 2.314933954933955 | 1.4904799572127838 |
| react-router-7.18.7/contributors.yml | 303 | 0.00030551161095364993 | 1.6961414790996783 | 0.5593449074143064 |
| react-router-7.18.7/packages/react-router/CHANGELOG.md | 185 | 0.0015970441733785686 | 1.4835874508005658 | 1.3851834876558922 |
| react-router-7.18.7/packages/react-router/lib/components.tsx | 166 | 0.0008273854619402687 | 6.381048387096773 | 2.873060237085037 |
| react-router-7.18.7/packages/react-router/lib/hooks.tsx | 163 | 0.000969909018963804 | 6.150823827629911 | 2.269773138736993 |
| react-router-7.18.7/packages/react-router/lib/router/router.ts | 133 | 0.0010850057105563713 | 6.971365638766519 | 2.5151286368425234 |
| react-router-7.18.7/packages/react-router/index.ts | 126 | 0.0011008597190186621 | 9.254385964912283 | 2.130127234510712 |
| react-router-7.18.7/packages/react-router-dev/CHANGELOG.md | 98 | 0.0005027652086475615 | 3.401537698412698 | 2.1284768269582552 |
| react-router-7.18.7/packages/react-router-dev/package.json | 96 | 0.0005645730416372619 | 1.7920407668041738 | 1.2769747612254465 |
| react-router-7.18.7/packages/react-router-node/CHANGELOG.md | 93 | 0.0009905419222903885 | 3.521310152582159 | 1.9828562434412764 |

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
| integration/CHANGELOG.md | packages/create-react-router/CHANGELOG.md | CHANGELOG<br>CHANGELOG | integration/CHANGELOG.md<br>packages/create-react-router/CHANGELOG.md | CHANGELOG↔CHANGELOG | integration/CHANGELOG.md↔packages/create-react-router/CHANGELOG.md | md | md | md↔md | 4 | 0.041237113402061855 | 0.001263823064770932 | 0.6185567010309279 | 0.013157894736842105 |
| packages/react-router-express/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-express/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-express/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.8907563025210083 | 0.07159904534606205 |
| packages/react-router-dev/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-dev/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-dev/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.4423076923076923 | 0.060851926977687626 |
| packages/react-router-node/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-node/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-node/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.859504132231405 | 0.07092198581560284 |
| packages/react-router-architect/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-architect/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-architect/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.8907563025210083 | 0.07159904534606205 |
| packages/react-router-cloudflare/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-cloudflare/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-cloudflare/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.875 | 0.07125890736342043 |
| packages/react-router/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 0.6293706293706294 | 0.033482142857142856 |
| packages/react-router-dom/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-dom/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-dom/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 0.6666666666666666 | 0.035046728971962614 |
| packages/create-react-router/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/create-react-router/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/create-react-router/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.9396551724137931 | 0.07263922518159806 |
| packages/react-router-serve/package.json | packages/create-react-router/CHANGELOG.md | package<br>CHANGELOG | packages/react-router-serve/package.json<br>packages/create-react-router/CHANGELOG.md | package↔CHANGELOG | packages/react-router-serve/package.json↔packages/create-react-router/CHANGELOG.md | json | md | json↔md | 30 | 0.14218009478672985 | 0.009478672985781991 | 1.89873417721519 | 0.07177033492822966 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ts↔ts | actions-test | actions | 3 | 0.5 | 175.83333333333334 | 0.25 | 0.0009478672985781991 | packages/react-router/__tests__/server-runtime/actions-test.ts | packages/react-router/lib/actions.ts |
| ts↔ts | vite-dev-custom-entry-test | vite-absolute-base-test | 3 | 1 | 158.25 | 0.15 | 0.0009478672985781991 | integration/vite-dev-custom-entry-test.ts | integration/vite-absolute-base-test.ts |
| ts↔ts | vite-loader-context-test | vite-node-env-test | 4 | 0.8 | 148.94117647058826 | 0.2222222222222222 | 0.001263823064770932 | integration/vite-loader-context-test.ts | integration/vite-node-env-test.ts |
| ts↔ts | sessions-test | sessions | 3 | 0.375 | 118.6875 | 0.2 | 0.0009478672985781991 | packages/react-router/__tests__/server-runtime/sessions-test.ts | packages/react-router/lib/server-runtime/sessions.ts |
| ts↔ts | remove-exports-test | remove-exports | 4 | 0.36363636363636365 | 104.62809917355372 | 0.2222222222222222 | 0.001263823064770932 | packages/react-router-dev/vite/remove-exports-test.ts | packages/react-router-dev/vite/remove-exports.ts |
| ts↔ts | vite-dotenv-test | vite-node-env-test | 4 | 0.8 | 93.77777777777779 | 0.14285714285714285 | 0.001263823064770932 | integration/vite-dotenv-test.ts | integration/vite-node-env-test.ts |
| ts↔ts | fileStorage | sessions-test | 3 | 0.3 | 86.31818181818181 | 0.16666666666666666 | 0.0009478672985781991 | packages/react-router-node/sessions/fileStorage.ts | packages/react-router-node/__tests__/sessions-test.ts |
| ts↔ts | routes | routes | 3 | 0.75 | 81.85344827586206 | 0.1 | 0.0009478672985781991 | packages/react-router-dev/config/routes.ts | packages/react-router-dev/routes.ts |
| ts↔ts | vite-server-bundles-test | vite-node-env-test | 5 | 1 | 75.35714285714286 | 0.11904761904761904 | 0.001579778830963665 | integration/vite-server-bundles-test.ts | integration/vite-node-env-test.ts |
| ts↔ts | vite-dot-server-test | vite-node-env-test | 5 | 1 | 73.60465116279069 | 0.11627906976744186 | 0.001579778830963665 | integration/vite-dot-server-test.ts | integration/vite-node-env-test.ts |

[Full data](./List_pairwise_changed_files_top_lift.csv)

### 5.3 Pairwise Changed Files With Dependencies

Files that are co-changed and also have a structural dependency relationship between them.

| dependencyWeight | fileDistance | commitCount | updateCommitMinConfidence | updateCommitSupport | updateCommitLift | updateCommitJaccardSimilarity |
| --- | --- | --- | --- | --- | --- | --- |
| 11 | 4 | 4 | 0.16 | 0.001263823064770932 | 2.2210526315789476 | 0.01606425702811245 |
| 22 | 5 | 3 | 0.07317073170731707 | 0.0009478672985781991 | 1.0157252888318358 | 0.011278195488721804 |
| 22 | 5 | 9 | 0.140625 | 0.002843601895734597 | 1.9520970394736847 | 0.03180212014134275 |
| 28 | 0 | 4 | 0.17391304347826086 | 0.001263823064770932 | 12.800808897876644 | 0.06451612903225806 |
| 28 | 0 | 4 | 0.36363636363636365 | 0.001263823064770932 | 18.867362146050674 | 0.058823529411764705 |
| 28 | 0 | 6 | 0.24 | 0.0018957345971563982 | 2.9215384615384616 | 0.021505376344086023 |
| 33 | 4 | 9 | 0.06923076923076923 | 0.002843601895734597 | 0.9610323886639677 | 0.025787965616045846 |
| 56 | 3 | 3 | 0.75 | 0.0009478672985781991 | 81.85344827586206 | 0.1 |
| 56 | 4 | 3 | 0.23076923076923078 | 0.0009478672985781991 | 7.231530845392231 | 0.02702702702702703 |
| 56 | 4 | 4 | 0.10256410256410256 | 0.001263823064770932 | 6.762820512820512 | 0.04819277108433735 |

[Full data](./List_pairwise_changed_files_with_dependencies.csv)

### 5.4 Pairwise Changed Files (Charts)



---

## 6. Files by Author

Per-author file commit stats. Useful for knowledge boundaries and bus-factor risk.

### 6.1 Files with Commit Statistics by Author

| filePath | author | commitCount | commitHashes | lastCommitDate | lastCreationDate | lastModificationDate | daysSinceLastCommit | daysSinceLastCreation | daysSinceLastModification | maxCommitSha |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | Matt Brophy | 7 | ["06c1149bc0b4f50db0cc6fc10471b4ad963b8969","2469dd6621fbcaec689571c3f003af5711bc54de","a842fca719e81505f454a8e6a8c728cdaed22067","1497c6ba52e55158e4f12b54617b1255935c75d5","46321cf2767cb820c1be8bbea3bafbc32c6c4ffd","963affeb924f2256bd20c0c5c87e4c4b4fcbd188","d6f3a05d4124ae9c1f2f74c599f80d091268ce0c"] | 2026-06-04 | 2026-03-18 | 2026-06-04 | 179 | 257 | 179 | d6f3a05d4124ae9c1f2f74c599f80d091268ce0c |
| react-router-7.18.7/.agents/skills/fix-bug/SKILL.md | Brooks Lybrand | 1 | ["4f8fff6cdb31c549fd011ac516fad5ad2e641b5f"] | 2026-05-29 | 2026-03-18 | 2026-06-04 | 185 | 257 | 179 | 4f8fff6cdb31c549fd011ac516fad5ad2e641b5f |
| react-router-7.18.7/.agents/skills/implement-rfc/SKILL.md | Matt Brophy | 4 | ["a6ab746a43675332ec3c190b1390724bf5c833db","522bc1b8cd0d7b3565bf9193789f2b7d5503856b","fadd6c490cc84abc560a2413ee6fa0f2617d098d","d6f3a05d4124ae9c1f2f74c599f80d091268ce0c"] | 2026-06-04 | 2026-05-07 | 2026-06-04 | 179 | 207 | 179 | fadd6c490cc84abc560a2413ee6fa0f2617d098d |
| react-router-7.18.7/.agents/skills/react-router/SKILL.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/data-mode.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/declarative-mode.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/framework-mode.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.agents/skills/react-router/references/rsc.md | Brooks Lybrand | 1 | ["8f364c820ef698952e4bed876d6c93c895357692"] | 2026-06-16 | 2026-06-16 | 2026-06-16 | 167 | 166 | 166 | 8f364c820ef698952e4bed876d6c93c895357692 |
| react-router-7.18.7/.browserslistrc | Michael Jackson | 3 | ["82c500c4a1a5d53a608faee25f8322c661b242a1","b3f728487ae6fe7d5ef4ddc759fb2a4ca0df712e","f6df0697e1b2064a2b3a12e8b39577326fdd945b"] | 2021-09-09 | 2018-10-30 | 2021-09-09 | 1908 | 2952 | 1907 | f6df0697e1b2064a2b3a12e8b39577326fdd945b |
| react-router-7.18.7/.browserslistrc | Matt Brophy | 1 | ["4fa24c1b12c7c2ff8f32bb611b8b5b3ac4678c61"] | 2024-03-27 | 2018-10-30 | 2021-09-09 | 978 | 2952 | 1907 | 4fa24c1b12c7c2ff8f32bb611b8b5b3ac4678c61 |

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
