---
title: "Git History Report"
generated: "2026-11-30"
model_version: "v6.0.0"
dataset: "AxonFramework-5.4.2"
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
| AxonFramework-5.4.2 | AxonFramework-5.4.2 |  |  | Steven van Beelen | Mateusz Nowak | Allard Buijze | 94 | 3877 | 7098 | 2026-11-13 | 2026-11-16 | 2026-11-16 | 14 | 17 | 14 | fff26e09ec5b1f676e7dce07c5b766bce3877bfa | AxonFramework-5.4.2/update/src/test/resources/META-INF/maven/org.axonframework/axon-modelling/pom.properties | 1 | 1 |
| AxonFramework-5.4.2/.claude | .claude | AxonFramework-5.4.2 | AxonFramework-5.4.2 | Steven van Beelen | Laura Devriendt | Mateusz Nowak | 9 | 13 | 47 | 2026-06-16 | 2026-06-16 | 2026-08-19 | 103 | 167 | 167 | f86e96cf1f82bb61b9c269c928ea1afba539c052 | AxonFramework-5.4.2/.claude/skills/migration-path/SKILL.md | 2 | 1 |
| AxonFramework-5.4.2/.claude/rules | rules | AxonFramework-5.4.2/.claude | .claude | Steven van Beelen | Laura Devriendt | Mateusz Nowak | 7 | 3 | 19 | 2026-05-27 | 2026-05-27 | 2026-08-19 | 103 | 187 | 187 | f86e96cf1f82bb61b9c269c928ea1afba539c052 | AxonFramework-5.4.2/.claude/rules/type-safety.md | 3 | 1 |
| AxonFramework-5.4.2/.claude/skills | skills | AxonFramework-5.4.2/.claude | .claude | Steven van Beelen | Allard Buijze | Mateusz Nowak | 8 | 8 | 28 | 2026-06-16 | 2026-06-16 | 2026-08-19 | 103 | 167 | 167 | f86e96cf1f82bb61b9c269c928ea1afba539c052 | AxonFramework-5.4.2/.claude/skills/migration-path/SKILL.md | 3 | 1 |
| AxonFramework-5.4.2/.claude/skills/dynamic-consistency-boundaries | dynamic-consistency-boundaries | AxonFramework-5.4.2/.claude/skills | skills | Steven van Beelen | Allard Buijze | Milan Savic | 3 | 5 | 5 | 2026-06-16 | 2026-06-16 | 2026-08-19 | 103 | 167 | 167 | f521585912e2915d086158f62e1e6e2c351ae39b | AxonFramework-5.4.2/.claude/skills/dynamic-consistency-boundaries/references/examples.md | 4 | 1 |
| AxonFramework-5.4.2/.claude/skills/dynamic-consistency-boundaries/references | references | AxonFramework-5.4.2/.claude/skills/dynamic-consistency-boundaries | dynamic-consistency-boundaries | Steven van Beelen | Allard Buijze | Milan Savic | 3 | 4 | 5 | 2026-06-16 | 2026-06-16 | 2026-08-19 | 103 | 167 | 167 | f521585912e2915d086158f62e1e6e2c351ae39b | AxonFramework-5.4.2/.claude/skills/dynamic-consistency-boundaries/references/examples.md | 5 | 1 |
| AxonFramework-5.4.2/.claude/skills/issue-from-notes | issue-from-notes | AxonFramework-5.4.2/.claude/skills | skills | Steven van Beelen | Mateusz Nowak | Jan Galinski | 5 | 2 | 11 | 2026-02-16 | 2026-02-24 | 2026-03-23 | 252 | 287 | 279 | f86e96cf1f82bb61b9c269c928ea1afba539c052 | AxonFramework-5.4.2/.claude/skills/issue-from-notes/references/examples.md | 4 | 1 |
| AxonFramework-5.4.2/.claude/skills/issue-from-notes/references | references | AxonFramework-5.4.2/.claude/skills/issue-from-notes | issue-from-notes | Steven van Beelen | Mateusz Nowak | Jan Galinski | 5 | 1 | 8 | 2026-02-16 | 2026-02-16 | 2026-03-23 | 252 | 287 | 287 | f86e96cf1f82bb61b9c269c928ea1afba539c052 | AxonFramework-5.4.2/.claude/skills/issue-from-notes/references/examples.md | 5 | 1 |
| AxonFramework-5.4.2/.claude/skills/migration-path | migration-path | AxonFramework-5.4.2/.claude/skills | skills | Steven van Beelen | Allard Buijze | hatzlj | 5 | 1 | 13 | 2026-05-01 | 2026-05-01 | 2026-08-19 | 103 | 213 | 213 | dd349fb6238414c77efee21ad851f78fd1265c1c | AxonFramework-5.4.2/.claude/skills/migration-path/SKILL.md | 4 | 1 |
| AxonFramework-5.4.2/.github | .github | AxonFramework-5.4.2 | AxonFramework-5.4.2 | Steven van Beelen | dependabot[bot] | Mitchell Herrijgers | 34 | 20 | 952 | 2026-08-25 | 2026-11-03 | 2026-11-03 | 27 | 97 | 27 | ffe75820f3cb4bb5d167941acb0f05e2c801c30c | AxonFramework-5.4.2/.github/workflows/spring-boot-compatibility.yml | 2 | 1 |

