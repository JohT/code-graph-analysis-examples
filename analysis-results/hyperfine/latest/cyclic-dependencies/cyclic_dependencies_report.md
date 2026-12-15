---
title: "Cyclic Dependencies Report"
generated: "2026-12-07"
model_version: "v6.0.4"
dataset: "hyperfine-2.0.0"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# ♻️ Cyclic Dependencies Report

## 1. Executive Overview

Analyzes **cyclic dependencies**: mutual cycles between Java packages, artifacts, and TypeScript modules.

**Cycle group**: Set of code units that depend on each other (A → B → A, directly or transitively). Prevents modular decomposition.

**Key metric**: `forwardToBackwardBalance` = ratio of forward to backward dependencies. Near 1.0 = easy fix (few backward deps to remove); near 0.0 = hard (many backward deps). Backward dependencies are removal candidates.

**Priority**: Rows sorted by `forwardToBackwardBalance` descending — highest priority first.

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Java Cyclic Dependencies](#2-java-cyclic-dependencies)
1. [TypeScript Cyclic Dependencies](#3-typescript-cyclic-dependencies)
1. [SCIP Semantic Index Cyclic Dependencies](#4-scip-semantic-index-cyclic-dependencies)
1. [Glossary](#5-glossary)

---

## 2. Java Cyclic Dependencies

### 2.1 Java Package Cyclic Dependencies (Overview)

`numberForward`: dependencies in cycle majority direction. `numberBackward`: against majority (removal candidates).

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.2 Java Package Cyclic Dependencies (Breakdown)

Individual dependency pairs per cycle group: concrete types involved.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.3 Java Package Cyclic Dependencies (Backward Only)

Backward dependencies only — primary candidates for removal/reversal to break cycles.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.4 Java Artifact Cyclic Dependencies

Artifact (JAR) level cycles — coarsest and most critical abstraction.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.5 Java Package Cyclic Dependencies (Graph Visualizations)

Top cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by package. [Source GraphViz files](./graphviz/) available for editing.



### 2.6 Java Package Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).



---

## 3. TypeScript Cyclic Dependencies

### 3.1 TypeScript Module Cyclic Dependencies (Overview)

TypeScript module cycles. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.2 TypeScript Module Cyclic Dependencies (Breakdown)

Individual TypeScript module dependency pairs per cycle group.

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.3 TypeScript Module Cyclic Dependencies (Backward Only)

Backward TypeScript dependencies — highest-value cycle breakers.

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.4 TypeScript Module Cyclic Dependencies (Graph Visualizations)

Top TypeScript cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module.



---

## 4. SCIP Semantic Index Cyclic Dependencies

### 4.1 SCIP Module Cyclic Dependencies (Overview)

SCIP Semantic Index module cycles. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

| projectName | moduleName | dependentProjectName | dependentModuleName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | true | 0.9444444444444444 | 35 | 1 | ["print->impl#[Metric]label()","impl#[Warnings][Display]fmt()->impl#[MetricSelection]display_unit()","print->impl#[MetricSelection]display_unit()","print->impl#[Unit]format_value()","warnings->metric","report->metric","Warnings#InitialRunOutlier->MetricSelection","warnings->MetricSelection","print->MetricSelection"] | ["crate->output"] |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src | true | 0.9090909090909091 | 84 | 4 | ["MarkupExporter#table_results()->impl#[Metric]label()","impl#[T][Exporter]serialize()->impl#[MetricSelection]display_unit()","MarkupExporter#table_results()->impl#[Unit]format_value()","tests->metric","markup->metric","json->metric","csv->metric","export->metric","impl#[JsonExporter][Exporter]serialize()->[Metric]ALL"] | ["run->impl#[ExportManager]from_cli_arguments()","run->ExportManager","crate->ExportManager","crate->export"] |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/benchmark | false | 0.8787878787878788 | 124 | 8 | ["test_markup_export_manual_s->display_name","test_markup_export_manual_ms->display_name","test_markup_export_auto_s->display_name","test_markup_export_auto_ms->display_name","MarkupExporter#table_results()->display_name","test_csv->display_name","test_markup_export_manual_s->Measurements","test_markup_export_manual_ms->Measurements","test_markup_export_auto_s->Measurements"] | ["generate_results->impl#[ExportManager]from_cli_arguments()","impl#[Scheduler<'a>]new()->ExportManager","generate_results->ExportManager","export_manager->ExportManager","scheduler->ExportManager","scheduler->export","impl#[Scheduler<'a>]run_benchmarks()->impl#[ExportManager]write_results()","impl#[Scheduler<'a>]final_export()->impl#[ExportManager]write_results()"] |
| hyperfine-2.0.0 | src/timer | hyperfine-2.0.0 | src/benchmark | false | 0.7391304347826086 | 20 | 3 | ["impl#[CounterGroup]read()->HardwareCounters","linux_counters->HardwareCounters","execute_and_measure->memory_peak_resident","execute_and_measure->time_system","execute_and_measure->exit_status","execute_and_measure->time_cpu","impl#[CounterGroup]read()->branch_misses","impl#[CounterGroup]read()->instructions","execute_and_measure->hardware_counters"] | ["run_command_and_measure_common->execute_and_measure","executor->execute_and_measure","executor->timer"] |
| hyperfine-2.0.0 | src/benchmark | hyperfine-2.0.0 | src | true | 0.6372549019607843 | 167 | 37 | ["impl#[ShellExecutor<'_>][Executor]run_command_and_measure()->Shell#Default","run_command_and_measure_common->impl#[CommandOutputPolicy]get_stdout_stderr()","impl#[Benchmark<'a>]run()->impl#[MetricSelection]display_unit()","impl#[Benchmark<'a>]validate_measurement()->skip_unavailable_metrics","impl#[Benchmark<'a>]run()->skip_unavailable_metrics","generate_results->impl#[Options]validate_against_command_list()","impl#[Benchmark<'a>]validate_measurement()->impl#[Command<'a>]get_command_line()","impl#[Benchmark<'a>]run()->impl#[Command<'a>]get_command_line()","impl#[ShellExecutor<'_>][Executor]run_command_and_measure()->impl#[Command<'a>]get_command_line()"] | ["summaries_require_complete_samples->Measurements","cpu_time_statistics_use_per_run_totals->Measurements","impl#[Metric]summarize()->Measurements","metric->Measurements","summaries_require_complete_samples->memory_peak_resident","impl#[Metric]value()->memory_peak_resident","run->impl#[Scheduler<'a>]new()","crate->scheduler","cpu_time_statistics_use_per_run_totals->time_system","impl#[Metric]value()->time_system","summaries_require_complete_samples->measurements","impl#[Metric]summarize()->measurements","cpu_time_statistics_use_per_run_totals->time_cpu","impl#[Metric]value()->time_cpu","impl#[Metric]value()->branch_misses","impl#[Metric]value()->instructions","impl#[Metric]value()->hardware_counters","cpu_time_statistics_use_per_run_totals->time_user","impl#[Metric]value()->time_user","impl#[Metric]value()->cache_references","run->impl#[Scheduler<'a>]run_benchmarks()","impl#[Metric]value()->time_wall_clock","run->impl#[Scheduler<'a>]final_export()","impl#[Metric]value()->cache_misses","impl#[Metric]value()->cpu_cycles","summaries_require_complete_samples->impl#[Measurements]new()","cpu_time_statistics_use_per_run_totals->impl#[Measurements]new()","metric->measurement","metric->benchmark","crate->benchmark","summaries_require_complete_samples->impl#[Measurements]push()","run->Scheduler","crate->Scheduler","summaries_require_complete_samples->Measurement","cpu_time_statistics_use_per_run_totals->Measurement","impl#[Metric]value()->Measurement","metric->Measurement"] |
| hyperfine-2.0.0 | src/timer | hyperfine-2.0.0 | src | true | 0.6 | 4 | 1 | ["wall_clock_timer->crate","unix_timer->crate","linux_counters->crate","timer->crate"] | ["crate->timer"] |
| hyperfine-2.0.0 | src/benchmark | hyperfine-2.0.0 | src/output | false | 0.4146341463414634 | 29 | 12 | ["impl#[Benchmark<'a>]run()->report","benchmark->report","impl#[Benchmark<'a>]run()->print","impl#[Benchmark<'a>]run()->OutlierWarningOptions","benchmark->OutlierWarningOptions","impl#[Benchmark<'a>]run()->prepare_in_use","impl#[Benchmark<'a>]run()->Warnings#InitialRunOutlier","impl#[Benchmark<'a>]run()->console_writeln!","benchmark->console_writeln!"] | ["print->Measurements","report->Measurements","report->benchmark_result","print->impl#[Measurements]len()","impl#[Warnings][Display]fmt()->MIN_EXECUTION_TIME","warnings->MIN_EXECUTION_TIME","print->measurements","print->BenchmarkResult","report->BenchmarkResult","report->measurement","warnings->benchmark","report->benchmark"] |
| hyperfine-2.0.0 | src | hyperfine-2.0.0 | src/parameter | true | 0.4857142857142857 | 26 | 9 | ["crate->parameter","command->parameter","impl#[Commands<'a>]build_parameter_scan_commands()->ParameterValue#Numeric","test_get_parameterized_command_name->ParameterValue","test_get_command_line_nonoverlapping->ParameterValue","test_build_commands_cross_product->ParameterValue","impl#[Commands<'a>]build_parameter_scan_commands()->ParameterValue","impl#[Commands<'a>]build_from_cli_arguments()->ParameterValue","impl#[Command<'a>]get_unused_parameters()->ParameterValue"] | ["impl#[RangeStep<T>]new()->ParameterScanError#NegativeStep","impl#[RangeStep<T>]new()->ParameterScanError#TooLarge","range_step->error","impl#[RangeStep<T>]new()->ParameterScanError","range_step->ParameterScanError","impl#[RangeStep<T>]new()->ParameterScanError#EmptyRange","range_step->crate","parameter->crate","impl#[RangeStep<T>]new()->ParameterScanError#ZeroStep"] |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/export/json | true | 0.3333333333333333 | 4 | 2 | ["JsonExporter->Metadata","metadata->Metadata","json->Metadata","json->metadata"] | ["Platform->json","Metadata->json"] |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_for_SCIP_Module.csv)

### 4.2 SCIP Module Cyclic Dependencies (Breakdown)

Individual SCIP module dependency pairs per cycle group.

| projectName | moduleName | dependentProjectName | dependentModuleName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | output<-crate | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | print->impl#[Metric]label() | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | impl#[Warnings][Display]fmt()->impl#[MetricSelection]display_unit() | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | print->impl#[MetricSelection]display_unit() | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | print->impl#[Unit]format_value() | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | warnings->metric | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | report->metric | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | Warnings#InitialRunOutlier->MetricSelection | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | warnings->MetricSelection | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | print->MetricSelection | true | 0.9444444444444444 | 35 | 1 |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_Breakdown_for_SCIP_Module.csv)

### 4.3 SCIP Module Cyclic Dependencies (Backward Only)

Backward SCIP module dependencies — highest-value cycle breakers.

| projectName | moduleName | dependentProjectName | dependentModuleName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hyperfine-2.0.0 | src/output | hyperfine-2.0.0 | src | output<-crate | true | 0.9444444444444444 | 35 | 1 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src | impl#[ExportManager]from_cli_arguments()<-run | true | 0.9090909090909091 | 84 | 4 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src | ExportManager<-run | true | 0.9090909090909091 | 84 | 4 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src | ExportManager<-crate | true | 0.9090909090909091 | 84 | 4 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src | export<-crate | true | 0.9090909090909091 | 84 | 4 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/benchmark | impl#[ExportManager]from_cli_arguments()<-generate_results | false | 0.8787878787878788 | 124 | 8 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/benchmark | ExportManager<-impl#[Scheduler<'a>]new() | false | 0.8787878787878788 | 124 | 8 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/benchmark | ExportManager<-generate_results | false | 0.8787878787878788 | 124 | 8 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/benchmark | ExportManager<-export_manager | false | 0.8787878787878788 | 124 | 8 |
| hyperfine-2.0.0 | src/export | hyperfine-2.0.0 | src/benchmark | ExportManager<-scheduler | false | 0.8787878787878788 | 124 | 8 |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_Breakdown_Backward_Only_for_SCIP_Module.csv)

### 4.4 SCIP Module Cyclic Dependencies (Graph Visualizations)

Top SCIP module cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module. [Source GraphViz files](./graphviz/) available for editing.

#### Graph Visualizations

##### Cycle 1: `src/output` ↔ `src`

![Cycle 1](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies1.svg)

##### Cycle 2: `src/export` ↔ `src`

![Cycle 2](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies2.svg)

##### Cycle 3: `src/export` ↔ `src/benchmark`

![Cycle 3](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies3.svg)

##### Cycle 4: `src/timer` ↔ `src/benchmark`

![Cycle 4](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies4.svg)

##### Cycle 5: `src/benchmark` ↔ `src`

![Cycle 5](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies5.svg)


### 4.5 SCIP Module Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).

#### Minimum Feedback Arc Set Analysis

Identify edge removals (feedback arc set) to break cycles with minimal edge count.

##### Top 5 Strongly Connected Components

| Component | Size | Classification | Total Edges | Feedback Arcs | Pattern |
|-----------|------|-----------------|-------------|---------------|----------|
| Cycle group src | 7 | Complex | 20 | 9 | Hub Module |

##### Adjacency Matrix Heatmaps

![Minimum_Feedback_Arc_Set_Heatmap_1_SCC_0.svg](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_1_SCC_0.svg)

##### Component Graphs

![Minimum_Feedback_Arc_Set_1_SCC_0](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_1_SCC_0.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_1_SCC_0.gv)


### 4.6 SCIP Directory Cyclic Dependencies (Overview)

SCIP Semantic Index directory cycles — cyclic dependencies between directories and their contained files. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

| directoryName | dependentDirectoryName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- |
| src/export | src/benchmark | false | 0.8461538461538461 | 12 | 1 | ["csv.rs->measurement.rs","csv.rs->mod.rs","csv.rs->benchmark_result.rs","json.rs->benchmark_result.rs","json.rs->mod.rs","markup.rs->mod.rs","markup.rs->benchmark_result.rs","mod.rs->benchmark_result.rs","mod.rs->mod.rs"] | ["mod.rs<-scheduler.rs"] |
| src/export | src | true | 0.8571428571428571 | 13 | 1 | ["asciidoc.rs->main.rs","csv.rs->main.rs","csv.rs->metric.rs","json.rs->main.rs","json.rs->metric.rs","markdown.rs->main.rs","markup.rs->main.rs","markup.rs->metric.rs","mod.rs->metric.rs"] | ["mod.rs<-main.rs"] |
| src/output | src | true | 0.75 | 7 | 1 | ["mod.rs->main.rs","progress_bar.rs->main.rs","progress_bar.rs->options.rs","report.rs->main.rs","report.rs->metric.rs","warnings.rs->metric.rs","warnings.rs->main.rs"] | ["mod.rs<-main.rs"] |
| src/timer | src/benchmark | false | 0.6 | 4 | 1 | ["linux_counters.rs->mod.rs","linux_counters.rs->measurement.rs","mod.rs->measurement.rs","mod.rs->mod.rs"] | ["mod.rs<-executor.rs"] |
| src/benchmark | src | true | 0.6 | 16 | 4 | ["benchmark_result.rs->main.rs","executor.rs->main.rs","executor.rs->options.rs","executor.rs->command.rs","measurement.rs->metric.rs","measurement.rs->main.rs","measurement.rs->outlier_detection.rs","mod.rs->options.rs","mod.rs->command.rs"] | ["scheduler.rs<-main.rs","mod.rs<-main.rs","measurement.rs<-metric.rs","mod.rs<-metric.rs"] |
| src/timer | src | true | 0.6 | 4 | 1 | ["linux_counters.rs->main.rs","mod.rs->main.rs","unix_timer.rs->main.rs","wall_clock_timer.rs->main.rs"] | ["mod.rs<-main.rs"] |
| src/benchmark | src/output | false | 0.2 | 6 | 4 | ["executor.rs->progress_bar.rs","executor.rs->mod.rs","mod.rs->warnings.rs","mod.rs->mod.rs","mod.rs->report.rs","mod.rs->progress_bar.rs"] | ["benchmark_result.rs<-report.rs","measurement.rs<-report.rs","mod.rs<-report.rs","mod.rs<-warnings.rs"] |
| src | src/parameter | true | 0.14285714285714285 | 4 | 3 | ["command.rs->mod.rs","command.rs->tokenize.rs","command.rs->range_step.rs","main.rs->mod.rs"] | ["main.rs<-mod.rs","main.rs<-range_step.rs","error.rs<-range_step.rs"] |
| src/export/json | src/export | true | 0 | 1 | 1 | ["metadata.rs->json.rs"] | ["metadata.rs<-json.rs"] |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_for_SCIP_Directory.csv)

### 4.7 SCIP Directory Cyclic Dependencies (Breakdown)

Individual SCIP directory dependency pairs per cycle group: concrete files involved.

| directoryName | dependentDirectoryName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- |
| src/export | src/benchmark | mod.rs<-scheduler.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | csv.rs->measurement.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | csv.rs->mod.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | csv.rs->benchmark_result.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | json.rs->benchmark_result.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | json.rs->mod.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | markup.rs->mod.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | markup.rs->benchmark_result.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | mod.rs->benchmark_result.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src/benchmark | mod.rs->mod.rs | false | 0.8461538461538461 | 12 | 1 |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_Breakdown_for_SCIP_Directory.csv)

