---
title: "Java Report"
generated: "2026-12-03"
model_version: "v6.0.1"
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
| axon-common-5.4.2.jar | 110 | 552 | 13 | 81 | 40.74 | ["org.axonframework.common","org.axonframework.common.io","org.axonframework.common.annotation","org.axonframework.common.jdbc","org.axonframework.common.util"] | ["Assert","FutureUtils","ObjectUtils","CollectionUtils","IdentifierFactory"] |
| axon-messaging-5.4.2.jar | 44 | 220 | 33 | 119 | 52.1 | ["org.axonframework.messaging.monitoring","org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation","org.axonframework.messaging.commandhandling.configuration","org.axonframework.messaging.eventhandling"] | ["MessageMonitor","MessageMonitor$MonitorCallback","GenericCommandResultMessage","CommandBus","CommandExecutionException"] |
| axon-conversion-5.4.2.jar | 28 | 57 | 2 | 6 | 33.33 | ["org.axonframework.conversion","org.axonframework.conversion.jackson"] | ["DelegatingGeneralConverter","CachingSupplier","GeneralConverter","Converter","ConversionException"] |
| axon-modelling-5.4.2.jar | 7 | 20 | 6 | 19 | 57.89 | ["org.axonframework.modelling","org.axonframework.modelling.annotation","org.axonframework.modelling.entity","org.axonframework.modelling.entity.annotation","org.axonframework.modelling.configuration"] | ["ConcurrencyException","EntityIdResolver","EntityIdResolutionException","StateManager","EntityEvolver"] |
| axon-eventsourcing-5.4.2.jar | 6 | 20 | 3 | 25 | 48 | ["org.axonframework.eventsourcing.snapshot.store","org.axonframework.eventsourcing.snapshot.api","org.axonframework.eventsourcing.eventstore"] | ["SnapshotStore","SnapshotPolicy","Snapshot","EventStorageEngine$AppendTransaction","AppendEventsTransactionRejectedException"] |
| axon-server-connector-5.4.2.jar | 3 | 9 | 3 | 7 | 28.57 | ["io.axoniq.framework.axonserver.connector.api","io.axoniq.framework.axonserver.connector.event","io.axoniq.framework.axonserver.connector.configuration"] | ["AxonServerConfiguration$PersistentStreamSettings","AxonServerConnectionManager","AxonServerConfiguration","TagsConfiguration","PersistentStreamEventSourceFactory"] |
| axoniq-tracing-micrometer-5.4.2.jar | 1 | 1 | 2 | 3 | 0 | ["io.axoniq.framework.tracing.micrometer","io.axoniq.framework.tracing.micrometer.threadlocal"] | ["MicrometerSpanFactory","MicrometerTracingConfigurationEnhancer","MicrometerThreadLocalContextPropagationConfigurationEnhancer"] |

[Full data](./MostUsedDependenciesAcrossArtifacts.csv)

### 2.4 All Artifact Dependencies

