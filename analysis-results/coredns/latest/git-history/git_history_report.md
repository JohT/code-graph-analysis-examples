---
title: "Git History Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "coredns-1.15.0"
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
| null | null | 4 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 3 |
| null | null | 4 |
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
| coredns/plugin/forward/setup.go | 179 | 0.10809178743961352 | 38.41159420289855 | 19.400739826088337 |
| coredns/plugin/kubernetes/kubernetes.go | 175 | 0.06292700467457749 | 17.544571932921446 | 10.139185454850061 |
| coredns/middleware/kubernetes/kubernetes.go | 173 | 0.07447266465777012 | 26.241584158415836 | 17.528430275451846 |
| coredns/go.mod | 165 | 0.008565199335548173 | 0.7223110465116279 | 0.34475701198344716 |
| coredns/plugin/kubernetes/handler_test.go | 163 | 0.09644970414201183 | 38.22692307692308 | 15.724439660424109 |
| coredns/plugin/kubernetes/controller.go | 156 | 0.10655737704918032 | 40.73360655737706 | 16.748757851201734 |
| coredns/plugin/cache/cache.go | 141 | 0.16244239631336405 | 40.07661290322581 | 24.547925853712382 |
| coredns/plugin/forward/README.md | 130 | 0.09103641456582633 | 29.23235294117647 | 17.77269969911438 |
| coredns/core/dnsserver/server.go | 124 | 0.051666666666666666 | 24.8475 | 10.597117270429967 |
| coredns/plugin/forward/forward.go | 108 | 0.072 | 33.129999999999995 | 18.589101059788735 |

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
| middleware/rewrite/class.go | middleware/rewrite/type.go | class<br>type | middleware/rewrite/class.go<br>middleware/rewrite/type.go | class↔type | middleware/rewrite/class.go↔middleware/rewrite/type.go | go | go | go↔go | 4 | 1.0 | 0.0012073649260488982 | 828.2500000000002 | 1.0 |
| plugin/bufsize/bufsize.go | plugin/bufsize/bufsize_test.go | bufsize<br>bufsize_test | plugin/bufsize/bufsize.go<br>plugin/bufsize/bufsize_test.go | bufsize↔bufsize_test | plugin/bufsize/bufsize.go↔plugin/bufsize/bufsize_test.go | go | go | go↔go | 3 | 1.0 | 0.0009055236945366737 | 828.25 | 0.75 |
| plugin/minimal/minimal_test.go | plugin/minimal/minimal.go | minimal_test<br>minimal | plugin/minimal/minimal_test.go<br>plugin/minimal/minimal.go | minimal_test↔minimal | plugin/minimal/minimal_test.go↔plugin/minimal/minimal.go | go | go | go↔go | 3 | 1.0 | 0.0009055236945366737 | 828.25 | 0.75 |
| middleware/rewrite/class.go | middleware/rewrite/field.go | class<br>field | middleware/rewrite/class.go<br>middleware/rewrite/field.go | class↔field | middleware/rewrite/class.go↔middleware/rewrite/field.go | go | go | go↔go | 3 | 1.0 | 0.0009055236945366737 | 828.25 | 0.75 |
| middleware/rewrite/type.go | middleware/rewrite/field.go | type<br>field | middleware/rewrite/type.go<br>middleware/rewrite/field.go | type↔field | middleware/rewrite/type.go↔middleware/rewrite/field.go | go | go | go↔go | 3 | 1.0 | 0.0009055236945366737 | 828.25 | 0.75 |
| plugin/secondary/catalog.go | plugin/secondary/catalog_test.go | catalog<br>catalog_test | plugin/secondary/catalog.go<br>plugin/secondary/catalog_test.go | catalog↔catalog_test | plugin/secondary/catalog.go↔plugin/secondary/catalog_test.go | go | go | go↔go | 4 | 1.0 | 0.0012073649260488982 | 662.6 | 0.8 |
| plugin/pkg/proxyproto/proxyproto.go | plugin/pkg/proxyproto/udp_session_test.go | proxyproto<br>udp_session_test | plugin/pkg/proxyproto/proxyproto.go<br>plugin/pkg/proxyproto/udp_session_test.go | proxyproto↔udp_session_test | plugin/pkg/proxyproto/proxyproto.go↔plugin/pkg/proxyproto/udp_session_test.go | go | go | go↔go | 3 | 1.0 | 0.0009055236945366737 | 662.6 | 0.6 |
| middleware/rewrite/class.go | middleware/rewrite/name.go | class<br>name | middleware/rewrite/class.go<br>middleware/rewrite/name.go | class↔name | middleware/rewrite/class.go↔middleware/rewrite/name.go | go | go | go↔go | 4 | 1.0 | 0.0012073649260488982 | 662.6 | 0.8 |
| middleware/rewrite/name.go | middleware/rewrite/type.go | name<br>type | middleware/rewrite/name.go<br>middleware/rewrite/type.go | name↔type | middleware/rewrite/name.go↔middleware/rewrite/type.go | go | go | go↔go | 4 | 1.0 | 0.0012073649260488982 | 662.6 | 0.8 |
| plugin/pkg/parse/transport.go | plugin/pkg/transport/transport.go | transport<br>transport | plugin/pkg/parse/transport.go<br>plugin/pkg/transport/transport.go | transport↔transport | plugin/pkg/parse/transport.go↔plugin/pkg/transport/transport.go | go | go | go↔go | 4 | 1.0 | 0.0012073649260488982 | 662.6 | 0.8 |

