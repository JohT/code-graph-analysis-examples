---
title: "Git History Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "hyperfine-2.0.0"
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
| null | null | 5 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 8 |
| null | null | 5 |
| null | null | 3 |
| null | null | 9 |

### 3.2 Co-Changed File Pairs (All in One Commit)

Files changed together in a single large commit.

⚠️ _No data available — git history not imported for this codebase._

### 3.3 Co-Changed With a Specific File

Shows all files that were changed together with another particular file.

| filePath | commitCount | coChangeRate | maxLift | avgLift |
| --- | --- | --- | --- | --- |
| hyperfine/Cargo.lock | 186 | 0.02965088474414156 | 1.2289972899728996 | 0.38735402300297334 |
| hyperfine/src/hyperfine/benchmark.rs | 167 | 0.09869976359338062 | 9.648936170212766 | 4.1830091495322606 |
| hyperfine/src/main.rs | 136 | 0.035620743844945 | 5.4638554216867465 | 1.9857071533614932 |
| hyperfine/Cargo.toml | 125 | 0.031001984126984128 | 3.0368303571428568 | 0.808216326536894 |
| hyperfine/src/options.rs | 107 | 0.09570661896243292 | 4.519933554817276 | 2.0115502516814234 |
| hyperfine/src/benchmark/mod.rs | 105 | 0.09075194468452895 | 3.705822267620021 | 2.5994200468709363 |
| hyperfine/src/benchmark/relative_speed.rs | 78 | 0.16352201257861634 | 5.989622641509435 | 3.0478358068554616 |
| hyperfine/tests/integration_tests.rs | 63 | 0.0875 | 6.478571428571429 | 2.4576536235939526 |
| hyperfine/src/benchmark/scheduler.rs | 61 | 0.11296296296296296 | 2.986008230452675 | 1.9433190778939227 |
| hyperfine/README.md | 53 | 0.029281767955801105 | 2.863456985003946 | 1.0380071733700729 |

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
| doc/execution-order.png | doc/execution-order.svg | execution-order<br>execution-order | doc/execution-order.png<br>doc/execution-order.svg | execution-order↔execution-order | doc/execution-order.png↔doc/execution-order.svg | png | svg | png↔svg | 5 | 1.0 | 0.005512679162072767 | 151.16666666666669 | 0.8333333333333334 |
| src/hyperfine/shell.rs | src/hyperfine/timer/mod.rs | shell<br>mod | src/hyperfine/shell.rs<br>src/hyperfine/timer/mod.rs | shell↔mod | src/hyperfine/shell.rs↔src/hyperfine/timer/mod.rs | rs | rs | rs↔rs | 3 | 0.6 | 0.0033076074972436605 | 36.28 | 0.17647058823529413 |
| ci/before_deploy.bash | .travis.yml | before_deploy<br>.travis | ci/before_deploy.bash<br>.travis.yml | before_deploy↔.travis | ci/before_deploy.bash↔.travis.yml | bash | yml | bash↔yml | 3 | 0.5 | 0.0033076074972436605 | 30.233333333333334 | 0.16666666666666666 |
| src/hyperfine/timer/unix_timer.rs | src/hyperfine/timer/windows_timer.rs | unix_timer<br>windows_timer | src/hyperfine/timer/unix_timer.rs<br>src/hyperfine/timer/windows_timer.rs | unix_timer↔windows_timer | src/hyperfine/timer/unix_timer.rs↔src/hyperfine/timer/windows_timer.rs | rs | rs | rs↔rs | 3 | 0.375 | 0.0033076074972436605 | 28.34375 | 0.17647058823529413 |
| tests/execution_order_tests.rs | tests/common.rs | execution_order_tests<br>common | tests/execution_order_tests.rs<br>tests/common.rs | execution_order_tests↔common | tests/execution_order_tests.rs↔tests/common.rs | rs | rs | rs↔rs | 3 | 0.375 | 0.0033076074972436605 | 24.294642857142854 | 0.15789473684210525 |
| src/hyperfine/shell.rs | src/hyperfine/timer/cputimer.rs | shell<br>cputimer | src/hyperfine/shell.rs<br>src/hyperfine/timer/cputimer.rs | shell↔cputimer | src/hyperfine/shell.rs↔src/hyperfine/timer/cputimer.rs | rs | rs | rs↔rs | 3 | 0.375 | 0.0033076074972436605 | 22.674999999999997 | 0.15 |
| scripts/plot_histogram.py | scripts/plot_parametrized.py | plot_histogram<br>plot_parametrized | scripts/plot_histogram.py<br>scripts/plot_parametrized.py | plot_histogram↔plot_parametrized | scripts/plot_histogram.py↔scripts/plot_parametrized.py | py | py | py↔py | 8 | 0.47058823529411764 | 0.008820286659316428 | 20.324929971988794 | 0.26666666666666666 |
| src/hyperfine/export/csv.rs | src/hyperfine/export/json.rs | csv<br>json | src/hyperfine/export/csv.rs<br>src/hyperfine/export/json.rs | csv↔json | src/hyperfine/export/csv.rs↔src/hyperfine/export/json.rs | rs | rs | rs↔rs | 5 | 0.4166666666666667 | 0.005512679162072767 | 19.890350877192983 | 0.19230769230769232 |
| src/hyperfine/parameter_range.rs | src/hyperfine/error.rs | parameter_range<br>error | src/hyperfine/parameter_range.rs<br>src/hyperfine/error.rs | parameter_range↔error | src/hyperfine/parameter_range.rs↔src/hyperfine/error.rs | rs | rs | rs↔rs | 3 | 0.2727272727272727 | 0.0033076074972436605 | 19.027972027972027 | 0.14285714285714285 |
| src/hyperfine/export/csv.rs | src/hyperfine/export/mod.rs | csv<br>mod | src/hyperfine/export/csv.rs<br>src/hyperfine/export/mod.rs | csv↔mod | src/hyperfine/export/csv.rs↔src/hyperfine/export/mod.rs | rs | rs | rs↔rs | 9 | 0.47368421052631576 | 0.009922822491730982 | 17.901315789473685 | 0.2647058823529412 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| rs↔rs | shell | mod | 3 | 0.6 | 36.28 | 0.17647058823529413 | 0.0033076074972436605 | src/hyperfine/shell.rs | src/hyperfine/timer/mod.rs |
| rs↔rs | unix_timer | windows_timer | 3 | 0.375 | 28.34375 | 0.17647058823529413 | 0.0033076074972436605 | src/hyperfine/timer/unix_timer.rs | src/hyperfine/timer/windows_timer.rs |
| rs↔rs | execution_order_tests | common | 3 | 0.375 | 24.294642857142854 | 0.15789473684210525 | 0.0033076074972436605 | tests/execution_order_tests.rs | tests/common.rs |
| rs↔rs | shell | cputimer | 3 | 0.375 | 22.674999999999997 | 0.15 | 0.0033076074972436605 | src/hyperfine/shell.rs | src/hyperfine/timer/cputimer.rs |
| rs↔rs | csv | json | 5 | 0.4166666666666667 | 19.890350877192983 | 0.19230769230769232 | 0.005512679162072767 | src/hyperfine/export/csv.rs | src/hyperfine/export/json.rs |
| rs↔rs | parameter_range | error | 3 | 0.2727272727272727 | 19.027972027972027 | 0.14285714285714285 | 0.0033076074972436605 | src/hyperfine/parameter_range.rs | src/hyperfine/error.rs |
| rs↔rs | csv | mod | 9 | 0.47368421052631576 | 17.901315789473685 | 0.2647058823529412 | 0.009922822491730982 | src/hyperfine/export/csv.rs | src/hyperfine/export/mod.rs |
| rs↔rs | types | parameter_range | 8 | 0.7272727272727273 | 16.913752913752912 | 0.19047619047619047 | 0.008820286659316428 | src/hyperfine/types.rs | src/hyperfine/parameter_range.rs |
| rs↔rs | mod | json | 5 | 0.4166666666666667 | 15.746527777777777 | 0.16129032258064516 | 0.005512679162072767 | src/hyperfine/export/mod.rs | src/hyperfine/export/json.rs |
| rs↔rs | shell | unix_timer | 3 | 0.25 | 15.116666666666667 | 0.125 | 0.0033076074972436605 | src/hyperfine/shell.rs | src/hyperfine/timer/unix_timer.rs |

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
| false | rs | 40 | ["File","Git","Log"] | ["src/hyperfine/shell.rs","src/hyperfine/benchmark.rs","src/hyperfine/format.rs","src/hyperfine/internal.rs","src/hyperfine/app.rs","src/hyperfine/types.rs","src/app.rs","src/benchmark.rs","src/timer/windows_timer.rs"] |
| false | py | 10 | ["File","Git","Log"] | ["scripts/plot_benchmark_results.py","scripts/advanced_statistics.py","scripts/plot_histogram.py","scripts/welch_ttest.py","scripts/plot_parametrized.py","scripts/plot_benchmark_comparison.py","scripts/plot_progression.py","scripts/plot_whisker.py","scripts/plot_benchmarks.py"] |
| false | yml | 6 | ["File","Git","Log"] | [".github/workflows/CICD.yml",".travis.yml","appveyor.yml",".github/dependabot.yml",".github/FUNDING.yml",".github/workflows/winget.yml"] |
| false | png | 5 | ["File","Git","Log"] | ["doc/histogram.png","doc/sponsors/tuple-logo.png","doc/sponsors/warp-logo.png","doc/whisker.png","doc/execution-order.png"] |
| false | md | 4 | ["File","Git","Log"] | ["README.md","CHANGELOG.md","doc/sponsors.md","scripts/README.md"] |
| false | snap | 3 | ["File","Git","Log"] | ["tests/snapshots/integration_tests__json_export_basic.snap","tests/snapshots/integration_tests__json_export_parameterized_with_reference.snap","tests/snapshots/integration_tests__json_export_single_run.snap"] |
| false | toml | 3 | ["File","Git","Log"] | ["Cargo.toml","scripts/ruff.toml","pyproject.toml"] |
| false | bash | 2 | ["File","Git","Log"] | ["ci/before_deploy.bash","ci/before_install.bash"] |
| false | svg | 2 | ["File","Git","Log"] | ["doc/sponsors/bencher_wordmark.svg","doc/execution-order.svg"] |
| false | yaml | 2 | ["File","Git","Log"] | ["snap/snapcraft.yaml",".snapcraft.yaml"] |