| artifactName | packagesInArtifactCount | packagesCount | packageSpread | typesInArtifactCount | typesCount | typesSpread | dependencyArtifactName | dependencyTypeIsInterface | dependencyPackagesCount | dependencyTypesCount | someDependencyPackages | someDependencyTypes | someCallingPackages | someCallingTypes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | 65 | 57 | 87.69 | 686 | 250 | 36.44 | axon-common-5.4.2.jar | false | 8 | 40 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["Assert","FutureUtils","ObjectUtils","CollectionUtils"] | ["org.axonframework.messaging.eventhandling.processing.streaming.segmenting","org.axonframework.messaging.eventhandling.processing.streaming.token"] | ["Segment","GapAwareTrackingToken","PooledStreamingEventProcessor","WorkPackage"] |
| axon-messaging-5.4.2.jar | 65 | 44 | 67.69 | 686 | 133 | 19.39 | axon-common-5.4.2.jar | true | 8 | 26 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","JdbcUtils$SqlResultConverter","Property","TransactionalExecutor"] | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.core"] | ["EventSubscribers","InterceptingEventBus","DelegatingEventBus","SubscribableEventSource"] |
| axon-eventsourcing-5.4.2.jar | 18 | 17 | 94.44 | 155 | 70 | 45.16 | axon-messaging-5.4.2.jar | true | 16 | 40 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.configuration"] | ["CommandBus","CommandHandlingComponent","CommandHandlingModule","EventBus"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["SimpleEventSourcedEntityModule","EventSourcingConfigurer","EventStore","StorageEngineBackedEventStore"] |
| axon-eventsourcing-5.4.2.jar | 18 | 15 | 83.33 | 155 | 46 | 29.68 | axon-messaging-5.4.2.jar | false | 11 | 24 | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.annotation"] | ["SimpleEventBus","InterceptingEventBus","GenericEventMessage","EventHandler"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["EventSourcingConfigurationDefaults","InterceptingEventStore","TerminalEventMessage","AggregateBasedJpaEventStorageEngine"] |
| axon-messaging-5.4.2.jar | 65 | 15 | 23.08 | 686 | 40 | 5.83 | axon-conversion-5.4.2.jar | true | 1 | 2 | ["org.axonframework.conversion"] | ["GeneralConverter","Converter"] | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled","org.axonframework.messaging.core.configuration"] | ["PooledStreamingEventProcessor","MessagingConfigurationDefaults","ReplayContextParameterResolverFactory$ReplayContextParameterResolver","DelegatingEventConverter"] |
| axon-eventsourcing-5.4.2.jar | 18 | 14 | 77.78 | 155 | 41 | 26.45 | axon-common-5.4.2.jar | true | 6 | 18 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","PersistenceExceptionResolver","TransactionalExecutor","ComponentDescriptor"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.jpa"] | ["StorageEngineBackedEventStore","AggregateBasedJpaEventStorageEngine","ContinuousMessageStream","TracingEventStore"] |
| axon-eventsourcing-5.4.2.jar | 18 | 12 | 66.67 | 155 | 52 | 33.55 | axon-common-5.4.2.jar | false | 4 | 21 | ["org.axonframework.common","org.axonframework.common.io"] | ["Assert","FutureUtils","ObjectUtils","CollectionUtils"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["AnnotatedEventSourcedEntityModule","GenericTaggedEventMessage","StorageEngineBackedEventStore","SimpleEventSourcedEntityModule"] |
| axon-modelling-5.4.2.jar | 10 | 10 | 100 | 120 | 52 | 43.33 | axon-messaging-5.4.2.jar | true | 14 | 29 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation"] | ["CommandBus","CommandHandler","CommandMessage","CommandResultMessage"] | ["org.axonframework.modelling.configuration","org.axonframework.modelling.entity"] | ["SimpleStateBasedEntityModule","ConcreteEntityMetamodel","EntityMetamodelBuilder","PolymorphicEntityMetamodel$Builder"] |
| axon-modelling-5.4.2.jar | 10 | 10 | 100 | 120 | 37 | 30.83 | axon-common-5.4.2.jar | false | 4 | 15 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["Assert","FutureUtils","StringUtils","AxonConfigurationException"] | ["org.axonframework.modelling","org.axonframework.modelling.entity.annotation"] | ["PropertyBasedEntityIdResolver","AnnotatedEntityMetamodel","SimpleStateBasedEntityModule","InMemoryRepository"] |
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
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | WorkPackage | 234 | 23 | processEvents | 6 | onProcessingComplete |
| axon-test-5.4.2.jar | org.axonframework.test.fixture | Reporter | 224 | 45 | appendEventOverview | 11 | appendEventOverview |
| axon-eventsourcing-5.4.2.jar | org.axonframework.eventsourcing.eventstore.jpa | AggregateBasedJpaEventStorageEngine | 219 | 18 | <init> | 6 | lambda$queryBatch$16 |
| axon-modelling-5.4.2.jar | org.axonframework.modelling.entity.annotation | AnnotatedEntityMetamodel | 217 | 18 | createOptionalChildForMember | 6 | getExpectedRepresentation |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessorConfiguration | 183 | 21 | describeTo | 3 | lambda$noCapacityDelay$10 |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.core.unitofwork | UnitOfWork$UnitOfWorkProcessingContext | 183 | 22 | runNextPhase | 6 | commit |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessor | 182 | 39 | <init> | 3 | lambda$new$0 |

[Full data](./EffectiveLinesOfMethodCodePerType.csv)

### 3.3 Top Packages by Effective LOC

| artifactName | fullPackageName | linesInPackage | complexityInPackage | methodCount | maxLinesMethod | maxLinesMethodType | maxLinesMethodName | maxComplexity | maxComplexityType | maxComplexityMethod | packageName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | 1719 | 708 | 507 | 53 | Coordinator$CoordinationTask | coordinateEvents | 11 | Coordinator$CoordinationTask | coordinateWorkPackages | pooled |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.core | 1400 | 842 | 576 | 24 | AbstractMessageStream | read | 11 | AbstractMessageStream | toString | core |
| axon-server-connector-5.4.2.jar | io.axoniq.framework.axonserver.connector.event | 963 | 399 | 260 | 22 | AggregateBasedAxonServerEventStorageEngine | lambda$appendEvents$0 | 11 | AxonServerEventStorageEngine | lambda$awaitSnapshottedSourceOrFallBack$1 | event |
| axon-common-5.4.2.jar | org.axonframework.common.configuration | 789 | 425 | 307 | 26 | DefaultAxonApplication$AxonConfigurationImpl | invokeLifecycleHandlers | 8 | DefaultComponentRegistry | hasComponent | configuration |
| axon-common-5.4.2.jar | org.axonframework.common | 788 | 481 | 230 | 24 | TypeReflectionUtils | getExactDirectSuperTypesOfParameterizedTypeOrClass | 9 | ReflectionUtils | isOverrideOrSame | common |
| axon-test-5.4.2.jar | org.axonframework.test.fixture | 776 | 336 | 219 | 45 | Reporter | appendEventOverview | 11 | Reporter | appendEventOverview | fixture |
| axon-eventsourcing-5.4.2.jar | org.axonframework.eventsourcing.eventstore | 760 | 481 | 318 | 19 | AnnotationBasedTagResolver | createTagsForValue | 8 | AggregateBasedConsistencyMarker | from | eventstore |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.core.annotation | 683 | 369 | 238 | 25 | MethodInvokingMessageHandlingMember | <init> | 14 | MessageStreamResolverUtils | resolve | annotation |
| axon-messaging-5.4.2.jar | org.axonframework.messaging.queryhandling | 519 | 284 | 222 | 24 | SimpleQueryBus | emitUpdate | 5 | SimpleQueryBus | emitUpdate | queryhandling |
| axon-eventsourcing-5.4.2.jar | org.axonframework.eventsourcing.eventstore.jpa | 481 | 233 | 148 | 20 | GapAwareTrackingTokenOperations | withGapsCleaned | 8 | GapAwareTrackingTokenOperations | withGapsCleaned | jpa |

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
| axon-common-5.4.2.jar | org.jspecify.annotations.Nullable | Method | 21 | ["org.axonframework.common.annotation.AnnotationUtils.getAnnotation","org.axonframework.common.ReflectionUtils.declaringClass","org.axonframework.common.property.PropertyAccessStrategy.getProperty","org.axonframework.common.property.DirectPropertyAccessStrategy.propertyFor","org.axonframework.common.StringUtils.capitalize","org.axonframework.common.jdbc.JdbcUtils.nextAndExtract","org.axonframework.common.property.Property.getValue","org.axonframework.common.caching.Cache.get","org.axonframework.common.FutureUtils.joinAndUnwrap"] |
| axon-common-5.4.2.jar | org.jspecify.annotations.NullMarked | Interface | 16 | ["org.axonframework.common.io.package-info","org.axonframework.common.annotation.package-info","org.axonframework.common.property.package-info","org.axonframework.common.jdbc.package-info","org.axonframework.common.package-info","org.axonframework.common.util.package-info","org.axonframework.common.caching.package-info","org.axonframework.common.tx.package-info","org.axonframework.common.digest.package-info"] |
| axon-common-5.4.2.jar | java.lang.FunctionalInterface | Interface | 12 | ["org.axonframework.common.jdbc.JdbcUtils$SqlResultConverter","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.jdbc.JdbcUtils$SqlFunction","org.axonframework.common.util.ExecutorServiceFactory","org.axonframework.common.Registration","org.axonframework.common.property.Property","org.axonframework.common.lock.LockFactory","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.configuration.ConfigurationEnhancer"] |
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
| axon-messaging-5.4.2.jar | Field | 12 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.MergeTask.tokenFor","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.now","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.mergeSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.run","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$isSegmentBlockedFromClaim$30","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$advanceReleaseDeadlineFor$46","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$releaseSegmentsIfTooManyClaimed$21","org.axonframework.messaging.eventhandling.processing.streaming.pooled.SplitTask.task","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.describeTo"] |
| axon-messaging-5.4.2.jar | Parameter | 1 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment"] |
| axon-messaging-5.4.2.jar | Class | 2 | ["org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.TokenEntry","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc.JdbcTokenEntry"] |
| axon-server-connector-5.4.2.jar | Class | 1 | ["io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$LocalSegmentAdapter"] |
| axon-server-connector-5.4.2.jar | Method | 4 | ["io.axoniq.framework.axonserver.connector.query.FlowControlledResponseSender.lambda$sendResponses$3","io.axoniq.framework.axonserver.connector.query.AbstractQueryResponseMessageStream.fetchNext","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine.aggregateSourceForCriterion","io.axoniq.framework.axonserver.connector.event.ConditionConverter.convertSourcingCondition"] |

[Full data](./DeprecatedElementUsage.csv)

### 4.4 Reflection Usages

| dependentArtifactName | numberOfReflectionCaller | someReflectionCaller | someReflectionTypes |
| --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | 686 | ["org.axonframework.messaging.monitoring.MultiMessageMonitor$1","org.axonframework.messaging.core.ConcatenatingMessageStream","org.axonframework.messaging.core.reflection.ClasspathHandlerDefinitionConfigurationEnhancer","org.axonframework.messaging.eventhandling.gateway.package-info","org.axonframework.messaging.core.unitofwork.transaction.jpa.EntityManagerTransactionManager","org.axonframework.messaging.eventhandling.processing.streaming.segmenting.SequenceOverridingEventHandlingComponent","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$NoToken","org.axonframework.messaging.eventhandling.annotation.ConcludesBatch","org.axonframework.messaging.queryhandling.QueryShutdownManager$TrackedItem","org.axonframework.messaging.eventhandling.InterceptingEventSink$InterceptingPublisher","org.axonframework.messaging.tracing.configuration.MessagingTracingSettings$SpanAttributesProviders","org.axonframework.messaging.core.unitofwork.annotation.ProcessingContextParameterResolverFactory$ProcessingContextParameterResolver","org.axonframework.messaging.core.ClassBasedMessageTypeResolver","org.axonframework.messaging.eventhandling.processing.streaming.segmenting.SegmentMatcher","org.axonframework.messaging.eventhandling.annotation.EventAppenderParameterResolverFactory","org.axonframework.messaging.core.SimpleVersionedType","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$BatchProcessingEntry","org.axonframework.messaging.core.DelayedMessageStream$Single","org.axonframework.messaging.commandhandling.gateway.CommandDispatcher"] | ["java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.Type","java.lang.reflect.Method","java.lang.reflect.Member","java.lang.reflect.WildcardType","java.lang.reflect.Modifier","java.lang.reflect.AnnotatedElement","java.lang.reflect.InvocationTargetException","java.lang.reflect.Constructor","java.lang.reflect.Field"] |
| axon-conversion-5.4.2.jar | 42 | ["org.axonframework.conversion.converter.package-info","org.axonframework.conversion.jackson.ObjectNodeToJsonNodeConverter","org.axonframework.conversion.avro.AvroConverter","org.axonframework.conversion.ChainedConverter$RouteCalculator","org.axonframework.conversion.jackson.ByteArrayToJsonNodeConverter","org.axonframework.conversion.avro.AvroUtil","org.axonframework.conversion.jackson.package-info","org.axonframework.conversion.converter.ByteArrayToInputStreamConverter","org.axonframework.conversion.jackson2.JsonNodeToObjectNodeConverter","org.axonframework.conversion.ChainedConverter","org.axonframework.conversion.jackson.JacksonConverter","org.axonframework.conversion.jackson2.package-info","org.axonframework.conversion.converter.StringToByteArrayConverter","org.axonframework.conversion.DelegatingGeneralConverter","org.axonframework.conversion.Converter","org.axonframework.conversion.CachingSupplier","org.axonframework.conversion.avro.SchemaIncompatibilityChecker","org.axonframework.conversion.converter.InputStreamToByteArrayConverter","org.axonframework.conversion.converter.BlobToInputStreamConverter"] | ["java.lang.reflect.Type","java.lang.reflect.InvocationTargetException","java.lang.reflect.Method","java.lang.reflect.Constructor"] |
| axon-common-5.4.2.jar | 185 | ["org.axonframework.common.jdbc.JdbcException","org.axonframework.common.tx.MaterializingResource","org.axonframework.common.caching.JCacheAdapter$JCacheListenerAdapter","org.axonframework.common.AxonException","org.axonframework.common.digest.Digester","org.axonframework.common.configuration.DefaultComponentRegistry$1","org.axonframework.common.configuration.ConfigurationExtension","org.axonframework.common.lock.PessimisticLockFactory$PubliclyOwnedReentrantLock","org.axonframework.common.infra.ComponentDescriptorException","org.axonframework.common.configuration.InstantiatedComponentDefinition","org.axonframework.common.configuration.Component$Identifier","org.axonframework.common.ListUtils","org.axonframework.common.property.BeanPropertyAccessStrategy","org.axonframework.common.BuilderUtils","org.axonframework.common.jdbc.ConnectionWrapperFactory$ConnectionCloseHandler","org.axonframework.common.tx.package-info","org.axonframework.common.caching.AbstractCacheAdapter","org.axonframework.common.lock.package-info","org.axonframework.common.property.PropertyAccessStrategy"] | ["java.lang.reflect.Type","java.lang.reflect.Field","java.lang.reflect.AnnotatedElement","java.lang.reflect.AnnotatedType","java.lang.reflect.InvocationTargetException","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Parameter","java.lang.reflect.AccessibleObject","java.lang.reflect.Array","java.lang.reflect.GenericArrayType","java.lang.reflect.ParameterizedType","java.lang.reflect.TypeVariable","java.lang.reflect.WildcardType","java.lang.reflect.Constructor","java.lang.reflect.Executable","java.lang.reflect.Modifier","java.lang.reflect.Proxy"] |
| axoniq-tracing-micrometer-5.4.2.jar | 15 | ["io.axoniq.framework.tracing.micrometer.ProcessingContextAccessor","io.axoniq.framework.tracing.micrometer.MicrometerSpanFactory","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorGetter","io.axoniq.framework.tracing.micrometer.propagator.package-info","io.axoniq.framework.tracing.micrometer.package-info","io.axoniq.framework.tracing.micrometer.MicrometerTracingAxoniqAddon","io.axoniq.framework.tracing.micrometer.MicrometerTracingConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.threadlocal.ThreadLocalContextPropagatingUnitOfWorkFactory","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerSpanThreadLocalAccessor","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerThreadLocalContextPropagationConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorSetter","io.axoniq.framework.tracing.micrometer.MicrometerSpan","io.axoniq.framework.tracing.micrometer.RawSpanCarrier","io.axoniq.framework.tracing.micrometer.MicrometerSpan$MicrometerSpanScope","io.axoniq.framework.tracing.micrometer.threadlocal.package-info"] | [] |
| axon-modelling-5.4.2.jar | 120 | ["org.axonframework.modelling.annotation.AnnotationBasedEntityIdResolver","org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodelFactory","org.axonframework.modelling.entity.annotation.AnnotatedEntityModelRoutingKeyMatcher","org.axonframework.modelling.annotation.TargetEntityIdMemberMismatchException","org.axonframework.modelling.configuration.EntityModule","org.axonframework.modelling.entity.annotation.CommandTargetResolverDefinition","org.axonframework.modelling.repository.Repository$LifecycleManagement","org.axonframework.modelling.configuration.SimpleStateBasedEntityModule$2","org.axonframework.modelling.configuration.StateBasedEntityModule$MessagingMetamodelPhase","org.axonframework.modelling.entity.EntityMetamodel","org.axonframework.modelling.entity.annotation.AbstractEntityChildModelDefinition","org.axonframework.modelling.SimpleEntityEvolvingComponent","org.axonframework.modelling.configuration.SimpleStateBasedEntityModule$1","org.axonframework.modelling.EntityEvolver","org.axonframework.modelling.HierarchicalStateManager","org.axonframework.modelling.tracing.configuration.ModellingTracingConfigurationEnhancer","org.axonframework.modelling.MissingRepositoryException","org.axonframework.modelling.entity.child.CommandTargetResolver","org.axonframework.modelling.entity.annotation.RoutingKeyEventTargetMatcherDefinition"] | ["java.lang.reflect.AnnotatedElement","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Modifier","java.lang.reflect.Field","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.ParameterizedType","java.lang.reflect.Type"] |
| axon-server-connector-5.4.2.jar | 95 | ["io.axoniq.framework.axonserver.connector.shared.package-info","io.axoniq.framework.axonserver.connector.configuration.TopologyChange$HandlerSubscription","io.axoniq.framework.axonserver.connector.event.StreamingEventMessageStream","io.axoniq.framework.axonserver.connector.util.ProcessingInstructionUtils","io.axoniq.framework.axonserver.connector.event.package-info","io.axoniq.framework.axonserver.connector.api.command.AxonServerCommandDispatchException","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine$1","io.axoniq.framework.axonserver.connector.api.query.AxonServerRemoteQueryHandlingException","io.axoniq.framework.axonserver.connector.event.SnapshottedSourcingEventMessageStream","io.axoniq.framework.axonserver.connector.api.TagsConfiguration","io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$AxonServerUpdateCallback","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeInterceptor$1","io.axoniq.framework.axonserver.connector.shared.ExceptionFactory$1","io.axoniq.framework.axonserver.connector.event.PersistentStreamEventSourceFactory","io.axoniq.framework.axonserver.connector.event.AxonServerMessageStream","io.axoniq.framework.axonserver.connector.api.AxonServerConfiguration$FlowControlConfiguration","io.axoniq.framework.axonserver.connector.query.FlowControlledResponseSender","io.axoniq.framework.axonserver.connector.shared.MetadataConverter$1","io.axoniq.framework.axonserver.connector.api.AxonServerConfiguration$Eventhandling$ProcessorSettings"] | ["java.lang.reflect.Array"] |
| axon-update-5.4.2.jar | 29 | ["org.axonframework.update.LoggingUpdateCheckerReporter","org.axonframework.update.api.package-info","org.axonframework.update.api.UpdateCheckResponse","org.axonframework.update.api.ArtifactAvailableUpgrade","org.axonframework.update.detection.package-info","org.axonframework.update.common.package-info","org.axonframework.update.UpdateCheckerHttpClient","org.axonframework.update.common.DelayedTask","org.axonframework.update.configuration.PropertyFileUsagePropertyProvider","org.axonframework.update.detection.MachineId","org.axonframework.update.UpdateCheckerReporter","org.axonframework.update.configuration.package-info","org.axonframework.update.detection.AxonVersionDetector","org.axonframework.update.detection.TestEnvironmentDetector","org.axonframework.update.api.Artifact","org.axonframework.update.configuration.UsagePropertyProvider","org.axonframework.update.configuration.CommandLineUsagePropertyProvider","org.axonframework.update.UpdateChecker","org.axonframework.update.configuration.DefaultUsagePropertyProvider"] | ["java.lang.reflect.Method"] |
| axon-eventsourcing-5.4.2.jar | 155 | ["org.axonframework.eventsourcing.configuration.EventSourcedEntityModule$CriteriaResolverPhase","org.axonframework.eventsourcing.CriteriaResolver","org.axonframework.eventsourcing.annotation.reflection.AnnotationBasedEventSourcedEntityFactory$ScannedEntityCreator","org.axonframework.eventsourcing.handler.tracing.annotation.TracingEventTagsHandlerEnhancerDefinition","org.axonframework.eventsourcing.snapshot.inmemory.InMemorySnapshotStore","org.axonframework.eventsourcing.annotation.reflection.AnnotationBasedEventSourcedEntityFactory$IdTypeParameterResolver","org.axonframework.eventsourcing.annotation.reflection.AnnotationBasedEventSourcedEntityFactory","org.axonframework.eventsourcing.eventstore.EmptyAppendTransaction","org.axonframework.eventsourcing.annotation.reflection.InjectEntityId","org.axonframework.eventsourcing.eventstore.EventStoreTransaction","org.axonframework.eventsourcing.eventstore.AggregateBasedConsistencyMarker","org.axonframework.eventsourcing.EntityMissingAfterFirstEventException","org.axonframework.eventsourcing.eventstore.AbstractConsistencyMarker","org.axonframework.eventsourcing.eventstore.tracing.attributes.EventTagsSpanAttributesProvider","org.axonframework.eventsourcing.eventstore.SourcingStrategy$Snapshot","org.axonframework.eventsourcing.eventstore.MetadataBasedTagResolver","org.axonframework.eventsourcing.eventstore.tracing.package-info","org.axonframework.eventsourcing.annotation.AnnotationBasedEventCriteriaResolver$WrappedEventCriteriaBuilderMethod","org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngineConfiguration"] | ["java.lang.reflect.Constructor","java.lang.reflect.Executable","java.lang.reflect.Method","java.lang.reflect.Modifier","java.lang.reflect.InvocationTargetException","java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.Member"] |
| axon-test-5.4.2.jar | 79 | ["org.axonframework.test.matchers.AllFieldsFilter","org.axonframework.test.fixture.AxonTestGiven","org.axonframework.test.fixture.RecordingEventBus","org.axonframework.test.fixture.AxonTestPhase$When$Event","org.axonframework.test.fixture.AxonTestWhen$Event","org.axonframework.test.matchers.DeepEqualsMatcher","org.axonframework.test.fixture.RecordingEventSink","org.axonframework.test.matchers.NonStaticFieldsFilter","org.axonframework.test.matchers.Matchers","org.axonframework.test.matchers.MapStringEntryMatcher","org.axonframework.test.util.CallbackBehavior","org.axonframework.test.matchers.ExactClassMatcher","org.axonframework.test.fixture.AxonTestWhen$Command","org.axonframework.test.fixture.AxonTestThenNothing","org.axonframework.test.util.MessageMonitorReport$Report$Ignored","org.axonframework.test.matchers.MapStringEntryMatcher$Matching","org.axonframework.test.fixture.AxonTestThenCommand","org.axonframework.test.matchers.MatchAllFieldFilter","org.axonframework.test.fixture.AxonTestPhase$Then"] | ["java.lang.reflect.Field","java.lang.reflect.Modifier","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.Method"] |
| axoniq-spring-boot-autoconfigure-5.4.2.jar | 64 | ["io.axoniq.framework.springboot.actuator.axonserver.AxonServerHealthIndicator","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$StaticTenantPropertyConfigured","io.axoniq.framework.springboot.WorkflowProperties","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration$2","io.axoniq.framework.springboot.actuator.package-info","io.axoniq.framework.springboot.DeadLetterQueueProcessorProperties$Dlq","io.axoniq.framework.springboot.autoconfig.JpaDeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration$MultiTenancyApplies","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$StaticTenantPropertyConfigured$CurrentPropertyConfigured","io.axoniq.framework.springboot.autoconfig.package-info","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$MultiTenancyDoesNotApply$MultiTenancyDisabled","io.axoniq.framework.springboot.autoconfig.JdbcDeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ReactiveWebApplicationGuard","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration","io.axoniq.framework.springboot.service.connection.AxonServerTestContainerConnectionDetailsFactory$AxonServerContainerConnectionDetails","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration$MultiTenancyApplies$MultiTenancyIsInactive"] | [] |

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
| axon-common-5.4.2.jar | false | 9 | 106 | 33.333333333333336 | 100 | 83.07692307692307 | 22.162806829790807 | 87.6923076923077 | 2 | 57 | 11.777777777777779 | 17.27554469313325 | 5 | 7.8125 | 72.41379310344827 | 33.76230197288979 | 18.568010289184688 | 33.54838709677419 |
| axon-common-5.4.2.jar | true | 8 | 83 | 33.333333333333336 | 100 | 64.43376068376068 | 22.275901987502884 | 66.66666666666667 | 2 | 44 | 10.375 | 14.262212811682282 | 4 | 13.68421052631579 | 31.666666666666668 | 22.46639479987155 | 5.836040147191903 | 20 |
| axon-conversion-5.4.2.jar | false | 2 | 7 | 7.6923076923076925 | 11.11111111111111 | 9.401709401709402 | 2.417459080979649 | 7.6923076923076925 | 2 | 5 | 3.5 | 2.1213203435596424 | 2 | 0.8746355685131195 | 1.2903225806451613 | 1.0824790745791404 | 0.29393510512974136 | 0.8746355685131195 |
| axon-conversion-5.4.2.jar | true | 3 | 24 | 22.22222222222222 | 50 | 31.766381766381762 | 15.796558289854095 | 23.076923076923077 | 4 | 15 | 8 | 6.082762530298219 | 5 | 2.5806451612903225 | 8.421052631578947 | 5.610867194318911 | 2.926414518204633 | 5.830903790087464 |
| axon-eventsourcing-5.4.2.jar | true | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 15.789473684210526 | 15.789473684210526 | 15.789473684210526 | 0 | 15.789473684210526 |
| axon-eventsourcing-5.4.2.jar | false | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 10.526315789473683 | 10.526315789473683 | 10.526315789473683 | 0 | 10.526315789473683 |
| axon-messaging-5.4.2.jar | true | 5 | 38 | 50 | 100 | 78.22222222222223 | 20.436592695154793 | 80 | 2 | 17 | 7.6 | 6.024948132556827 | 5 | 35.78947368421053 | 46.66666666666667 | 42.03825406718102 | 4.4645111050845205 | 43.333333333333336 |
| axon-messaging-5.4.2.jar | false | 6 | 37 | 33.333333333333336 | 100 | 67.77777777777777 | 26.04838802149796 | 70 | 2 | 15 | 6.166666666666666 | 5.036533199202271 | 3 | 7.8125 | 29.677419354838708 | 18.921907870857897 | 8.390131951692203 | 18.333333333333336 |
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
| axon-modelling-5.4.2.jar | false | 2 | 11 | 90 | 80 | 100 | 90 | 14.142135623730951 | 80 | 8 | 10 | 9 | 1.4142135623730951 | 8 | 18.333333333333336 | 30.833333333333336 | 24.583333333333336 | 8.838834764831844 | 18.333333333333336 |
| axon-modelling-5.4.2.jar | true | 2 | 18 | 100 | 100 | 100 | 100 | 0 | 100 | 10 | 10 | 10 | 0 | 10 | 31.666666666666668 | 43.333333333333336 | 37.5 | 8.249579113843053 | 31.666666666666668 |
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