[Full data](./List_pairwise_changed_files.csv)

### 5.2 Pairwise Changed Files (Top by Lift)

File pairs that co-change more often than random chance (lift > 1).

| fileExtensionPair | firstFileNameShort | secondFileNameShort | updateCommitCount | updateCommitMinConfidence | updateCommitLift | updateCommitJaccardSimilarity | updateCommitSupport | firstFileName | secondFileName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| go↔go | class | type | 4 | 1.0 | 828.2500000000002 | 1.0 | 0.0012073649260488982 | middleware/rewrite/class.go | middleware/rewrite/type.go |
| go↔go | class | field | 3 | 1.0 | 828.25 | 0.75 | 0.0009055236945366737 | middleware/rewrite/class.go | middleware/rewrite/field.go |
| go↔go | type | field | 3 | 1.0 | 828.25 | 0.75 | 0.0009055236945366737 | middleware/rewrite/type.go | middleware/rewrite/field.go |
| go↔go | bufsize | bufsize_test | 3 | 1.0 | 828.25 | 0.75 | 0.0009055236945366737 | plugin/bufsize/bufsize.go | plugin/bufsize/bufsize_test.go |
| go↔go | minimal_test | minimal | 3 | 1.0 | 828.25 | 0.75 | 0.0009055236945366737 | plugin/minimal/minimal_test.go | plugin/minimal/minimal.go |
| go↔go | class | name | 4 | 1.0 | 662.6 | 0.8 | 0.0012073649260488982 | middleware/rewrite/class.go | middleware/rewrite/name.go |
| go↔go | name | field | 3 | 1.0 | 662.6 | 0.6 | 0.0009055236945366737 | middleware/rewrite/name.go | middleware/rewrite/field.go |
| go↔go | name | type | 4 | 1.0 | 662.6 | 0.8 | 0.0012073649260488982 | middleware/rewrite/name.go | middleware/rewrite/type.go |
| go↔go | transport | transport | 4 | 1.0 | 662.6 | 0.8 | 0.0012073649260488982 | plugin/pkg/parse/transport.go | plugin/pkg/transport/transport.go |
| go↔go | proxyproto | udp_session_test | 3 | 1.0 | 662.6 | 0.6 | 0.0009055236945366737 | plugin/pkg/proxyproto/proxyproto.go | plugin/pkg/proxyproto/udp_session_test.go |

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
| false | go | 9104 | ["File","Git","Log"] | ["middleware/proxy/google.go","middleware/proxy/upstream_test.go","middleware/etcd/multi_test.go","middleware/kubernetes/federation.go","middleware/kubernetes/federation_test.go","test/etcd_test.go","plugin/cache/fuzz.go","plugin/file/fuzz.go","plugin/proxy/fuzz.go"] |
| false | json | 1004 | ["File","Git","Log"] | ["vendor/github.com/apache/thrift/composer.json","vendor/github.com/apache/thrift/lib/haxe/haxelib.json","vendor/github.com/apache/thrift/lib/js/package.json","vendor/github.com/apache/thrift/lib/json/schema.json","vendor/github.com/apache/thrift/package-lock.json","vendor/github.com/apache/thrift/package.json","vendor/github.com/apache/thrift/test/features/known_failures_Linux.json","vendor/github.com/apache/thrift/test/features/tests.json","vendor/github.com/apache/thrift/test/known_failures_Linux.json"] |
| false | md | 803 | ["File","Git","Log"] | ["plugin/header/README.md","plugin/kubernetes/README.md","middleware/reverse/README.md","plugin/metrics/README.md","plugin/template/README.md","middleware/etcd/README.md","middleware/kubernetes/README.md","plugin/rewrite/README.md","notes/coredns-1.11.2.md"] |
| false | proto | 372 | ["File","Git","Log"] | ["vendor/github.com/DataDog/dd-trace-go/contrib/google.golang.org/grpc.v12/fixtures.proto","vendor/github.com/DataDog/dd-trace-go/contrib/google.golang.org/grpc/fixtures.proto","vendor/github.com/DataDog/dd-trace-go/tracer/contrib/tracegrpc/fixtures.proto","vendor/github.com/coreos/etcd/auth/authpb/auth.proto","vendor/github.com/coreos/etcd/etcdserver/api/v3election/v3electionpb/v3election.proto","vendor/github.com/coreos/etcd/etcdserver/api/v3lock/v3lockpb/v3lock.proto","vendor/github.com/coreos/etcd/etcdserver/etcdserverpb/etcdserver.proto","vendor/github.com/coreos/etcd/etcdserver/etcdserverpb/raft_internal.proto","vendor/github.com/coreos/etcd/etcdserver/etcdserverpb/rpc.proto"] |
| false | BUILD | 363 | ["File","Git","Log"] | ["vendor/k8s.io/api/admission/v1beta1/BUILD","vendor/k8s.io/api/imagepolicy/v1alpha1/BUILD","vendor/k8s.io/apimachinery/pkg/api/equality/BUILD","vendor/k8s.io/apimachinery/pkg/api/testing/BUILD","vendor/k8s.io/apimachinery/pkg/api/testing/fuzzer/BUILD","vendor/k8s.io/apimachinery/pkg/api/testing/roundtrip/BUILD","vendor/k8s.io/apimachinery/pkg/api/validation/BUILD","vendor/k8s.io/apimachinery/pkg/api/validation/path/BUILD","vendor/k8s.io/apimachinery/pkg/apimachinery/BUILD"] |
| false | java | 233 | ["File","Git","Log"] | ["vendor/github.com/apache/thrift/contrib/fb303/java/src/FacebookBase.java","vendor/github.com/apache/thrift/contrib/thrift-maven-plugin/src/main/java/org/apache/thrift/maven/AbstractThriftMojo.java","vendor/github.com/apache/thrift/contrib/thrift-maven-plugin/src/main/java/org/apache/thrift/maven/Thrift.java","vendor/github.com/apache/thrift/contrib/thrift-maven-plugin/src/main/java/org/apache/thrift/maven/ThriftCompileMojo.java","vendor/github.com/apache/thrift/contrib/thrift-maven-plugin/src/main/java/org/apache/thrift/maven/ThriftTestCompileMojo.java","vendor/github.com/apache/thrift/contrib/thrift-maven-plugin/src/test/java/org/apache/thrift/maven/TestAbstractThriftMojo.java","vendor/github.com/apache/thrift/contrib/thrift-maven-plugin/src/test/java/org/apache/thrift/maven/TestThrift.java","vendor/github.com/apache/thrift/lib/java/src/org/apache/thrift/AsyncProcessFunction.java","vendor/github.com/apache/thrift/lib/java/src/org/apache/thrift/EncodingUtils.java"] |
| false | h | 226 | ["File","Git","Log"] | ["vendor/github.com/apache/thrift/compiler/cpp/src/thrift/audit/t_audit.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/common.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/generate/t_generator.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/generate/t_generator_registry.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/generate/t_html_generator.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/generate/t_oop_generator.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/globals.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/logging.h","vendor/github.com/apache/thrift/compiler/cpp/src/thrift/main.h"] |
| false | sh | 209 | ["File","Git","Log"] | [".benchmark.sh","vendor/github.com/DataDog/dd-trace-go/contrib/google.golang.org/grpc.v12/compile.sh","vendor/github.com/DataDog/dd-trace-go/contrib/google.golang.org/grpc/compile.sh","vendor/github.com/DataDog/dd-trace-go/tracer/contrib/tracegrpc/compile.sh","vendor/github.com/Shopify/sarama/vagrant/boot_cluster.sh","vendor/github.com/Shopify/sarama/vagrant/create_topics.sh","vendor/github.com/Shopify/sarama/vagrant/halt_cluster.sh","vendor/github.com/Shopify/sarama/vagrant/install_cluster.sh","vendor/github.com/Shopify/sarama/vagrant/provision.sh"] |
| false | yaml | 195 | ["File","Git","Log"] | [".github/workflows/trivy-scan.yaml","vendor/github.com/apache/thrift/lib/dart/pubspec.yaml","vendor/github.com/apache/thrift/test/dart/test_client/pubspec.yaml","vendor/github.com/apache/thrift/tutorial/dart/client/pubspec.yaml","vendor/github.com/apache/thrift/tutorial/dart/console_client/pubspec.yaml","vendor/github.com/apache/thrift/tutorial/dart/server/pubspec.yaml","vendor/github.com/coreos/etcd/functional.yaml","vendor/github.com/coreos/etcd/glide.yaml","vendor/github.com/emicklei/go-restful/examples/google_app_engine/app.yaml"] |
| false | cs | 165 | ["File","Git","Log"] | ["vendor/github.com/apache/thrift/contrib/Rebus/Program.cs","vendor/github.com/apache/thrift/contrib/Rebus/Properties/AssemblyInfo.cs","vendor/github.com/apache/thrift/contrib/Rebus/ServiceImpl/Both.cs","vendor/github.com/apache/thrift/contrib/Rebus/ServiceImpl/Client.cs","vendor/github.com/apache/thrift/contrib/Rebus/ServiceImpl/Server.cs","vendor/github.com/apache/thrift/contrib/zeromq/csharp/AssemblyInfo.cs","vendor/github.com/apache/thrift/contrib/zeromq/csharp/Main.cs","vendor/github.com/apache/thrift/contrib/zeromq/csharp/TZmqClient.cs","vendor/github.com/apache/thrift/contrib/zeromq/csharp/TZmqServer.cs"] |