[Full data](./List_git_file_directories_with_commit_statistics.csv)

### 2.2 Directory Commit Statistics (Charts)



---

## 3. Co-Changed Files

Files committed together = logical coupling signal. May belong to the same conceptual unit or share a concern.

### 3.1 Co-Changed File Pairs

| firstFile | secondFile | commitCount |
| --- | --- | --- |
| AxonFramework-5.4.2/.github/workflows/main.yml | AxonFramework-5.4.2/.github/workflows/pullrequest.yml | 388 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/jpa/AggregateBasedJpaEventStorageEngine.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | 152 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 151 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/jpa/AggregateBasedJpaEventStorageEngine.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 118 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 98 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | 96 |
| AxonFramework-5.4.2/.github/workflows/main.yml | AxonFramework-5.4.2/.github/workflows/slack-release-notification.yml | 85 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransaction.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 82 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/SimpleEventStoreTest.java | 82 |
| AxonFramework-5.4.2/.github/workflows/pullrequest.yml | AxonFramework-5.4.2/.github/workflows/slack-release-notification.yml | 81 |

### 3.2 Co-Changed File Pairs (All in One Commit)

Files changed together in a single large commit.

| firstFile | secondFile | commitCount |
| --- | --- | --- |
| AxonFramework-5.4.2/.github/workflows/main.yml | AxonFramework-5.4.2/.github/workflows/pullrequest.yml | 465 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/jpa/AggregateBasedJpaEventStorageEngine.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | 171 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 161 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/jpa/AggregateBasedJpaEventStorageEngine.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 129 |
| AxonFramework-5.4.2/build/parent/pom.xml | AxonFramework-5.4.2/examples/university-java/pom.xml | 126 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | 104 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 103 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/SimpleEventStoreTest.java | 92 |
| AxonFramework-5.4.2/.github/workflows/main.yml | AxonFramework-5.4.2/.github/workflows/slack-release-notification.yml | 89 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/SimpleEventStoreTest.java | 87 |

### 3.3 Co-Changed With a Specific File

Shows all files that were changed together with another particular file.

| filePath | commitCount | coChangeRate | maxLift | avgLift |
| --- | --- | --- | --- | --- |
| AxonFramework-5.4.2/.github/workflows/main.yml | 395 | 0.0007161090081074417 | 5.324509171818309 | 3.3054489079297986 |
| AxonFramework-5.4.2/.github/workflows/pullrequest.yml | 211 | 0.0005858474797452258 | 3.680440771349862 | 1.8761477463718168 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | 200 | 0.0004536999228710131 | 6.893077925901006 | 3.730949461479054 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/jpa/AggregateBasedJpaEventStorageEngine.java | 188 | 0.0005466006094015305 | 6.8253495491023415 | 3.319135280257309 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | 142 | 0.0009765759322173777 | 7.81449453491945 | 4.365666033901642 |
| AxonFramework-5.4.2/build/parent/pom.xml | 137 | 0.00028328846209517666 | 5.400497512437811 | 1.5981219674562117 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransaction.java | 135 | 0.0008482457022217754 | 7.26602434077079 | 4.800465974120515 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/SimpleEventStoreTest.java | 111 | 0.0011252128781120752 | 6.811514628598322 | 3.7587739555640254 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/configuration/EventSourcingConfigurerTest.java | 108 | 0.0006185921301334555 | 15.33823962319694 | 4.969088945388497 |
| AxonFramework-5.4.2/.github/workflows/release-notes.yml | 104 | 0.001098901098901099 | 13.39348370927318 | 5.320454666092815 |

