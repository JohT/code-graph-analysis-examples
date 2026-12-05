---
title: "Git History Report"
generated: "2026-12-05"
model_version: "v6.0.2"
dataset: "react-router-scip-8.5.3"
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

[Full data](./List_git_file_directories_with_commit_statistics.csv)

### 2.2 Directory Commit Statistics (Charts)



---

## 3. Co-Changed Files

Files committed together = logical coupling signal. May belong to the same conceptual unit or share a concern.

### 3.1 Co-Changed File Pairs

| firstFile | secondFile | commitCount |
| --- | --- | --- |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 4 |
| null | null | 4 |
| null | null | 4 |
| null | null | 3 |

### 3.2 Co-Changed File Pairs (All in One Commit)

Files changed together in a single large commit.

⚠️ _No data available — git history not imported for this codebase._

### 3.3 Co-Changed With a Specific File

Shows all files that were changed together with another particular file.

| filePath | commitCount | coChangeRate | maxLift | avgLift |
| --- | --- | --- | --- | --- |
| react-router/packages/remix-express/package.json | 1151 | 0.18685064935064935 | 9.336002066115704 | 5.147797927896371 |
| react-router/packages/remix-dev/package.json | 1115 | 0.05807291666666667 | 6.846401515151515 | 2.369173478512378 |
| react-router/package.json | 979 | 0.007117722328854766 | 9.376199616122841 | 1.721418526671207 |
| react-router/packages/remix-node/package.json | 780 | 0.13948497854077252 | 8.862758486149042 | 4.4389299318596995 |
| react-router/packages/react-router-dom/package.json | 694 | 0.025108538350217077 | 8.517427161613167 | 2.8704585859210434 |
| react-router/packages/remix-serve/package.json | 583 | 0.14722222222222223 | 6.965304182509505 | 4.529363235884642 |
| react-router/packages/remix-server-runtime/package.json | 527 | 0.050095057034220535 | 5.825027560915247 | 2.3737466015866984 |
| react-router/contributors.yml | 507 | 0.006241690057615601 | 5.051706308169596 | 1.0510959375264244 |
| react-router/packages/react-router/package.json | 439 | 0.012338739143877005 | 7.308335057535292 | 2.200557346167878 |
| react-router/packages/react-router-native/package.json | 433 | 0.03714187682278264 | 11.881702598120508 | 5.3228415988480755 |

[Full data](./List_git_files_that_were_changed_together_with_another_file.csv)

### 3.4 Co-Changed With a Specific File (All in One)

⚠️ _No data available — git history not imported for this codebase._

### 3.5 Co-Changed Files (Charts)



---

## 4. File Change Distribution

Files changed per commit. High proportion of large commits = low commit granularity.

### 4.1 Files per Commit Distribution

| filesPerCommit | commitCount |
| --- | --- |

[Full data](./List_git_files_per_commit_distribution.csv)

### 4.2 Files per Commit Chart



---

## 5. Pairwise Changed Files

Commit overlap counts and dependency info between file pairs.

### 5.1 Pairwise Changed Files

