---
title: "External Dependencies Report"
generated: "2026-12-31"
model_version: "v6.1.0"
dataset: "hyperfine-2.0.0"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 📦 External Dependencies Report

## 1. Executive Overview

Analyzes which external packages, modules, and namespaces the codebase depends on, their spread, and per-artifact usage.

> **Who imports whom?**
> High spread (many internal modules referencing the same external package) = candidate for a **facade** or **anti-corruption layer**.

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Java External Dependencies](#2-java-external-dependencies)
1. [TypeScript External Dependencies](#3-typescript-external-dependencies)
1. [Package Management](#4-package-management)
1. [SCIP External Dependencies](#5-scip-external-dependencies)
1. [Glossary](#6-glossary)

---

## 2. Java External Dependencies

### 2.1 Most Used External Packages

External Java packages by internal caller type count. High `numberOfExternalCallerTypes` = deeply embedded.



### 2.2 Most Used External Packages - Second-Level Grouping

Second-level package names (e.g. `javax.xml` from `javax.xml.stream`) reveal **framework-level** coupling that is hidden when viewing full package names.



### 2.3 Most Spread External Packages

Packages referenced from the highest number of **different internal packages**.  
High spread indicates a pervasive cross-cutting dependency that is hard to replace.



### 2.4 External Package Usage per Artifact (Top)

Artifacts ranked by number of internal packages with external dependencies.



### 2.5 Aggregated External Package Usage per Artifact

Per-artifact: how many internal packages use external ones and their percentage.



### 2.6 Java Charts



---

## 3. TypeScript External Dependencies

### 3.1 Most Used External Modules

External npm modules ranked by how many internal TypeScript elements import them.



### 3.2 Most Used External Namespaces

Groups by namespace to reveal declaration-level coupling within npm packages.



### 3.3 Most Spread External Modules

External modules referenced from the highest number of **different internal TypeScript modules**.



### 3.4 External Module Usage per Internal Module (Sorted)

Which internal TypeScript modules depend on the most external modules?



### 3.5 TypeScript Charts



---

## 4. Package Management

### 4.1 Maven POM Declared Dependencies

Java dependencies declared in Maven `pom.xml` files.



### 4.2 package.json Declared Dependencies

Node.js dependencies declared in `package.json` files, ranked by occurrence across repository packages.



---

## 5. SCIP External Dependencies

Language-agnostic external dependency analysis based on SCIP index data. Groups by external artifact (`module` property). Applicable to any language with a SCIP indexer.

### 5.1 Most Used External Artifacts

External artifacts ranked by the number of distinct internal caller modules.

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| alloc | 10 | 134 | 334 | 853 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["String","BTreeMap","Vec","format!","impl#[Vec<T,","impl#[T][ToString]to_string()","impl#[String][Clone]clone()","impl#[str][ToOwned]to_owned()","vec!"] |
| core | 10 | 199 | 1157 | 2421 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["impl#[Result<T,","Result#Ok","Option#Some","Option","impl#[&T][Deref]deref()","cfg!","Result","Option#None","derive:"] |
| std | 10 | 68 | 278 | 565 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["impl#[Command]envs()","impl#[Command]arg()","ExitStatus","process","os","lib","collections","impl#[process::ExitStatus][ExitStatusExt]from_raw()","ExitStatusExt"] |
| uom | 6 | 52 | 188 | 798 | ["benchmark","src","export","output","quantity","timer"] | [] | ["impl#[Quantity<D,","Time","Information","second","impl#[super::Quantity<dyn","byte","ratio","impl#[Quantity<Dl,","Ratio"] |
| anyhow | 5 | 55 | 104 | 123 | ["benchmark","src","export","output","timer"] | [] | ["Result","anyhow!","ensure!","bail!","Context","lib","impl#[Result<T,","impl#[Option<T>][Context<T,","impl#[Error]downcast_ref()"] |
| serde | 5 | 8 | 8 | 10 | ["benchmark","export","json","quantity","util"] | [] | ["lib"] |
| serde_core | 5 | 10 | 33 | 35 | ["benchmark","export","json","quantity","util"] | [] | ["Serializer#serialize_none()","Serializer#Ok","Serializer#Error","Serializer","Serialize","Serializer#serialize_unit()","Serializer#serialize_i32()","impl#[Option<T>][Serialize]serialize()","SerializeStruct"] |
| num-traits | 4 | 8 | 11 | 11 | ["benchmark","export","quantity","util"] | [] | ["Zero","Zero#zero()","lib","ToPrimitive"] |
| serde_derive | 4 | 29 | 33 | 35 | ["benchmark","export","json","util"] | [] | ["serde:","Serialize:"] |
| colored | 3 | 7 | 24 | 32 | ["benchmark","src","output"] | [] | ["impl#[&str][Colorize]bold()","impl#[ColoredString][Colorize]bold()","Colorize#yellow()","Colorize#white()","Colorize#green()","lib","control","Colorize#red()","set_override"] |
| insta | 3 | 7 | 18 | 51 | ["benchmark","export","tests"] | [] | ["assert_yaml_snapshot!","lib","assert_snapshot!","impl#[Settings]clone_current()","impl#[Settings]bind_to_scope()","impl#[Settings]add_filter()","Settings"] |
| rust_decimal | 3 | 7 | 19 | 54 | ["src","parameter","util"] | [] | ["impl#[Decimal][FromStr]from_str()","Decimal","lib","Error","impl#[Decimal][From<i32>]from()","[Decimal]ZERO","prelude","impl#[Decimal][ToPrimitive]to_u64()","impl#[Decimal][Display]fmt()"] |
| serde_json | 3 | 4 | 13 | 24 | ["src","export","tests"] | [] | ["to_value","impl#[Value][Index<I>]index()","impl#[Value]as_array()","lib","to_vec_pretty","impl#[Value]as_str()","Value","from_slice"] |
| approx | 2 | 3 | 6 | 14 | ["src","quantity"] | [] | ["assert_relative_eq!","lib"] |
| clap | 2 | 5 | 5 | 8 | ["src","export"] | [] | ["lib"] |
| clap_builder | 2 | 11 | 81 | 429 | ["src","export"] | [] | ["ArgMatches","impl#[ArgMatches]get_many()","impl#[ArgMatches]get_flag()","impl#[ArgMatches]get_one()","ValuesRef","parser","crate_version!","value_parser!","impl#[RangedU64ValueParser<T>]range()"] |
| csv | 2 | 4 | 19 | 23 | ["export","tests"] | [] | ["WriterBuilder","lib","impl#[WriterBuilder]from_writer()","impl#[WriterBuilder]new()","impl#[Writer<W>]into_inner()","impl#[Writer<W>]write_record()","impl#[StringRecord][Index<usize>]index()","impl#[StringRecordsIter<'r,","impl#[Reader<R>]records()"] |
| indicatif | 2 | 7 | 36 | 44 | ["benchmark","output"] | [] | ["impl#[ProgressBar]set_message()","impl#[ProgressBar]set_length()","impl#[ProgressBar]inc()","impl#[ProgressBar]finish_and_clear()","impl#[ProgressStyle]tick_chars()","impl#[ProgressStyle]template()","impl#[ProgressStyle]default_spinner()","impl#[ProgressStyle]default_bar()","ProgressStyle"] |
| anstyle | 1 | 1 | 7 | 23 | ["src"] | [] | ["impl#[Style]effects()","[Effects]BOLD","Effects","impl#[AnsiColor]on_default()","AnsiColor#Green","AnsiColor#Cyan","AnsiColor"] |
| assert_cmd | 1 | 3 | 24 | 401 | ["tests"] | [] | ["impl#[Command]assert()","impl#[Command]arg()","Command","impl#[Assert]success()","lib","cargo_bin!","impl#[Command]from_std()","cargo","impl#[Command]current_dir()"] |
| humantime | 1 | 1 | 2 | 2 | ["json"] | [] | ["format_rfc3339_seconds","lib"] |
| insta-cmd | 1 | 1 | 2 | 13 | ["tests"] | [] | ["assert_cmd_snapshot!","lib"] |
| libc | 1 | 2 | 10 | 13 | ["timer"] | [] | ["wait4","tv_usec","tv_sec","timeval","ru_utime","ru_stime","ru_maxrss","lib","pid_t"] |
| nix | 1 | 1 | 5 | 7 | ["timer"] | [] | ["splice","impl#[SpliceFFlags]empty()","SpliceFFlags","fcntl","lib"] |
| perf-event-open-sys | 1 | 1 | 20 | 31 | ["timer"] | [] | ["perf_event_open","type_","size","config","perf_event_attr","impl#[perf_event_attr]set_inherit()","impl#[perf_event_attr]set_exclude_kernel()","impl#[perf_event_attr]set_exclude_hv()","impl#[perf_event_attr]set_enable_on_exec()"] |
| platform-info | 1 | 1 | 7 | 8 | ["json"] | [] | ["impl#[PlatformInfo][UNameAPI]sysname()","impl#[PlatformInfo][UNameAPI]machine()","impl#[PlatformInfo][PlatformInfoAPI]new()","PlatformInfo","UNameAPI","PlatformInfoAPI","lib"] |
| predicates | 1 | 1 | 11 | 172 | ["tests"] | [] | ["is_match","is_empty","impl#[ContainsPredicate]count()","contains","str","predicate","prelude","PredicateBooleanExt#or()","PredicateBooleanExt#not()"] |
| rand | 1 | 1 | 2 | 2 | ["util"] | [] | ["random_range","lib"] |
| shell-words | 1 | 6 | 12 | 12 | ["src"] | [] | ["split","lib","join","quote","ParseError"] |
| tempfile | 1 | 2 | 7 | 36 | ["tests"] | [] | ["tempdir","impl#[TempDir]path()","TempDir","lib"] |
| terminal_size | 1 | 1 | 3 | 4 | ["output"] | [] | ["terminal_size","Width","lib"] |
| thiserror | 1 | 1 | 1 | 1 | ["src"] | [] | ["lib"] |
| thiserror-impl | 1 | 20 | 22 | 23 | ["src"] | [] | ["error:","Error:"] |

#### 5.1.1 Most Used External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| alloc | 10 | 134 | 334 | 853 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["String","BTreeMap","Vec","format!","impl#[Vec<T,","impl#[T][ToString]to_string()","impl#[String][Clone]clone()","impl#[str][ToOwned]to_owned()","vec!"] |
| core | 10 | 199 | 1157 | 2421 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["impl#[Result<T,","Result#Ok","Option#Some","Option","impl#[&T][Deref]deref()","cfg!","Result","Option#None","derive:"] |
| std | 10 | 68 | 278 | 565 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["impl#[Command]envs()","impl#[Command]arg()","ExitStatus","process","os","lib","collections","impl#[process::ExitStatus][ExitStatusExt]from_raw()","ExitStatusExt"] |
| uom | 6 | 52 | 188 | 798 | ["benchmark","src","export","output","quantity","timer"] | [] | ["impl#[Quantity<D,","Time","Information","second","impl#[super::Quantity<dyn","byte","ratio","impl#[Quantity<Dl,","Ratio"] |
| anyhow | 5 | 55 | 104 | 123 | ["benchmark","src","export","output","timer"] | [] | ["Result","anyhow!","ensure!","bail!","Context","lib","impl#[Result<T,","impl#[Option<T>][Context<T,","impl#[Error]downcast_ref()"] |
| serde | 5 | 8 | 8 | 10 | ["benchmark","export","json","quantity","util"] | [] | ["lib"] |
| serde_core | 5 | 10 | 33 | 35 | ["benchmark","export","json","quantity","util"] | [] | ["Serializer#serialize_none()","Serializer#Ok","Serializer#Error","Serializer","Serialize","Serializer#serialize_unit()","Serializer#serialize_i32()","impl#[Option<T>][Serialize]serialize()","SerializeStruct"] |
| num-traits | 4 | 8 | 11 | 11 | ["benchmark","export","quantity","util"] | [] | ["Zero","Zero#zero()","lib","ToPrimitive"] |
| serde_derive | 4 | 29 | 33 | 35 | ["benchmark","export","json","util"] | [] | ["serde:","Serialize:"] |
| colored | 3 | 7 | 24 | 32 | ["benchmark","src","output"] | [] | ["impl#[&str][Colorize]bold()","impl#[ColoredString][Colorize]bold()","Colorize#yellow()","Colorize#white()","Colorize#green()","lib","control","Colorize#red()","set_override"] |
| insta | 3 | 7 | 18 | 51 | ["benchmark","export","tests"] | [] | ["assert_yaml_snapshot!","lib","assert_snapshot!","impl#[Settings]clone_current()","impl#[Settings]bind_to_scope()","impl#[Settings]add_filter()","Settings"] |
| rust_decimal | 3 | 7 | 19 | 54 | ["src","parameter","util"] | [] | ["impl#[Decimal][FromStr]from_str()","Decimal","lib","Error","impl#[Decimal][From<i32>]from()","[Decimal]ZERO","prelude","impl#[Decimal][ToPrimitive]to_u64()","impl#[Decimal][Display]fmt()"] |
| serde_json | 3 | 4 | 13 | 24 | ["src","export","tests"] | [] | ["to_value","impl#[Value][Index<I>]index()","impl#[Value]as_array()","lib","to_vec_pretty","impl#[Value]as_str()","Value","from_slice"] |
| approx | 2 | 3 | 6 | 14 | ["src","quantity"] | [] | ["assert_relative_eq!","lib"] |
| clap | 2 | 5 | 5 | 8 | ["src","export"] | [] | ["lib"] |
| clap_builder | 2 | 11 | 81 | 429 | ["src","export"] | [] | ["ArgMatches","impl#[ArgMatches]get_many()","impl#[ArgMatches]get_flag()","impl#[ArgMatches]get_one()","ValuesRef","parser","crate_version!","value_parser!","impl#[RangedU64ValueParser<T>]range()"] |
| csv | 2 | 4 | 19 | 23 | ["export","tests"] | [] | ["WriterBuilder","lib","impl#[WriterBuilder]from_writer()","impl#[WriterBuilder]new()","impl#[Writer<W>]into_inner()","impl#[Writer<W>]write_record()","impl#[StringRecord][Index<usize>]index()","impl#[StringRecordsIter<'r,","impl#[Reader<R>]records()"] |
| indicatif | 2 | 7 | 36 | 44 | ["benchmark","output"] | [] | ["impl#[ProgressBar]set_message()","impl#[ProgressBar]set_length()","impl#[ProgressBar]inc()","impl#[ProgressBar]finish_and_clear()","impl#[ProgressStyle]tick_chars()","impl#[ProgressStyle]template()","impl#[ProgressStyle]default_spinner()","impl#[ProgressStyle]default_bar()","ProgressStyle"] |
| anstyle | 1 | 1 | 7 | 23 | ["src"] | [] | ["impl#[Style]effects()","[Effects]BOLD","Effects","impl#[AnsiColor]on_default()","AnsiColor#Green","AnsiColor#Cyan","AnsiColor"] |
| assert_cmd | 1 | 3 | 24 | 401 | ["tests"] | [] | ["impl#[Command]assert()","impl#[Command]arg()","Command","impl#[Assert]success()","lib","cargo_bin!","impl#[Command]from_std()","cargo","impl#[Command]current_dir()"] |
| humantime | 1 | 1 | 2 | 2 | ["json"] | [] | ["format_rfc3339_seconds","lib"] |
| insta-cmd | 1 | 1 | 2 | 13 | ["tests"] | [] | ["assert_cmd_snapshot!","lib"] |
| libc | 1 | 2 | 10 | 13 | ["timer"] | [] | ["wait4","tv_usec","tv_sec","timeval","ru_utime","ru_stime","ru_maxrss","lib","pid_t"] |
| nix | 1 | 1 | 5 | 7 | ["timer"] | [] | ["splice","impl#[SpliceFFlags]empty()","SpliceFFlags","fcntl","lib"] |
| perf-event-open-sys | 1 | 1 | 20 | 31 | ["timer"] | [] | ["perf_event_open","type_","size","config","perf_event_attr","impl#[perf_event_attr]set_inherit()","impl#[perf_event_attr]set_exclude_kernel()","impl#[perf_event_attr]set_exclude_hv()","impl#[perf_event_attr]set_enable_on_exec()"] |
| platform-info | 1 | 1 | 7 | 8 | ["json"] | [] | ["impl#[PlatformInfo][UNameAPI]sysname()","impl#[PlatformInfo][UNameAPI]machine()","impl#[PlatformInfo][PlatformInfoAPI]new()","PlatformInfo","UNameAPI","PlatformInfoAPI","lib"] |
| predicates | 1 | 1 | 11 | 172 | ["tests"] | [] | ["is_match","is_empty","impl#[ContainsPredicate]count()","contains","str","predicate","prelude","PredicateBooleanExt#or()","PredicateBooleanExt#not()"] |
| rand | 1 | 1 | 2 | 2 | ["util"] | [] | ["random_range","lib"] |
| shell-words | 1 | 6 | 12 | 12 | ["src"] | [] | ["split","lib","join","quote","ParseError"] |
| tempfile | 1 | 2 | 7 | 36 | ["tests"] | [] | ["tempdir","impl#[TempDir]path()","TempDir","lib"] |
| terminal_size | 1 | 1 | 3 | 4 | ["output"] | [] | ["terminal_size","Width","lib"] |
| thiserror | 1 | 1 | 1 | 1 | ["src"] | [] | ["lib"] |
| thiserror-impl | 1 | 20 | 22 | 23 | ["src"] | [] | ["error:","Error:"] |

#### 5.1.2 Most Used External Artifacts - Normalized Names

Groups by `packageId` (slashes replaced with dots) instead of `module`. Resolves ambiguous single-segment names such as `core` → `reactor.core`.

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| alloc | 10 | 134 | 334 | 853 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["String","BTreeMap","Vec","format!","impl#[Vec<T,","impl#[T][ToString]to_string()","impl#[String][Clone]clone()","impl#[str][ToOwned]to_owned()","vec!"] |
| core | 10 | 199 | 1157 | 2421 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["impl#[Result<T,","Result#Ok","Option#Some","Option","impl#[&T][Deref]deref()","cfg!","Result","Option#None","derive:"] |
| std | 10 | 68 | 278 | 565 | ["benchmark","src","export","json","output","parameter","quantity","timer","util"] | [] | ["impl#[Command]envs()","impl#[Command]arg()","ExitStatus","process","os","lib","collections","impl#[process::ExitStatus][ExitStatusExt]from_raw()","ExitStatusExt"] |
| uom | 6 | 52 | 188 | 798 | ["benchmark","src","export","output","quantity","timer"] | [] | ["impl#[Quantity<D,","Time","Information","second","impl#[super::Quantity<dyn","byte","ratio","impl#[Quantity<Dl,","Ratio"] |
| anyhow | 5 | 55 | 104 | 123 | ["benchmark","src","export","output","timer"] | [] | ["Result","anyhow!","ensure!","bail!","Context","lib","impl#[Result<T,","impl#[Option<T>][Context<T,","impl#[Error]downcast_ref()"] |
| serde | 5 | 8 | 8 | 10 | ["benchmark","export","json","quantity","util"] | [] | ["lib"] |
| serde_core | 5 | 10 | 33 | 35 | ["benchmark","export","json","quantity","util"] | [] | ["Serializer#serialize_none()","Serializer#Ok","Serializer#Error","Serializer","Serialize","Serializer#serialize_unit()","Serializer#serialize_i32()","impl#[Option<T>][Serialize]serialize()","SerializeStruct"] |
| num-traits | 4 | 8 | 11 | 11 | ["benchmark","export","quantity","util"] | [] | ["Zero","Zero#zero()","lib","ToPrimitive"] |
| serde_derive | 4 | 29 | 33 | 35 | ["benchmark","export","json","util"] | [] | ["serde:","Serialize:"] |
| colored | 3 | 7 | 24 | 32 | ["benchmark","src","output"] | [] | ["impl#[&str][Colorize]bold()","impl#[ColoredString][Colorize]bold()","Colorize#yellow()","Colorize#white()","Colorize#green()","lib","control","Colorize#red()","set_override"] |
| insta | 3 | 7 | 18 | 51 | ["benchmark","export","tests"] | [] | ["assert_yaml_snapshot!","lib","assert_snapshot!","impl#[Settings]clone_current()","impl#[Settings]bind_to_scope()","impl#[Settings]add_filter()","Settings"] |
| rust_decimal | 3 | 7 | 19 | 54 | ["src","parameter","util"] | [] | ["impl#[Decimal][FromStr]from_str()","Decimal","lib","Error","impl#[Decimal][From<i32>]from()","[Decimal]ZERO","prelude","impl#[Decimal][ToPrimitive]to_u64()","impl#[Decimal][Display]fmt()"] |
| serde_json | 3 | 4 | 13 | 24 | ["src","export","tests"] | [] | ["to_value","impl#[Value][Index<I>]index()","impl#[Value]as_array()","lib","to_vec_pretty","impl#[Value]as_str()","Value","from_slice"] |
| approx | 2 | 3 | 6 | 14 | ["src","quantity"] | [] | ["assert_relative_eq!","lib"] |
| clap | 2 | 5 | 5 | 8 | ["src","export"] | [] | ["lib"] |
| clap_builder | 2 | 11 | 81 | 429 | ["src","export"] | [] | ["ArgMatches","impl#[ArgMatches]get_many()","impl#[ArgMatches]get_flag()","impl#[ArgMatches]get_one()","ValuesRef","parser","crate_version!","value_parser!","impl#[RangedU64ValueParser<T>]range()"] |
| csv | 2 | 4 | 19 | 23 | ["export","tests"] | [] | ["WriterBuilder","lib","impl#[WriterBuilder]from_writer()","impl#[WriterBuilder]new()","impl#[Writer<W>]into_inner()","impl#[Writer<W>]write_record()","impl#[StringRecord][Index<usize>]index()","impl#[StringRecordsIter<'r,","impl#[Reader<R>]records()"] |
| indicatif | 2 | 7 | 36 | 44 | ["benchmark","output"] | [] | ["impl#[ProgressBar]set_message()","impl#[ProgressBar]set_length()","impl#[ProgressBar]inc()","impl#[ProgressBar]finish_and_clear()","impl#[ProgressStyle]tick_chars()","impl#[ProgressStyle]template()","impl#[ProgressStyle]default_spinner()","impl#[ProgressStyle]default_bar()","ProgressStyle"] |
| anstyle | 1 | 1 | 7 | 23 | ["src"] | [] | ["impl#[Style]effects()","[Effects]BOLD","Effects","impl#[AnsiColor]on_default()","AnsiColor#Green","AnsiColor#Cyan","AnsiColor"] |
| assert_cmd | 1 | 3 | 24 | 401 | ["tests"] | [] | ["impl#[Command]assert()","impl#[Command]arg()","Command","impl#[Assert]success()","lib","cargo_bin!","impl#[Command]from_std()","cargo","impl#[Command]current_dir()"] |
| humantime | 1 | 1 | 2 | 2 | ["json"] | [] | ["format_rfc3339_seconds","lib"] |
| insta-cmd | 1 | 1 | 2 | 13 | ["tests"] | [] | ["assert_cmd_snapshot!","lib"] |
| libc | 1 | 2 | 10 | 13 | ["timer"] | [] | ["wait4","tv_usec","tv_sec","timeval","ru_utime","ru_stime","ru_maxrss","lib","pid_t"] |
| nix | 1 | 1 | 5 | 7 | ["timer"] | [] | ["splice","impl#[SpliceFFlags]empty()","SpliceFFlags","fcntl","lib"] |
| perf-event-open-sys | 1 | 1 | 20 | 31 | ["timer"] | [] | ["perf_event_open","type_","size","config","perf_event_attr","impl#[perf_event_attr]set_inherit()","impl#[perf_event_attr]set_exclude_kernel()","impl#[perf_event_attr]set_exclude_hv()","impl#[perf_event_attr]set_enable_on_exec()"] |
| platform-info | 1 | 1 | 7 | 8 | ["json"] | [] | ["impl#[PlatformInfo][UNameAPI]sysname()","impl#[PlatformInfo][UNameAPI]machine()","impl#[PlatformInfo][PlatformInfoAPI]new()","PlatformInfo","UNameAPI","PlatformInfoAPI","lib"] |
| predicates | 1 | 1 | 11 | 172 | ["tests"] | [] | ["is_match","is_empty","impl#[ContainsPredicate]count()","contains","str","predicate","prelude","PredicateBooleanExt#or()","PredicateBooleanExt#not()"] |
| rand | 1 | 1 | 2 | 2 | ["util"] | [] | ["random_range","lib"] |
| shell-words | 1 | 6 | 12 | 12 | ["src"] | [] | ["split","lib","join","quote","ParseError"] |
| tempfile | 1 | 2 | 7 | 36 | ["tests"] | [] | ["tempdir","impl#[TempDir]path()","TempDir","lib"] |
| terminal_size | 1 | 1 | 3 | 4 | ["output"] | [] | ["terminal_size","Width","lib"] |
| thiserror | 1 | 1 | 1 | 1 | ["src"] | [] | ["lib"] |
| thiserror-impl | 1 | 20 | 22 | 23 | ["src"] | [] | ["error:","Error:"] |

### 5.2 Most Spread External Artifacts

External artifacts referenced from the highest number of distinct internal artifacts. High spread is a candidate for an Anti-Corruption Layer.

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| std | 1 | 10 | 68 | 565 |
| core | 1 | 10 | 199 | 2421 |
| alloc | 1 | 10 | 134 | 853 |
| uom | 1 | 6 | 52 | 798 |
| anyhow | 1 | 5 | 55 | 123 |
| serde_core | 1 | 5 | 10 | 35 |
| serde | 1 | 5 | 8 | 10 |
| serde_derive | 1 | 4 | 29 | 35 |
| num-traits | 1 | 4 | 8 | 11 |
| colored | 1 | 3 | 7 | 32 |
| insta | 1 | 3 | 7 | 51 |
| serde_json | 1 | 3 | 4 | 24 |
| rust_decimal | 1 | 3 | 7 | 54 |
| indicatif | 1 | 2 | 7 | 44 |
| clap_builder | 1 | 2 | 11 | 429 |
| clap | 1 | 2 | 5 | 8 |
| approx | 1 | 2 | 3 | 14 |
| csv | 1 | 2 | 4 | 23 |
| shell-words | 1 | 1 | 6 | 12 |
| thiserror-impl | 1 | 1 | 20 | 23 |
| thiserror | 1 | 1 | 1 | 1 |
| anstyle | 1 | 1 | 1 | 23 |
| platform-info | 1 | 1 | 1 | 8 |
| humantime | 1 | 1 | 1 | 2 |
| terminal_size | 1 | 1 | 1 | 4 |
| libc | 1 | 1 | 2 | 13 |
| nix | 1 | 1 | 1 | 7 |
| perf-event-open-sys | 1 | 1 | 1 | 31 |
| rand | 1 | 1 | 1 | 2 |
| tempfile | 1 | 1 | 2 | 36 |
| assert_cmd | 1 | 1 | 3 | 401 |
| predicates | 1 | 1 | 1 | 172 |
| insta-cmd | 1 | 1 | 1 | 13 |

#### 5.2.1 Most Spread External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| std | 1 | 10 | 68 | 565 |
| core | 1 | 10 | 199 | 2421 |
| alloc | 1 | 10 | 134 | 853 |
| uom | 1 | 6 | 52 | 798 |
| anyhow | 1 | 5 | 55 | 123 |
| serde_core | 1 | 5 | 10 | 35 |
| serde | 1 | 5 | 8 | 10 |
| serde_derive | 1 | 4 | 29 | 35 |
| num-traits | 1 | 4 | 8 | 11 |
| colored | 1 | 3 | 7 | 32 |
| insta | 1 | 3 | 7 | 51 |
| serde_json | 1 | 3 | 4 | 24 |
| rust_decimal | 1 | 3 | 7 | 54 |
| indicatif | 1 | 2 | 7 | 44 |
| clap_builder | 1 | 2 | 11 | 429 |
| clap | 1 | 2 | 5 | 8 |
| approx | 1 | 2 | 3 | 14 |
| csv | 1 | 2 | 4 | 23 |
| shell-words | 1 | 1 | 6 | 12 |
| thiserror-impl | 1 | 1 | 20 | 23 |
| thiserror | 1 | 1 | 1 | 1 |
| anstyle | 1 | 1 | 1 | 23 |
| platform-info | 1 | 1 | 1 | 8 |
| humantime | 1 | 1 | 1 | 2 |
| terminal_size | 1 | 1 | 1 | 4 |
| libc | 1 | 1 | 2 | 13 |
| nix | 1 | 1 | 1 | 7 |
| perf-event-open-sys | 1 | 1 | 1 | 31 |
| rand | 1 | 1 | 1 | 2 |
| tempfile | 1 | 1 | 2 | 36 |
| assert_cmd | 1 | 1 | 3 | 401 |
| predicates | 1 | 1 | 1 | 172 |
| insta-cmd | 1 | 1 | 1 | 13 |

#### 5.2.2 Most Spread External Artifacts - Normalized Names

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| std | 1 | 10 | 68 | 565 |
| core | 1 | 10 | 199 | 2421 |
| alloc | 1 | 10 | 134 | 853 |
| uom | 1 | 6 | 52 | 798 |
| anyhow | 1 | 5 | 55 | 123 |
| serde_core | 1 | 5 | 10 | 35 |
| serde | 1 | 5 | 8 | 10 |
| serde_derive | 1 | 4 | 29 | 35 |
| num-traits | 1 | 4 | 8 | 11 |
| colored | 1 | 3 | 7 | 32 |
| insta | 1 | 3 | 7 | 51 |
| serde_json | 1 | 3 | 4 | 24 |
| rust_decimal | 1 | 3 | 7 | 54 |
| indicatif | 1 | 2 | 7 | 44 |
| clap_builder | 1 | 2 | 11 | 429 |
| clap | 1 | 2 | 5 | 8 |
| approx | 1 | 2 | 3 | 14 |
| csv | 1 | 2 | 4 | 23 |
| shell-words | 1 | 1 | 6 | 12 |
| thiserror-impl | 1 | 1 | 20 | 23 |
| thiserror | 1 | 1 | 1 | 1 |
| anstyle | 1 | 1 | 1 | 23 |
| platform-info | 1 | 1 | 1 | 8 |
| humantime | 1 | 1 | 1 | 2 |
| terminal_size | 1 | 1 | 1 | 4 |
| libc | 1 | 1 | 2 | 13 |
| nix | 1 | 1 | 1 | 7 |
| perf-event-open-sys | 1 | 1 | 1 | 31 |
| rand | 1 | 1 | 1 | 2 |
| tempfile | 1 | 1 | 2 | 36 |
| assert_cmd | 1 | 1 | 3 | 401 |
| predicates | 1 | 1 | 1 | 172 |
| insta-cmd | 1 | 1 | 1 | 13 |

### 5.3 External Artifact Usage per Internal Artifact (Top)

Internal artifacts ranked by the rate of modules with external dependencies.

| internalArtifactName | artifactModules | numberOfModulesUsingExternal | numberOfExternalArtifacts | modulesUsingExternalRate |
| --- | --- | --- | --- | --- |
| hyperfine | 10 | 10 | 33 | 1.0 |

### 5.4 External Artifact Usage per Internal Module

Internal modules ranked by the number of distinct external artifacts they depend on.

| internalModuleName | internalArtifactName | numberOfExternalArtifacts | numberOfExternalTypes | totalReferenceCount |
| --- | --- | --- | --- | --- |
| src | hyperfine | 15 | 326 | 2070 |
| export | hyperfine | 14 | 120 | 1075 |
| benchmark | hyperfine | 12 | 151 | 668 |
| tests | hyperfine | 10 | 126 | 1095 |
| util | hyperfine | 9 | 51 | 73 |
| json | hyperfine | 8 | 36 | 57 |
| output | hyperfine | 8 | 106 | 308 |
| quantity | hyperfine | 8 | 98 | 422 |
| timer | hyperfine | 8 | 125 | 262 |
| parameter | hyperfine | 4 | 71 | 248 |

### 5.5 SCIP Charts


![Scip_Top_external_artifacts_by_symbols_above_threshold](./Scip_Top_external_artifacts_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_by_symbols_others_drilldown](./Scip_Top_external_artifacts_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_by_modules_above_threshold](./Scip_Top_external_artifacts_by_modules_above_threshold.svg)

![Scip_Most_spread_artifacts_by_symbols_above_threshold](./Scip_Most_spread_artifacts_by_symbols_above_threshold.svg)

![Scip_Most_spread_artifacts_by_modules_above_threshold](./Scip_Most_spread_artifacts_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_symbols_above_threshold](./Scip_Top_external_artifacts_excluding_tests_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_symbols_others_drilldown](./Scip_Top_external_artifacts_excluding_tests_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_excluding_tests_by_modules_above_threshold](./Scip_Top_external_artifacts_excluding_tests_by_modules_above_threshold.svg)

![Scip_Most_spread_artifacts_excluding_tests_by_symbols_above_threshold](./Scip_Most_spread_artifacts_excluding_tests_by_symbols_above_threshold.svg)

![Scip_Most_spread_artifacts_excluding_tests_by_modules_above_threshold](./Scip_Most_spread_artifacts_excluding_tests_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_normalized_by_symbols_above_threshold](./Scip_Top_external_artifacts_normalized_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_normalized_by_symbols_others_drilldown](./Scip_Top_external_artifacts_normalized_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_normalized_by_modules_above_threshold](./Scip_Top_external_artifacts_normalized_by_modules_above_threshold.svg)

![Scip_Most_spread_artifacts_normalized_by_symbols_above_threshold](./Scip_Most_spread_artifacts_normalized_by_symbols_above_threshold.svg)

![Scip_Most_spread_artifacts_normalized_by_modules_above_threshold](./Scip_Most_spread_artifacts_normalized_by_modules_above_threshold.svg)

![Scip_External_artifact_usage_per_artifact_stacked](./Scip_External_artifact_usage_per_artifact_stacked.svg)

![Scip_External_artifact_usage_max_internal_modules_percent](./Scip_External_artifact_usage_max_internal_modules_percent.svg)

---

## 6. Glossary

| Term | Definition |
|------|-----------|
| **Second-level package** | First two dot-separated segments of a package name (e.g. `org.springframework`). Used to group variant packages under one framework name. |
| **numberOfExternalCallerTypes** | Count of *internal Java types* that directly reference the external package. |
| **numberOfExternalCallerPackages** | Count of *internal Java packages* containing at least one type referencing the external package. |
| **numberOfExternalCallerElements** | Count of *internal TypeScript elements* that import from the external module. |
| **numberOfExternalCallerModules** | Count of *internal TypeScript modules* that import from the external module. |
| **sumNumberOfTypes / sumNumberOfPackages** | Sum across all artifacts of internal types/packages dependent on the external package. Measures total spread. |
| **sumNumberOfUsedExternalDeclarations** | Total distinct external declarations imported from the module across all internal modules. |
| **packagesCallingExternalRate** | Ratio of internal packages with external references to total artifact packages. |
| **typesCallingExternalRate** | Ratio of internal types with external references to total artifact types. |
| **Anti-Corruption Layer (ACL)** | Isolates the internal domain from external library APIs by wrapping them behind an internal interface. |
| **Façade** | Simplified interface hiding external library complexity. Useful when many internal modules call the same external package. |
| **Hexagonal Architecture** | Ports & Adapters style that pushes all external dependencies to the outer ring, preventing them from leaking into the core domain. |