[Full data](./List_git_files_that_were_changed_together_with_another_file.csv)

### 3.4 Co-Changed With a Specific File (All in One)

| filePath | commitCount |
| --- | --- |
| AxonFramework-5.4.2/.github/workflows/pullrequest.yml | 479 |
| AxonFramework-5.4.2/.github/workflows/main.yml | 478 |
| AxonFramework-5.4.2/build/parent/pom.xml | 259 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/AggregateBasedStorageEngineTestSuite.java | 240 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/jpa/AggregateBasedJpaEventStorageEngine.java | 212 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/StorageEngineTestSuite.java | 203 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransactionTest.java | 159 |
| AxonFramework-5.4.2/eventsourcing/src/main/java/org/axonframework/eventsourcing/eventstore/DefaultEventStoreTransaction.java | 149 |
| AxonFramework-5.4.2/examples/university-java/pom.xml | 141 |
| AxonFramework-5.4.2/eventsourcing/src/test/java/org/axonframework/eventsourcing/eventstore/SimpleEventStoreTest.java | 138 |

### 3.5 Co-Changed Files (Charts)



---

## 4. File Change Distribution

Files changed per commit. High proportion of large commits = low commit granularity.

### 4.1 Files per Commit Distribution

| filesPerCommit | commitCount |
| --- | --- |
| 1 | 7321 |
| 2 | 3072 |
| 3 | 1474 |
| 4 | 991 |
| 5 | 686 |
| 6 | 496 |
| 7 | 399 |
| 8 | 313 |
| 9 | 248 |
| 10 | 227 |

[Full data](./List_git_files_per_commit_distribution.csv)

### 4.2 Files per Commit Chart



---

## 5. Pairwise Changed Files

Commit overlap counts and dependency info between file pairs.

### 5.1 Pairwise Changed Files

