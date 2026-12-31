---
title: "Cyclic Dependencies Report"
generated: "2026-12-31"
model_version: "v6.1.0"
dataset: "AxonFramework-5.4.3"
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

| artifactName | packageName | dependentArtifactName | dependentPackageName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | false | 0.9428571428571428 | 34 | 1 | ["EventBus->SubscribableEventSource","SimpleEventHandlingComponent->MessageStream","SimpleEventHandlingComponent->Message","SimpleEventHandlingComponent->QualifiedName","SimpleEventHandlingComponent->MessageStream$Empty","SimpleEventHandlingComponent->MessageType","NoHandlerForEventException->QualifiedName","GenericEventMessage->GenericMessage","GenericEventMessage->MessageType"] | ["SubscribableEventSource->EventMessage"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | false | 0.9310344827586207 | 28 | 1 | ["EventAppenderParameterResolverFactory->ParameterResolver","EventAppenderParameterResolverFactory->ParameterResolverFactory","EventAppenderParameterResolverFactory$1->ParameterResolver","MethodSequencingPolicyEventHandlerDefinition$SequencingPolicyEventMessageHandlingMember->MessageHandlingMember","MethodSequencingPolicyEventHandlerDefinition$SequencingPolicyEventMessageHandlingMember->WrappedMessageHandlingMember","MethodSequencingPolicyEventHandlerDefinition$SequencingPolicyEventMessageHandlingMember->UnsupportedHandlerException","AnnotatedEventHandlingComponent->MessageHandlingMember","AnnotatedEventHandlingComponent->AnnotatedHandlerInspector","AnnotatedEventHandlingComponent->HandlerDefinition"] | ["HandlerTypeResolver->EventHandler"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | true | 0.9591836734693877 | 48 | 1 | ["Message->Message","DefaultParameterResolverFactory$MessageParameterResolver->Message","MultiHandlerDefinition->MessageStream","AnnotationMessageTypeResolver$1->MessageType","MethodInvokingMessageHandlingMember->MessageStream$Empty","MethodInvokingMessageHandlingMember->DelayedMessageStream","MethodInvokingMessageHandlingMember->MessageStream","MethodInvokingMessageHandlingMember->Message","MessageHandlingMember->MessageStream"] | ["SimpleHandlerAttributes->HandlerAttributes"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.commandhandling.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | false | 0.875 | 15 | 1 | ["CommandDispatcherParameterResolverFactory$1->ParameterResolver","AnnotatedCommandHandlingComponent->ParameterResolverFactory","AnnotatedCommandHandlingComponent->HandlerDefinition","AnnotatedCommandHandlingComponent->MessageHandlingMember","AnnotatedCommandHandlingComponent->AnnotatedHandlerInspector","CommandDispatcherParameterResolverFactory->ParameterResolverFactory","CommandDispatcherParameterResolverFactory->ParameterResolver","CommandHandlingMember->MessageHandlingMember","MethodCommandHandlerDefinition$MethodCommandHandlingMember->WrappedMessageHandlingMember"] | ["HandlerTypeResolver->CommandHandler"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.queryhandling.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | false | 0.8571428571428571 | 13 | 1 | ["QueryHandlingMember->MessageHandlingMember","Query->Message","MethodQueryHandlerDefinition->MessageHandlingMember","MethodQueryHandlerDefinition->HandlerEnhancerDefinition","MethodQueryHandlerDefinition$MethodQueryHandlingMember->WrappedMessageHandlingMember","MethodQueryHandlerDefinition$MethodQueryHandlingMember->UnsupportedHandlerException","MethodQueryHandlerDefinition$MethodQueryHandlingMember->MessageHandlingMember","QueryHandler->MessageHandler","AnnotatedQueryHandlingComponent->HandlerDefinition"] | ["HandlerTypeResolver->QueryHandler"] |
| axon-modelling-5.4.3.jar | org.axonframework.modelling.annotation | axon-modelling-5.4.3.jar | org.axonframework.modelling | true | 0.8461538461538461 | 12 | 1 | ["EntityIdResolverDefinition->EntityIdResolver","AnnotationBasedEntityEvolvingComponent->EntityEvolvingComponent","AnnotationBasedEntityEvolvingComponent->StateEvolvingException","AnnotationBasedEntityIdResolverDefinition->EntityIdResolver","InjectEntityParameterResolverFactory->PropertyBasedEntityIdResolver","InjectEntityParameterResolverFactory->EntityIdResolver","InjectEntity->EntityIdResolver","AnnotationBasedEntityIdResolver->EntityIdResolver","AnnotationBasedEntityIdResolver->EntityIdResolutionException"] | ["PropertyBasedEntityIdResolver->TargetEntityIdMemberMismatchException"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.unitofwork.transaction | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.unitofwork | true | 0.7142857142857143 | 6 | 1 | ["TransactionalExecutorProvider->ProcessingContext","TransactionManager->ProcessingLifecycle$Phase","TransactionManager->ProcessingContext","TransactionManager->ProcessingLifecycle","TransactionManager->ProcessingLifecycle$ErrorHandler","TransactionalExecutorProvider$1->ProcessingContext"] | ["TransactionalUnitOfWorkFactory->TransactionManager"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.configuration | false | 0.6666666666666666 | 15 | 3 | ["PooledStreamingEventProcessorsConfigurer->EventProcessorModule$CustomizationPhase","PooledStreamingEventProcessorsConfigurer->EventHandlingComponentsConfigurer$CompletePhase","PooledStreamingEventProcessorsConfigurer->EventProcessingConfigurer","PooledStreamingEventProcessorsConfigurer->EventProcessorModule$EventHandlingPhase","PooledStreamingEventProcessorsConfigurer->EventHandlingComponentsConfigurer$RequiredComponentPhase","PooledStreamingEventProcessorsConfigurer->EventProcessorModule","PooledStreamingEventProcessorModule->EventProcessorModule","PooledStreamingEventProcessorModule->DefaultEventHandlingComponentsConfigurer","PooledStreamingEventProcessorModule->EventProcessorConfiguration"] | ["EventProcessingConfigurer->PooledStreamingEventProcessorsConfigurer","EventProcessorModule->PooledStreamingEventProcessorConfiguration","EventProcessorModule->PooledStreamingEventProcessorModule"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.subscribing | axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.configuration | false | 0.6666666666666666 | 15 | 3 | ["SubscribingEventProcessorModule->EventProcessorModule","SubscribingEventProcessorModule->EventHandlingComponentsConfigurer$RequiredComponentPhase","SubscribingEventProcessorModule->EventProcessorCustomization","SubscribingEventProcessorModule->EventProcessorModule$EventHandlingPhase","SubscribingEventProcessorModule->DefaultEventHandlingComponentsConfigurer","SubscribingEventProcessorModule->EventProcessorModule$CustomizationPhase","SubscribingEventProcessorModule->EventProcessorConfiguration","SubscribingEventProcessorModule->EventHandlingComponentsConfigurer$CompletePhase","SubscribingEventProcessorConfiguration->EventProcessorConfiguration"] | ["EventProcessingConfigurer->SubscribingEventProcessorsConfigurer","EventProcessorModule->SubscribingEventProcessorModule","EventProcessorModule->SubscribingEventProcessorConfiguration"] |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.interception.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | false | 0.6190476190476191 | 17 | 4 | ["MessageHandlerInterceptor->MessageHandler","MessageInterceptingMember->MessageHandlingMember","ResultParameterResolverFactory->ParameterResolver","ResultParameterResolverFactory->ParameterResolverFactory","InterceptorChainParameterResolverFactory->ParameterResolverFactory","InterceptorChainParameterResolverFactory->ParameterResolver","MessageHandlerInterceptorDefinition$ResultHandlingInterceptorMember->MessageHandlingMember","MessageHandlerInterceptorDefinition$ResultHandlingInterceptorMember->WrappedMessageHandlingMember","ChainedMessageHandlerInterceptorMember->MessageHandlingMember"] | ["AnnotatedHandlerInspector->MessageHandlerInterceptorMemberChain","AnnotatedHandlerInspector->MessageInterceptingMember","AnnotatedHandlerInspector->ChainedMessageHandlerInterceptorMember","AnnotatedHandlerInspector->NoMoreInterceptors"] |

[Full data](./Java_Package/Cyclic_Dependencies.csv)

### 2.2 Java Package Cyclic Dependencies (Breakdown)

Individual dependency pairs per cycle group: concrete types involved.

| artifactName | packageName | dependentArtifactName | dependentPackageName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | EventMessage<-SubscribableEventSource | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | EventBus->SubscribableEventSource | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | SimpleEventHandlingComponent->MessageStream | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | SimpleEventHandlingComponent->Message | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | SimpleEventHandlingComponent->QualifiedName | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | SimpleEventHandlingComponent->MessageStream$Empty | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | SimpleEventHandlingComponent->MessageType | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | NoHandlerForEventException->QualifiedName | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | GenericEventMessage->GenericMessage | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | GenericEventMessage->MessageType | false | 0.9428571428571428 | 34 | 1 |

[Full data](./Java_Package/Cyclic_Dependencies_Breakdown.csv)

### 2.3 Java Package Cyclic Dependencies (Backward Only)

Backward dependencies only — primary candidates for removal/reversal to break cycles.

| artifactName | packageName | dependentArtifactName | dependentPackageName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | EventMessage<-SubscribableEventSource | false | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | EventHandler<-HandlerTypeResolver | false | 0.9310344827586207 | 28 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core | HandlerAttributes<-SimpleHandlerAttributes | true | 0.9591836734693877 | 48 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.commandhandling.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | CommandHandler<-HandlerTypeResolver | false | 0.875 | 15 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.queryhandling.annotation | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | QueryHandler<-HandlerTypeResolver | false | 0.8571428571428571 | 13 | 1 |
| axon-modelling-5.4.3.jar | org.axonframework.modelling.annotation | axon-modelling-5.4.3.jar | org.axonframework.modelling | TargetEntityIdMemberMismatchException<-PropertyBasedEntityIdResolver | true | 0.8461538461538461 | 12 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.unitofwork.transaction | axon-messaging-5.4.3.jar | org.axonframework.messaging.core.unitofwork | TransactionManager<-TransactionalUnitOfWorkFactory | true | 0.7142857142857143 | 6 | 1 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.configuration | PooledStreamingEventProcessorsConfigurer<-EventProcessingConfigurer | false | 0.6666666666666666 | 15 | 3 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.configuration | PooledStreamingEventProcessorConfiguration<-EventProcessorModule | false | 0.6666666666666666 | 15 | 3 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.configuration | PooledStreamingEventProcessorModule<-EventProcessorModule | false | 0.6666666666666666 | 15 | 3 |

[Full data](./Java_Package/Cyclic_Dependencies_Breakdown_Backward_Only.csv)

### 2.4 Java Artifact Cyclic Dependencies

Artifact (JAR) level cycles — coarsest and most critical abstraction.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.5 Java Package Cyclic Dependencies (Graph Visualizations)

Top cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by package. [Source GraphViz files](./graphviz/) available for editing.

#### Graph Visualizations

##### Cycle 1: `org.axonframework.messaging.eventhandling` ↔ `org.axonframework.messaging.core`

![Cycle 1](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies1.svg)

##### Cycle 2: `org.axonframework.messaging.eventhandling.annotation` ↔ `org.axonframework.messaging.core.annotation`

![Cycle 2](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies2.svg)

##### Cycle 3: `org.axonframework.messaging.core.annotation` ↔ `org.axonframework.messaging.core`

![Cycle 3](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies3.svg)

##### Cycle 4: `org.axonframework.messaging.commandhandling.annotation` ↔ `org.axonframework.messaging.core.annotation`

![Cycle 4](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies4.svg)

##### Cycle 5: `org.axonframework.messaging.queryhandling.annotation` ↔ `org.axonframework.messaging.core.annotation`

![Cycle 5](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies5.svg)


### 2.6 Java Package Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).

#### Minimum Feedback Arc Set Analysis

Identify edge removals (feedback arc set) to break cycles with minimal edge count.

##### Top 5 Strongly Connected Components

| Component | Size | Classification | Total Edges | Feedback Arcs | Pattern |
|-----------|------|-----------------|-------------|---------------|----------|
| Cycle group core | 19 | Complex | 75 | 12 | Hub Module |
| Cycle group configuration | 4 | Intermediate | 6 | 3 | Hub Module |
| Cycle group modelling | 4 | Intermediate | 7 | 2 | Balanced Coupling |
| Cycle group infra | 2 | Intermediate | 2 | 1 | Directory Locality |
| Cycle group eventstore | 7 | Intermediate | 15 | 4 | Hub Module |

##### Adjacency Matrix Heatmaps

![Minimum_Feedback_Arc_Set_Heatmap_1_SCC_8.svg](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_1_SCC_8.svg)

![Minimum_Feedback_Arc_Set_Heatmap_2_SCC_95.svg](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_2_SCC_95.svg)

![Minimum_Feedback_Arc_Set_Heatmap_3_SCC_49.svg](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_3_SCC_49.svg)

![Minimum_Feedback_Arc_Set_Heatmap_4_SCC_24.svg](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_4_SCC_24.svg)

![Minimum_Feedback_Arc_Set_Heatmap_5_SCC_76.svg](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_5_SCC_76.svg)

##### Component Graphs

![Minimum_Feedback_Arc_Set_1_SCC_8](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_1_SCC_8.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_1_SCC_8.gv)

![Minimum_Feedback_Arc_Set_2_SCC_95](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_2_SCC_95.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_2_SCC_95.gv)

![Minimum_Feedback_Arc_Set_3_SCC_49](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_3_SCC_49.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_3_SCC_49.gv)

![Minimum_Feedback_Arc_Set_4_SCC_24](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_4_SCC_24.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_4_SCC_24.gv)

![Minimum_Feedback_Arc_Set_5_SCC_76](./Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_5_SCC_76.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_5_SCC_76.gv)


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

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.2 SCIP Module Cyclic Dependencies (Breakdown)

Individual SCIP module dependency pairs per cycle group.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.3 SCIP Module Cyclic Dependencies (Backward Only)

Backward SCIP module dependencies — highest-value cycle breakers.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.4 SCIP Module Cyclic Dependencies (Graph Visualizations)

Top SCIP module cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module. [Source GraphViz files](./graphviz/) available for editing.



### 4.5 SCIP Module Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).



### 4.6 SCIP Directory Cyclic Dependencies (Overview)

SCIP Semantic Index directory cycles — cyclic dependencies between directories and their contained files. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.7 SCIP Directory Cyclic Dependencies (Breakdown)

Individual SCIP directory dependency pairs per cycle group: concrete files involved.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.8 SCIP Directory Cyclic Dependencies (Backward Only)

Backward SCIP directory dependencies — highest-value cycle breakers. Removal targets to untangle directory-level cycles.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.9 SCIP Directory Cyclic Dependencies (Graph Visualizations)

Top SCIP directory cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by directory.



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
