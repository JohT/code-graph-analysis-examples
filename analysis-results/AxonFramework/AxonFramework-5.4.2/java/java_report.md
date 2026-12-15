---
title: "Java Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "AxonFramework-5.4.2"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# ☕ Java Report

## 1. Overview

Analyzes the Java codebase:

- **Artifact dependencies** — which artifacts depend on which, and spread across modules
- **Method metrics** — effective LOC per type and package
- **Java code quality** — annotation usage, deprecated element usages, and reflection
- **Web framework annotations** — Spring Web and Jakarta EE REST endpoints

> High dependency counts may indicate coupling hotspots.  
> Deprecated element usages should be migrated to their replacements.

## 📚 Table of Contents

1. [Overview](#1-overview)
1. [Artifact Dependencies](#2-artifact-dependencies)
1. [Method Metrics](#3-method-metrics)
1. [Java Code Quality](#4-java-code-quality)
1. [Web Framework Annotations](#5-web-framework-annotations)
1. [Duplicate Package Names](#6-duplicate-package-names)
1. [Dependency Spread](#7-dependency-spread)
1. [Glossary and Column Definitions](#8-glossary-and-column-definitions)

---

## 2. Artifact Dependencies

Maven artifact dependencies. High incoming = central/shared; high outgoing = depends on many others.

### 2.1 Incoming Artifact Dependencies

| a.fileName | incomingDependencies | incomingDependenciesWeight |
| --- | --- | --- |
| /axon-messaging-5.4.2.jar | 6 | 1604 |
| /axon-conversion-5.4.2.jar | 5 | 138 |
| /axon-common-5.4.2.jar | 9 | 2240 |
| /axoniq-tracing-micrometer-5.4.2.jar | 1 | 6 |
| /axon-modelling-5.4.2.jar | 2 | 82 |
| /axon-server-connector-5.4.2.jar | 1 | 30 |
| /axon-update-5.4.2.jar | 0 | 0 |
| /axon-eventsourcing-5.4.2.jar | 3 | 136 |
| /axon-test-5.4.2.jar | 0 | 0 |
| /axoniq-spring-boot-autoconfigure-5.4.2.jar | 0 | 0 |

[Full data](./IncomingDependencies.csv)

### 2.2 Outgoing Artifact Dependencies

| a.fileName | outgoingDependencies | outgoingDependenciesWeight |
| --- | --- | --- |
| /axon-messaging-5.4.2.jar | 2 | 1304 |
| /axon-conversion-5.4.2.jar | 1 | 34 |
| /axon-common-5.4.2.jar | 0 | 0 |
| /axoniq-tracing-micrometer-5.4.2.jar | 2 | 80 |
| /axon-modelling-5.4.2.jar | 3 | 654 |
| /axon-server-connector-5.4.2.jar | 5 | 678 |
| /axon-update-5.4.2.jar | 1 | 58 |
| /axon-eventsourcing-5.4.2.jar | 4 | 966 |
| /axon-test-5.4.2.jar | 3 | 298 |
| /axoniq-spring-boot-autoconfigure-5.4.2.jar | 6 | 164 |

[Full data](./OutgoingDependencies.csv)

### 2.3 Most Used Internal Dependencies

| dependency | usedByPackages | usedByTypes | providesPackages | providesTypes | interfaceRate | someProvidedPackages | someProvidedTypes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-common-5.4.2.jar | 110 | 552 | 13 | 81 | 40.74 | ["org.axonframework.common","org.axonframework.common.io","org.axonframework.common.annotation","org.axonframework.common.jdbc","org.axonframework.common.util"] | ["AxonThreadFactory","AxonNonTransientException","Assert","ProcessUtils","AxonException"] |
| axon-messaging-5.4.2.jar | 44 | 220 | 33 | 119 | 52.1 | ["org.axonframework.messaging.monitoring","org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation","org.axonframework.messaging.commandhandling.configuration","org.axonframework.messaging.eventhandling"] | ["MessageMonitor","MessageMonitor$MonitorCallback","CommandHandlerRegistry","CommandExecutionException","CommandResultMessage"] |
| axon-conversion-5.4.2.jar | 28 | 57 | 2 | 6 | 33.33 | ["org.axonframework.conversion","org.axonframework.conversion.jackson"] | ["CachingSupplier","GeneralConverter","Converter","ConversionException","DelegatingGeneralConverter"] |
| axon-modelling-5.4.2.jar | 7 | 20 | 6 | 19 | 57.89 | ["org.axonframework.modelling","org.axonframework.modelling.annotation","org.axonframework.modelling.entity","org.axonframework.modelling.entity.annotation","org.axonframework.modelling.configuration"] | ["ConcurrencyException","EntityIdResolver","EntityIdResolutionException","EntityEvolver","StateManager"] |
| axon-eventsourcing-5.4.2.jar | 6 | 20 | 3 | 25 | 48 | ["org.axonframework.eventsourcing.snapshot.store","org.axonframework.eventsourcing.snapshot.api","org.axonframework.eventsourcing.eventstore"] | ["SnapshotStore","Snapshot","SnapshotPolicy","TaggedEventMessage","EventStorageEngine"] |
| axon-server-connector-5.4.2.jar | 3 | 9 | 3 | 7 | 28.57 | ["io.axoniq.framework.axonserver.connector.api","io.axoniq.framework.axonserver.connector.event","io.axoniq.framework.axonserver.connector.configuration"] | ["AxonServerConfiguration$PersistentStreamSettings","AxonServerConfiguration","AxonServerConnectionManager","TagsConfiguration","PersistentStreamScheduledExecutorBuilder"] |
| axoniq-tracing-micrometer-5.4.2.jar | 1 | 1 | 2 | 3 | 0 | ["io.axoniq.framework.tracing.micrometer","io.axoniq.framework.tracing.micrometer.threadlocal"] | ["MicrometerTracingConfigurationEnhancer","MicrometerSpanFactory","MicrometerThreadLocalContextPropagationConfigurationEnhancer"] |

[Full data](./MostUsedDependenciesAcrossArtifacts.csv)

### 2.4 All Artifact Dependencies

| artifactName | packagesInArtifactCount | packagesCount | packageSpread | typesInArtifactCount | typesCount | typesSpread | dependencyArtifactName | dependencyTypeIsInterface | dependencyPackagesCount | dependencyTypesCount | someDependencyPackages | someDependencyTypes | someCallingPackages | someCallingTypes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | 65 | 57 | 87.69 | 686 | 250 | 36.44 | axon-common-5.4.2.jar | false | 8 | 40 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["AxonThreadFactory","AxonNonTransientException","Assert","ProcessUtils"] | ["org.axonframework.messaging.core.timeout","org.axonframework.messaging.eventhandling.processing.streaming.pooled"] | ["AxonTaskJanitor","PooledStreamingEventProcessorModule","JSR303ViolationException","AxonNonTransientExceptionClassesPredicate"] |
| axon-messaging-5.4.2.jar | 65 | 44 | 67.69 | 686 | 133 | 19.39 | axon-common-5.4.2.jar | true | 8 | 26 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","JdbcUtils$SqlResultConverter","Property","MaterializationAware"] | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.tracing"] | ["EventSubscribers","TracingEventBus","SimpleEventBus","SubscribableEventSource"] |
| axon-eventsourcing-5.4.2.jar | 18 | 17 | 94.44 | 155 | 70 | 45.16 | axon-messaging-5.4.2.jar | true | 16 | 40 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.configuration"] | ["CommandHandlingComponent","CommandBus","CommandHandlingModule","EventMessage"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["SimpleEventSourcedEntityModule","EventSourcingConfigurer","EventStorageEngine","AnnotationBasedEventSourcedEntityFactory$ScannedEntityCreator"] |
| axon-eventsourcing-5.4.2.jar | 18 | 15 | 83.33 | 155 | 46 | 29.68 | axon-messaging-5.4.2.jar | false | 11 | 24 | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.annotation"] | ["InterceptingEventBus","GenericEventMessage","SimpleEventBus","EventHandler"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.jpa"] | ["InterceptingEventStore","SnapshotEventMessage","TerminalEventMessage","AggregateBasedJpaEventStorageEngine"] |
| axon-messaging-5.4.2.jar | 65 | 15 | 23.08 | 686 | 40 | 5.83 | axon-conversion-5.4.2.jar | true | 1 | 2 | ["org.axonframework.conversion"] | ["GeneralConverter","Converter"] | ["org.axonframework.messaging.eventhandling.replay.annotation","org.axonframework.messaging.eventhandling.processing.streaming.pooled"] | ["ReplayContextParameterResolverFactory$ReplayContextParameterResolver","PooledStreamingEventProcessor","MessagingConfigurationDefaults","EventMessage"] |
| axon-eventsourcing-5.4.2.jar | 18 | 14 | 77.78 | 155 | 41 | 26.45 | axon-common-5.4.2.jar | true | 6 | 18 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","PersistenceExceptionResolver","TransactionalExecutor","ComponentDescriptor"] | ["org.axonframework.eventsourcing.eventstore.jpa","org.axonframework.eventsourcing.eventstore.tracing"] | ["AggregateBasedJpaEventStorageEngine","TracingEventStore","InterceptingEventStore","ContinuousMessageStream"] |
| axon-eventsourcing-5.4.2.jar | 18 | 12 | 66.67 | 155 | 52 | 33.55 | axon-common-5.4.2.jar | false | 4 | 21 | ["org.axonframework.common","org.axonframework.common.io"] | ["AxonNonTransientException","Assert","ExceptionUtils","ConstructorUtils"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.configuration"] | ["EventStoreException","AppendEventsTransactionRejectedException","GenericTaggedEventMessage","AnnotatedEventSourcedEntityModule"] |
| axon-modelling-5.4.2.jar | 10 | 10 | 100 | 120 | 52 | 43.33 | axon-messaging-5.4.2.jar | true | 14 | 29 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation"] | ["CommandResultMessage","CommandHandlingComponent","CommandHandler","CommandBus"] | ["org.axonframework.modelling.entity","org.axonframework.modelling.entity.annotation"] | ["EntityCommandHandlingComponent","ConcreteEntityMetamodel","AnnotatedEntityMetamodel","AbstractEntityChildMetamodel"] |
| axon-modelling-5.4.2.jar | 10 | 10 | 100 | 120 | 37 | 30.83 | axon-common-5.4.2.jar | false | 4 | 15 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["AxonNonTransientException","Assert","AxonTransientException","ConstructorUtils"] | ["org.axonframework.modelling.repository","org.axonframework.modelling.entity.annotation"] | ["EntityNotFoundException","AnnotatedEntityMetamodel","PropertyBasedEntityIdResolver","ConcurrencyException"] |
| axon-modelling-5.4.2.jar | 10 | 10 | 100 | 120 | 38 | 31.67 | axon-common-5.4.2.jar | true | 4 | 15 | ["org.axonframework.common.property","org.axonframework.common.nullability"] | ["Property","NullabilityResolver","ComponentDescriptor","DescribableComponent"] | ["org.axonframework.modelling","org.axonframework.modelling.entity.annotation"] | ["PropertyBasedEntityIdResolver","AnnotatedEntityModelRoutingKeyMatcher","InjectEntityParameterResolverFactory","SimpleEntityEvolvingComponent"] |

[Full data](./DependenciesAcrossArtifacts.csv)

### 2.5 Artifact Dependency Charts


![ArtifactDependencies_IncomingTop20_Bar](./ArtifactDependencies_IncomingTop20_Bar.svg)

![ArtifactDependencies_MostUsedTop20_Bar](./ArtifactDependencies_MostUsedTop20_Bar.svg)

![ArtifactDependencies_OutgoingTop20_Bar](./ArtifactDependencies_OutgoingTop20_Bar.svg)

![ArtifactDependencies_SpreadPerDependency_Bar](./ArtifactDependencies_SpreadPerDependency_Bar.svg)

![ArtifactDependencies_SpreadPerDependent_Bar](./ArtifactDependencies_SpreadPerDependent_Bar.svg)

---

## 3. Method Metrics

Effective Lines Of Code (LOC) per type and package. High values = complex or large.

### 3.1 Effective Method Line Count Distribution

| artifactName | effectiveLineCount | methods |
| --- | --- | --- |
| axon-common-5.4.2.jar | 1 | 421 |
| axon-common-5.4.2.jar | 2 | 160 |
| axon-common-5.4.2.jar | 3 | 105 |
| axon-common-5.4.2.jar | 4 | 41 |
| axon-common-5.4.2.jar | 5 | 41 |
| axon-common-5.4.2.jar | 6 | 40 |
| axon-common-5.4.2.jar | 7 | 20 |
| axon-common-5.4.2.jar | 8 | 22 |
| axon-common-5.4.2.jar | 9 | 12 |
| axon-common-5.4.2.jar | 10 | 8 |

[Full data](./EffectiveMethodLineCountDistribution.csv)

### 3.2 Top Types by Effective LOC

| artifactName | packageName | typeName | sumEffectiveLinesOfMethodCode | maxEffectiveLinesOfMethodCode | methodWithMaxEffectiveLinesOfMethodCode | maxCyclomaticComplexity | methodWithMaxCyclomaticComplexity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | Coordinator$CoordinationTask | 488 | 53 | coordinateEvents | 11 | coordinateWorkPackages |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc | JdbcTokenStore | 321 | 25 | updateToken | 8 | updateToken |
| axon-common-5.4.2.jar | org.axonframework.common | ReflectionUtils | 263 | 19 | dispatchTargetOnce | 9 | isOverrideOrSame |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | WorkPackage | 234 | 23 | processEvents | 6 | processEvents |
| axon-test-5.4.2.jar | org.axonframework.test.fixture | Reporter | 224 | 45 | appendEventOverview | 11 | appendEventOverview |
| axon-eventsourcing-5.4.2.jar | org.axonframework.eventsourcing.eventstore.jpa | AggregateBasedJpaEventStorageEngine | 219 | 18 | <init> | 6 | lambda$queryBatch$16 |
| axon-modelling-5.4.2.jar | org.axonframework.modelling.entity.annotation | AnnotatedEntityMetamodel | 217 | 18 | createOptionalChildForMember | 6 | getExpectedRepresentation |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessorConfiguration | 183 | 21 | describeTo | 3 | lambda$noCapacityDelay$10 |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.core.unitofwork | UnitOfWork$UnitOfWorkProcessingContext | 183 | 22 | runNextPhase | 6 | runNextPhase |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessor | 182 | 39 | <init> | 3 | lambda$new$0 |

[Full data](./EffectiveLinesOfMethodCodePerType.csv)

### 3.3 Top Packages by Effective LOC

| artifactName | fullPackageName | linesInPackage | complexityInPackage | methodCount | maxLinesMethod | maxLinesMethodType | maxLinesMethodName | maxComplexity | maxComplexityType | maxComplexityMethod | packageName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | 1719 | 708 | 507 | 53 | Coordinator$CoordinationTask | coordinateEvents | 11 | Coordinator$CoordinationTask | coordinateWorkPackages | pooled |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.core | 1400 | 842 | 576 | 24 | AbstractMessageStream | read | 11 | QueueMessageStream | fetchNext | core |
| axon-server-connector-5.4.2.jar | io.axoniq.framework.axonserver.connector.event | 963 | 399 | 260 | 22 | AggregateBasedAxonServerEventStorageEngine | lambda$appendEvents$0 | 11 | AxonServerEventStorageEngine | lambda$awaitSnapshottedSourceOrFallBack$1 | event |
| axon-common-5.4.2.jar | org.axonframework.common.configuration | 789 | 425 | 307 | 26 | DefaultAxonApplication$AxonConfigurationImpl | invokeLifecycleHandlers | 8 | DefaultComponentRegistry | hasComponent | configuration |
| axon-common-5.4.2.jar | org.axonframework.common | 788 | 481 | 230 | 24 | TypeReflectionUtils | getExactDirectSuperTypesOfParameterizedTypeOrClass | 9 | ConstructorUtils | doConstructionWithOptionalArgument | common |
| axon-test-5.4.2.jar | org.axonframework.test.fixture | 776 | 336 | 219 | 45 | Reporter | appendEventOverview | 11 | Reporter | appendEventOverview | fixture |
| axon-eventsourcing-5.4.2.jar | org.axonframework.eventsourcing.eventstore | 760 | 481 | 318 | 19 | AnnotationBasedTagResolver | createTagsForValue | 8 | AggregateBasedConsistencyMarker | from | eventstore |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.core.annotation | 683 | 369 | 238 | 25 | MethodInvokingMessageHandlingMember | <init> | 14 | MessageStreamResolverUtils | resolve | annotation |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.queryhandling | 519 | 284 | 222 | 24 | SimpleQueryBus | emitUpdate | 5 | SimpleQueryBus | emitUpdate | queryhandling |
| axon-eventsourcing-5.4.2.jar | org.axonframework.eventsourcing.eventstore.jpa | 481 | 233 | 148 | 20 | GapAwareTrackingTokenOperations | withGapsCleaned | 8 | SQLErrorCodesResolver | loadKeyViolationCodes | jpa |

[Full data](./EffectiveLinesOfMethodCodePerPackage.csv)

### 3.4 Method Metrics Charts


![MethodMetrics_CyclomaticComplexityDistribution_Normalized](./MethodMetrics_CyclomaticComplexityDistribution_Normalized.svg)

![MethodMetrics_LineCountDistribution_Histogram](./MethodMetrics_LineCountDistribution_Histogram.svg)

![MethodMetrics_TopPackagesLOC_Bar](./MethodMetrics_TopPackagesLOC_Bar.svg)

![MethodMetrics_TopTypesLOC_Bar](./MethodMetrics_TopTypesLOC_Bar.svg)

---

## 4. Java Code Quality

Annotations, deprecated API usages, and reflection calls.

### 4.1 Annotated Code Elements

| annotationName | languageElement | numberOfAnnotatedElements | examples |
| --- | --- | --- | --- |
| org.jspecify.annotations.Nullable | Parameter | 731 | ["org.axonframework.messaging.monitoring.interception.MonitoringSubscriptionQueryUpdateDispatchInterceptor.interceptOnDispatch(1)","org.axonframework.messaging.monitoring.interception.MonitoringEventDispatchInterceptor.interceptOnDispatch(1)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.commandMonitor(2)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.eventMonitor(2)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.queryMonitor(2)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.subscriptionQueryUpdateMonitor(2)","org.axonframework.messaging.monitoring.configuration.DefaultMessageMonitorRegistry.commandMonitor(2)","org.axonframework.messaging.monitoring.configuration.DefaultMessageMonitorRegistry.eventMonitor(2)","org.axonframework.messaging.monitoring.configuration.DefaultMessageMonitorRegistry.queryMonitor(2)"] |
| org.jspecify.annotations.Nullable | Method | 225 | ["org.axonframework.messaging.monitoring.MessageMonitor$MonitorCallback.complete","org.axonframework.messaging.monitoring.configuration.MessageMonitorFactory.build","org.axonframework.messaging.commandhandling.annotation.CommandDispatcherParameterResolverFactory.createInstance","org.axonframework.messaging.commandhandling.gateway.CommandGateway.sendAndWait","org.axonframework.messaging.eventhandling.annotation.EventAppenderParameterResolverFactory.createInstance","org.axonframework.messaging.eventhandling.replay.annotation.ReplayParameterResolverFactory.createInstance","org.axonframework.messaging.eventhandling.replay.annotation.ReplayContextParameterResolverFactory.createInstance","org.axonframework.messaging.eventhandling.conversion.EventConverter.convertPayload","org.axonframework.messaging.eventhandling.conversion.DelegatingEventConverter.convert"] |
| org.jspecify.annotations.NullMarked | Interface | 143 | ["org.axonframework.messaging.monitoring.package-info","org.axonframework.messaging.monitoring.interception.package-info","org.axonframework.messaging.monitoring.configuration.package-info","org.axonframework.messaging.commandhandling.annotation.package-info","org.axonframework.messaging.commandhandling.package-info","org.axonframework.messaging.commandhandling.interception.annotation.package-info","org.axonframework.messaging.commandhandling.interception.package-info","org.axonframework.messaging.commandhandling.gateway.package-info","org.axonframework.messaging.commandhandling.retry.package-info"] |
| org.axonframework.common.annotation.Internal | Class | 136 | ["org.axonframework.messaging.monitoring.configuration.DefaultMessageMonitorRegistry","org.axonframework.messaging.commandhandling.annotation.CommandDispatcherParameterResolverFactory","org.axonframework.messaging.commandhandling.interception.CommandMessageHandlerInterceptorChain","org.axonframework.messaging.commandhandling.interception.InterceptingCommandHandlingComponent","org.axonframework.messaging.commandhandling.gateway.ContextAwareCommandDispatcher","org.axonframework.messaging.commandhandling.tracing.TracingCommandBus","org.axonframework.messaging.eventhandling.annotation.MethodSequencingPolicyEventHandlerDefinition$SequencingPolicyEventMessageHandlingMember","org.axonframework.messaging.eventhandling.annotation.MethodEventHandlerDefinition$MethodEventMessageHandlingMember","org.axonframework.messaging.eventhandling.InterceptingEventSink"] |
| org.jspecify.annotations.Nullable | Field | 74 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.sequencingPolicy","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.eventStream","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorModule.customizedProcessorConfigurationBuilder","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.lastDeliveredToken","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.lastStoredToken","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.batchProcessedCallback","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.lastConsumedToken","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor$SegmentToken.token","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.name"] |
| java.lang.FunctionalInterface | Interface | 69 | ["org.axonframework.messaging.monitoring.configuration.MessageMonitorFactory","org.axonframework.messaging.commandhandling.CommandHandler","org.axonframework.messaging.commandhandling.CommandHandlingExceptionHandler","org.axonframework.messaging.commandhandling.CommandPriorityCalculator","org.axonframework.messaging.eventhandling.EventHandlingExceptionHandler","org.axonframework.messaging.eventhandling.replay.ResetHandler","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.EventHandler","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorModule$Customization"] |
| java.lang.annotation.Retention | Annotation | 47 | ["org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.commandhandling.annotation.Command","org.axonframework.messaging.commandhandling.interception.annotation.CommandHandlerInterceptor","org.axonframework.messaging.eventhandling.annotation.SequenceNumber","org.axonframework.messaging.eventhandling.annotation.EventHandler","org.axonframework.messaging.eventhandling.annotation.ConcludesBatch","org.axonframework.messaging.eventhandling.annotation.Event","org.axonframework.messaging.eventhandling.annotation.Timestamp","org.axonframework.messaging.eventhandling.replay.annotation.AllowReplay"] |
| java.lang.annotation.Target | Annotation | 47 | ["org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.commandhandling.annotation.Command","org.axonframework.messaging.commandhandling.interception.annotation.CommandHandlerInterceptor","org.axonframework.messaging.eventhandling.annotation.SequenceNumber","org.axonframework.messaging.eventhandling.annotation.EventHandler","org.axonframework.messaging.eventhandling.annotation.ConcludesBatch","org.axonframework.messaging.eventhandling.annotation.Event","org.axonframework.messaging.eventhandling.annotation.Timestamp","org.axonframework.messaging.eventhandling.replay.annotation.AllowReplay"] |
| org.springframework.context.annotation.Bean | Method | 45 | ["io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudRestClient","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudQueryRestClient","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudCapabilitiesRestClient","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudCapabilityDiscoveryMode","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudMemberDiscovery","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudMembershipTrigger","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudDiscoveryExecutor","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudDispatchExecutor","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration.axoniqSpringCloudQueryScheduler"] |
| org.axonframework.common.annotation.Internal | Interface | 33 | ["org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry","org.axonframework.messaging.commandhandling.annotation.CommandHandlingMember","org.axonframework.messaging.eventhandling.annotation.EventHandlingMember","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandlerRegistry","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.replay.ReplayStatusChanged","org.axonframework.messaging.eventhandling.processing.streaming.token.store.LegacyTokenTypeMapper","org.axonframework.messaging.eventhandling.processing.streaming.progress.SegmentProgressContext","org.axonframework.messaging.eventhandling.processing.streaming.progress.SegmentProgressStrategy"] |

[Full data](./AnnotatedCodeElements.csv)

### 4.2 Annotated Code Elements per Artifact

| artifactName | annotationName | languageElement | numberOfAnnotatedElements | examples |
| --- | --- | --- | --- | --- |
| axon-common-5.4.2.jar | org.jspecify.annotations.Nullable | Parameter | 88 | ["org.axonframework.common.AxonException.<init>(1)","org.axonframework.common.annotation.AnnotationUtils.isTypeAnnotatedWithHavingAttributeValue(2)","org.axonframework.common.Assert.notNull(0)","org.axonframework.common.Assert.nonNull(0)","org.axonframework.common.Assert.assertThat(0)","org.axonframework.common.Assert.assertThat(1)","org.axonframework.common.Assert.assertNonNull(0)","org.axonframework.common.Assert.nonEmpty(0)","org.axonframework.common.StringUtils.nonEmptyOrNull(0)"] |
| axon-common-5.4.2.jar | org.jspecify.annotations.Nullable | Method | 21 | ["org.axonframework.common.annotation.AnnotationUtils.getAnnotation","org.axonframework.common.StringUtils.capitalize","org.axonframework.common.ReflectionUtils.declaringClass","org.axonframework.common.property.PropertyAccessStrategy.getProperty","org.axonframework.common.property.DirectPropertyAccessStrategy.propertyFor","org.axonframework.common.jdbc.JdbcUtils.nextAndExtract","org.axonframework.common.property.Property.getValue","org.axonframework.common.caching.Cache.get","org.axonframework.common.FutureUtils.joinAndUnwrap"] |
| axon-common-5.4.2.jar | org.jspecify.annotations.NullMarked | Interface | 16 | ["org.axonframework.common.io.package-info","org.axonframework.common.annotation.package-info","org.axonframework.common.property.package-info","org.axonframework.common.jdbc.package-info","org.axonframework.common.package-info","org.axonframework.common.util.package-info","org.axonframework.common.caching.package-info","org.axonframework.common.tx.package-info","org.axonframework.common.digest.package-info"] |
| axon-common-5.4.2.jar | java.lang.FunctionalInterface | Interface | 12 | ["org.axonframework.common.jdbc.JdbcUtils$SqlResultConverter","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.jdbc.JdbcUtils$SqlFunction","org.axonframework.common.util.ExecutorServiceFactory","org.axonframework.common.property.Property","org.axonframework.common.Registration","org.axonframework.common.lock.LockFactory","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.configuration.ConfigurationEnhancer"] |
| axon-common-5.4.2.jar | org.axonframework.common.annotation.Internal | Class | 8 | ["org.axonframework.common.jdbc.JdbcUtils","org.axonframework.common.tx.MaterializingResource","org.axonframework.common.nullability.NullabilityResolverChain","org.axonframework.common.nullability.AnnotationBasedNullabilityResolver","org.axonframework.common.configuration.LazyInitializedComponentDefinition","org.axonframework.common.configuration.ConfigurationExtensions","org.axonframework.common.configuration.InstantiatedComponentDefinition","org.axonframework.common.configuration.Components"] |
| axon-common-5.4.2.jar | org.axonframework.common.annotation.Internal | Interface | 6 | ["org.axonframework.common.tx.MaterializationAware","org.axonframework.common.nullability.NullabilityResolver","org.axonframework.common.configuration.ExtensibleConfigurer","org.axonframework.common.configuration.ConfigurationExtension","org.axonframework.common.configuration.Component","org.axonframework.common.configuration.ExtendedConfiguration"] |
| axon-common-5.4.2.jar | java.lang.annotation.Retention | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.4.2.jar | java.lang.annotation.Target | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.4.2.jar | java.lang.annotation.Documented | Annotation | 2 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope"] |
| axon-common-5.4.2.jar | org.jspecify.annotations.Nullable | Field | 2 | ["org.axonframework.common.configuration.DefaultComponentRegistry$LocalConfiguration.parent","org.axonframework.common.configuration.Component$Identifier.name"] |

[Full data](./AnnotatedCodeElementsPerArtifact.csv)

### 4.3 Deprecated Element Usages

| artifactName | deprecatedElement | numberOfElementsUsingDeprecatedElements | someElementsUsingDeprecatedElements |
| --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | Method | 4 | ["org.axonframework.messaging.core.HandlerExecutionException.resolveDetails","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.spawnWorker","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.releaseSegment"] |
| axon-messaging-5.4.2.jar | Field | 12 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.MergeTask.tokenFor","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.SplitTask.task","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.now","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.mergeSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.run","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$advanceReleaseDeadlineFor$46","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$releaseSegmentsIfTooManyClaimed$21","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$isSegmentBlockedFromClaim$30","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.describeTo"] |
| axon-messaging-5.4.2.jar | Parameter | 1 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment"] |
| axon-messaging-5.4.2.jar | Class | 2 | ["org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.TokenEntry","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc.JdbcTokenEntry"] |
| axon-server-connector-5.4.2.jar | Class | 1 | ["io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$LocalSegmentAdapter"] |
| axon-server-connector-5.4.2.jar | Method | 4 | ["io.axoniq.framework.axonserver.connector.query.FlowControlledResponseSender.lambda$sendResponses$3","io.axoniq.framework.axonserver.connector.query.AbstractQueryResponseMessageStream.fetchNext","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine.aggregateSourceForCriterion","io.axoniq.framework.axonserver.connector.event.ConditionConverter.convertSourcingCondition"] |

[Full data](./DeprecatedElementUsage.csv)

### 4.4 Reflection Usages

| dependentArtifactName | numberOfReflectionCaller | someReflectionCaller | someReflectionTypes |
| --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | 686 | ["org.axonframework.messaging.core.ConversionCache$Target","org.axonframework.messaging.core.reflection.HierarchicalParameterResolverFactoryConfigurationEnhancer","org.axonframework.messaging.eventhandling.gateway.package-info","org.axonframework.messaging.core.unitofwork.transaction.jpa.EntityManagerTransactionManager","org.axonframework.messaging.eventhandling.processing.streaming.segmenting.SequenceOverridingEventHandlingComponent","org.axonframework.messaging.eventhandling.processing.streaming.pooled.DefaultWorkPackageEventFilter","org.axonframework.messaging.eventhandling.annotation.ConcludesBatch","org.axonframework.messaging.queryhandling.QueryUpdateEmitterParameterResolverFactory","org.axonframework.messaging.eventhandling.InterceptingEventSink$InterceptingPublisher","org.axonframework.messaging.tracing.configuration.package-info","org.axonframework.messaging.core.unitofwork.annotation.ProcessingContextParameterResolverFactory$ProcessingContextParameterResolver","org.axonframework.messaging.eventhandling.processing.streaming.token.store.TokenStore","org.axonframework.messaging.core.ClassBasedMessageTypeResolver","org.axonframework.messaging.eventhandling.processing.streaming.segmenting.SequencingEventHandlingComponent","org.axonframework.messaging.eventhandling.annotation.MethodEventHandlerDefinition$MethodEventMessageHandlingMember","org.axonframework.messaging.core.VersionedType","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$BatchProcessingEntry","org.axonframework.messaging.core.DelayedMessageStream$Single","org.axonframework.messaging.tracing.attributes.MessageIdSpanAttributesProvider"] | ["java.lang.reflect.Type","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.WildcardType","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.Field","java.lang.reflect.InvocationTargetException","java.lang.reflect.Modifier"] |
| axon-conversion-5.4.2.jar | 42 | ["org.axonframework.conversion.jackson.package-info","org.axonframework.conversion.avro.AvroConverterConfiguration","org.axonframework.conversion.ChainedConverter","org.axonframework.conversion.jackson.JacksonConverter$1","org.axonframework.conversion.avro.ByteArrayToGenericRecordConverter","org.axonframework.conversion.converter.ByteArrayToStringConverter","org.axonframework.conversion.jackson2.ObjectNodeToJsonNodeConverter","org.axonframework.conversion.ChainingContentTypeConverter","org.axonframework.conversion.jackson.JsonNodeToByteArrayConverter","org.axonframework.conversion.converter.package-info","org.axonframework.conversion.GeneralConverter","org.axonframework.conversion.jackson2.ByteArrayToJsonNodeConverter","org.axonframework.conversion.DelegatingGeneralConverter","org.axonframework.conversion.ChainedConverter$Route","org.axonframework.conversion.jackson.ByteArrayToJsonNodeConverter","org.axonframework.conversion.avro.SpecificRecordBaseConverterStrategy","org.axonframework.conversion.converter.StringToByteArrayConverter","org.axonframework.conversion.converter.ByteArrayToInputStreamConverter","org.axonframework.conversion.avro.AvroUtil"] | ["java.lang.reflect.Constructor","java.lang.reflect.Type","java.lang.reflect.InvocationTargetException","java.lang.reflect.Method"] |
| axon-common-5.4.2.jar | 185 | ["org.axonframework.common.jdbc.JdbcUtils","org.axonframework.common.util.ClasspathResolver","org.axonframework.common.caching.WeakReferenceCache","org.axonframework.common.AxonException","org.axonframework.common.function.ThrowingFunction","org.axonframework.common.configuration.DuplicateModuleRegistrationException","org.axonframework.common.configuration.DecoratorDefinition$1","org.axonframework.common.nullability.AnnotationBasedNullabilityResolver","org.axonframework.common.infra.FilesystemStyleComponentDescriptor$TreeRenderer","org.axonframework.common.configuration.Module","org.axonframework.common.configuration.Component$Identifier","org.axonframework.common.ListUtils","org.axonframework.common.property.BeanPropertyAccessStrategy","org.axonframework.common.BuilderUtils","org.axonframework.common.jdbc.JdbcException","org.axonframework.common.util.MavenArtifactVersionResolver","org.axonframework.common.caching.AbstractCacheAdapter","org.axonframework.common.nullability.NullabilityResolver","org.axonframework.common.property.PropertyAccessStrategy"] | ["java.lang.reflect.Parameter","java.lang.reflect.Type","java.lang.reflect.Field","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.InvocationTargetException","java.lang.reflect.Executable","java.lang.reflect.ParameterizedType","java.lang.reflect.TypeVariable","java.lang.reflect.AnnotatedType","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Proxy","java.lang.reflect.AccessibleObject","java.lang.reflect.Modifier","java.lang.reflect.Array","java.lang.reflect.GenericArrayType","java.lang.reflect.WildcardType"] |
| axoniq-tracing-micrometer-5.4.2.jar | 15 | ["io.axoniq.framework.tracing.micrometer.RawSpanCarrier","io.axoniq.framework.tracing.micrometer.MicrometerTracingAxoniqAddon","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorSetter","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorGetter","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerSpanThreadLocalAccessor","io.axoniq.framework.tracing.micrometer.MicrometerTracingConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.ProcessingContextAccessor","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerThreadLocalContextPropagationConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.MicrometerSpan$MicrometerSpanScope","io.axoniq.framework.tracing.micrometer.threadlocal.ThreadLocalContextPropagatingUnitOfWorkFactory","io.axoniq.framework.tracing.micrometer.propagator.package-info","io.axoniq.framework.tracing.micrometer.MicrometerSpanFactory","io.axoniq.framework.tracing.micrometer.package-info","io.axoniq.framework.tracing.micrometer.MicrometerSpan","io.axoniq.framework.tracing.micrometer.threadlocal.package-info"] | [] |
| axon-modelling-5.4.2.jar | 120 | ["org.axonframework.modelling.EntityIdResolutionException","org.axonframework.modelling.annotation.AnnotationBasedEntityIdResolver","org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodelFactory","org.axonframework.modelling.entity.annotation.EventTargetMatcherDefinition","org.axonframework.modelling.configuration.EntityModule","org.axonframework.modelling.configuration.SimpleStateBasedEntityModule$2","org.axonframework.modelling.entity.annotation.CommandTargetResolverDefinition","org.axonframework.modelling.repository.Repository$LifecycleManagement","org.axonframework.modelling.configuration.StateBasedEntityModule$MessagingMetamodelPhase","org.axonframework.modelling.configuration.package-info","org.axonframework.modelling.entity.PolymorphicEntityMetamodel","org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel","org.axonframework.modelling.SimpleEntityEvolvingComponent","org.axonframework.modelling.configuration.SimpleStateBasedEntityModule$1","org.axonframework.modelling.EntityEvolver","org.axonframework.modelling.FallbackEntityIdResolver","org.axonframework.modelling.HierarchicalStateManager","org.axonframework.modelling.tracing.configuration.ModellingTracingConfigurationEnhancer","org.axonframework.modelling.MissingRepositoryException"] | ["java.lang.reflect.AnnotatedElement","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Modifier","java.lang.reflect.Field","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.ParameterizedType","java.lang.reflect.Type"] |
| axon-server-connector-5.4.2.jar | 95 | ["io.axoniq.framework.axonserver.connector.configuration.TopologyChange$Type","io.axoniq.framework.axonserver.connector.event.TaggedEventConverter","io.axoniq.framework.axonserver.connector.util.Scheduler$ScheduledTask","io.axoniq.framework.axonserver.connector.api.command.AxonServerNonTransientRemoteCommandHandlingException","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine$AggregateSource","io.axoniq.framework.axonserver.connector.api.query.package-info","io.axoniq.framework.axonserver.connector.event.SourcingEventMessageStream","io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$LocalSegmentAdapter$QueryInProgress","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeInterceptor","io.axoniq.framework.axonserver.connector.shared.ExceptionFactory","io.axoniq.framework.axonserver.connector.event.PersistentStreamScheduledExecutorBuilder","io.axoniq.framework.axonserver.connector.event.ConditionConverter","io.axoniq.framework.axonserver.connector.api.AxonServerConfiguration$HeartbeatConfiguration","io.axoniq.framework.axonserver.connector.query.QueryConverter","io.axoniq.framework.axonserver.connector.shared.MetadataConverter","io.axoniq.framework.axonserver.connector.api.AxonServerConfiguration$Eventhandling","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeWarningThresholdReachedException","io.axoniq.framework.axonserver.connector.command.AxonServerCommandBusConnector$1","io.axoniq.framework.axonserver.connector.configuration.package-info"] | ["java.lang.reflect.Array"] |
| axon-update-5.4.2.jar | 29 | ["org.axonframework.update.configuration.CommandLineUsagePropertyProvider","org.axonframework.update.UpdateChecker","org.axonframework.update.api.package-info","org.axonframework.update.api.DetectedVulnerability","org.axonframework.update.api.Artifact","org.axonframework.update.UpdateCheckerReporter","org.axonframework.update.common.package-info","org.axonframework.update.configuration.UsagePropertyProvider","org.axonframework.update.detection.MachineUserName","org.axonframework.update.common.DelayedTask","org.axonframework.update.detection.KotlinVersion","org.axonframework.update.LoggingUpdateCheckerReporter","org.axonframework.update.detection.package-info","org.axonframework.update.detection.AxonVersionDetector","org.axonframework.update.api.ArtifactAvailableUpgrade","org.axonframework.update.configuration.package-info","org.axonframework.update.configuration.DefaultUsagePropertyProvider","org.axonframework.update.UpdateCheckerConfigurationEnhancer","org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider$EnvironmentVariableSupplier"] | ["java.lang.reflect.Method"] |
| axon-eventsourcing-5.4.2.jar | 155 | ["org.axonframework.eventsourcing.annotation.reflection.AnnotationBasedEventSourcedEntityFactoryDefinition","org.axonframework.eventsourcing.handler.tracing.package-info","org.axonframework.eventsourcing.snapshot.api.package-info","org.axonframework.eventsourcing.annotation.reflection.InjectEntityId","org.axonframework.eventsourcing.annotation.reflection.AnnotationBasedEventSourcedEntityFactory$IdTypeParameterResolver","org.axonframework.eventsourcing.eventstore.DefaultEventStoreTransaction","org.axonframework.eventsourcing.annotation.reflection.EntityCreator","org.axonframework.eventsourcing.snapshot.store.tracing.package-info","org.axonframework.eventsourcing.eventstore.EventStore","org.axonframework.eventsourcing.eventstore.AggregateSequenceNumberPosition","org.axonframework.eventsourcing.EventSourcedEntityFactory","org.axonframework.eventsourcing.eventstore.AggregateBasedConsistencyMarker","org.axonframework.eventsourcing.eventstore.tracing.TracingEventStore","org.axonframework.eventsourcing.eventstore.StartPosition","org.axonframework.eventsourcing.eventstore.InterceptingEventStore$InterceptingEventStoreTransaction","org.axonframework.eventsourcing.handler.SnapshottingEntityLifecycleHandler","org.axonframework.eventsourcing.annotation.AnnotationBasedEventCriteriaResolverDefinition","org.axonframework.eventsourcing.eventstore.jpa.GapAwareTrackingTokenOperations","org.axonframework.eventsourcing.annotation.CriteriaResolverDefinition"] | ["java.lang.reflect.Method","java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.Member","java.lang.reflect.Constructor","java.lang.reflect.Executable","java.lang.reflect.Modifier","java.lang.reflect.InvocationTargetException"] |
| axon-test-5.4.2.jar | 79 | ["org.axonframework.test.matchers.FieldFilter","org.axonframework.test.fixture.AxonTestPhase$Then$MessageAssertions","org.axonframework.test.fixture.RecordingCommandBus","org.axonframework.test.fixture.AxonTestPhase$Then","org.axonframework.test.fixture.AxonTestWhen","org.axonframework.test.matchers.EqualsMatcher","org.axonframework.test.util.DefaultCallbackBehavior","org.axonframework.test.fixture.Reporter","org.axonframework.test.matchers.SequenceMatcher","org.axonframework.test.extension.AxonTestFixtureProvider","org.axonframework.test.matchers.NonTransientFieldsFilter","org.axonframework.test.matchers.NullOrVoidMatcher","org.axonframework.test.package-info","org.axonframework.test.matchers.ListWithAnyOfMatcher","org.axonframework.test.fixture.AxonTestThenMessage","org.axonframework.test.fixture.AxonTestWhen$Event","org.axonframework.test.util.DescriptionUtils","org.axonframework.test.matchers.MatchAllFieldFilter","org.axonframework.test.fixture.AxonTestPhase$When"] | ["java.lang.reflect.Field","java.lang.reflect.Parameter","java.lang.reflect.Modifier","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.Method","java.lang.reflect.Executable"] |
| axoniq-spring-boot-autoconfigure-5.4.2.jar | 64 | ["io.axoniq.framework.springboot.actuator.axonserver.AxonServerStatusAggregator","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration$MultiTenancyApplies$MultiTenancyIsInactive","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$NonWebApplicationGuard","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration","io.axoniq.framework.springboot.DeadLetterQueueProcessorProperties$DlqCache","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration","io.axoniq.framework.springboot.autoconfig.DeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$StaticTenantPropertyConfigured$LegacyPropertyConfigured","io.axoniq.framework.springboot.package-info","io.axoniq.framework.springboot.actuator.axonserver.AxonServerHealthIndicator","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$MultiTenancyDoesNotApply","io.axoniq.framework.springboot.autoconfig.JpaDeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$1","io.axoniq.framework.springboot.service.connection.AxonServerTestContainerConnectionDetailsFactory","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration$MultiTenancyApplies","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$1"] | [] |

[Full data](./ReflectionUsage.csv)

### 4.5 Java Code Quality Charts


![JavaCodeQuality_AnnotatedElementsPerArtifact_Bar](./JavaCodeQuality_AnnotatedElementsPerArtifact_Bar.svg)

![JavaCodeQuality_AnnotationTypeDistribution_Bar](./JavaCodeQuality_AnnotationTypeDistribution_Bar.svg)

![JavaCodeQuality_DeprecatedElementUsageTop20_Bar](./JavaCodeQuality_DeprecatedElementUsageTop20_Bar.svg)

---

## 5. Web Framework Annotations

HTTP mapping annotations from Spring Web and Jakarta EE REST — declared REST endpoints.

### 5.1 Spring Web Request Annotations



### 5.2 Jakarta EE REST Annotations



### 5.3 Web Framework Charts



---

## 6. Duplicate Package Names

Package names in multiple artifacts. Can cause split-package issues on the module path.



---

## 7. Dependency Spread

How many distinct artifacts each internal module is depended on by (spread) and vice versa. Highly spread = critical infrastructure.

### 7.1 Spread per Dependency (most used by others)

| dependencyArtifactName | dependencyTypeIsInterface | usedInArtifacts | usedInPackages | minPackageSpread | maxPackageSpread | avgPackageSpread | stdPackageSpread | per5PackageSpread | minPackageCount | maxPackageCount | avgPackageCount | stdPackageCount | per5PackageCount | minTypeSpread | maxTypeSpread | avgTypeSpread | stdTypeSpread | per5TypeSpread |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-common-5.4.2.jar | false | 9 | 106 | 33.333333333333336 | 100 | 83.07692307692307 | 22.162806829790807 | 87.6923076923077 | 2 | 57 | 11.777777777777779 | 17.275544693133252 | 5 | 7.8125 | 72.41379310344827 | 33.76230197288979 | 18.568010289184688 | 33.54838709677419 |
| axon-common-5.4.2.jar | true | 8 | 83 | 33.333333333333336 | 100 | 64.43376068376068 | 22.275901987502888 | 66.66666666666667 | 2 | 44 | 10.375 | 14.262212811682282 | 4 | 13.68421052631579 | 31.666666666666668 | 22.46639479987155 | 5.836040147191903 | 20 |
| axon-conversion-5.4.2.jar | false | 2 | 7 | 7.6923076923076925 | 11.11111111111111 | 9.401709401709402 | 2.417459080979649 | 7.6923076923076925 | 2 | 5 | 3.5 | 2.1213203435596424 | 2 | 0.8746355685131195 | 1.2903225806451613 | 1.0824790745791404 | 0.29393510512974136 | 0.8746355685131195 |
| axon-conversion-5.4.2.jar | true | 3 | 24 | 22.22222222222222 | 50 | 31.766381766381762 | 15.796558289854095 | 23.076923076923077 | 4 | 15 | 8 | 6.082762530298219 | 5 | 2.5806451612903225 | 8.421052631578947 | 5.610867194318911 | 2.926414518204633 | 5.830903790087464 |
| axon-eventsourcing-5.4.2.jar | true | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 15.789473684210526 | 15.789473684210526 | 15.789473684210526 | 0 | 15.789473684210526 |
| axon-eventsourcing-5.4.2.jar | false | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 10.526315789473683 | 10.526315789473683 | 10.526315789473683 | 0 | 10.526315789473683 |
| axon-messaging-5.4.2.jar | true | 5 | 38 | 50 | 100 | 78.22222222222223 | 20.436592695154793 | 80 | 2 | 17 | 7.6 | 6.024948132556828 | 5 | 35.78947368421053 | 46.66666666666667 | 42.03825406718102 | 4.464511105084519 | 43.333333333333336 |
| axon-messaging-5.4.2.jar | false | 6 | 37 | 33.333333333333336 | 100 | 67.77777777777777 | 26.04838802149796 | 70 | 2 | 15 | 6.166666666666666 | 5.036533199202271 | 3 | 7.8125 | 29.677419354838708 | 18.9219078708579 | 8.390131951692203 | 18.333333333333336 |
| axon-modelling-5.4.2.jar | true | 1 | 6 | 33.33333333333333 | 33.33333333333333 | 33.33333333333333 | 0 | 33.33333333333333 | 6 | 6 | 6 | 0 | 6 | 12.258064516129032 | 12.258064516129032 | 12.258064516129032 | 0 | 12.258064516129032 |
| axon-modelling-5.4.2.jar | false | 1 | 4 | 22.22222222222222 | 22.22222222222222 | 22.22222222222222 | 0 | 22.22222222222222 | 4 | 4 | 4 | 0 | 4 | 4.516129032258064 | 4.516129032258064 | 4.516129032258064 | 0 | 4.516129032258064 |

[Full data](./InternalArtifactUsageSpreadPerDependency.csv)

### 7.2 Spread per Dependent (depends on most others)

| artifactName | dependencyTypeIsInterface | artifactDependencies | artifactDependencyPackages | dependentPackagesRate | minPackageSpread | maxPackageSpread | avgPackageSpread | stdPackageSpread | per5PackageSpread | minPackageCount | maxPackageCount | avgPackageCount | stdPackageCount | per5PackageCount | minTypeSpread | maxTypeSpread | avgTypeSpread | stdTypeSpread | per5TypeSpread |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-conversion-5.4.2.jar | false | 1 | 2 | 80 | 80 | 80 | 80 | 0 | 80 | 4 | 4 | 4 | 0 | 4 | 19.047619047619047 | 19.047619047619047 | 19.047619047619047 | 0 | 19.047619047619047 |
| axon-conversion-5.4.2.jar | true | 1 | 1 | 80 | 80 | 80 | 80 | 0 | 80 | 4 | 4 | 4 | 0 | 4 | 21.428571428571427 | 21.428571428571427 | 21.428571428571427 | 0 | 21.428571428571427 |
| axon-eventsourcing-5.4.2.jar | true | 4 | 28 | 56.94444444444444 | 22.22222222222222 | 94.44444444444444 | 56.94444444444444 | 34.65734680039426 | 33.33333333333333 | 4 | 17 | 10.25 | 6.238322424070967 | 6 | 2.5806451612903225 | 45.16129032258064 | 21.61290322580645 | 18.508371984233612 | 12.258064516129032 |
| axon-eventsourcing-5.4.2.jar | false | 4 | 22 | 45.83333333333333 | 11.11111111111111 | 83.33333333333333 | 45.83333333333333 | 34.65734680039426 | 22.22222222222222 | 2 | 15 | 8.25 | 6.238322424070967 | 4 | 1.2903225806451613 | 33.54838709677419 | 17.258064516129032 | 16.702701246451117 | 4.516129032258064 |
| axon-messaging-5.4.2.jar | false | 2 | 10 | 47.69230769230769 | 7.6923076923076925 | 87.6923076923077 | 47.69230769230769 | 56.568542494923804 | 7.6923076923076925 | 5 | 57 | 31 | 36.76955262170047 | 5 | 0.8746355685131195 | 36.44314868804665 | 18.658892128279884 | 25.15073682354484 | 0.8746355685131195 |
| axon-messaging-5.4.2.jar | true | 2 | 9 | 45.38461538461539 | 23.076923076923077 | 67.6923076923077 | 45.38461538461539 | 31.547841006784427 | 23.076923076923077 | 15 | 44 | 29.5 | 20.506096654409877 | 15 | 5.830903790087464 | 19.387755102040817 | 12.609329446064141 | 9.586141494219959 | 5.830903790087464 |
| axon-modelling-5.4.2.jar | true | 2 | 18 | 100 | 100 | 100 | 100 | 0 | 100 | 10 | 10 | 10 | 0 | 10 | 31.666666666666668 | 43.333333333333336 | 37.5 | 8.249579113843053 | 31.666666666666668 |
| axon-modelling-5.4.2.jar | false | 2 | 11 | 90 | 80 | 100 | 90 | 14.142135623730951 | 80 | 8 | 10 | 9 | 1.4142135623730951 | 8 | 18.333333333333336 | 30.833333333333336 | 24.583333333333336 | 8.838834764831844 | 18.333333333333336 |
| axon-server-connector-5.4.2.jar | false | 3 | 16 | 60 | 30 | 80 | 60 | 26.457513110645905 | 70 | 3 | 8 | 6 | 2.6457513110645907 | 7 | 10.526315789473683 | 36.84210526315789 | 24.561403508771928 | 13.245323570650436 | 26.31578947368421 |
| axon-server-connector-5.4.2.jar | true | 4 | 19 | 45 | 30 | 50 | 45 | 10 | 50 | 3 | 5 | 4.5 | 1 | 5 | 8.421052631578947 | 35.78947368421053 | 18.42105263157895 | 11.986449721079806 | 13.68421052631579 |

[Full data](./InternalArtifactUsageSpreadPerDependent.csv)

---

## 8. Glossary and Column Definitions

| Term | Definition |
|------|-----------|
| `a.fileName` | File path of the artifact (JAR/WAR/EAR) |
| `incomingDependencies` | Number of other artifacts that depend on this artifact |
| `outgoingDependencies` | Number of artifacts this artifact depends on |
| `dependency` | Name of an internal artifact that others depend upon |
| `usedByPackages` | Number of distinct packages depending on this artifact |
| `dependencyArtifactName` | Name of the dependency artifact in a spread analysis |
| `usedInArtifacts` | Number of distinct artifacts using this dependency (spread) |
| `artifactDependencies` | Number of distinct dependency artifacts used by this artifact (spread) |
| `typeName` | Simple name of a Java type (class, interface, enum, annotation type) |
| `packageName` | Simple name of a Java package |
| `fullPackageName` | Fully qualified name of a Java package |
| `artifactName` | Name of the artifact (JAR/module) containing the element |
| `methods` | Number of methods with a given effective line count |
| `effectiveLineCount` | Non-blank, non-comment lines in a method |
| `sumEffectiveLinesOfMethodCode` | Sum of effective lines of method code in a type |
| `linesInPackage` | Sum of effective lines across all methods in a package |
| `annotationName` | Fully qualified name of a Java annotation type |
| `languageElement` | Kind of code element annotated (Class, Method, Field, Type, Parameter, etc.) |
| `numberOfAnnotatedElements` | Count of distinct elements annotated with a particular annotation |
| `deprecatedElement` | Kind of deprecated code element (Class, Method, Field, etc.) |
| `numberOfElementsUsingDeprecatedElements` | Count of distinct non-deprecated elements using a deprecated element |