| firstFileName | secondFileName | filePairLineBreak | filePairWithRelativePathLineBreak | filePair | filePairWithRelativePath | firstFileExtension | secondFileExtension | fileExtensionPair | updateCommitCount | updateCommitMinConfidence | updateCommitSupport | updateCommitLift | updateCommitJaccardSimilarity |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/EventProcessingAnnotatedStateBasedPooledStreamingIT.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | EventProcessingAnnotatedStateBasedPooledStreamingIT<br>SequencingEventHandlingComponentTest | integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/EventProcessingAnnotatedStateBasedPooledStreamingIT.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | EventProcessingAnnotatedStateBasedPooledStreamingIT↔SequencingEventHandlingComponentTest | integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/EventProcessingAnnotatedStateBasedPooledStreamingIT.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 6 | 0.10909090909090909 | 0.0013818516812528789 | 6.578787878787878 | 0.049586776859504134 |
| messaging/src/test/java/org/axonframework/messaging/eventhandling/SimpleEventHandlingComponentTest.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | SimpleEventHandlingComponentTest<br>SequencingEventHandlingComponentTest | messaging/src/test/java/org/axonframework/messaging/eventhandling/SimpleEventHandlingComponentTest.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | SimpleEventHandlingComponentTest↔SequencingEventHandlingComponentTest | messaging/src/test/java/org/axonframework/messaging/eventhandling/SimpleEventHandlingComponentTest.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 4 | 0.07407407407407407 | 0.0009212344541685859 | 5.847811447811448 | 0.0380952380952381 |
| messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequenceOverridingEventHandlingComponentTest.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | SequenceOverridingEventHandlingComponentTest<br>SequencingEventHandlingComponentTest | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequenceOverridingEventHandlingComponentTest.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | SequenceOverridingEventHandlingComponentTest↔SequencingEventHandlingComponentTest | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequenceOverridingEventHandlingComponentTest.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 4 | 0.07272727272727272 | 0.0009212344541685859 | 5.352234206471495 | 0.03636363636363636 |
| messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequenceCachingEventHandlingComponentTest.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | SequenceCachingEventHandlingComponentTest<br>SequencingEventHandlingComponentTest | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequenceCachingEventHandlingComponentTest.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | SequenceCachingEventHandlingComponentTest↔SequencingEventHandlingComponentTest | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequenceCachingEventHandlingComponentTest.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 3 | 0.125 | 0.0006909258406264394 | 9.868181818181817 | 0.039473684210526314 |
| integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/EventProcessingDeclarativeEventSourcedPooledStreamingIT.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | EventProcessingDeclarativeEventSourcedPooledStreamingIT<br>SequencingEventHandlingComponentTest | integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/EventProcessingDeclarativeEventSourcedPooledStreamingIT.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | EventProcessingDeclarativeEventSourcedPooledStreamingIT↔SequencingEventHandlingComponentTest | integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/EventProcessingDeclarativeEventSourcedPooledStreamingIT.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 6 | 0.10909090909090909 | 0.0013818516812528789 | 5.322165474974464 | 0.043478260869565216 |
| integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/MonitoringPooledEventProcessingReportIT.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | MonitoringPooledEventProcessingReportIT<br>SequencingEventHandlingComponentTest | integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/MonitoringPooledEventProcessingReportIT.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | MonitoringPooledEventProcessingReportIT↔SequencingEventHandlingComponentTest | integrationtests/src/test/java/org/axonframework/integrationtests/testsuite/student/MonitoringPooledEventProcessingReportIT.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 6 | 0.10909090909090909 | 0.0013818516812528789 | 6.4009828009828 | 0.04878048780487805 |
| modelling/src/test/java/org/axonframework/modelling/event/StatefulEventHandlingComponentTest.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | StatefulEventHandlingComponentTest<br>SequencingEventHandlingComponentTest | modelling/src/test/java/org/axonframework/modelling/event/StatefulEventHandlingComponentTest.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | StatefulEventHandlingComponentTest↔SequencingEventHandlingComponentTest | modelling/src/test/java/org/axonframework/modelling/event/StatefulEventHandlingComponentTest.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 6 | 0.16216216216216217 | 0.0013818516812528789 | 12.8019656019656 | 0.06976744186046512 |
| test/src/test/java/org/axonframework/test/fixture/AxonTestFixtureStatelessEventHandlerTest.java | messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | AxonTestFixtureStatelessEventHandlerTest<br>SequencingEventHandlingComponentTest | test/src/test/java/org/axonframework/test/fixture/AxonTestFixtureStatelessEventHandlerTest.java<br>messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | AxonTestFixtureStatelessEventHandlerTest↔SequencingEventHandlingComponentTest | test/src/test/java/org/axonframework/test/fixture/AxonTestFixtureStatelessEventHandlerTest.java↔messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java | java | java | java↔java | 3 | 0.08823529411764706 | 0.0006909258406264394 | 6.96577540106952 | 0.03488372093023256 |
| messaging/src/main/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponent.java | modelling/src/main/java/org/axonframework/modelling/repository/SimpleRepository.java | SequencingEventHandlingComponent<br>SimpleRepository | messaging/src/main/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponent.java<br>modelling/src/main/java/org/axonframework/modelling/repository/SimpleRepository.java | SequencingEventHandlingComponent↔SimpleRepository | messaging/src/main/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponent.java↔modelling/src/main/java/org/axonframework/modelling/repository/SimpleRepository.java | java | java | java↔java | 3 | 0.125 | 0.0006909258406264394 | 13.23780487804878 | 0.04838709677419355 |
| modelling/src/main/java/org/axonframework/modelling/repository/SimpleRepository.java | modelling/src/test/java/org/axonframework/modelling/SimpleRepositoryTest.java | SimpleRepository<br>SimpleRepositoryTest | modelling/src/main/java/org/axonframework/modelling/repository/SimpleRepository.java<br>modelling/src/test/java/org/axonframework/modelling/SimpleRepositoryTest.java | SimpleRepository↔SimpleRepositoryTest | modelling/src/main/java/org/axonframework/modelling/repository/SimpleRepository.java↔modelling/src/test/java/org/axonframework/modelling/SimpleRepositoryTest.java | java | java | java↔java | 3 | 0.07317073170731707 | 0.0006909258406264394 | 7.564459930313587 | 0.0375 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| java↔java | EurekaTransportConfiguration | UniversityApplication | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | examples/spring-cloud/springboot3/src/main/java/org/axonframework/examples/springcloud/EurekaTransportConfiguration.java | examples/spring-cloud/springboot3/src/main/java/org/axonframework/examples/springcloud/UniversityApplication.java |
| java↔java | NoOpSequencingPolicy | RoutingKeySequencingPolicy | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/NoOpSequencingPolicy.java | messaging/src/main/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicy.java |
| java↔java | NoOpSequencingPolicy | FullConcurrencyPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/NoOpSequencingPolicy.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/FullConcurrencyPolicyTest.java |
| java↔java | NoOpSequencingPolicy | RoutingKeySequencingPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/NoOpSequencingPolicy.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicyTest.java |
| java↔java | NoOpSequencingPolicy | SequentialPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/NoOpSequencingPolicy.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/SequentialPolicyTest.java |
| java↔java | RoutingKeySequencingPolicy | FullConcurrencyPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicy.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/FullConcurrencyPolicyTest.java |
| java↔java | RoutingKeySequencingPolicy | RoutingKeySequencingPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicy.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicyTest.java |
| java↔java | RoutingKeySequencingPolicy | SequentialPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/main/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicy.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/SequentialPolicyTest.java |
| java↔java | FullConcurrencyPolicyTest | RoutingKeySequencingPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/test/java/org/axonframework/messaging/core/sequencing/FullConcurrencyPolicyTest.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/RoutingKeySequencingPolicyTest.java |
| java↔java | FullConcurrencyPolicyTest | SequentialPolicyTest | 3 | 1 | 1447.3333333333335 | 1 | 0.0006909258406264394 | messaging/src/test/java/org/axonframework/messaging/core/sequencing/FullConcurrencyPolicyTest.java | messaging/src/test/java/org/axonframework/messaging/core/sequencing/SequentialPolicyTest.java |

