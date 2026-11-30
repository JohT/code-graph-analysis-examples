---
title: "Cyclic Dependencies Report"
generated: "2026-11-30"
model_version: "v6.0.0"
dataset: "AxonFramework-5.4.2"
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
1. [Glossary](#4-glossary)

---

## 2. Java Cyclic Dependencies

### 2.1 Java Package Cyclic Dependencies (Overview)

`numberForward`: dependencies in cycle majority direction. `numberBackward`: against majority (removal candidates).

| artifactName | packageName | dependentArtifactName | dependentPackageName | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | 0.9583333333333334 | 47 | 1 | ["AnnotationMessageTypeResolver$AnnotationSpecification->QualifiedName","MessageStreamResolverUtils->MessageStream$Single","MessageStreamResolverUtils->FluxUtils","MessageStreamResolverUtils->MessageStream$Empty","MessageStreamResolverUtils->MonoUtils","MessageStreamResolverUtils->GenericMessage","MessageStreamResolverUtils->Message","MessageStreamResolverUtils->MessageStream","MessageStreamResolverUtils->MessageTypeResolver"] | ["SimpleHandlerAttributes->HandlerAttributes"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling | axon-messaging-5.4.2 | org.axonframework.messaging.core | 0.9428571428571428 | 34 | 1 | ["SimpleEventHandlingComponent->QualifiedName","SimpleEventHandlingComponent->MessageStream","SimpleEventHandlingComponent->MessageType","SimpleEventHandlingComponent->MessageStream$Empty","SimpleEventHandlingComponent->Message","SimpleEventBus->Context$ResourceKey","InterceptingEventSink$InterceptingPublisher->MessageStream","InterceptingEventSink$InterceptingPublisher->DefaultMessageDispatchInterceptorChain","InterceptingEventSink$InterceptingPublisher->MessageStream$Entry"] | ["SubscribableEventSource->EventMessage"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | 0.9310344827586207 | 28 | 1 | ["TimestampParameterResolverFactory->AbstractAnnotatedParameterResolverFactory","TimestampParameterResolverFactory->ParameterResolver","EventAppenderParameterResolverFactory$1->ParameterResolver","TimestampParameterResolverFactory$TimestampParameterResolver->ParameterResolver","SequenceNumberParameterResolverFactory->AbstractAnnotatedParameterResolverFactory","SequenceNumberParameterResolverFactory->ParameterResolver","MethodSequencingPolicyEventHandlerDefinition->MessageHandlingMember","MethodSequencingPolicyEventHandlerDefinition->HandlerEnhancerDefinition","MethodSequencingPolicyEventHandlerDefinition->SequencingPolicy"] | ["HandlerTypeResolver->EventHandler"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.commandhandling.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | 0.875 | 15 | 1 | ["MethodCommandHandlerDefinition->MessageHandlingMember","MethodCommandHandlerDefinition->HandlerEnhancerDefinition","Command->Message","CommandHandlingMember->MessageHandlingMember","CommandDispatcherParameterResolverFactory->ParameterResolverFactory","CommandDispatcherParameterResolverFactory->ParameterResolver","MethodCommandHandlerDefinition$MethodCommandHandlingMember->WrappedMessageHandlingMember","MethodCommandHandlerDefinition$MethodCommandHandlingMember->MessageHandlingMember","AnnotatedCommandHandlingComponent->HandlerDefinition"] | ["HandlerTypeResolver->CommandHandler"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.queryhandling.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | 0.8571428571428571 | 13 | 1 | ["Query->Message","QueryHandlingMember->MessageHandlingMember","QueryHandler->MessageHandler","MethodQueryHandlerDefinition->HandlerEnhancerDefinition","MethodQueryHandlerDefinition->MessageHandlingMember","AnnotatedQueryHandlingComponent->HandlerDefinition","AnnotatedQueryHandlingComponent->MessageHandlingMember","AnnotatedQueryHandlingComponent->ParameterResolverFactory","AnnotatedQueryHandlingComponent->AnnotatedHandlerInspector"] | ["HandlerTypeResolver->QueryHandler"] |
| axon-modelling-5.4.2 | org.axonframework.modelling.annotation | axon-modelling-5.4.2 | org.axonframework.modelling | 0.8461538461538461 | 12 | 1 | ["InjectEntity->EntityIdResolver","AnnotationBasedEntityEvolvingComponent->EntityEvolvingComponent","AnnotationBasedEntityEvolvingComponent->StateEvolvingException","InjectEntityParameterResolverFactory->PropertyBasedEntityIdResolver","InjectEntityParameterResolverFactory->EntityIdResolver","AnnotationBasedEntityIdResolverDefinition->EntityIdResolver","EntityIdResolverDefinition->EntityIdResolver","InjectEntityParameterResolver->EntityIdResolutionException","InjectEntityParameterResolver->StateManager"] | ["PropertyBasedEntityIdResolver->TargetEntityIdMemberMismatchException"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.unitofwork.transaction | axon-messaging-5.4.2 | org.axonframework.messaging.core.unitofwork | 0.7142857142857143 | 6 | 1 | ["TransactionalExecutorProvider->ProcessingContext","TransactionManager->ProcessingLifecycle$Phase","TransactionManager->ProcessingContext","TransactionManager->ProcessingLifecycle","TransactionManager->ProcessingLifecycle$ErrorHandler","TransactionalExecutorProvider$1->ProcessingContext"] | ["TransactionalUnitOfWorkFactory->TransactionManager"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.configuration | 0.6666666666666666 | 15 | 3 | ["PooledStreamingEventProcessorsConfigurer->EventHandlingComponentsConfigurer$RequiredComponentPhase","PooledStreamingEventProcessorsConfigurer->EventProcessorModule","PooledStreamingEventProcessorsConfigurer->EventHandlingComponentsConfigurer$CompletePhase","PooledStreamingEventProcessorsConfigurer->EventProcessingConfigurer","PooledStreamingEventProcessorsConfigurer->EventProcessorModule$EventHandlingPhase","PooledStreamingEventProcessorsConfigurer->EventProcessorModule$CustomizationPhase","PooledStreamingEventProcessorConfiguration->EventProcessorConfiguration","PooledStreamingEventProcessorModule->EventProcessorModule$CustomizationPhase","PooledStreamingEventProcessorModule->EventProcessorCustomization"] | ["EventProcessingConfigurer->PooledStreamingEventProcessorsConfigurer","EventProcessorModule->PooledStreamingEventProcessorModule","EventProcessorModule->PooledStreamingEventProcessorConfiguration"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.processing.subscribing | axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.configuration | 0.6666666666666666 | 15 | 3 | ["SubscribingEventProcessorsConfigurer->EventHandlingComponentsConfigurer$RequiredComponentPhase","SubscribingEventProcessorsConfigurer->EventHandlingComponentsConfigurer$CompletePhase","SubscribingEventProcessorsConfigurer->EventProcessorModule$EventHandlingPhase","SubscribingEventProcessorsConfigurer->EventProcessorModule$CustomizationPhase","SubscribingEventProcessorsConfigurer->EventProcessorModule","SubscribingEventProcessorsConfigurer->EventProcessingConfigurer","SubscribingEventProcessorConfiguration->EventProcessorConfiguration","SubscribingEventProcessorModule->EventHandlingComponentsConfigurer$RequiredComponentPhase","SubscribingEventProcessorModule->EventProcessorModule$EventHandlingPhase"] | ["EventProcessingConfigurer->SubscribingEventProcessorsConfigurer","EventProcessorModule->SubscribingEventProcessorModule","EventProcessorModule->SubscribingEventProcessorConfiguration"] |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.interception.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | 0.6190476190476191 | 17 | 4 | ["NoMoreInterceptors->MessageHandlingMember","MessageInterceptingMember->MessageHandlingMember","MessageHandlerInterceptor->MessageHandler","InterceptorChainParameterResolverFactory->ParameterResolverFactory","InterceptorChainParameterResolverFactory->ParameterResolver","MessageHandlerInterceptorMemberChain->MessageHandlingMember","ResultHandler->HasHandlerAttributes","MessageHandlerInterceptorDefinition->HandlerEnhancerDefinition","MessageHandlerInterceptorDefinition->MessageHandlingMember"] | ["AnnotatedHandlerInspector->NoMoreInterceptors","AnnotatedHandlerInspector->MessageInterceptingMember","AnnotatedHandlerInspector->MessageHandlerInterceptorMemberChain","AnnotatedHandlerInspector->ChainedMessageHandlerInterceptorMember"] |

[Full data](./Java_Package/Cyclic_Dependencies.csv)

### 2.2 Java Package Cyclic Dependencies (Breakdown)

Individual dependency pairs per cycle group: concrete types involved.

| artifactName | packageName | dependentArtifactName | dependentPackageName | dependency | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | HandlerAttributes<-SimpleHandlerAttributes | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | AnnotationMessageTypeResolver$AnnotationSpecification->QualifiedName | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->MessageStream$Single | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->FluxUtils | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->MessageStream$Empty | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->MonoUtils | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->GenericMessage | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->Message | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->MessageStream | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | MessageStreamResolverUtils->MessageTypeResolver | 0.9583333333333334 | 47 | 1 |

[Full data](./Java_Package/Cyclic_Dependencies_Breakdown.csv)

### 2.3 Java Package Cyclic Dependencies (Backward Only)

Backward dependencies only — primary candidates for removal/reversal to break cycles.

| artifactName | packageName | dependentArtifactName | dependentPackageName | dependency | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core | HandlerAttributes<-SimpleHandlerAttributes | 0.9583333333333334 | 47 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling | axon-messaging-5.4.2 | org.axonframework.messaging.core | EventMessage<-SubscribableEventSource | 0.9428571428571428 | 34 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | EventHandler<-HandlerTypeResolver | 0.9310344827586207 | 28 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.commandhandling.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | CommandHandler<-HandlerTypeResolver | 0.875 | 15 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.queryhandling.annotation | axon-messaging-5.4.2 | org.axonframework.messaging.core.annotation | QueryHandler<-HandlerTypeResolver | 0.8571428571428571 | 13 | 1 |
| axon-modelling-5.4.2 | org.axonframework.modelling.annotation | axon-modelling-5.4.2 | org.axonframework.modelling | TargetEntityIdMemberMismatchException<-PropertyBasedEntityIdResolver | 0.8461538461538461 | 12 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.core.unitofwork.transaction | axon-messaging-5.4.2 | org.axonframework.messaging.core.unitofwork | TransactionManager<-TransactionalUnitOfWorkFactory | 0.7142857142857143 | 6 | 1 |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.configuration | PooledStreamingEventProcessorsConfigurer<-EventProcessingConfigurer | 0.6666666666666666 | 15 | 3 |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.configuration | PooledStreamingEventProcessorModule<-EventProcessorModule | 0.6666666666666666 | 15 | 3 |
| axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | axon-messaging-5.4.2 | org.axonframework.messaging.eventhandling.configuration | PooledStreamingEventProcessorConfiguration<-EventProcessorModule | 0.6666666666666666 | 15 | 3 |

[Full data](./Java_Package/Cyclic_Dependencies_Breakdown_Backward_Only.csv)

### 2.4 Java Artifact Cyclic Dependencies

Artifact (JAR) level cycles — coarsest and most critical abstraction.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.5 Java Package Cyclic Dependencies (Graph Visualizations)

Top cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by package.

#### Graph Visualizations

##### Cycle 1: `org.axonframework.messaging.core.annotation` ↔ `org.axonframework.messaging.core`

![Cycle 1](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies1.svg)

##### Cycle 2: `org.axonframework.messaging.eventhandling` ↔ `org.axonframework.messaging.core`

![Cycle 2](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies2.svg)

##### Cycle 3: `org.axonframework.messaging.eventhandling.annotation` ↔ `org.axonframework.messaging.core.annotation`

![Cycle 3](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies3.svg)

##### Cycle 4: `org.axonframework.messaging.commandhandling.annotation` ↔ `org.axonframework.messaging.core.annotation`

![Cycle 4](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies4.svg)

##### Cycle 5: `org.axonframework.messaging.queryhandling.annotation` ↔ `org.axonframework.messaging.core.annotation`

![Cycle 5](./Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies5.svg)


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

## 4. Glossary

| Term | Definition |
|------|-----------|
| **cycle group** | Set of code units that mutually depend on each other (directly or transitively). |
| **forwardToBackwardBalance** | Ratio of forward:backward dependencies. ~1.0 = easy fix; ~0.0 = hard. |
| **numberForward** | Forward dependencies in cycle majority direction. |
| **numberBackward** | Backward dependencies — removal candidates. |
| **forward dependency** | Dependency in cycle group majority direction. |
| **backward dependency** | Dependency against majority flow — highest-value removal candidate. |