| firstFileName | secondFileName | filePairLineBreak | filePairWithRelativePathLineBreak | filePair | filePairWithRelativePath | firstFileExtension | secondFileExtension | fileExtensionPair | updateCommitCount | updateCommitMinConfidence | updateCommitSupport | updateCommitLift | updateCommitJaccardSimilarity |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| modules/__tests__/matchContext-test.js | modules/matchProvider.js | matchContext-test<br>matchProvider | modules/__tests__/matchContext-test.js<br>modules/matchProvider.js | matchContext-test↔matchProvider | modules/__tests__/matchContext-test.js↔modules/matchProvider.js | js | js | js↔js | 3 | 1 | 0.0003070624360286592 | 3256.6666666666665 | 1 |
| modules/matchProvider.js | modules/withMatch.js | matchProvider<br>withMatch | modules/matchProvider.js<br>modules/withMatch.js | matchProvider↔withMatch | modules/matchProvider.js↔modules/withMatch.js | js | js | js↔js | 3 | 1 | 0.0003070624360286592 | 3256.6666666666665 | 1 |
| modules/__tests__/matchContext-test.js | modules/withMatch.js | matchContext-test<br>withMatch | modules/__tests__/matchContext-test.js<br>modules/withMatch.js | matchContext-test↔withMatch | modules/__tests__/matchContext-test.js↔modules/withMatch.js | js | js | js↔js | 3 | 1 | 0.0003070624360286592 | 3256.6666666666665 | 1 |
| modules/__tests__/RenderTestSequences/RevertUndoesAPush.js | modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js | RevertUndoesAPush<br>RevertUndoesAReplace | modules/__tests__/RenderTestSequences/RevertUndoesAPush.js<br>modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js | RevertUndoesAPush↔RevertUndoesAReplace | modules/__tests__/RenderTestSequences/RevertUndoesAPush.js↔modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js | js | js | js↔js | 3 | 1 | 0.0003070624360286592 | 3256.6666666666665 | 1 |
| packages/remix-dev/compiler/plugins/serverAssetsPlugin.ts | packages/remix-dev/compiler/plugins/serverEntryModulesPlugin.ts | serverAssetsPlugin<br>serverEntryModulesPlugin | packages/remix-dev/compiler/plugins/serverAssetsPlugin.ts<br>packages/remix-dev/compiler/plugins/serverEntryModulesPlugin.ts | serverAssetsPlugin↔serverEntryModulesPlugin | packages/remix-dev/compiler/plugins/serverAssetsPlugin.ts↔packages/remix-dev/compiler/plugins/serverEntryModulesPlugin.ts | ts | ts | ts↔ts | 3 | 1 | 0.0003070624360286592 | 3256.6666666666665 | 1 |
| dist/react-nested-router.js | dist/react-nested-router.min.js | react-nested-router<br>react-nested-router.min | dist/react-nested-router.js<br>dist/react-nested-router.min.js | react-nested-router↔react-nested-router.min | dist/react-nested-router.js↔dist/react-nested-router.min.js | js | js | js↔js | 3 | 1 | 0.0003070624360286592 | 3256.6666666666665 | 1 |
| modules/__tests__/RenderTestSequences/RevertUndoesAPop.js | modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js | RevertUndoesAPop<br>RevertUndoesAReplace | modules/__tests__/RenderTestSequences/RevertUndoesAPop.js<br>modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js | RevertUndoesAPop↔RevertUndoesAReplace | modules/__tests__/RenderTestSequences/RevertUndoesAPop.js↔modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js | js | js | js↔js | 3 | 1 | 0.0003070624360286592 | 2442.5 | 0.75 |
| packages/react-router-website/api/Prompt.md | packages/react-router-website/api/NativeRouter.md | Prompt<br>NativeRouter | packages/react-router-website/api/Prompt.md<br>packages/react-router-website/api/NativeRouter.md | Prompt↔NativeRouter | packages/react-router-website/api/Prompt.md↔packages/react-router-website/api/NativeRouter.md | md | md | md↔md | 3 | 1 | 0.0003070624360286592 | 2442.5 | 0.75 |
| packages/react-router-website/api/HashRouter.md | packages/react-router-website/api/NativeRouter.md | HashRouter<br>NativeRouter | packages/react-router-website/api/HashRouter.md<br>packages/react-router-website/api/NativeRouter.md | HashRouter↔NativeRouter | packages/react-router-website/api/HashRouter.md↔packages/react-router-website/api/NativeRouter.md | md | md | md↔md | 3 | 1 | 0.0003070624360286592 | 2442.5 | 0.75 |
| packages/react-router-website/api/MemoryRouter.md | packages/react-router-website/api/NativeRouter.md | MemoryRouter<br>NativeRouter | packages/react-router-website/api/MemoryRouter.md<br>packages/react-router-website/api/NativeRouter.md | MemoryRouter↔NativeRouter | packages/react-router-website/api/MemoryRouter.md↔packages/react-router-website/api/NativeRouter.md | md | md | md↔md | 3 | 1 | 0.0003070624360286592 | 2442.5 | 0.75 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| js↔js | react-nested-router | react-nested-router.min | 3 | 1 | 3256.6666666666665 | 1 | 0.0003070624360286592 | dist/react-nested-router.js | dist/react-nested-router.min.js |
| js↔js | RevertUndoesAPush | RevertUndoesAReplace | 3 | 1 | 3256.6666666666665 | 1 | 0.0003070624360286592 | modules/__tests__/RenderTestSequences/RevertUndoesAPush.js | modules/__tests__/RenderTestSequences/RevertUndoesAReplace.js |
| js↔js | matchContext-test | matchProvider | 3 | 1 | 3256.6666666666665 | 1 | 0.0003070624360286592 | modules/__tests__/matchContext-test.js | modules/matchProvider.js |
| js↔js | matchContext-test | withMatch | 3 | 1 | 3256.6666666666665 | 1 | 0.0003070624360286592 | modules/__tests__/matchContext-test.js | modules/withMatch.js |
| js↔js | matchProvider | withMatch | 3 | 1 | 3256.6666666666665 | 1 | 0.0003070624360286592 | modules/matchProvider.js | modules/withMatch.js |
| js↔js | Auth | NestedNoMatch | 3 | 1 | 2442.5 | 0.75 | 0.0003070624360286592 | example/components/Auth.js | example/components/NestedNoMatch.js |
| js↔js | Auth | Params | 4 | 1 | 2442.5 | 1 | 0.00040941658137154553 | example/components/Auth.js | example/components/Params.js |
| js↔js | Auth | Recursive | 4 | 1 | 2442.5 | 1 | 0.00040941658137154553 | example/components/Auth.js | example/components/Recursive.js |
| js↔js | Params | NestedNoMatch | 3 | 1 | 2442.5 | 0.75 | 0.0003070624360286592 | example/components/Params.js | example/components/NestedNoMatch.js |
| js↔js | Params | Recursive | 4 | 1 | 2442.5 | 1 | 0.00040941658137154553 | example/components/Params.js | example/components/Recursive.js |