[Full data](./List_pairwise_changed_files_top_lift.csv)

### 5.3 Pairwise Changed Files With Dependencies

Files that are co-changed and also have a structural dependency relationship between them.

| dependencyWeight | fileDistance | commitCount | updateCommitMinConfidence | updateCommitSupport | updateCommitLift | updateCommitJaccardSimilarity |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 0.10344827586206896 | 0.0006909258406264394 | 7.244716351501669 | 0.03409090909090909 |
| 1 | 0 | 3 | 0.10714285714285714 | 0.0006909258406264394 | 14.0974025974026 | 0.05172413793103448 |
| 1 | 0 | 3 | 0.10714285714285714 | 0.0006909258406264394 | 14.0974025974026 | 0.05172413793103448 |
| 1 | 0 | 3 | 0.10714285714285714 | 0.0006909258406264394 | 13.291836734693877 | 0.05 |
| 1 | 0 | 3 | 0.08571428571428572 | 0.0006909258406264394 | 6.8920634920634924 | 0.03488372093023256 |
| 1 | 2 | 4 | 0.2 | 0.0009212344541685859 | 13.157575757575758 | 0.04878048780487805 |
| 1 | 2 | 4 | 0.0975609756097561 | 0.0009212344541685859 | 4.073170731707317 | 0.028368794326241134 |
| 1 | 2 | 4 | 0.0975609756097561 | 0.0009212344541685859 | 7.431750106974753 | 0.0425531914893617 |
| 1 | 0 | 4 | 0.13333333333333333 | 0.0009212344541685859 | 14.120325203252033 | 0.05970149253731343 |
| 1 | 0 | 4 | 0.12121212121212122 | 0.0009212344541685859 | 14.224406224406223 | 0.06060606060606061 |

[Full data](./List_pairwise_changed_files_with_dependencies.csv)

### 5.4 Pairwise Changed Files (Charts)



---

## 6. Files by Author

Per-author file commit stats. Useful for knowledge boundaries and bus-factor risk.

### 6.1 Files with Commit Statistics by Author