[Full data](./List_git_files_by_resolved_label_and_extension.csv)

### 7.2 Ambiguous Git Files

Match multiple codebase files — excluded from co-change analysis.

| fileName | fileExtension | gitFilesCount | numberOfCases | artifacts | gitFileFirstPathExamples | gitFileExamples |
| --- | --- | --- | --- | --- | --- | --- |
| errors.go | go | 185 | 1 | [] | ["vendor","plugin","middleware","core"] | ["vendor/github.com/aws/aws-sdk-go/service/codecommit/errors.go","vendor/github.com/coreos/etcd/etcdserver/membership/errors.go","vendor/github.com/mholt/caddy/caddyhttp/errors/errors.go","vendor/github.com/aws/aws-sdk-go/service/workmail/errors.go","plugin/errors/errors.go","vendor/k8s.io/client-go/1.5/pkg/util/validation/field/errors.go"] |
| service.go | go | 177 | 1 | [] | ["vendor","middleware","plugin"] | ["vendor/github.com/googleapis/gnostic/plugins/gnostic-go-generator/examples/v3.0/bookstore/service/service.go","vendor/golang.org/x/sys/windows/svc/example/service.go","vendor/google.golang.org/grpc/credentials/alts/core/handshaker/service/service.go","vendor/github.com/aws/aws-sdk-go/service/storagegateway/service.go","vendor/github.com/aws/aws-sdk-go/service/batch/service.go","vendor/github.com/aws/aws-sdk-go/service/iotdataplane/service.go"] |
| register.go | go | 132 | 1 | [] | ["vendor","core","plugin"] | ["vendor/k8s.io/client-go/1.5/pkg/apis/extensions/v1beta1/register.go","vendor/k8s.io/client-go/pkg/apis/authentication/v1/register.go","vendor/k8s.io/client-go/pkg/apis/certificates/register.go","vendor/k8s.io/client-go/pkg/apis/policy/v1beta1/register.go","vendor/k8s.io/client-go/1.5/pkg/apis/authentication/register.go","vendor/k8s.io/api/autoscaling/v1/register.go"] |
| up.go | go | 127 | 1 | [] | ["vendor","middleware","plugin","core"] | ["vendor/github.com/mholt/caddy/caddyhttp/extensions/setup.go","vendor/github.com/mholt/caddy/caddyhttp/fastcgi/setup.go","middleware/proxy/setup.go","plugin/hosts/setup.go","vendor/github.com/mholt/caddy/caddyhttp/internalsrv/setup.go","middleware/hosts/setup.go"] |
| up_test.go | go | 118 | 1 | [] | ["plugin","vendor","middleware","core"] | ["plugin/grpc/setup_test.go","plugin/pprof/setup_test.go","vendor/github.com/mholt/caddy/caddyhttp/expvar/setup_test.go","vendor/github.com/mholt/caddy/caddyhttp/redirect/setup_test.go","plugin/any/setup_test.go","vendor/github.com/mholt/caddy/caddyhttp/errors/setup_test.go"] |
| example_test.go | go | 113 | 1 | [] | ["vendor","test","core"] | ["vendor/github.com/DataDog/dd-trace-go/opentracing/example_test.go","vendor/golang.org/x/net/webdav/internal/xml/example_test.go","vendor/cloud.google.com/go/pubsub/example_test.go","vendor/golang.org/x/oauth2/example_test.go","vendor/cloud.google.com/go/longrunning/example_test.go","vendor/golang.org/x/crypto/hkdf/example_test.go"] |
| setup.go | go | 109 | 1 | [] | ["vendor","plugin","middleware","core"] | ["vendor/github.com/mholt/caddy/caddyhttp/redirect/setup.go","plugin/transfer/setup.go","plugin/kubernetes/setup.go","plugin/pkg/fuzz/setup.go","plugin/erratic/setup.go","plugin/dynupdate/setup.go"] |
| setup_test.go | go | 103 | 1 | [] | ["middleware","plugin","vendor","core"] | ["middleware/reverse/setup_test.go","middleware/cache/setup_test.go","middleware/erratic/setup_test.go","plugin/health/setup_test.go","plugin/pprof/setup_test.go","plugin/reverse/setup_test.go"] |
| version.go | go | 96 | 1 | [] | ["vendor","coremain"] | ["vendor/k8s.io/client-go/1.5/tools/clientcmd/api/v1/conversion.go","vendor/k8s.io/client-go/pkg/apis/batch/v1/conversion.go","vendor/k8s.io/client-go/pkg/apis/storage/v1beta1/zz_generated.conversion.go","vendor/k8s.io/client-go/1.5/pkg/apis/authorization/v1beta1/conversion.go","vendor/k8s.io/client-go/1.5/pkg/runtime/conversion.go","vendor/k8s.io/client-go/pkg/apis/networking/v1/conversion.go"] |
| util.go | go | 75 | 1 | [] | ["vendor","middleware","plugin"] | ["vendor/github.com/coreos/etcd/client/util.go","vendor/github.com/coreos/go-oidc/oidc/util.go","vendor/github.com/coreos/etcd/etcdmain/util.go","vendor/github.com/coreos/etcd/pkg/fileutil/fileutil.go","vendor/k8s.io/kube-openapi/pkg/util/util.go","vendor/github.com/coreos/etcd/raft/util.go"] |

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