[Full data](./List_pairwise_changed_files_top_lift.csv)

### 5.3 Pairwise Changed Files With Dependencies

Files that are co-changed and also have a structural dependency relationship between them.

⚠️ _No data available — git history not imported for this codebase._

### 5.4 Pairwise Changed Files (Charts)



---

## 6. Files by Author

Per-author file commit stats. Useful for knowledge boundaries and bus-factor risk.

### 6.1 Files with Commit Statistics by Author

| filePath | author | commitCount | commitHashes | lastCommitDate | lastCreationDate | lastModificationDate | daysSinceLastCommit | daysSinceLastCreation | daysSinceLastModification | maxCommitSha |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

[Full data](./List_git_files_with_commit_statistics_by_author.csv)

---

## 7. Data Quality

Files in git log that are unresolved (not found in codebase) or ambiguous (multiple matches). Affects reliability of co-change metrics.

### 7.1 File Resolution Summary

Resolved vs. ambiguous vs. unresolved files by extension.

| resolved | extension | gitFileCount | fileLabels | gitFileExamples |
| --- | --- | --- | --- | --- |
| false | md | 2126 | ["File","Git","Log"] | ["GOVERNANCE.md","README.md","packages/remix-server-runtime/README.md","packages/create-react-router/.changes/patch.use-node-parse-args.md","docs/API.md","packages/react-router-dev/CHANGELOG.md","packages/react-router-dom/CHANGELOG.md","packages/react-router-express/CHANGELOG.md","packages/react-router-node/CHANGELOG.md"] |
| false | js | 1746 | ["File","Git","Log"] | ["modules/MatcherCache.js","modules/__tests__/MatcherCache-test.js","modules/matchPattern.js","examples/animations/app.js","modules/Route.js","modules/withHistory.js","modules/createRouter.js","karma.conf.js","modules/Router.js"] |
| false | ts | 660 | ["File","Git","Log"] | ["packages/remix-dev/devServer/liveReload.ts","packages/remix-dev/devServer2.ts","packages/remix-dev/cli/setup.ts","packages/remix-node/cookieSigning.ts","packages/remix-node/globals.ts","packages/remix-node/implementations.ts","packages/remix-node/magicExports/remix.ts","packages/remix-server-runtime/__tests__/cookies-test.ts","packages/remix-server-runtime/__tests__/sessions-test.ts"] |
| false | tsx | 278 | ["File","Git","Log"] | ["examples/data-router/src/app.tsx","examples/data-router/src/routes.tsx","examples/navigation-blocking/src/app.tsx","packages/react-router-dom/__tests__/use-blocker-test.tsx","packages/react-router-dom/index.tsx","packages/react-router-dom/server.tsx","packages/react-router-native/index.tsx","packages/react-router/lib/components.tsx","packages/react-router/lib/hooks.tsx"] |
| false | json | 193 | ["File","Git","Log"] | [".changeset/pre.json","templates/basic/.vscode/settings.json","templates/basic/tsconfig.json","examples/navigation-blocking/package-lock.json","examples/navigation-blocking/tsconfig.json","packages/remix-dev/__tests__/fixtures/replace-remix-magic-imports/tsconfig.json","packages/remix-dev/__tests__/fixtures/replace-remix-imports/tsconfig.json","packages/remix-dev/tsconfig.json","packages/react-router-dom-v5-compat/tsconfig.json"] |
| false | css | 85 | ["File","Git","Log"] | ["examples/breadcrumbs/app.css","examples/basic-data-router/src/index.css","examples/animations/app.css","fixtures/hello-cra/src/App.css","fixtures/hello-cra/src/index.css","examples/sidebar/app.css","templates/basic/app/app.css","examples/app.css","examples/async-data/app.css"] |
| false | gitignore | 85 | ["File","Git","Log"] | ["templates/basic/.gitignore",".gitignore","examples/navigation-blocking/.gitignore","examples/basic-data-router/.gitignore","playground/framework-vite-5/.gitignore","playground/split-route-modules-spa/.gitignore","playground/split-route-modules/.gitignore","integration/helpers/cloudflare-dev-proxy-template/.gitignore","integration/helpers/vite-cloudflare-template/.gitignore"] |
| false | html | 64 | ["File","Git","Log"] | ["examples/navigation-blocking/index.html","examples/breadcrumbs/index.html","examples/index.html","examples/basic-data-router/index.html","example/index.html","fixtures/hello-cra/public/index.html","examples/active-links/index.html","examples/animations/index.html","examples/auth-flow/index.html"] |
| false | yml | 59 | ["File","Git","Log"] | [".github/workflows/release.yml","contributors.yml",".github/ISSUE_TEMPLATE/bug_report.yml",".github/ISSUE_TEMPLATE/config.yml",".github/ISSUE_TEMPLATE/documentation_isse.yml",".github/ISSUE_TEMPLATE/feature_request.yml",".github/workflows/postrelease.yml",".github/workflows/aw-command-iterate.lock.yml",".github/workflows/close-no-repro-issues.yml"] |
| false | ico | 52 | ["File","Git","Log"] | ["packages/remix-dev/__tests__/fixtures/replace-remix-magic-imports/public/favicon.ico","packages/remix-dev/__tests__/fixtures/replace-remix-imports/public/favicon.ico","playground/framework-vite-5/public/favicon.ico","playground/split-route-modules-spa/public/favicon.ico","playground/split-route-modules/public/favicon.ico","integration/helpers/cloudflare-dev-proxy-template/public/favicon.ico","integration/helpers/vite-cloudflare-template/public/favicon.ico","integration/helpers/vite-plugin-cloudflare-template/public/favicon.ico","playground/middleware/public/favicon.ico"] |