| filePath | author | commitCount | commitHashes | lastCommitDate | lastCreationDate | lastModificationDate | daysSinceLastCommit | daysSinceLastCreation | daysSinceLastModification | maxCommitSha |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AxonFramework-5.4.2/.claude/.mcp.json | Steven van Beelen | 3 | ["0d8494935f3df632c2f51767b80f3624b5d8ac14","5066f797b0ded94ff826b40752e4affd0f88f7dd","f86e96cf1f82bb61b9c269c928ea1afba539c052"] | 2026-03-23 | 2026-02-16 | 2026-02-16 | 252 | 287 | 287 | f86e96cf1f82bb61b9c269c928ea1afba539c052 |
| AxonFramework-5.4.2/.claude/.mcp.json | Mateusz Nowak | 2 | ["99bdfbc6fd46aea88993c080da524a14afcff9da","56bd673b907885495d8442ffbea9a5d2e4b6c5f5"] | 2026-02-16 | 2026-02-16 | 2026-02-16 | 287 | 287 | 287 | 99bdfbc6fd46aea88993c080da524a14afcff9da |
| AxonFramework-5.4.2/.claude/.mcp.json | Jan Galinski | 1 | ["be2d983a48bccdd3830d0d967e21cf5173a9c83b"] | 2026-02-19 | 2026-02-16 | 2026-02-16 | 284 | 287 | 287 | be2d983a48bccdd3830d0d967e21cf5173a9c83b |
| AxonFramework-5.4.2/.claude/.mcp.json | John Hendrikx | 1 | ["346c595d30b9744f3c62e68e2ae0410ef66ba4a2"] | 2026-03-11 | 2026-02-16 | 2026-02-16 | 264 | 287 | 287 | 346c595d30b9744f3c62e68e2ae0410ef66ba4a2 |
| AxonFramework-5.4.2/.claude/.mcp.json | hatzlj | 1 | ["28ead9298f9202653d199ccc5c96d9d6e176646f"] | 2026-03-20 | 2026-02-16 | 2026-02-16 | 255 | 287 | 287 | 28ead9298f9202653d199ccc5c96d9d6e176646f |
| AxonFramework-5.4.2/.claude/rules/completablefuture-blocking.md | Steven van Beelen | 3 | ["0d8494935f3df632c2f51767b80f3624b5d8ac14","5066f797b0ded94ff826b40752e4affd0f88f7dd","f86e96cf1f82bb61b9c269c928ea1afba539c052"] | 2026-03-23 | 2026-02-19 | 2026-02-19 | 252 | 284 | 284 | f86e96cf1f82bb61b9c269c928ea1afba539c052 |
| AxonFramework-5.4.2/.claude/rules/completablefuture-blocking.md | Mateusz Nowak | 2 | ["b5e771cf5a3bc0c91adcff8aa469393626f60f6f","534620c2aea7e5a5864d7d9bb59ecc9c866379a7"] | 2026-02-19 | 2026-02-19 | 2026-02-19 | 284 | 284 | 284 | b5e771cf5a3bc0c91adcff8aa469393626f60f6f |
| AxonFramework-5.4.2/.claude/rules/completablefuture-blocking.md | Jan Galinski | 1 | ["8a7cfbddb3ca69a62e0fd88926fce6d014c42ac4"] | 2026-02-24 | 2026-02-19 | 2026-02-19 | 279 | 284 | 284 | 8a7cfbddb3ca69a62e0fd88926fce6d014c42ac4 |
| AxonFramework-5.4.2/.claude/rules/completablefuture-blocking.md | John Hendrikx | 1 | ["346c595d30b9744f3c62e68e2ae0410ef66ba4a2"] | 2026-03-11 | 2026-02-19 | 2026-02-19 | 264 | 284 | 284 | 346c595d30b9744f3c62e68e2ae0410ef66ba4a2 |
| AxonFramework-5.4.2/.claude/rules/completablefuture-blocking.md | hatzlj | 1 | ["28ead9298f9202653d199ccc5c96d9d6e176646f"] | 2026-03-20 | 2026-02-19 | 2026-02-19 | 255 | 284 | 284 | 28ead9298f9202653d199ccc5c96d9d6e176646f |

[Full data](./List_git_files_with_commit_statistics_by_author.csv)

---

## 7. Data Quality

Files in git log that are unresolved (not found in codebase) or ambiguous (multiple matches). Affects reliability of co-change metrics.

### 7.1 File Resolution Summary

Resolved vs. ambiguous vs. unresolved files by extension.

