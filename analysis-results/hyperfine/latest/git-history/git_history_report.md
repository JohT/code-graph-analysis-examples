---
title: "Git History Report"
generated: "2026-12-31"
model_version: "v6.1.0"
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
| hyperfine | hyperfine |  |  | David Peter | dependabot[bot] | sharkdp | 130 | 95 | 1169 | 2026-10-07 | 2026-10-07 | 2026-10-07 | 85 | 85 | 84 | ffa1c0e839788ba4f90dec81605278da4eee214e | hyperfine/tests/snapshots/integration_tests__json_export_single_run.snap | 1 | 1 |
| hyperfine/.github | .github | hyperfine | hyperfine | David Peter | dependabot[bot] | Ryan Caezar Itang | 9 | 2 | 51 | 2021-07-27 | 2026-10-06 | 2026-10-06 | 86 | 1983 | 85 | fe75d1cb1b6ab137079bde774e531789b0173ad3 | hyperfine/.github/workflows/CICD.yml | 2 | 1 |
| hyperfine/.github/workflows | workflows | hyperfine/.github | .github | David Peter | dependabot[bot] | Marshall Porter | 8 | 1 | 46 | 2021-07-27 | 2026-10-06 | 2026-10-06 | 86 | 1983 | 85 | fe75d1cb1b6ab137079bde774e531789b0173ad3 | hyperfine/.github/workflows/CICD.yml | 3 | 1 |
| hyperfine/doc | doc | hyperfine | hyperfine | David Peter | Alain Martin | Cade Ekblad-Frank | 10 | 5 | 44 | 2022-03-05 | 2026-10-07 | 2026-10-07 | 85 | 1762 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 | hyperfine/doc/whisker.png | 2 | 1 |
| hyperfine/doc/hyperfine | hyperfine | hyperfine/doc | doc | David Peter | Alain Martin | Cade Ekblad-Frank | 10 | 1 | 37 | 2020-01-18 | 2026-10-07 | 2026-10-07 | 85 | 2538 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 | hyperfine/doc/hyperfine.1 | 3 | 1 |
| hyperfine/scripts | scripts | hyperfine | hyperfine | David Peter | sharkdp | Serpent7776 | 14 | 12 | 69 | 2026-10-05 | 2026-10-07 | 2026-10-07 | 85 | 86 | 85 | fe75d1cb1b6ab137079bde774e531789b0173ad3 | hyperfine/scripts/welch_ttest.py | 2 | 1 |
| hyperfine/snap | snap | hyperfine | hyperfine | Alan Pope | null | null | 1 | 1 | 1 | 2018-12-12 | 2018-12-12 | 2018-12-12 | 2941 | 2941 | 2941 | 266105b52c90c67274f21ea82f0118da0e2fa598 | hyperfine/snap/snapcraft.yaml | 2 | 1 |
| hyperfine/src | src | hyperfine | hyperfine | David Peter | sharkdp | Steve Pentland | 76 | 84 | 557 | 2026-10-07 | 2026-10-07 | 2026-10-07 | 85 | 85 | 84 | ffa1c0e839788ba4f90dec81605278da4eee214e | hyperfine/src/warnings.rs | 2 | 1 |
| hyperfine/src/benchmark | benchmark | hyperfine/src | src | David Peter | sharkdp | Steve Pentland | 41 | 6 | 265 | 2026-10-05 | 2026-10-07 | 2026-10-07 | 85 | 87 | 84 | ffa1c0e839788ba4f90dec81605278da4eee214e | hyperfine/src/benchmark/scheduler.rs | 3 | 1 |
| hyperfine/src/export | export | hyperfine/src | src | David Peter | sharkdp | Steve Pentland | 22 | 9 | 175 | 2026-10-05 | 2026-10-07 | 2026-10-07 | 85 | 86 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 | hyperfine/src/export/tests.rs | 3 | 1 |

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
| 1 | 653 |
| 2 | 241 |
| 3 | 96 |
| 4 | 60 |
| 5 | 41 |
| 6 | 28 |
| 7 | 27 |
| 8 | 16 |
| 9 | 8 |
| 10 | 8 |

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
| hyperfine/Cargo.lock | dependabot[bot] | 161 | ["1f909a11e5760efd6d08921f272ef3c27b5397d9","f6112df0f949c9b3b4e296a35a2b0f437f324837","f862699f52525cd80c30a1427432ef1432ae24ca","faa18bb31699dffc0540a9381e2889bd8bf224b7","f56c7a5f067df256d4645b503523b82114045af8","f6794c313cde8647c017608018a9ca2ae6c48684","fab11decec3070751d7cbe69ba25330810060e0f","f92cb00deec06119334277147faf53a4d3c5fddc","fc3a31f2ee80a47e1b96fd6f5afa22f7b81d3a26","fb914c41db0bc36967a184c1a98da2452b4053f4","f68d347593a04b5c3e5bca7d89eac201d9c82489","e16b7305d7945a67a2b09acf49b6acb497548cea","e60bc3ac0cc116ca6a44503cdbd6913914bb594f","d761bfef0a8c9914fe437a8e5816c71263d2066f","e3dfc7f269910053b84d7b3e6cc0a38d950c2bfa","ee1227b322225b7a45c28dbcada7e0ba1b457d9f","f2343608873d9937c808b0177766e827472e612c","e91317535367496a7e517c9cec338b200f847239","e3117158135461dc4a652306bd3009f99d4a0f8e","e601c007d0c63b7c5f50949b70ed6582445b8f42","ddc733dd3c4f1359c4229db7f34e5c834345183d","e2d702eed599d5440c021f53c56afff2b9811af8","df34f32dca744f085856abd864da7a8acddec48a","df2bb235866b12ec607b329ad7518f7fbf80cfb9","d6435715e6d2ae17572f9a90e7d6d2e14416faa5","deaec1569356c4ccc6fb3589f38be52151bc626e","edc1b4db5c0c311ee61a8f0c782788a8e67c974f","efe3b5376749c8a19b2958f7fc2fba3101aef32f","d74ea21d1a1216ab580a26191a34279418593839","f077ab1118d7851311c493034936e80c5376c3ce","ed85ac2c89b94c7537062e11b2ed455bcbd160b0","ef4049f8f897d4adc4c47a07e60e39d9760fb9ed","d459c75ba8aafee28a259ab908dbff8ec860a2e4","e8ebfc4913db5d631f02eede713c7531e09f7c87","f3a20c2c5fea699d1fd42df3dde6a5c3421de478","e996be124e16d331e797986376c9c884336fd1dc","e8ff88dad130d4b4bc2362be92aa8dfedc35074a","d693c11e6e577109bb539c1caa3f422ac7f9a480","eed6599d44881f0892d2a4cbb29ff7099e3480d7","c1725b3caa50d002635de2762e3c8831ecddbf10","b0d29f01b097ad1e49f911b0cc0fe8f3a110f9f7","ab5ae5f0812d711f44d3f75377e31c6c6060fc46","bdc52a61661678473c6766cd15f7fc957b6276d9","d27cd1518744ed062cf518455bb027b5df4d68e6","b1797ceb5257689bc34c08260529fc3818197418","d21c46f4e596983d653fc840cdc33f7b4a5bff29","b9240335f5e8e8c48050cf32e224490ec8301ffc","b7747abbdd3b4d9180d75ddc4237df491df90f95","c65745465502e4b90fa9cc61cab4d59cf5cefe92","d02690c8a8eb5fae5c3805eeef803028f0b371d3","cb3346821f26d2136db8d6a678489d0796850d16","ce6df59f0f02c5e6b4fa826ddc173f4443e97541","bb2c3d158910fcbe42f165a332460786f568d231","cc135d00729dd2a7e5a353045157f26e35f5cec3","bf40395428ab8e5687536a57664e13092a7fce4c","b12aaad1f4d474badd36c4b0553c9109f2be8791","be29b93cda9c3772d510518b1e2d405f4f42345a","b44890ba90b3c746b7c80f7817d4ef8165cc6643","b0b96bc5c14ae252c8bee8a2520b1136f31e34cd","aee3668f8680841fecee812259e40908cbefcb03","d3321dc363dc34e2732bc63ed778fc290cae0f67","ac649fdaa75d45502fa7dff8db6db203772c44da","c6bc4e3320061a6e6afa16bd6b0c526752359508","caa9c4e9f1a090dce13e0c175721bab47239e38e","ac8bb8664a2bf44faac56f2bc90ff62d9e8b4b8f","d2e857f1509a55ea7c0457ca2e656f72e8e8693e","c6fd0395b9931fc8dc5f56a699028571f123d488","b8b7af75dfb562eb1a6228e24885be341a4f6f92","c440cb702d7dfc9f4f755a4f1482b36c43731b7b","ac3b351f2951a08ab67ce76db0783af4753b02d3","cb3a91ea2cc8bf0d6bf2936d7ad2aa75071f4d7b","cd8e4f444aa4c4d0d5609df0f1e046961c9e9d58","9afe57dcd25fff72f81369d38b25b261de3c7c52","97163ce830539287aa0f00b9623afcce88789303","9f905114591e9a82b78e1abf454390b1fd0dbdb7","9298f78dfdf8a4dc20c1381f35a76781f2cefc1a","a6f61a6bda66c7d589d3c7c6f2719b3e64be7df2","a37cb6c668d0f9ae570883e3f4e8b4cd9e88d6ed","94cda2eb59755189d4a39aba559ab91702c0f3c5","a46b7ab50a7a025cd0d2558ce670ba895ddba7df","9484a137a8ec0113f27c8527509b369297d4f3cc","a3a8952db95f8eb680b236e66e0f0327114f7f65","9715b897efc062b3687cdb0012d115864504206d","91388e73027c3fd4555b493c32624968b6a06d23","8f0c0209e8690d40d3278b155624456500555f7c","9c514161ac3ee5bb56ee679b2abb548abea4fe53","9b3b26eab483ce2513e5f8c158b29b78752cd756","a596c70c339d83b9753fea3c9275aa87dd7579ef","98fb2375467f2538a6620e09a8b13e8d9c30eeee","9b171908e74672c5e6b86af292b4b1dd5bda644e","a4ccf3bf11a926e8b7449f4d34971f15a4f1f7be","668f83eaa710445c5a0d3c0c8f865c1e8e8f438c","5e326844116ff3e569513c9ea1c161770ca4f7f6","651fb186f5c1f87f3158575df2f6a46589035de1","7e180965ead4186b0b2bdb3dca8a404846a45d6b","770e23bc1bed3a2601e1e3ac3abf19ac759e982f","6bbb8372a37d7e3de00c0c9ebc6181eb74c04d9d","6b1981c94109fb5d7ed55f99e722f057c3b80fe9","7b5345ae70c1d74c0889bcaefb0b913dd6d1de65","7fea66b5bf75abfb1a18a955cc0f3b9c42c8cef7","5bffbb1f4164c7dae92e961a7c878d8b2137065c","5c6879e4c102b399131f34a2d2fbe005f0570691","775a4a59b356356d03d6c21042dd1c0e06568ae5","73851e0fb26f446f54b8134c6add0f64af1a8049","77e1b5e72fb255da84c494e802cba0b0bafffcff","75460bb9b4edda8faaf2ad08d99e475d17605c45","7205ac62f29ceeee2ce825a6be0ef946e330f769","82836d8425f85f73d6ab336797fe3791ef9bc3bb","634e41406423a871165e6178104466c9a41aa27a","83e214e8606409fff614033a968cc9cdccccda63","716e52d05b881f9562370c2315627dc1c72f3b64","84d5c6bf8cbbddef3ba6b947751d15ce2207eb01","85963af061118224c16e18d242523cf43b6e37e7","6ba7936b8e37a994af264bcf9ff8d513ad6d0830","6447ab3a4eaafd3cafb13157224abd1bba79239d","5f5d55aaf6fdac8b9fbc8a8b8bbecdc12b1f0d85","5e8bf65288a7db09a8d7b5957acbf89618ac0428","63d7442dc507d1aa3f928f2a2d9774e971b978b3","6ae7ddf1fbaabcd2d88ba84fbc367c08c7fa2a22","4b419c6ab48a2018a5418fb4b70e25dcc401eba1","57ef17cdcb109701325d02a410c829f79686b7b8","3013c9d28b7846a1837630b73c2aa44adf4a81d1","440ec41291e9590a1d7a316a7436dd98b3fb4815","36d7fb82a9092eb191f597204fc5579592e41b53","4fe8db41a4bd151ad54908762fba635d25ef230b","54913a36ca927316b19f798cf897b2932e91807c","34558bf141132f2aa94a3ab851185ee142e611bd","422279924ec8fdbdef55a2d11cab28a3386c0e99","3f6e38708e04e27ecb9f6700c2910f124b1ee497","4f3e8008a8cddd1871174445e3f315619a20c929","34716f130cc205997b583c2c191712783062b0df","42d60053aa9746ddb8c8306d0fd1f2fc24783149","4c3f6ad4f8ffc1276345c5f90e6e9671d2b193f7","4fd1c18c1deb89bf787e403bf98b0aac94ea2fcf","526bad6db39fc439958c916d42c79ca746f91deb","4fc0d56eee7d0de1bfebd0c79ccc6b7940071c2f","4e1e9f2e48d81c249002fe1d9cd9cddaccda6629","39e810ee668d2946c7a18a20584d36003130bf7c","523d8ce310aec5a3a55b8c9e83986beec9b9ea0a","31fbd57f0924783ed5a07caa4f73ed237a30fecc","531fee318817967fc0d6d6eb227c77abd5148499","442af4a6eb4e601d76c99aa8f9e9b76867b519e6","446b84d5d80c8b83f5b0d65bf7802ab0ff86bde7","350797430e48dce47702081babb2731017c7805b","4298c83028b33b99e8210f1572c1a650095f61ae","063bcffd6b11c63a011f084167755758079ef850","213a45165d18e9641c8e8f1e6f990d589f68fb18","2a5b638de2ff809071c23e67465327ca65e6251d","0e8082eb8bca3ff5f1b38d140ab3e7bbcd5cecbc","2c174d4ab1129fe33f805bad12b461970f177fbf","0f91d0c20e3646dd027682dddf04bbdd4688901c","251a697e30ac5b76b3323e5c4accae27f89a5bc3","1098ab6659d29b9289d8d0dd0ba971d1bbb6c132","2763b411afe0f035be1a6dcd304e4635d9b2ea47","05bf2d17cc9db0ff18366a699da6e31f91739b78","1d49e523b884777130c7dc2268d606f8f46a6153","1ec810f8d42484575daf7aed693133e910df4bab","043d372d8747c0e3111dd758d665442f3cb07070","029766bb686a8b3dd586da08196dc1d933a282b7","0fe17cf6c37c96831584d7ce10a2f89c0f8e2502","135857d4f20ef3896e905df4bad3945e92a67143"] | 2025-11-18 | 2018-01-13 | 2026-10-07 | 408 | 3273 | 84 | fc3a31f2ee80a47e1b96fd6f5afa22f7b81d3a26 |
| hyperfine/README.md | David Peter | 112 | ["4ae793ca3146e79b1d9541e5961baa3cab2eaefc","fe75d1cb1b6ab137079bde774e531789b0173ad3","f7429e2fb25b8cddcdc1742231a8bff37bb85639","f5bd1aea6609a73a8c4a5659d50df3b636d5b8fb","faff3e680e98afd3bf0db7dcb3abbdb3c9da17ec","f8cbb339d2a22c9d6082559e836bfafddf4ba4ea","f5de5487cc5be00d8833350eec82a78110a43aaa","f1d44434163c0e2196701cf2644d3e61807ad66c","f443195d9272c597bec19444e423e94b959ec52b","d83d9ffd0d431ce930c7517fecb28bedb1439046","f3f623e7ead2976f8641c908771d9658b4a16d93","d91c126a9be8ea8d96c219d44ac8f458e402ffa1","d75c16d39c623dfea52d35dcdac56e709c3156ee","e4a3213bf32281db964c0c4910dec61ec43e4775","d60eba407d1ee7694fd2d24cd4de8a8e5b1da514","f12f3d9f86f3643b3b7deace5e160b1f0f44d2b7","f26c0155186b9b73d45424432ce9efaf9c2c8e10","d5e02ff76880ad2209fb73e56a26fa09d060e8d8","ebc2ea6d6d22bffbe5444ee21fe46653c5994aeb","ce495297802766c3d916df930462d4e8a1bce86e","ccc84495ec747e0f650ff229df21a54558c2ac80","bdbfae9907cafea6788282cd1cf973b794989f8e","b33755fe1fca8bcc1f182c773ca3ab040bfe517d","b4cfbfaf7b4a1e3ec688a4b6b404fd0ca1038a15","c4b54b085ef057022f6e6f1c495d32d1b1819953","be746aee55a64799c35713db2eaabade0a944d8f","b0bab45e515b14e399b8f6d913f56f9b3a88bcf4","b5bd054cf4af8881add58ca1c1b2d3b666ce870c","ab86cb99cc595f3827c74bb7ae790dfced323540","bc3a3f052471fec6a3e84bfac65b8c12dfa133ac","ce5daff3c11dac55cfd37f2092eafa66a0745453","b20df39f0f3575209398588c4f13c06ec88e82da","caff4e10fbb2cc0b0dde4189075ce22b05eeaf50","ba28b40a9f1ec19c71ab593ead86a60583162813","cda5816dd39016076269024ef868e94c07a3e0c8","9cdb9c4c50585964c05e6a155ad1b518b64d566f","a08581e33a8a200f3e80d525ab32fcde60fd09c3","a2d7094282d19238d9c066e401b1c5068d6904d8","9b97116caa370ee135f24f3be964e703d107c274","9f4e285d3c8a112a357b2dc71b27465ef2b4ae05","8e121352b878727287745b09040b76985ad8b880","983a97699b598b7ee2b42c829be3837f7e920b53","a0445321f549ef360e64c6496ed1039c95c77ba5","975fe108c4ee7bd2600d10758207b44ca3dae738","92cc4f2d79ff2a4ed5968cc28dfd0f55804c5a71","92bab7ef319f15c4e2d2fba40841761c0dff311b","a6c301099bceb30cf8131267d0db6581a8efa993","9e534922cce015764a95a0cfc63a2866183b9362","94322c50e51100efd6d90ca466349741025c47aa","93c16534c0da2fa9321ee084f70eb9b483bcd328","88a9150b4c8dec7c1d5a39ba647e1fe32e7628f5","a526f4cb6a24dca9e8a2951d56d021d59d6d846f","933d1672016330dec222083a5330c5b103952803","87d77c861f1b6c761acc6b8f26023e60ff63082a","9361ee7fb9277051351048e6be745d3b178bdad5","95118147af07f0e5f2605c3168264ef5fcf4e9e3","6dddb02d73de28517cc2a228f5053271be7416ca","7d308a8149c2f82f97271620f531894997e2d87e","851e9b8dfaa75d30c36b724fc3e78353356d827f","779d4250c45c722c760d7cc369dd177ad791962b","80a9f5171079fa9092f747953c4c9b51982ba68e","5c676a9626b97df4f656f5060172245bfb3a3c4b","72f113ef4af5674b77e5e1b3d6cf41ec20dfa1b3","69c91f5b2ddcfd3c8af1d68f2af1595a7b4a3ce5","65844b00b850d516772afec8c9cb2c9eaba8918f","73efc650de4da7397960ebc70d0cde2fa6c03753","62cfbf0265f3bd74c1bc757c483ca929b930bc27","74615f01fbdb5534eed34992af1faf3089e19de2","5e696897df4018e77c54ce45af688a5d8a08d835","78a042236ae348969bba9ee90318ef15bd9a8f76","8295327263e1b1e0be529b685b31079129671c3c","6cb7bb01d141678e79c0169557dba06875399995","7dc13e4964abe1d573019917a293ca962dea79a8","6f95f08d2fbdba854a29086ba08007a067e79c78","6063b405ec4ef68530b5f53739542659d8cb0979","5d06e3979c04b53e95e23e2ef47c95fe786401ec","790e1bfa2c6571395448ffbe5d1c4820eacd497b","4593572d9d4cd916f987e0ded1723452f71e5a4d","46e1f9f2c1ea6f47d3b2a3bf7d1f76a5ae0d80a1","272183efd1ff5b46c0ec4cae90100fdd91e802bc","1c925876a558d2809ae5fc282dd3c7a6ea9eb4c0","0c5701bae0bb9cc01ff328f74e915b23ead3c08c","094d0121efd002efc692a0c141c119f5914a3f11","214bff7065be5b810b60a69413463711578974ee","12fec42098642a19855ead34c8cb1e0be28c8ead","0a61e330cfc938e9f533f3ecd65f1db163455014","0a77b43d17cb3cd04b6a0f77a3eda069f69f7065","0ad80759c0d7f6c3bf48280bb628d3f7f1ec3db5","0d86e78edeeec6817cb2a06e2626ab7cea2ff046","258af076cbbcd75661dd1d02d119026e9ca87c70","027f11b90de7f88df65506f6a11a62d6cd10c41d","25b0b54a5d67baa41916a978a61a2b3e8396e259","0ec1eeb40c0d39ab0e4695df83c36b26e3220811","148632c5f9463400558ce81e5cdc84729f75804d","1fe3c664309025c1edea4d4dba876346e724a4d1","1068db5adde541994eb28fbca7efb6bc2e56f005","067ee70f20a4b93e1f76c6b9f661800309a54c53","06a2885f75e8f3cc8a06c5aba1ee752609aa278a","0c987c11a99148f43f649ae173ae2ad0c2563431","0bb209e509d42df7bd212976ad07f8ae9ec9b927","4861321884f115a80532d460e3a7b9dfc5320766","3b64ea1bf53d4b635cb4aa11a9a3b72bc525acf8","52cbac44177670ad5397b074b5522e2a90ddddf7","4cd0e245865f998ffb66b77ad91926b9ec2e003b","3cf3c5d3f2b5d982e623fdbddc133933daddaf0b","57850d4e5705618ef0d8a3c8d20654590c15e7f3","2efc63348659c04c2fe97ade2a5eb09766b7168f","327d5f4d9107141929f67f062bf9ef59f98b7399","463a8896383d34c997df767554ca5e11a6c17f5f","4d073e08aeae48ccecbe713a955fbe365885cd2f","3395914a201f40ab7699a7bb231e2f0bd5d1cd3d","4a9e066b418b30def9db3e9ff4343d750d6ae8ca"] | 2026-10-07 | 2018-01-13 | 2026-10-07 | 85 | 3273 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 |
| hyperfine/src/benchmark/mod.rs | David Peter | 99 | ["a2d7094282d19238d9c066e401b1c5068d6904d8","f9334e15fccb41248eb82fdf2e2572caca14e02f","f7e6d7286fd8810695ad988cc6c7cee8ed0c6a26","fe75d1cb1b6ab137079bde774e531789b0173ad3","f9aa299c0fe7dd5c23affdbfa20a04b222748417","ecf8a24b1effa1d268f963f7c3011ce572efda0e","d4c6b53e404e7c8390c31356a35186ce5d06e5b4","e5e4c8c0206c65b5c1b9be3c8660db1a1aa55863","ebf127338ceaa89672e9e4f651ba62f8a5c6a218","db3a3dedc724d933c14f283b8275ae91b6389be4","ec4321392f3905bcf0079d8a73d3d27231d8cf88","d3d67fc90894f84913c871be24e77a6b1d97cf21","d9418e0731d549e927ecdd0c034d6b808d5b76a4","dcfeede18e587c0f327532df04ec06d3edcf1bd2","f26c0155186b9b73d45424432ce9efaf9c2c8e10","f342e1f5de6871414e3ed2d04d4d3f3b03c3fbf1","e689520fb52c6bd5c4295d2b16dd82c7c9f93dda","c5a2266199b7556799fce8bfca05a8822ba13e61","bea0cfab3029ec69b0b1296c8057b1566dadb7c6","ae0035ad56e949cdc36f74e5faf9689f74cea0f0","be66a6668f29270dc55593773f0a881104c43d9a","c5d3a81fc571172d20896daff9e953054e9e1168","b658e20110b0ea202594702c46ecc763ebf94425","b23372c5e297b91f37b3c26fc44a22eab2e8e5f4","bdbfae9907cafea6788282cd1cf973b794989f8e","cf381994d13ba5e2f1c9dd7cdb57944000213c9b","af4422d2126f6b97fa687bec2d3970aa29d65330","c20fcc0bda8045bee6e71a88d078fed6a83882c8","bef66df7e422a8a30d9e2d32e948bb886b502738","9cdb9c4c50585964c05e6a155ad1b518b64d566f","8ed8757ac2dc02bb57c67c8d6d1c76252b5dee80","8c40de45f8011a445cf5a65f1f9815cf7abd70b8","914d5cbc5981b6338cb78141cc539dff9ed24ad8","a8752769ab28078b6d8dc3d9a96d16d3f1af9ca8","9c2ee56cba2c89c06d9b383a753cb09c24a1a9d7","a6c301099bceb30cf8131267d0db6581a8efa993","1fb03c3807b2aba92dba06dd2e792afab5f71a5d","14d773998a732a49d9867b67b06f9d95704706bc","2d0cd4b53caaa7fe10aaa9936f3fcbdefd6f9036","0d86e78edeeec6817cb2a06e2626ab7cea2ff046","0bccf959b95bdc9cd57c80564dbe0761095783d5","05de077d8e1d3c5858ed588224606b4fcb977bea","0ebd76dfc2e630304f8e0255e753602a3af86a0c","16e23a1b428d9ed184c9c375dcb6afd8c4587deb","258af076cbbcd75661dd1d02d119026e9ca87c70","0f2871bd665d3f19fba032c4a3b2effadfaef4a2","3a2c8ab177b6819691d7868b8e24ef6027bd2299","305e89d5368a9d17672bdb5a0d0010648c7ac303","4badeb63129a1592c5c53bf9ab0664e2cc74ccbd","4a9e066b418b30def9db3e9ff4343d750d6ae8ca","579b7627906d206c694528da5cc23ed41f579e5c","30a2b61d4cfcfc103e8e06e4a77e8625ffbaef75","50232feb22df2cb9fed1180b4407c7fe5f503fff","3558138ceaa195926620f52cdad234fa0fd36bdd","42e75c1737a9a59dcd85b831fae59824f0f8c6ea","35c94a0e36a8d5636d4b8ad3506ba072b76444d3","4aa36c8051a4e052d5fd84724deaf3f8af41e623","534d5683ab754adf4943023d812be37dcc86829a","6556b2bd4605f7058c058a7697b29ff44e148797","72d27729faf82cf58dd8caa456c645a0ce319cf8","862625fb3d46111ebc752c3ed08d439dfe89c572","5c9c8c238310fce0381fbc343270fd9c6e05ec46","7c929f7e48167c2561ec464c39171aa033fa8e3c","6cb9566118c274d8511f0df5acf0035acce731fc","6887835f34857d952f95a7d90af2264ce8b0cfde","5b5daa0493c539168e8b916089e13c52f0d5e8c1","750fe11b85f29046233f63608e99a142e0cf1df5","5d501b62f985dfac4f6bf5ff243745794980d038","6f557e0494cd083228d880bf91e81301ad3f8cb5","6af615c19f54d919c5c0efabf2b719513eb176cc","71365c227e3f4275e319a44445e966c8f98a1b1b","6dddb02d73de28517cc2a228f5053271be7416ca","641451aea69d6f07d346d8ce21f14546ca215de3","5c634c9f2f8816857cc6754c07e1d525c3bd9b7a","6f51232a8affc7e193847dc4a2c2ce1df27e2aed","83f04cdd31704c48175b47f1f1482193108036a7","865290a144e863501bf5b099b8f4b54774eae829","975a25ce4469b869e9cef82e8ec3de602221d940","999e7c4566f4a60df9509999d3b1ffe7df7571de","8ba632c95492ca1bc00cd18e71e7b3d905f8603a","99d24b7a2edcd9d7b9aafd897796f99d6f723bc1","a8e56efeccddbea9449ccab38d46881361e78f95","aa14b8c0d966d659a3f2cbe27b94d0516dec3801","eb31e0f5f937cdad1176adba99bf30b14c38548b","b54b2f81f414a73b5422bd443b7096f935e05e61","abd0d335ab76598df2c3c3f954955269b4b121d4","81b737fdc16dfcec7ff21f56a2aee1b898811f00","30c381fe2abaa16a1df9ca75155eebbe7ff33a8c","1027940e3a8dfd6a1b284d4d2ce1a5f6d1857359","2040810ce3791cf2766e5c9d17b804d260b3baf9","13986b17f437079351600331d39cdd10afa91a65","f860c3cf6b0deb7d0061b9bb5ca6e75c28a117ee","eee32308b79aed1896402f797a98c1c8ed0fcd1f","b2ea743adfcb0f7e78350ba0d5a4ad3d75d60459","9b328ff35428c24891897757dab549aa1abfc27e","9e57bf613cd34441a5b51de1db9440b2ab1cd3a8","068bebb4e6d8f161aa11f70579aa7901be21ded1","465160b9aa189780fd6c9c96a5a7e0ad4e1cd93f","85730b3f0ffc680dade6c5b29131aa7bd7f831c6"] | 2026-10-07 | 2022-02-06 | 2026-10-07 | 85 | 1788 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 |
| hyperfine/Cargo.lock | dependabot-preview[bot] | 95 | ["f7e08712c2e41bdcf461197279624bf7f9c79f84","fef5e7d8d3e2cb3351519dc4332fb3b2433843d8","fac08093032cf97c5cfa39b988634298703b1fee","e29718c502dcbd5b1619d3f5cd198ed7eb19450f","e412edfd67731e47ce1cc6866cf59d8b46196eda","e58a7f10182fb31e57312b860d8ed795adc7879f","d6c4cd59c73d042219b3e46d987e90f09d0a4961","d5e32a77ad44654dede5a06ba3e14683d5ab2979","d40a571d4b1972edcd0e377d6321c7ea8a3a8239","ddeaf7a9c3d8774341e4ea6a75139b0618779dce","e6c1a64d69b17bfbfb7c59c2515818e635c8656e","b6b27b1580da4a183e32ed2138fb273f634db145","c95933194b55414533898e50be2504e8b8ce90c9","d18bdd98d79bd6ab4010f3b283ed712d0fed803c","c6d2c3ce6fd2361e1ee94e32d0265a918aeba81f","cf0ce696a780362032817f3f0c1533455a48f354","bfa88589106734b8f8e6fa3d8db81c0b12510f4e","cb590535640a76af2bc6ea15324af5d6a540405c","b728c3c1f61ce9f2e954ae31071a068e2ed64568","aaf28f8ef1c968b686c58eef37666400d306f17e","af4c057ba62f65b16d3bed030eeb6e74b4e637da","c29ede0bfffee25e4326c4b87af4907664ddaf15","cf2c051812424905560707ec4fb70351fd980f14","b1e1e55b9669938193472eeac0ca1ad074a5667a","ae77fa1c490da623d5e08c0e2bd3e9201e67a1a1","9f6886604fb0a40c32c948ca1aa03f17e7f61541","98d148c50b0290d40001273092611d5b0086e512","9e5ebc83e1885b63f05d262891ab54a7535d34a3","866fa80118d26e8e016a99756aec0173108dd97c","90e466794a46d970c44c0758b3ebba0df441944f","8dc38d244c8862339f1516b20feb919cb775ff16","a909a948c986700e19fd401ea177151935765f7e","9d25c0e286bcf7bcd914d67eb0baabc9c83a83a0","a4d9c5eff7f7a95dded24ec21551cc9f366ad6d2","8dd5796fdb272c8cc5908f18cda2a7c149dc760a","96cd2bd2ea1b25f8dab3d238375948a271eb967d","a76a89b08ceaf63e849d090a6f9eca6166a2a8b0","89700a244cbdcdb66992d2c9c0eb13ee65246b34","9a56c5d5f3e9a4fa5d337f70feaadc317be2ba48","a8835df9d62fccd87a6f5c52b1726b8e666972cb","5c3a56764536732d0f83b1da6c1160c1cc0256c6","7232f6940f42017e9c9f658c6451bf857ab9f88b","63c8dd15e185dd2be8db6d7658fc5dd0ce3a82e6","591cce786aaaf21e432c754fcf5e9c65cd50c385","6c6a550ba4d4aa128c9de01453a27617803562d0","7da3a026b4d97143c2377cc7bfece15f42631599","77fcb6a6b3a5cf6cf80952f9c0eb02dd8a195a3d","5a2095fb80d3e8ff94452414bea260d8f8abc66c","80cca466130614f532355b4c979047e4f5ac24b4","6dd32ad4863b6b6efa6e20b7ce810c08530e8325","80b6bdb90b432d8dd414cff1d4489fc1f00f2411","7fe65c569f15a33e7071696999107d0558f89f05","7cdd1f259f607388efb03d980ef41ccd8f0e78a6","5a71de4056be39adb505e0f0e86f1307c336b3e9","7ea4f13d9a5dece8bfb0031659a36e2c9317b749","5f949b17ad159dffaf1a6f4dde1ee374e7203f3b","66aa200b376af46c982a89a027be227c53af4c15","6d3eb9e830a89836001967e67753927535154c0d","77b8b65b2b40dd82b1a9e52227c25e5a271b1ff7","3f68aef139a47e509d46e76240e0e76ab829e237","3553812436867dad2d5a492b38b01515c66a4b17","393122dcde7336faf917520210eee4c5a2f3eeee","3ee82e6cebc9fb13058aac002d70515292b97a2d","45d4e02cd3a9a41720ba34d02a84c70bd6537245","3ff9e510b27b068688b45436906d15db0a6d8865","525941da50845705e0a3183f29ac2d68f0dd4408","2e4bce63d3237aafa8efa73a7ad4ab6f06b8682b","45fc206891933ebfcd631df345b40b938738d685","40ceadb1631fcf423d7ac97144df6e4cfb1cc5d1","4b105d13d5b02bb5548ad94de8616882f043835f","53bc46f6b687d26f1f4680bc601f08f4c9df7fc6","471d65d99ceaf5effe1e8763ed1faf774958011f","3a99fe2f75ebd2b3337e0db95daee6d7124b1dc5","585c69af444f796a67881df4dbcbd272fc4417dd","31ce96e86c8062398d5d6962c53169ee441e33ac","1d5626207a1fea73e8628f4a555a83ffedd8c948","0e198365fa57c3446b9b53c5d1ae1f0fcaae1169","0ab24d49b3f52b31ebda656c06c08c3980d14deb","0ff252454262536c095f5b614696e90d6aa41213","0f5991f7649773b90929ca5255cc08d72956c4ca","0dd820e3b8c5ef883017bd2396e01ba176ec1355","1a4b5df205413e49b57521dbb26c6e45e6e32d3f","2cca0b7b9c29c337f8154caab16e45ef3e70390b","17145686895e8005973e20fc72c3c9ee360e38e8","105a0bb949c8de189cfd40e2ac0a52686d8e0311","1f7284dae358cdfd769323a28e845d900eeeb842","0cc0fb26569b814f226cb9370572685197c3f05d","0ee0e201130f3feee74cada0c4ad97e0275ee814","0ce49b2c48cf8e12f62e8fc0df54d1dde9de7213","2802bb8ded1a09d8a7a9eba60838daa5301041ad","2a6b1eca056822647cafb6470a50677415f90e90","1e08cd503c17c41a0b72324634540d56ae72a683","000139a3d3e6ba785d242590629a68bd27b3776a","1213d5f47374e86d1d23e685eefb4ce97382c573","1547ba5a2b672997ee8ae5d8aa3be73fd06308cf"] | 2021-05-09 | 2018-01-13 | 2026-10-07 | 2062 | 3273 | 84 | fef5e7d8d3e2cb3351519dc4332fb3b2433843d8 |
| hyperfine/Cargo.toml | dependabot[bot] | 74 | ["4298c83028b33b99e8210f1572c1a650095f61ae","fab11decec3070751d7cbe69ba25330810060e0f","f862699f52525cd80c30a1427432ef1432ae24ca","f92cb00deec06119334277147faf53a4d3c5fddc","fb914c41db0bc36967a184c1a98da2452b4053f4","f68d347593a04b5c3e5bca7d89eac201d9c82489","e996be124e16d331e797986376c9c884336fd1dc","e2d702eed599d5440c021f53c56afff2b9811af8","e16b7305d7945a67a2b09acf49b6acb497548cea","d761bfef0a8c9914fe437a8e5816c71263d2066f","eed6599d44881f0892d2a4cbb29ff7099e3480d7","f2343608873d9937c808b0177766e827472e612c","e8ff88dad130d4b4bc2362be92aa8dfedc35074a","ef4049f8f897d4adc4c47a07e60e39d9760fb9ed","efe3b5376749c8a19b2958f7fc2fba3101aef32f","e3dfc7f269910053b84d7b3e6cc0a38d950c2bfa","df34f32dca744f085856abd864da7a8acddec48a","deaec1569356c4ccc6fb3589f38be52151bc626e","f3a20c2c5fea699d1fd42df3dde6a5c3421de478","b0b96bc5c14ae252c8bee8a2520b1136f31e34cd","ab5ae5f0812d711f44d3f75377e31c6c6060fc46","cb3346821f26d2136db8d6a678489d0796850d16","bf40395428ab8e5687536a57664e13092a7fce4c","ac649fdaa75d45502fa7dff8db6db203772c44da","b1797ceb5257689bc34c08260529fc3818197418","b7747abbdd3b4d9180d75ddc4237df491df90f95","d21c46f4e596983d653fc840cdc33f7b4a5bff29","b8b7af75dfb562eb1a6228e24885be341a4f6f92","bb2c3d158910fcbe42f165a332460786f568d231","ac8bb8664a2bf44faac56f2bc90ff62d9e8b4b8f","cc135d00729dd2a7e5a353045157f26e35f5cec3","caa9c4e9f1a090dce13e0c175721bab47239e38e","c6fd0395b9931fc8dc5f56a699028571f123d488","8f0c0209e8690d40d3278b155624456500555f7c","9afe57dcd25fff72f81369d38b25b261de3c7c52","a596c70c339d83b9753fea3c9275aa87dd7579ef","9b171908e74672c5e6b86af292b4b1dd5bda644e","9c514161ac3ee5bb56ee679b2abb548abea4fe53","9715b897efc062b3687cdb0012d115864504206d","9298f78dfdf8a4dc20c1381f35a76781f2cefc1a","a6f61a6bda66c7d589d3c7c6f2719b3e64be7df2","a37cb6c668d0f9ae570883e3f4e8b4cd9e88d6ed","91388e73027c3fd4555b493c32624968b6a06d23","6ae7ddf1fbaabcd2d88ba84fbc367c08c7fa2a22","6447ab3a4eaafd3cafb13157224abd1bba79239d","84d5c6bf8cbbddef3ba6b947751d15ce2207eb01","775a4a59b356356d03d6c21042dd1c0e06568ae5","5e326844116ff3e569513c9ea1c161770ca4f7f6","5f5d55aaf6fdac8b9fbc8a8b8bbecdc12b1f0d85","7b5345ae70c1d74c0889bcaefb0b913dd6d1de65","7e180965ead4186b0b2bdb3dca8a404846a45d6b","651fb186f5c1f87f3158575df2f6a46589035de1","6ba7936b8e37a994af264bcf9ff8d513ad6d0830","634e41406423a871165e6178104466c9a41aa27a","526bad6db39fc439958c916d42c79ca746f91deb","57ef17cdcb109701325d02a410c829f79686b7b8","31fbd57f0924783ed5a07caa4f73ed237a30fecc","442af4a6eb4e601d76c99aa8f9e9b76867b519e6","531fee318817967fc0d6d6eb227c77abd5148499","4fc0d56eee7d0de1bfebd0c79ccc6b7940071c2f","2763b411afe0f035be1a6dcd304e4635d9b2ea47","029766bb686a8b3dd586da08196dc1d933a282b7","1ec810f8d42484575daf7aed693133e910df4bab","213a45165d18e9641c8e8f1e6f990d589f68fb18","135857d4f20ef3896e905df4bad3945e92a67143","1f909a11e5760efd6d08921f272ef3c27b5397d9","523d8ce310aec5a3a55b8c9e83986beec9b9ea0a","39e810ee668d2946c7a18a20584d36003130bf7c","3f6e38708e04e27ecb9f6700c2910f124b1ee497","4c3f6ad4f8ffc1276345c5f90e6e9671d2b193f7","4b419c6ab48a2018a5418fb4b70e25dcc401eba1","4f3e8008a8cddd1871174445e3f315619a20c929","36d7fb82a9092eb191f597204fc5579592e41b53","440ec41291e9590a1d7a316a7436dd98b3fb4815"] | 2025-11-18 | 2018-01-13 | 2026-10-07 | 408 | 3273 | 84 | fb914c41db0bc36967a184c1a98da2452b4053f4 |
| hyperfine/src/export/csv.rs | David Peter | 65 | ["e43bf855c04070f6f318219f3adb3f26fc2be5bf","f7429e2fb25b8cddcdc1742231a8bff37bb85639","f7e6d7286fd8810695ad988cc6c7cee8ed0c6a26","f9aa299c0fe7dd5c23affdbfa20a04b222748417","f26c0155186b9b73d45424432ce9efaf9c2c8e10","ecf8a24b1effa1d268f963f7c3011ce572efda0e","ee96552daec4845d14a677d719f28ba20d87dd18","e5e4c8c0206c65b5c1b9be3c8660db1a1aa55863","d4c6b53e404e7c8390c31356a35186ce5d06e5b4","e689520fb52c6bd5c4295d2b16dd82c7c9f93dda","d3d67fc90894f84913c871be24e77a6b1d97cf21","dcfeede18e587c0f327532df04ec06d3edcf1bd2","f342e1f5de6871414e3ed2d04d4d3f3b03c3fbf1","da399ab65408a1d201440ec8fd216461e4c17b2e","27ad0fb65e391f7d0eed2f8f09ba7898e6dfbb26","0d86e78edeeec6817cb2a06e2626ab7cea2ff046","05de077d8e1d3c5858ed588224606b4fcb977bea","2040810ce3791cf2766e5c9d17b804d260b3baf9","16f53eb8d65bb3c5b16b699f402e2e92168fcf4f","067ee70f20a4b93e1f76c6b9f661800309a54c53","0d2e3a4dd71a07a22012010abdbf6a7ee6a6d1ca","14d773998a732a49d9867b67b06f9d95704706bc","580b500052cba83657f77178139e2dc7a9be0a84","534d5683ab754adf4943023d812be37dcc86829a","430dc5ed25f18501c1b58ac89c83587284d44081","46e1f9f2c1ea6f47d3b2a3bf7d1f76a5ae0d80a1","4cd0e245865f998ffb66b77ad91926b9ec2e003b","418e43a652f1d31d639270c13d15656116ff189c","50232feb22df2cb9fed1180b4407c7fe5f503fff","30a2b61d4cfcfc103e8e06e4a77e8625ffbaef75","579b7627906d206c694528da5cc23ed41f579e5c","3494c8abe6b5178ef020e6761db2173e1cc1ee89","4aa36c8051a4e052d5fd84724deaf3f8af41e623","30c381fe2abaa16a1df9ca75155eebbe7ff33a8c","4badeb63129a1592c5c53bf9ab0664e2cc74ccbd","42e75c1737a9a59dcd85b831fae59824f0f8c6ea","641451aea69d6f07d346d8ce21f14546ca215de3","6b4e9eb5c21e6f5641ef080d99afec3e281128b4","683885a6c873462032e8e941ee1c53dd446ee58c","862625fb3d46111ebc752c3ed08d439dfe89c572","5c634c9f2f8816857cc6754c07e1d525c3bd9b7a","81b737fdc16dfcec7ff21f56a2aee1b898811f00","6556b2bd4605f7058c058a7697b29ff44e148797","6dddb02d73de28517cc2a228f5053271be7416ca","8ba632c95492ca1bc00cd18e71e7b3d905f8603a","9c2ee56cba2c89c06d9b383a753cb09c24a1a9d7","a8752769ab28078b6d8dc3d9a96d16d3f1af9ca8","9df6174bc29e0407bbbf769295121db9844a06d7","95118147af07f0e5f2605c3168264ef5fcf4e9e3","a2d7094282d19238d9c066e401b1c5068d6904d8","8c40de45f8011a445cf5a65f1f9815cf7abd70b8","aa14b8c0d966d659a3f2cbe27b94d0516dec3801","b23372c5e297b91f37b3c26fc44a22eab2e8e5f4","abd0d335ab76598df2c3c3f954955269b4b121d4","be66a6668f29270dc55593773f0a881104c43d9a","ac617c8714310265986fcdb38adc04cc19e6b1e8","af4422d2126f6b97fa687bec2d3970aa29d65330","ae0035ad56e949cdc36f74e5faf9689f74cea0f0","c20fcc0bda8045bee6e71a88d078fed6a83882c8","c5d3a81fc571172d20896daff9e953054e9e1168","b4fb20f85b10ba30545924a336ffa1d937269039","bdbfae9907cafea6788282cd1cf973b794989f8e","bc3a3f052471fec6a3e84bfac65b8c12dfa133ac","9b328ff35428c24891897757dab549aa1abfc27e","068bebb4e6d8f161aa11f70579aa7901be21ded1"] | 2026-10-07 | 2021-08-24 | 2026-10-07 | 85 | 1954 | 84 | f9aa299c0fe7dd5c23affdbfa20a04b222748417 |
| hyperfine/Cargo.toml | David Peter | 64 | ["fbdb75efc3f5dc6db5aa5878e66bfed1b272b19e","f9aa299c0fe7dd5c23affdbfa20a04b222748417","f8db978653a957e3484a735c8acb9e93873ff85a","fe75d1cb1b6ab137079bde774e531789b0173ad3","da7165fa58dc1487d597eaf4726d50e31865ec05","f20bea1f1ddd5a813522ec16e68087a597fd83ab","d8136521781d109af104095bc499352503203c30","f26c0155186b9b73d45424432ce9efaf9c2c8e10","d91c126a9be8ea8d96c219d44ac8f458e402ffa1","e71ff559f35bb3e921cf789dcc517e9c158d5ecd","e8cdbf25b1e94415baf5ad025288a7e3548a0a85","bc3a3f052471fec6a3e84bfac65b8c12dfa133ac","d3d67fc90894f84913c871be24e77a6b1d97cf21","c64e69f3d4e9df35fd4afe36b49245f3595539c8","b33755fe1fca8bcc1f182c773ca3ab040bfe517d","ccc84495ec747e0f650ff229df21a54558c2ac80","ce7087b1076d3bf8de54ccaa6c0d76d0a684e36c","b4cfbfaf7b4a1e3ec688a4b6b404fd0ca1038a15","ca9e29ad8c98513be03c6fc5450c507b4878e07d","c4f7bbbd2b8f9e34be189980aef40eb9898e9e76","cf381994d13ba5e2f1c9dd7cdb57944000213c9b","a24f76c0cee2bc39cd1802f5d89e842bcd8fab93","a2d7094282d19238d9c066e401b1c5068d6904d8","975fe108c4ee7bd2600d10758207b44ca3dae738","8f20aed2dac0ea660807eae0fe711239d4abb4fb","975a25ce4469b869e9cef82e8ec3de602221d940","94322c50e51100efd6d90ca466349741025c47aa","9cdb9c4c50585964c05e6a155ad1b518b64d566f","9e57bf613cd34441a5b51de1db9440b2ab1cd3a8","9612427753eb7408ce48d670d1efc868ec2b1a1f","a8e56efeccddbea9449ccab38d46881361e78f95","93c16534c0da2fa9321ee084f70eb9b483bcd328","790e1bfa2c6571395448ffbe5d1c4820eacd497b","6d0ae4f87c089aaface7a3b5d3698065939c6f52","60e9771ad560974a2da97ea993ca5548a2bed05d","7a9d04d35c8e5325c09270b9863fd83d4b2439d8","74d240cadd597f63482b2845310739b16adb3c13","6a4239d23647eefeabc0fffe0631ddb28a29ffe2","5c676a9626b97df4f656f5060172245bfb3a3c4b","64b9c715e99467312c6414e370742bd3fe5972be","73cf51eda48b006cd6e729f5a4b8061c7b0f0b6d","862625fb3d46111ebc752c3ed08d439dfe89c572","80a9f5171079fa9092f747953c4c9b51982ba68e","750fe11b85f29046233f63608e99a142e0cf1df5","6b4e9eb5c21e6f5641ef080d99afec3e281128b4","641451aea69d6f07d346d8ce21f14546ca215de3","7178fedde1d2e6f9c67bcf5ee82eec7efe13ec98","623ce2d2d9386efd554bc48dd39584a9c83e7a81","2efc63348659c04c2fe97ade2a5eb09766b7168f","45b18d9d361ed32b255d46d97158ea10fce04215","36d4f82abd93e28506c3954672f26ff951c8824a","564ccafb0319278d3846a02e47ec65d0ad92035d","1fb03c3807b2aba92dba06dd2e792afab5f71a5d","272183efd1ff5b46c0ec4cae90100fdd91e802bc","2393de0c363f3dbe8257b62cd884c0e0c2c17f98","0bccf959b95bdc9cd57c80564dbe0761095783d5","2040810ce3791cf2766e5c9d17b804d260b3baf9","258af076cbbcd75661dd1d02d119026e9ca87c70","2dfc919227be24b313bd7c144f156c510d025d3e","027f11b90de7f88df65506f6a11a62d6cd10c41d","46e1f9f2c1ea6f47d3b2a3bf7d1f76a5ae0d80a1","57850d4e5705618ef0d8a3c8d20654590c15e7f3","4d073e08aeae48ccecbe713a955fbe365885cd2f","3a0bcd977d08c9db942159d03eeb04f8cf719da2"] | 2026-10-07 | 2018-01-13 | 2026-10-07 | 85 | 3273 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 |
| hyperfine/Cargo.lock | David Peter | 63 | ["f9aa299c0fe7dd5c23affdbfa20a04b222748417","fe75d1cb1b6ab137079bde774e531789b0173ad3","fbdb75efc3f5dc6db5aa5878e66bfed1b272b19e","da7165fa58dc1487d597eaf4726d50e31865ec05","e8cdbf25b1e94415baf5ad025288a7e3548a0a85","f26c0155186b9b73d45424432ce9efaf9c2c8e10","f2f1dd9d40af6524f2d7ca116d91128f43181cc7","f20bea1f1ddd5a813522ec16e68087a597fd83ab","e71ff559f35bb3e921cf789dcc517e9c158d5ecd","d8136521781d109af104095bc499352503203c30","ce7087b1076d3bf8de54ccaa6c0d76d0a684e36c","d3d67fc90894f84913c871be24e77a6b1d97cf21","cf381994d13ba5e2f1c9dd7cdb57944000213c9b","b33755fe1fca8bcc1f182c773ca3ab040bfe517d","c64e69f3d4e9df35fd4afe36b49245f3595539c8","bc3a3f052471fec6a3e84bfac65b8c12dfa133ac","b38bfc894c02d8ed7b70d6e43c198099dccc9d00","ccc84495ec747e0f650ff229df21a54558c2ac80","bbde07fcf6d4af2d4336f11f5e431aa07602165c","b4cfbfaf7b4a1e3ec688a4b6b404fd0ca1038a15","c4f7bbbd2b8f9e34be189980aef40eb9898e9e76","a8e56efeccddbea9449ccab38d46881361e78f95","93c16534c0da2fa9321ee084f70eb9b483bcd328","a36e5990c5b3f5318c4f85a20749a5bed7a3b1f8","a2d7094282d19238d9c066e401b1c5068d6904d8","9e57bf613cd34441a5b51de1db9440b2ab1cd3a8","975a25ce4469b869e9cef82e8ec3de602221d940","94322c50e51100efd6d90ca466349741025c47aa","a24f76c0cee2bc39cd1802f5d89e842bcd8fab93","9612427753eb7408ce48d670d1efc868ec2b1a1f","9cdb9c4c50585964c05e6a155ad1b518b64d566f","975fe108c4ee7bd2600d10758207b44ca3dae738","7178fedde1d2e6f9c67bcf5ee82eec7efe13ec98","60e9771ad560974a2da97ea993ca5548a2bed05d","623ce2d2d9386efd554bc48dd39584a9c83e7a81","5c676a9626b97df4f656f5060172245bfb3a3c4b","64b9c715e99467312c6414e370742bd3fe5972be","6b4e9eb5c21e6f5641ef080d99afec3e281128b4","750fe11b85f29046233f63608e99a142e0cf1df5","6d0ae4f87c089aaface7a3b5d3698065939c6f52","790e1bfa2c6571395448ffbe5d1c4820eacd497b","862625fb3d46111ebc752c3ed08d439dfe89c572","80a9f5171079fa9092f747953c4c9b51982ba68e","641451aea69d6f07d346d8ce21f14546ca215de3","7a9d04d35c8e5325c09270b9863fd83d4b2439d8","73cf51eda48b006cd6e729f5a4b8061c7b0f0b6d","57850d4e5705618ef0d8a3c8d20654590c15e7f3","3a0bcd977d08c9db942159d03eeb04f8cf719da2","46e1f9f2c1ea6f47d3b2a3bf7d1f76a5ae0d80a1","564ccafb0319278d3846a02e47ec65d0ad92035d","4d073e08aeae48ccecbe713a955fbe365885cd2f","45b18d9d361ed32b255d46d97158ea10fce04215","2efc63348659c04c2fe97ade2a5eb09766b7168f","027f11b90de7f88df65506f6a11a62d6cd10c41d","176275ecabb17d31b1b87ca74b0cabe3e3afce86","2393de0c363f3dbe8257b62cd884c0e0c2c17f98","0bccf959b95bdc9cd57c80564dbe0761095783d5","272183efd1ff5b46c0ec4cae90100fdd91e802bc","1fb03c3807b2aba92dba06dd2e792afab5f71a5d","21a5ed2b89c5bbe2c45743ab5d049081bf9f6866","2040810ce3791cf2766e5c9d17b804d260b3baf9","133930bb31ac31a3053874c8ea0b0aee014a030d","258af076cbbcd75661dd1d02d119026e9ca87c70"] | 2026-10-07 | 2018-01-13 | 2026-10-07 | 85 | 3273 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 |
| hyperfine/src/options.rs | David Peter | 63 | ["fae8b0ef649b18e88a98408bf47e92f4af9b8e16","f57c4e6d78cefc617ec06f2e6233eb8a076a11be","f5de5487cc5be00d8833350eec82a78110a43aaa","f7429e2fb25b8cddcdc1742231a8bff37bb85639","f9e62e5e7f722bd0dcc0eafa0a2dfd2f298e5b85","fbdb75efc3f5dc6db5aa5878e66bfed1b272b19e","f9aa299c0fe7dd5c23affdbfa20a04b222748417","fe75d1cb1b6ab137079bde774e531789b0173ad3","dffbdc34d4e0e98fd93ebe941bd93020a26abfbb","f029a46ff970d3615fd3e65f0d853d5f2b0d00ca","ecf8a24b1effa1d268f963f7c3011ce572efda0e","de07c77387c00920f824e8d7cdd6713d3434cd59","d3d67fc90894f84913c871be24e77a6b1d97cf21","d9418e0731d549e927ecdd0c034d6b808d5b76a4","c4f7bbbd2b8f9e34be189980aef40eb9898e9e76","b54b2f81f414a73b5422bd443b7096f935e05e61","c7e56942f7d32e8bacab055c743bc0d3f17680b1","be66a6668f29270dc55593773f0a881104c43d9a","bdbfae9907cafea6788282cd1cf973b794989f8e","ac617c8714310265986fcdb38adc04cc19e6b1e8","c44aa1d006a1ee5649f283fabba034ce0974bf8c","ce7087b1076d3bf8de54ccaa6c0d76d0a684e36c","b5a6860d964e6b394ddfd8cdb0a2f14fbb22ab21","ab86cb99cc595f3827c74bb7ae790dfced323540","21f76a338f737a5a203c7c5b1723e0dda9189763","0ebd76dfc2e630304f8e0255e753602a3af86a0c","1c7a8cc2f6b0f9a8cd7eda2ff7a6d8db2e04061f","0705d6c7d0497b4b94927f03b07be3455e1e9ebc","258af076cbbcd75661dd1d02d119026e9ca87c70","250db61fa098561d7adf20b83bf8fd95edcf0b7f","4564977b7ac4fc9131feaecbfbf1a7567897e629","46e1f9f2c1ea6f47d3b2a3bf7d1f76a5ae0d80a1","3494c8abe6b5178ef020e6761db2173e1cc1ee89","4badeb63129a1592c5c53bf9ab0664e2cc74ccbd","463a8896383d34c997df767554ca5e11a6c17f5f","30c381fe2abaa16a1df9ca75155eebbe7ff33a8c","39a85b88cf0ccc13d53de284773b8e87000047e9","418e43a652f1d31d639270c13d15656116ff189c","365ff2584d2f58a65cc006a6293ec0b83bc6f587","42e85f240cadac39ddaee68b6fb428bac6b99bfe","80ec1c5ddf814feff7a3cae26384e5f2bd868dcb","72d27729faf82cf58dd8caa456c645a0ce319cf8","5c634c9f2f8816857cc6754c07e1d525c3bd9b7a","862625fb3d46111ebc752c3ed08d439dfe89c572","6645fa10b9be8f6f409a47c9a8a87bf04dcd7411","811e6b5fcd29947153addde5f224543b9c97f4c0","6f51232a8affc7e193847dc4a2c2ce1df27e2aed","6887835f34857d952f95a7d90af2264ce8b0cfde","84ff04f35de5a70e15f81ccc64fbd1bd07e119ea","641451aea69d6f07d346d8ce21f14546ca215de3","a35e7e2caf3ca881c5119364e616536224f5bc65","aa14b8c0d966d659a3f2cbe27b94d0516dec3801","99d24b7a2edcd9d7b9aafd897796f99d6f723bc1","975a25ce4469b869e9cef82e8ec3de602221d940","a8e56efeccddbea9449ccab38d46881361e78f95","9cdb9c4c50585964c05e6a155ad1b518b64d566f","a2d7094282d19238d9c066e401b1c5068d6904d8","9df6174bc29e0407bbbf769295121db9844a06d7","9fefe9af314bc7c6e93befa59fa17bc0b135561e","9b8f2a9ee2dda6f745ee1544052bb59e324698ef","bea0cfab3029ec69b0b1296c8057b1566dadb7c6","cbfd9f5b419b816b767d3871360d64f98a306a41","465160b9aa189780fd6c9c96a5a7e0ad4e1cd93f"] | 2026-10-06 | 2021-08-24 | 2026-10-06 | 86 | 1954 | 86 | fe75d1cb1b6ab137079bde774e531789b0173ad3 |
| hyperfine/tests/integration_tests.rs | David Peter | 62 | ["fbdb75efc3f5dc6db5aa5878e66bfed1b272b19e","fe75d1cb1b6ab137079bde774e531789b0173ad3","f7429e2fb25b8cddcdc1742231a8bff37bb85639","e689520fb52c6bd5c4295d2b16dd82c7c9f93dda","d9418e0731d549e927ecdd0c034d6b808d5b76a4","e666b01e0980b7bfe0b52e6b9876bd61599d5e56","e71ff559f35bb3e921cf789dcc517e9c158d5ecd","e4790ab4417fc0546752dcbe6310ba97f500cb05","f26c0155186b9b73d45424432ce9efaf9c2c8e10","d3d67fc90894f84913c871be24e77a6b1d97cf21","eedec078127a2dcbe725077132e3d21090b35fc9","d31936ec2894c8f15e5dd03653e3c3760243cd20","c5d3a81fc571172d20896daff9e953054e9e1168","d13454a0d49df8d8847369bbe3a424baae2e8663","bf9644d74a5ba875eda407421d6007f3d66377d3","b5a6860d964e6b394ddfd8cdb0a2f14fbb22ab21","d27cbceed26297c2e1973b2d764ae7030e9c33b0","c0ce6b9537e29fae6f170b8d3de47a8bcf8d9637","ab86cb99cc595f3827c74bb7ae790dfced323540","ac617c8714310265986fcdb38adc04cc19e6b1e8","b3c002238625451030ec241d051baf8c214b33c5","bdbfae9907cafea6788282cd1cf973b794989f8e","26760e8365f5a7122fa9533d5120d8953dd68c1b","1eafcf4739892746d0221ac87df044a4d349fda4","0bccf959b95bdc9cd57c80564dbe0761095783d5","09af0517bcf7d6ee41804c8a048b04bd4feefdd7","0a61e330cfc938e9f533f3ecd65f1db163455014","258af076cbbcd75661dd1d02d119026e9ca87c70","0d86e78edeeec6817cb2a06e2626ab7cea2ff046","02b0db5c9635546ae739171a92fc58753cfbcf51","1e2e0be25c341f0f56621bc0fd7fa26c7699c6a4","29a0ef164d9eee09b78f7be285e91ec80bf2faaa","463a8896383d34c997df767554ca5e11a6c17f5f","4fa0aba266f49122be806b2c80ee6e6a41ae69fd","3348b37b8e537f5d3fbeec6c73d1404ede8fa27f","4d3314f26f9728e9f9aae285df1e71bbe53ea93c","4564977b7ac4fc9131feaecbfbf1a7567897e629","2e6abb70d14a9054cc4812dc2d631a5c8d40d21f","34dabcbed7b1d34f952534d87c0df3b3ff0f0856","46e1f9f2c1ea6f47d3b2a3bf7d1f76a5ae0d80a1","4a9e066b418b30def9db3e9ff4343d750d6ae8ca","365ff2584d2f58a65cc006a6293ec0b83bc6f587","30a2b61d4cfcfc103e8e06e4a77e8625ffbaef75","4cd0e245865f998ffb66b77ad91926b9ec2e003b","4b9cd06d864a4f4ff8d9d4f69991da70a8b0b35e","6887835f34857d952f95a7d90af2264ce8b0cfde","6dddb02d73de28517cc2a228f5053271be7416ca","73cf51eda48b006cd6e729f5a4b8061c7b0f0b6d","6f51232a8affc7e193847dc4a2c2ce1df27e2aed","6cb7bb01d141678e79c0169557dba06875399995","72d27729faf82cf58dd8caa456c645a0ce319cf8","a24f76c0cee2bc39cd1802f5d89e842bcd8fab93","a8752769ab28078b6d8dc3d9a96d16d3f1af9ca8","87f39056786cd152be36ed1b1ba7a81d7e54ba95","9cdb9c4c50585964c05e6a155ad1b518b64d566f","862625fb3d46111ebc752c3ed08d439dfe89c572","a2d7094282d19238d9c066e401b1c5068d6904d8","9bf42b337d69b022ad99e2b13f9b64c74cf3a137","95118147af07f0e5f2605c3168264ef5fcf4e9e3","92330ce75d001ec0fdfe28482b2384649b6d4a3b","8c5ae87ca23ddcfca25786d9d3e8d325eed5de41","c751a7735cba57b5a2b7d01fbb0119da5464b070"] | 2026-10-07 | 2021-08-23 | 2026-10-07 | 85 | 1955 | 84 | fe75d1cb1b6ab137079bde774e531789b0173ad3 |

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