[Full data](./List_git_files_by_resolved_label_and_extension.csv)

### 7.2 Ambiguous Git Files

Match multiple codebase files — excluded from co-change analysis.

| fileName | fileExtension | gitFilesCount | numberOfCases | artifacts | gitFileFirstPathExamples | gitFileExamples |
| --- | --- | --- | --- | --- | --- | --- |
| package.json | json | 146 | 1 | [] | ["integration","packages","react-builds","examples","playground","build"] | ["integration/helpers/vite-plugin-cloudflare-template/package.json","packages/react-router-dev/__tests__/fixtures/node/package.json","react-builds/16.3.2/node_modules/react-noop-renderer/package.json","react-builds/16.3.2/node_modules/create-subscription/package.json","packages/remix-dev/__tests__/fixtures/cloudflare/package.json","react-builds/16.3.2/node_modules/react-call-return/package.json"] |
| config.ts | ts | 109 | 1 | [] | ["examples","playground","packages","integration","templates","tutorials"] | ["examples/custom-link/vite.config.ts","playground/compiler-spa/react-router.config.ts","packages/create-react-router/tsdown.config.ts","playground/split-route-modules-spa/react-router.config.ts","playground/framework-spa/vite.config.ts","packages/create-react-router/__tests__/fixtures/basic/vite.config.ts"] |
| index.ts | ts | 64 | 1 | [] | ["packages","integration"] | ["packages/remix-dev/compiler/js/index.ts","packages/remix-dev/cli/migrate/index.ts","packages/remix-dev/cli/migrate/migrations/index.ts","packages/remix-express/index.ts","packages/remix-dev/codemod/index.ts","packages/remix-dev/cli/migrate/run/index.ts"] |
| vite.config.ts | ts | 57 | 1 | [] | ["playground","examples","integration","templates","tutorials","packages"] | ["playground/performance/vite.config.ts","examples/notes/vite.config.ts","playground/framework/vite.config.ts","integration/helpers/vite-template/vite.config.ts","examples/auth-router-provider/vite.config.ts","examples/lazy-loading/vite.config.ts"] |
| routes.ts | ts | 54 | 1 | [] | ["tutorials","integration","packages","playground","templates"] | ["tutorials/address-book/app/routes.ts","integration/helpers/vite-plugin-cloudflare-template/app/routes.ts","integration/helpers/vite-7-template/app/routes.ts","packages/react-router-dev/config/routes.ts","integration/helpers/rsc-vite-framework/app/routes.ts","playground/compiler-spa/app/routes.ts"] |
| root.tsx | tsx | 51 | 1 | [] | ["integration","playground","packages","templates","tutorials"] | ["integration/helpers/cloudflare-dev-proxy-template/app/root.tsx","playground/split-route-modules-spa/app/root.tsx","packages/remix-dev/__tests__/fixtures/cloudflare/app/root.tsx","integration/helpers/rsc-parcel/src/routes/root.tsx","playground/rsc-vite/src/routes/root/root.tsx","integration/helpers/rsc-vite/src/routes/root.tsx"] |
| _index.tsx | tsx | 35 | 1 | [] | ["playground","packages","integration"] | ["playground/framework-express/app/routes/_index.tsx","packages/remix-dev/__tests__/fixtures/deno/app/routes/_index.tsx","integration/helpers/vite-template/app/routes/_index.tsx","playground/middleware/app/routes/_index.tsx","packages/react-router-dev/__tests__/fixtures/basic/app/routes/_index.tsx","integration/helpers/rsc-parcel-framework/app/routes/_index.tsx"] |
| route.tsx | tsx | 29 | 1 | [] | ["playground"] | ["playground/rsc-parcel-framework/app/routes/fixture.server-component/route.tsx","playground/rsc-vite-7-framework/app/routes/fixture.server-component/route.tsx","playground/rsc-vite-7-framework/app/routes/_index/route.tsx","playground/rsc-vite-7-framework/app/routes/client-loader-without-server-loader/route.tsx","playground/rsc-vite-7-framework/app/routes/fixture.client-component/route.tsx","playground/rsc-vite-7-framework/app/routes/server-loader/route.tsx"] |
| server.ts | ts | 29 | 1 | [] | ["packages","integration","playground"] | ["packages/remix-dev/__tests__/fixtures/replace-remix-magic-imports/app/db.server.ts","packages/react-router-node/server.ts","packages/react-router-express/server.ts","packages/remix-dev/__tests__/fixtures/deno/server.ts","packages/remix-dev/__tests__/fixtures/replace-remix-imports/app/db.server.ts","packages/react-router/lib/server-runtime/server.ts"] |
| main.tsx | tsx | 22 | 1 | [] | ["examples","playground"] | ["examples/use-routes/src/main.tsx","examples/error-boundaries/src/main.tsx","examples/basic-data-router/src/main.tsx","examples/modal/src/main.tsx","examples/custom-link/src/main.tsx","examples/lazy-loading-router-provider/src/main.tsx"] |

[Full data](./List_ambiguous_git_files.csv)

### 7.3 Unresolved Git Files

Not found in scanned codebase. May indicate deleted files, renames, or out-of-scope paths.

⚠️ _No data available — git history not imported for this codebase._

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
