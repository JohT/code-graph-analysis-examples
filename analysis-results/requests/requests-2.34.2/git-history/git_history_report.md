---
title: "Git History Report"
generated: "2026-12-06"
model_version: "v6.0.4"
dataset: "requests-2.34.2"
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
| null | null | 12 |
| null | null | 4 |
| null | null | 10 |
| null | null | 75 |
| null | null | 13 |
| null | null | 5 |
| null | null | 3 |
| null | null | 3 |
| null | null | 4 |
| null | null | 4 |

### 3.2 Co-Changed File Pairs (All in One Commit)

Files changed together in a single large commit.

⚠️ _No data available — git history not imported for this codebase._

### 3.3 Co-Changed With a Specific File

Shows all files that were changed together with another particular file.

| filePath | commitCount | coChangeRate | maxLift | avgLift |
| --- | --- | --- | --- | --- |
| requests/requests/models.py | 304 | 0.009922966444705575 | 0.41098241098241095 | 0.16826863912079387 |
| requests/HISTORY.rst | 102 | 0.023314285714285714 | 1.292722891566265 | 0.43816528943937655 |
| requests/test_requests.py | 95 | 0.015275767808329314 | 1.5996883001224533 | 0.3532117381638829 |
| requests/requests/sessions.py | 85 | 0.011096605744125326 | 0.2679970160387915 | 0.1751222406993671 |
| requests/docs/_templates/sidebarintro.html | 75 | 0.3138075313807531 | 8.63872457076901 | 8.63872457076901 |
| requests/tests/test_utils.py | 36 | 0.061224489795918366 | 6.034265558075082 | 2.761835117837652 |
| requests/tests/test_requests.py | 32 | 0.011111111111111112 | 0.203656462585034 | 0.15733123686681214 |
| requests/requests/utils.py | 28 | 0.009061488673139158 | 2.8184760223595178 | 0.7178961909510586 |
| requests/docs/user/advanced.rst | 26 | 0.011284722222222222 | 0.2445874183006536 | 0.20537349545753839 |
| requests/HISTORY.md | 25 | 0.13020833333333334 | 37.42187499999999 | 22.61844252008032 |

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
| HISTORY.md | src/requests/__version__.py | HISTORY<br>__version__ | HISTORY.md<br>src/requests/__version__.py | HISTORY↔__version__ | HISTORY.md↔src/requests/__version__.py | md | py | md↔py | 12 | 0.75 | 0.0025052192066805845 | 37.42187499999999 | 0.12 |
| requirements.txt | requirements-to-freeze.txt | requirements<br>requirements-to-freeze | requirements.txt<br>requirements-to-freeze.txt | requirements↔requirements-to-freeze | requirements.txt↔requirements-to-freeze.txt | txt | txt | txt↔txt | 4 | 0.4 | 0.0008350730688935282 | 20.16842105263158 | 0.039603960396039604 |
| Pipfile | Pipfile.lock | Pipfile<br>Pipfile | Pipfile<br>Pipfile.lock | Pipfile↔Pipfile | Pipfile↔Pipfile.lock |  | lock | ↔lock | 10 | 0.19230769230769232 | 0.0020876826722338203 | 16.16059379217274 | 0.10101010101010101 |
| docs/_templates/sidebarintro.html | docs/_templates/sidebarlogo.html | sidebarintro<br>sidebarlogo | docs/_templates/sidebarintro.html<br>docs/_templates/sidebarlogo.html | sidebarintro↔sidebarlogo | docs/_templates/sidebarintro.html↔docs/_templates/sidebarlogo.html | html | html | html↔html | 75 | 0.43103448275862066 | 0.015657620041753653 | 8.63872457076901 | 0.22189349112426035 |
| HISTORY.md | requests/__version__.py | HISTORY<br>__version__ | HISTORY.md<br>requests/__version__.py | HISTORY↔__version__ | HISTORY.md↔requests/__version__.py | md | py | md↔py | 13 | 0.1566265060240964 | 0.0027139874739039666 | 7.815010040160643 | 0.0783132530120482 |
| tests/test_utils.py | src/requests/utils.py | test_utils<br>utils | tests/test_utils.py<br>src/requests/utils.py | test_utils↔utils | tests/test_utils.py↔src/requests/utils.py | py | py | py↔py | 5 | 0.18518518518518517 | 0.0010438413361169101 | 6.034265558075082 | 0.029585798816568046 |
| requirements-dev.txt | .github/workflows/run-tests.yml | requirements-dev<br>run-tests | requirements-dev.txt<br>.github/workflows/run-tests.yml | requirements-dev↔run-tests | requirements-dev.txt↔.github/workflows/run-tests.yml | txt | yml | txt↔yml | 3 | 0.0967741935483871 | 0.0006263048016701461 | 5.093938319744771 | 0.025210084033613446 |
| tests/test_utils.py | tests/test_testserver.py | test_utils<br>test_testserver | tests/test_utils.py<br>tests/test_testserver.py | test_utils↔test_testserver | tests/test_utils.py↔tests/test_testserver.py | py | py | py↔py | 3 | 0.10714285714285714 | 0.0006263048016701461 | 3.491253644314869 | 0.01744186046511628 |
| Makefile | reqs.txt | Makefile<br>reqs | Makefile<br>reqs.txt | Makefile↔reqs | Makefile↔reqs.txt |  | txt | ↔txt | 4 | 0.14814814814814814 | 0.0008350730688935282 | 2.994217846538522 | 0.015384615384615385 |
| requests/utils.py | requests/_internal_utils.py | utils<br>_internal_utils | requests/utils.py<br>requests/_internal_utils.py | utils↔_internal_utils | requests/utils.py↔requests/_internal_utils.py | py | py | py↔py | 4 | 0.36363636363636365 | 0.0008350730688935282 | 2.8184760223595178 | 0.0064 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| py↔py | test_utils | utils | 5 | 0.18518518518518517 | 6.034265558075082 | 0.029585798816568046 | 0.0010438413361169101 | tests/test_utils.py | src/requests/utils.py |
| py↔py | test_utils | test_testserver | 3 | 0.10714285714285714 | 3.491253644314869 | 0.01744186046511628 | 0.0006263048016701461 | tests/test_utils.py | tests/test_testserver.py |
| py↔py | utils | _internal_utils | 4 | 0.36363636363636365 | 2.8184760223595178 | 0.0064 | 0.0008350730688935282 | requests/utils.py | requests/_internal_utils.py |
| py↔py | test_requests | server | 3 | 0.23076923076923078 | 1.5996883001224533 | 0.0042796005706134095 | 0.0006263048016701461 | test_requests.py | testserver/server.py |
| py↔py | test_utils | utils | 25 | 0.17006802721088435 | 1.3181648063756246 | 0.033783783783783786 | 0.005219206680584551 | tests/test_utils.py | requests/utils.py |
| py↔py | core | async | 3 | 0.03571428571428571 | 0.8683828861493837 | 0.01079136690647482 | 0.0006263048016701461 | requests/core.py | requests/async.py |
| py↔py | adapters | test_lowlevel | 3 | 0.04285714285714286 | 0.5734237829209897 | 0.007058823529411765 | 0.0006263048016701461 | requests/adapters.py | tests/test_lowlevel.py |
| py↔py | api | hooks | 3 | 0.04 | 0.535195530726257 | 0.0069767441860465115 | 0.0006263048016701461 | requests/api.py | requests/hooks.py |
| py↔py | connectionpool | response | 3 | 0.02158273381294964 | 0.5067710537452391 | 0.008823529411764706 | 0.0006263048016701461 | requests/packages/urllib3/connectionpool.py | requests/packages/urllib3/response.py |
| py↔py | models | monkeys | 4 | 0.11428571428571428 | 0.41098241098241095 | 0.00293470286133529 | 0.0008350730688935282 | requests/models.py | requests/monkeys.py |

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
| false | py | 206 | ["File","Git","Log"] | ["test_requests.py","tests/test_requests_ext.py","tests/test_requests.py","requests/core.py","setup.py","docs/conf.py","requests/packages/urllib3/util.py","requests/defaults.py","tests/test_testserver.py"] |
| false | rst | 28 | ["File","Git","Log"] | ["docs/index.rst","HISTORY.rst","docs/user/install.rst","docs/user/advanced.rst","README.rst","docs/user/quickstart.rst","docs/api.rst","AUTHORS.rst","docs/dev/todo.rst"] |
| false | yml | 17 | ["File","Git","Log"] | [".github/workflows/publish.yml",".travis.yml",".github/FUNDING.yml",".github/workflows/run-tests.yml",".github/workflows/close-issues.yml",".github/workflows/codeql-analysis.yml",".github/workflows/lint.yml",".github/workflows/lock-issues.yml","_azure-pipelines/template-linux.yml"] |
| false | md | 15 | ["File","Git","Log"] | ["README.md","HISTORY.md","SECURITY.md",".github/ISSUE_TEMPLATE/Custom.md",".github/ISSUE_TEMPLATE/Feature_request.md","tests/certs/README.md","tests/certs/expired/README.md","tests/certs/mtls/README.md","CONTRIBUTING.md"] |
| false | png | 12 | ["File","Git","Log"] | ["docs/_static/requests-logo-small.png","docs/_static/requests-sidebar.png","ext/kr-compressed.png","ext/kr.png","ext/psf-compressed.png","ext/psf.png","ext/requests-logo-compressed.png","ext/requests-logo.png","ext/ss-compressed.png"] |
| false | Makefile | 8 | ["File","Git","Log"] | ["Makefile","tests/certs/expired/Makefile","tests/certs/expired/ca/Makefile","tests/certs/expired/server/Makefile","tests/certs/mtls/Makefile","tests/certs/mtls/client/Makefile","tests/certs/valid/server/Makefile","docs/Makefile"] |
| false | html | 8 | ["File","Git","Log"] | ["docs/_templates/sidebarintro.html","docs/_templates/sidebarlogo.html","docs/_templates/hacks.html","docs/_templates/layout.html","docs/_themes/kr/layout.html","docs/_themes/kr/relations.html","docs/_themes/kr_small/layout.html","docs/_templates/sidebar.html"] |
| false | jpg | 5 | ["File","Git","Log"] | ["docs/_static/requests-logo-small.jpg","docs/_static/requests-sidebar.jpg","ext/deepmind-kr.jpg","ext/flourish.jpg","ext/flower-of-life.jpg"] |
| false | txt | 5 | ["File","Git","Log"] | ["requirements-dev.txt","requirements.txt","docs/requirements.txt","reqs.txt","requirements-to-freeze.txt"] |
| false | xml | 5 | ["File","Git","Log"] | [".idea/dictionaries/kmadac.xml",".idea/misc.xml",".idea/modules.xml",".idea/vcs.xml",".idea/workspace.xml"] |