### 4.8 SCIP Directory Cyclic Dependencies (Backward Only)

Backward SCIP directory dependencies — highest-value cycle breakers. Removal targets to untangle directory-level cycles.

| directoryName | dependentDirectoryName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- |
| src/export | src/benchmark | mod.rs<-scheduler.rs | false | 0.8461538461538461 | 12 | 1 |
| src/export | src | mod.rs<-main.rs | true | 0.8571428571428571 | 13 | 1 |
| src/output | src | mod.rs<-main.rs | true | 0.75 | 7 | 1 |
| src/timer | src/benchmark | mod.rs<-executor.rs | false | 0.6 | 4 | 1 |
| src/benchmark | src | scheduler.rs<-main.rs | true | 0.6 | 16 | 4 |
| src/benchmark | src | mod.rs<-main.rs | true | 0.6 | 16 | 4 |
| src/benchmark | src | measurement.rs<-metric.rs | true | 0.6 | 16 | 4 |
| src/benchmark | src | mod.rs<-metric.rs | true | 0.6 | 16 | 4 |
| src/timer | src | mod.rs<-main.rs | true | 0.6 | 4 | 1 |
| src/benchmark | src/output | benchmark_result.rs<-report.rs | false | 0.2 | 6 | 4 |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_Breakdown_Backward_Only_for_SCIP_Directory.csv)