| resolved | extension | gitFileCount | fileLabels | gitFileExamples |
| --- | --- | --- | --- | --- |
| false | java | 16030 | ["File","Git"] | ["eventsourcing/src/test/java/org/axonframework/eventsourcing/EventSourcingRepositoryTest.java","messaging/src/test/java/org/axonframework/messaging/eventhandling/processing/streaming/segmenting/SequencingEventHandlingComponentTest.java","modelling/src/test/java/org/axonframework/modelling/SimpleRepositoryTest.java","docs/reference-guide/modules/extensions/examples/extensions/reactor/dispatching/CommandGatewayExamples.java","docs/reference-guide/modules/extensions/examples/extensions/reactor/dispatching/EventGatewayExamples.java","docs/reference-guide/modules/extensions/examples/extensions/reactor/dispatching/Messages.java","docs/reference-guide/modules/extensions/examples/extensions/reactor/dispatching/PlainJavaGatewayLookup.java","docs/reference-guide/modules/extensions/examples/extensions/reactor/dispatching/QueryGatewayExamples.java","docs/reference-guide/modules/extensions/examples/extensions/reactor/intercepting/InterceptorExamples.java"] |
| false | adoc | 558 | ["File","Git"] | ["docs/reference-guide/modules/ROOT/partials/nav.adoc","docs/reference-guide/modules/extensions/pages/index.adoc","docs/reference-guide/modules/extensions/pages/kotlin/eventsourcing.adoc","docs/reference-guide/modules/extensions/pages/kotlin/index.adoc","docs/reference-guide/modules/extensions/pages/kotlin/messaging.adoc","docs/reference-guide/modules/extensions/pages/kotlin/reflection.adoc","docs/reference-guide/modules/extensions/pages/kotlin/testing.adoc","docs/reference-guide/modules/extensions/pages/reactor/dispatching.adoc","docs/reference-guide/modules/extensions/pages/reactor/index.adoc"] |
| false | xml | 550 | ["File","Git"] | ["pom.xml","docs/_samples-kotlin/pom.xml","docs/_samples/pom.xml","build/parent/pom.xml","extensions/spring/spring/pom.xml","examples/spring-cloud/domain/pom.xml","examples/spring-cloud/pom.xml","examples/spring-cloud/springboot3/pom.xml","examples/spring-cloud/springboot4/pom.xml"] |
| false | png | 201 | ["File","Git"] | ["docs/saga-guide/modules/ROOT/images/EventModeling_BikeRentalPaymentProcess.png","docs/saga-guide/modules/ROOT/images/EventModeling_PaymentDeadline.png","examples/university-demo-kotlin/docs/images/AxonServer_DCBContext_Creation.png","examples/university-demo-kotlin/docs/images/EventModeling_GWT_SubscribeStudent.png","examples/university-demo-kotlin/docs/images/FacultyContext_EventModeling.png","docs/reference-guide/modules/commands/images/distributed-command-bus.png","docs/af5-getting-started/modules/ROOT/images/AxonServer_DCBContext_Creation.png","docs/getting-started/modules/ROOT/images/AxonServer_DCBContext_Creation.png","docs/getting-started/modules/ROOT/images/AxonServer_DCBEvents_Search.png"] |
| false | properties | 165 | ["File","Git"] | ["extensions/spring/spring/src/test/resources/quartz.test.properties",".mvn/wrapper/maven-wrapper.properties","stash/legacy/src/test/resources/log4j.properties","examples/saga-recipes/src/test/resources/spring.properties","eventsourcing/src/test/resources/log4j2.properties","examples/university-demo-kotlin/src/test/resources/application.properties","examples/university-message-transformation/src/main/resources/application.properties","examples/university-multi-tenancy-examples/university-multi-tenancy-declarative/src/main/resources/application.properties","extensions/metrics/metrics-dropwizard/src/test/resources/log4j2.properties"] |
| false | xsl | 160 | ["File","Git"] | ["documentation/src/main/docbook/styles/docbook/VERSION.xsl","documentation/src/main/docbook/styles/docbook/common/autoidx-kimber.xsl","documentation/src/main/docbook/styles/docbook/common/autoidx-kosek.xsl","documentation/src/main/docbook/styles/docbook/common/charmap.xsl","documentation/src/main/docbook/styles/docbook/common/common.xsl","documentation/src/main/docbook/styles/docbook/common/gentext.xsl","documentation/src/main/docbook/styles/docbook/common/insertfile.xsl","documentation/src/main/docbook/styles/docbook/common/l10n.xsl","documentation/src/main/docbook/styles/docbook/common/labels.xsl"] |
| false | yml | 115 | ["File","Git"] | ["examples/spring-cloud/springboot3/src/main/resources/application-courses.yml","examples/spring-cloud/springboot4/src/main/resources/application-courses.yml","examples/spring-cloud/springboot4/src/main/resources/application-discovery-server.yml","examples/spring-cloud/springboot4/src/main/resources/application-portal.yml","examples/spring-cloud/springboot4/src/main/resources/application.yml",".github/workflows/release-notes.yml","migration/src/main/resources/META-INF/rewrite/axon4-to-axon5-conversion.yml","migration/src/main/resources/META-INF/rewrite/axon4-to-axon5-extension-spring.yml","migration/src/main/resources/META-INF/rewrite/axon4-to-axon5-messaging.yml"] |
| false | as | 97 | ["File","Git"] | ["sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/NotificationImagesCollection.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/commands/ChangeContactNameCommand.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/commands/CreateContactCommand.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/controllers/BaseController.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/controllers/ChangeContactController.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/controllers/NewAddressController.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/controllers/NewContactController.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/commands/RegisterAddressCommand.as","sample/addressbook/flex-ui/swf/src/main/flex/org/axonframework/examples/addressbook/commands/RemoveAddressCommand.as"] |
| false | md | 94 | ["File","Git"] | ["docs/_samples/README.md","examples/spring-cloud/README.md","axon-5/api-changes/02-processing-context.md","axon-5/api-changes/11-class-reference.md","axon-5/api-changes/12-method-reference.md","axon-5/api-changes/10-stored-format-changes.md","examples/saga-recipes/README.md","migration/README.md","axon-5/api-changes/01-overview-and-dependencies.md"] |
| false | svg | 65 | ["File","Git"] | [".idea/icon.svg","documentation/src/main/resources/images/callouts/1.svg","documentation/src/main/resources/images/callouts/10.svg","documentation/src/main/resources/images/callouts/13.svg","documentation/src/main/resources/images/callouts/14.svg","documentation/src/main/resources/images/callouts/11.svg","documentation/src/main/resources/images/callouts/12.svg","documentation/src/main/resources/images/callouts/19.svg","documentation/src/main/resources/images/callouts/2.svg"] |