[Full data](./List_git_files_by_resolved_label_and_extension.csv)

### 7.2 Ambiguous Git Files

Match multiple codebase files — excluded from co-change analysis.

| fileName | fileExtension | gitFilesCount | numberOfCases | artifacts | gitFileFirstPathExamples | gitFileExamples |
| --- | --- | --- | --- | --- | --- | --- |
| __init__.py | py | 28 | 1 | [] | ["requests","src","tests","testserver","dummyserver"] | ["requests/__init__.py","requests/packages/urllib3/__init__.py","requests/packages/urllib3/packages/__init__.py","requests/packages/urllib3/util/__init__.py","requests/packages/__init__.py","requests/packages/chardet/__init__.py"] |
| utils.py | py | 8 | 1 | [] | ["tests","requests","src"] | ["tests/test_utils.py","requests/utils.py","src/requests/utils.py","requests/packages/oauthlib/oauth1/rfc5849/utils.py","requests/packages/oauthlib/oauth2/draft25/utils.py","tests/utils.py"] |
| compat.py | py | 6 | 1 | [] | ["src","requests","tests"] | ["src/requests/compat.py","requests/compat.py","requests/packages/chardet/compat.py","requests/packages/charade/compat.py","tests/compat.py","requests/packages/idna/compat.py"] |
| api.py | py | 4 | 1 | [] | ["requests","tests","src","docs"] | ["requests/api.py","tests/unit/test_requests_api.py","src/requests/api.py","docs/api.py"] |
| structures.py | py | 4 | 1 | [] | ["requests","tests","src"] | ["requests/structures.py","requests/packages/oreos/structures.py","tests/test_structures.py","src/requests/structures.py"] |
| adapters.py | py | 3 | 1 | [] | ["requests","src","tests"] | ["requests/adapters.py","src/requests/adapters.py","tests/test_adapters.py"] |
| auth.py | py | 3 | 1 | [] | ["requests","src"] | ["requests/auth.py","requests/_oauth.py","src/requests/auth.py"] |
| cookies.py | py | 3 | 1 | [] | ["requests","tests","src"] | ["requests/cookies.py","tests/test_cookies.py","src/requests/cookies.py"] |
| exceptions.py | py | 3 | 1 | [] | ["requests","src"] | ["requests/exceptions.py","requests/packages/urllib3/exceptions.py","src/requests/exceptions.py"] |
| help.py | py | 3 | 1 | [] | ["tests","requests","src"] | ["tests/test_help.py","requests/help.py","src/requests/help.py"] |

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