### 4.9 SCIP Directory Cyclic Dependencies (Graph Visualizations)

Top SCIP directory cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by directory.

#### Graph Visualizations

##### Cycle 1: `src/export` ↔ `src/benchmark`

![Cycle 1](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies1.svg)

##### Cycle 2: `src/export` ↔ `src`

![Cycle 2](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies2.svg)

##### Cycle 3: `src/output` ↔ `src`

![Cycle 3](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies3.svg)

##### Cycle 4: `src/timer` ↔ `src/benchmark`

![Cycle 4](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies4.svg)

##### Cycle 5: `src/benchmark` ↔ `src`

![Cycle 5](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies5.svg)


### 4.10 SCIP Artifact Cyclic Dependencies

SCIP artifact-level cycles — coarsest and most critical abstraction.

⚠️ _No data available — no SCIP Semantic Index data detected._

---

## 5. Glossary

| Term | Definition |
|------|-----------|
| **cycle group** | Set of code units that mutually depend on each other (directly or transitively). |
| **forwardToBackwardBalance** | Ratio of forward:backward dependencies. ~1.0 = easy fix; ~0.0 = hard. |
| **numberForward** | Forward dependencies in cycle majority direction. |
| **numberBackward** | Backward dependencies — removal candidates. |
| **forward dependency** | Dependency in cycle group majority direction. |
| **backward dependency** | Dependency against majority flow — highest-value removal candidate. |
| **SCIP module** | Directory-level code unit in a SCIP Semantic Index (`SemanticCodeIndexModule`). Equivalent to a Java package. |
| **SCIP directory** | File-level grouping within a SCIP Semantic Index based on file system paths (`SemanticCodeIndexInternalFile` with `directory` property). |
| **SCIP artifact** | Package-level code unit in a SCIP Semantic Index (`SemanticCodeIndexArtifact`). Equivalent to a Java artifact (JAR). |
| **Minimum Feedback Arc Set (MFAS)** | Minimal edge set whose removal breaks all cycles. Blue edges = DAG (keep). Red edges = feedback arcs (remove). |
| **DAG edge** | Edge in acyclic subgraph (direction preserved after cycle-breaking). |
| **feedback arc** | Edge whose removal contributes to cycle-breaking; identifies problematic reverse dependencies. |