[Full data](./List_git_files_by_resolved_label_and_extension.csv)

### 7.2 Ambiguous Git Files

Match multiple codebase files — excluded from co-change analysis.

⚠️ _No data available — git history not imported for this codebase._

### 7.3 Unresolved Git Files

Not found in scanned codebase. May indicate deleted files, renames, or out-of-scope paths.

| codeFileExtension | firstThreeCodeFileLabels | codeFileCount | codeFileExamples |
| --- | --- | --- | --- |
| jar | ["File","Artifact"] | 10 | ["/axon-messaging-5.4.2.jar","/axon-conversion-5.4.2.jar","/axon-common-5.4.2.jar","/axoniq-tracing-micrometer-5.4.2.jar","/axon-modelling-5.4.2.jar","/axon-server-connector-5.4.2.jar"] |
| MF | ["File","Java"] | 1 | ["/META-INF/MANIFEST.MF"] |
| class | ["Type","File"] | 1302 | ["/org/axonframework/messaging/monitoring/MessageMonitor$MonitorCallback.class","/java/lang/Object.class","/java/lang/invoke/MethodHandles$Lookup.class","/void.class","/java/lang/Throwable.class","/java/util/function/BiConsumer.class"] |
| xml | ["File","Maven"] | 10 | ["/META-INF/maven/org.axonframework/axon-messaging/pom.xml","/META-INF/maven/org.axonframework/axon-conversion/pom.xml","/META-INF/maven/org.axonframework/axon-common/pom.xml","/META-INF/maven/io.axoniq.framework/axoniq-tracing-micrometer/pom.xml","/META-INF/maven/org.axonframework/axon-modelling/pom.xml","/META-INF/maven/io.axoniq.framework/axon-server-connector/pom.xml"] |
| properties | ["File","Java"] | 9 | ["/META-INF/maven/org.axonframework/axon-messaging/pom.properties","/META-INF/maven/org.axonframework/axon-conversion/pom.properties","/META-INF/maven/org.axonframework/axon-common/pom.properties","/META-INF/maven/io.axoniq.framework/axoniq-tracing-micrometer/pom.properties","/META-INF/maven/io.axoniq.framework/axon-server-connector/pom.properties","/META-INF/maven/org.axonframework/axon-update/pom.properties"] |
| AxoniqAddon | ["File","Java"] | 1 | ["/META-INF/services/io.axoniq.license.entitlement.AxoniqAddon"] |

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