[Full data](./List_git_files_by_resolved_label_and_extension.csv)

### 7.2 Ambiguous Git Files

Match multiple codebase files — excluded from co-change analysis.

| fileName | fileExtension | gitFilesCount | numberOfCases | artifacts | gitFileFirstPathExamples | gitFileExamples |
| --- | --- | --- | --- | --- | --- | --- |
| mod.rs | rs | 10 | 1 | [] | ["src"] | ["src/export/mod.rs","src/benchmark/mod.rs","src/hyperfine/mod.rs","src/hyperfine/export/mod.rs","src/timer/mod.rs","src/util/mod.rs"] |
| benchmark_result.rs | rs | 3 | 1 | [] | ["src"] | ["src/benchmark/benchmark_result.rs","src/benchmark_result.rs","src/hyperfine/benchmark_result.rs"] |
| statistics.rs | rs | 3 | 1 | [] | ["src"] | ["src/hyperfine/statistics.rs","src/util/statistics.rs","src/quantity/statistics.rs"] |
| tests.rs | rs | 3 | 1 | [] | ["tests","src"] | ["tests/integration_tests.rs","src/export/tests.rs","tests/execution_order_tests.rs"] |
| warnings.rs | rs | 3 | 1 | [] | ["src"] | ["src/warnings.rs","src/hyperfine/warnings.rs","src/output/warnings.rs"] |
| asciidoc.rs | rs | 2 | 1 | [] | ["src"] | ["src/hyperfine/export/asciidoc.rs","src/export/asciidoc.rs"] |
| command.rs | rs | 2 | 1 | [] | ["src"] | ["src/command.rs","src/hyperfine/command.rs"] |
| csv.rs | rs | 2 | 1 | [] | ["src"] | ["src/export/csv.rs","src/hyperfine/export/csv.rs"] |
| error.rs | rs | 2 | 1 | [] | ["src"] | ["src/hyperfine/error.rs","src/error.rs"] |
| json.rs | rs | 2 | 1 | [] | ["src"] | ["src/export/json.rs","src/hyperfine/export/json.rs"] |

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
