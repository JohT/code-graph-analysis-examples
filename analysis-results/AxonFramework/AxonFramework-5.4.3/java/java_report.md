---
title: "Java Report"
generated: "2026-12-21"
model_version: "v6.0.5"
dataset: "AxonFramework-5.4.3"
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
| /axon-update-5.4.3.jar | 0 | 0 |
| /axon-messaging-5.4.3.jar | 6 | 1618 |
| /axon-server-connector-5.4.3.jar | 1 | 30 |
| /axoniq-spring-boot-autoconfigure-5.4.3.jar | 0 | 0 |
| /axon-conversion-5.4.3.jar | 5 | 138 |
| /axon-common-5.4.3.jar | 9 | 2246 |
| /axon-test-5.4.3.jar | 0 | 0 |
| /axon-eventsourcing-5.4.3.jar | 3 | 152 |
| /axoniq-tracing-micrometer-5.4.3.jar | 1 | 6 |
| /axon-modelling-5.4.3.jar | 2 | 82 |

[Full data](./IncomingDependencies.csv)

### 2.2 Outgoing Artifact Dependencies

| a.fileName | outgoingDependencies | outgoingDependenciesWeight |
| --- | --- | --- |
| /axon-update-5.4.3.jar | 1 | 58 |
| /axon-messaging-5.4.3.jar | 2 | 1306 |
| /axon-server-connector-5.4.3.jar | 5 | 698 |
| /axoniq-spring-boot-autoconfigure-5.4.3.jar | 6 | 164 |
| /axon-conversion-5.4.3.jar | 1 | 34 |
| /axon-common-5.4.3.jar | 0 | 0 |
| /axon-test-5.4.3.jar | 3 | 298 |
| /axon-eventsourcing-5.4.3.jar | 4 | 978 |
| /axoniq-tracing-micrometer-5.4.3.jar | 2 | 80 |
| /axon-modelling-5.4.3.jar | 3 | 656 |

[Full data](./OutgoingDependencies.csv)

### 2.3 Most Used Internal Dependencies

| dependency | usedByPackages | usedByTypes | providesPackages | providesTypes | interfaceRate | someProvidedPackages | someProvidedTypes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-common-5.4.3.jar | 111 | 554 | 13 | 81 | 40.74 | ["org.axonframework.common","org.axonframework.common.io","org.axonframework.common.annotation","org.axonframework.common.jdbc","org.axonframework.common.util"] | ["CollectionUtils","DateTimeUtils","ReflectionUtils","AxonNonTransientException","FutureUtils"] |
| axon-messaging-5.4.3.jar | 44 | 223 | 33 | 119 | 52.1 | ["org.axonframework.messaging.monitoring","org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation","org.axonframework.messaging.commandhandling.configuration","org.axonframework.messaging.eventhandling"] | ["MessageMonitor$MonitorCallback","MessageMonitor","CommandHandler","CommandExecutionException","CommandHandlingComponent"] |
| axon-conversion-5.4.3.jar | 28 | 57 | 2 | 6 | 33.33 | ["org.axonframework.conversion","org.axonframework.conversion.jackson"] | ["ConversionException","CachingSupplier","GeneralConverter","DelegatingGeneralConverter","Converter"] |
| axon-modelling-5.4.3.jar | 7 | 20 | 6 | 19 | 57.89 | ["org.axonframework.modelling","org.axonframework.modelling.annotation","org.axonframework.modelling.entity","org.axonframework.modelling.entity.annotation","org.axonframework.modelling.configuration"] | ["EntityIdResolutionException","ConcurrencyException","EntityEvolver","StateManager","EntityIdResolver"] |
| axon-eventsourcing-5.4.3.jar | 6 | 21 | 3 | 27 | 44.44 | ["org.axonframework.eventsourcing.snapshot.store","org.axonframework.eventsourcing.snapshot.api","org.axonframework.eventsourcing.eventstore"] | ["SnapshotStore","SnapshotPolicy","SnapshotMatch","SnapshotQuery","Snapshot"] |
| axon-server-connector-5.4.3.jar | 3 | 9 | 3 | 7 | 28.57 | ["io.axoniq.framework.axonserver.connector.api","io.axoniq.framework.axonserver.connector.event","io.axoniq.framework.axonserver.connector.configuration"] | ["AxonServerConfiguration","AxonServerConnectionManager","AxonServerConfiguration$PersistentStreamSettings","TagsConfiguration","PersistentStreamScheduledExecutorBuilder"] |
| axoniq-tracing-micrometer-5.4.3.jar | 1 | 1 | 2 | 3 | 0 | ["io.axoniq.framework.tracing.micrometer","io.axoniq.framework.tracing.micrometer.threadlocal"] | ["MicrometerTracingConfigurationEnhancer","MicrometerSpanFactory","MicrometerThreadLocalContextPropagationConfigurationEnhancer"] |

[Full data](./MostUsedDependenciesAcrossArtifacts.csv)

### 2.4 All Artifact Dependencies

| artifactName | packagesInArtifactCount | packagesCount | packageSpread | typesInArtifactCount | typesCount | typesSpread | dependencyArtifactName | dependencyTypeIsInterface | dependencyPackagesCount | dependencyTypesCount | someDependencyPackages | someDependencyTypes | someCallingPackages | someCallingTypes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | 65 | 57 | 87.69 | 686 | 250 | 36.44 | axon-common-5.4.3.jar | false | 8 | 40 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["CollectionUtils","DateTimeUtils","ReflectionUtils","AxonNonTransientException"] | ["org.axonframework.messaging.eventhandling.processing.streaming.token","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa"] | ["GapAwareTrackingToken","JpaTokenStore","JdbcTokenStore","TokenEntry"] |
| axon-messaging-5.4.3.jar | 65 | 44 | 67.69 | 686 | 133 | 19.39 | axon-common-5.4.3.jar | true | 8 | 26 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","JdbcUtils$SqlResultConverter","Property","MaterializationAware"] | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.tracing"] | ["InterceptingEventBus","EventSubscribers","TracingEventBus","DelegatingEventBus"] |
| axon-eventsourcing-5.4.3.jar | 18 | 17 | 94.44 | 157 | 71 | 45.22 | axon-messaging-5.4.3.jar | true | 16 | 40 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.configuration"] | ["CommandHandlingComponent","CommandBus","CommandHandlingModule","EventBus"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["SimpleEventSourcedEntityModule","EventSourcingConfigurer","StorageEngineBackedEventStore","EventStore"] |
| axon-eventsourcing-5.4.3.jar | 18 | 16 | 88.89 | 157 | 48 | 30.57 | axon-messaging-5.4.3.jar | false | 11 | 24 | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.annotation"] | ["InterceptingEventBus","SimpleEventBus","GenericEventMessage","EventHandler"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.configuration"] | ["InterceptingEventStore","EventSourcingConfigurationDefaults","TerminalEventMessage","SnapshotEventMessage"] |
| axon-messaging-5.4.3.jar | 65 | 15 | 23.08 | 686 | 40 | 5.83 | axon-conversion-5.4.3.jar | true | 1 | 2 | ["org.axonframework.conversion"] | ["GeneralConverter","Converter"] | ["org.axonframework.messaging.core.configuration","org.axonframework.messaging.eventhandling.processing.streaming.pooled"] | ["MessagingConfigurationDefaults","PooledStreamingEventProcessor","ReplayContextParameterResolverFactory$ReplayContextParameterResolver","JpaTokenStore"] |
| axon-eventsourcing-5.4.3.jar | 18 | 14 | 77.78 | 157 | 41 | 26.11 | axon-common-5.4.3.jar | true | 6 | 18 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","PersistenceExceptionResolver","TransactionalExecutor","DescribableComponent"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.jpa"] | ["StorageEngineBackedEventStore","AggregateBasedJpaEventStorageEngine","ContinuousMessageStream","TracingEventStore"] |
| axon-eventsourcing-5.4.3.jar | 18 | 13 | 72.22 | 157 | 53 | 33.76 | axon-common-5.4.3.jar | false | 4 | 21 | ["org.axonframework.common","org.axonframework.common.io"] | ["CollectionUtils","DateTimeUtils","ReflectionUtils","AxonNonTransientException"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.jpa"] | ["AggregateBasedConsistencyMarker","AggregateEventEntry","GapAwareTrackingTokenOperations","AggregateBasedJpaEventStorageEngine"] |
| axon-modelling-5.4.3.jar | 10 | 10 | 100 | 120 | 52 | 43.33 | axon-messaging-5.4.3.jar | true | 14 | 29 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation"] | ["CommandHandler","CommandHandlingComponent","CommandMessage","CommandResultMessage"] | ["org.axonframework.modelling.entity","org.axonframework.modelling.configuration"] | ["ConcreteEntityMetamodel$Builder","PolymorphicEntityMetamodel$Builder","EntityMetamodelBuilder","PolymorphicEntityMetamodelBuilder"] |
| axon-modelling-5.4.3.jar | 10 | 10 | 100 | 120 | 37 | 30.83 | axon-common-5.4.3.jar | false | 4 | 15 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["ReflectionUtils","AxonNonTransientException","FutureUtils","BuilderUtils"] | ["org.axonframework.modelling.annotation","org.axonframework.modelling.entity.annotation"] | ["AnnotationBasedEntityIdResolver","AbstractEntityChildModelDefinition","AnnotationBasedEntityEvolvingComponent","ListEntityChildModelDefinition"] |
| axon-modelling-5.4.3.jar | 10 | 10 | 100 | 120 | 38 | 31.67 | axon-common-5.4.3.jar | true | 4 | 15 | ["org.axonframework.common.property","org.axonframework.common.nullability"] | ["Property","NullabilityResolver","DescribableComponent","ComponentDescriptor"] | ["org.axonframework.modelling.entity.annotation","org.axonframework.modelling"] | ["AnnotatedEntityModelRoutingKeyMatcher","PropertyBasedEntityIdResolver","InjectEntityParameterResolverFactory","AnnotatedEntityIdResolver"] |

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
| axon-common-5.4.3.jar | 1 | 421 |
| axon-common-5.4.3.jar | 2 | 160 |
| axon-common-5.4.3.jar | 3 | 105 |
| axon-common-5.4.3.jar | 4 | 41 |
| axon-common-5.4.3.jar | 5 | 41 |
| axon-common-5.4.3.jar | 6 | 40 |
| axon-common-5.4.3.jar | 7 | 20 |
| axon-common-5.4.3.jar | 8 | 22 |
| axon-common-5.4.3.jar | 9 | 12 |
| axon-common-5.4.3.jar | 10 | 8 |

[Full data](./EffectiveMethodLineCountDistribution.csv)

### 3.2 Top Types by Effective LOC

| artifactName | packageName | typeName | sumEffectiveLinesOfMethodCode | maxEffectiveLinesOfMethodCode | methodWithMaxEffectiveLinesOfMethodCode | maxCyclomaticComplexity | methodWithMaxCyclomaticComplexity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | Coordinator$CoordinationTask | 488 | 53 | coordinateEvents | 11 | coordinateWorkPackages |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc | JdbcTokenStore | 321 | 25 | updateToken | 8 | updateToken |
| axon-common-5.4.3.jar | org.axonframework.common | ReflectionUtils | 263 | 19 | dispatchTargetOnce | 9 | fieldNameFromMember |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | WorkPackage | 234 | 23 | <init> | 6 | onProcessingComplete |
| axon-test-5.4.3.jar | org.axonframework.test.fixture | Reporter | 224 | 45 | appendEventOverview | 11 | appendEventOverview |
| axon-modelling-5.4.3.jar | org.axonframework.modelling.entity.annotation | AnnotatedEntityMetamodel | 223 | 18 | createOptionalChildForMember | 6 | getExpectedRepresentation |
| axon-eventsourcing-5.4.3.jar | org.axonframework.eventsourcing.eventstore.jpa | AggregateBasedJpaEventStorageEngine | 219 | 18 | <init> | 6 | lambda$queryBatch$16 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core | AbstractMessageStream | 191 | 24 | read | 13 | applyFetchResult |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessorConfiguration | 183 | 21 | describeTo | 3 | lambda$noCapacityDelay$10 |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.unitofwork | UnitOfWork$UnitOfWorkProcessingContext | 183 | 22 | runNextPhase | 6 | commit |

[Full data](./EffectiveLinesOfMethodCodePerType.csv)

### 3.3 Top Packages by Effective LOC

| artifactName | fullPackageName | linesInPackage | complexityInPackage | methodCount | maxLinesMethod | maxLinesMethodType | maxLinesMethodName | maxComplexity | maxComplexityType | maxComplexityMethod | packageName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.eventhandling.processing.streaming.pooled | 1719 | 708 | 507 | 53 | Coordinator$CoordinationTask | coordinateEvents | 11 | Coordinator$CoordinationTask | coordinateWorkPackages | pooled |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core | 1488 | 881 | 588 | 24 | AbstractMessageStream | read | 13 | AbstractMessageStream | applyFetchResult | core |
| axon-server-connector-5.4.3.jar | io.axoniq.framework.axonserver.connector.event | 946 | 397 | 261 | 22 | AggregateBasedAxonServerEventStorageEngine | lambda$appendEvents$0 | 10 | AxonServerEventStorageEngine | lambda$awaitSnapshottedSourceOrFallBack$1 | event |
| axon-common-5.4.3.jar | org.axonframework.common.configuration | 789 | 425 | 307 | 26 | DefaultAxonApplication$AxonConfigurationImpl | invokeLifecycleHandlers | 8 | DefaultComponentRegistry | hasComponent | configuration |
| axon-common-5.4.3.jar | org.axonframework.common | 788 | 481 | 230 | 24 | TypeReflectionUtils | getExactDirectSuperTypesOfParameterizedTypeOrClass | 9 | ReflectionUtils | fieldNameFromMember | common |
| axon-eventsourcing-5.4.3.jar | org.axonframework.eventsourcing.eventstore | 776 | 489 | 324 | 19 | AnnotationBasedTagResolver | createTagsForValue | 8 | AggregateBasedConsistencyMarker | from | eventstore |
| axon-test-5.4.3.jar | org.axonframework.test.fixture | 776 | 336 | 219 | 45 | Reporter | appendEventOverview | 11 | Reporter | appendEventOverview | fixture |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | 690 | 374 | 241 | 25 | MethodInvokingMessageHandlingMember | <init> | 14 | MessageStreamResolverUtils | resolve | annotation |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.queryhandling | 519 | 284 | 222 | 24 | SimpleQueryBus | emitUpdate | 5 | SimpleQueryBus | emitUpdate | queryhandling |
| axon-eventsourcing-5.4.3.jar | org.axonframework.eventsourcing.eventstore.jpa | 481 | 233 | 148 | 20 | GapAwareTrackingTokenOperations | withGapsCleaned | 8 | JpaPollingEventCoordinator | lambda$startCoordination$0 | jpa |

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
| org.jspecify.annotations.Nullable | Parameter | 765 | ["org.axonframework.update.api.UpdateCheckResponse.fromRequest(0)","org.axonframework.messaging.monitoring.interception.MonitoringSubscriptionQueryUpdateDispatchInterceptor.interceptOnDispatch(1)","org.axonframework.messaging.monitoring.interception.MonitoringEventDispatchInterceptor.interceptOnDispatch(1)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.commandMonitor(2)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.eventMonitor(2)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.queryMonitor(2)","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry.subscriptionQueryUpdateMonitor(2)","org.axonframework.messaging.monitoring.configuration.DefaultMessageMonitorRegistry.commandMonitor(2)","org.axonframework.messaging.monitoring.configuration.DefaultMessageMonitorRegistry.eventMonitor(2)"] |
| org.jspecify.annotations.Nullable | Method | 245 | ["org.axonframework.update.detection.AxonVersionDetector.safeDetectAxonModules","org.axonframework.update.detection.AxonVersionDetector.detectAxonModules","org.axonframework.update.detection.AxonVersionDetector.extractVersionFromJar","org.axonframework.update.configuration.UsagePropertyProvider.getUrl","org.axonframework.messaging.monitoring.MessageMonitor$MonitorCallback.complete","org.axonframework.messaging.monitoring.configuration.MessageMonitorFactory.build","org.axonframework.messaging.commandhandling.annotation.CommandDispatcherParameterResolverFactory.createInstance","org.axonframework.messaging.commandhandling.gateway.CommandGateway.sendAndWait","org.axonframework.messaging.eventhandling.annotation.EventAppenderParameterResolverFactory.createInstance"] |
| org.jspecify.annotations.NullMarked | Interface | 143 | ["org.axonframework.update.detection.package-info","org.axonframework.update.common.package-info","org.axonframework.update.package-info","org.axonframework.update.api.package-info","org.axonframework.update.configuration.package-info","org.axonframework.messaging.monitoring.package-info","org.axonframework.messaging.monitoring.interception.package-info","org.axonframework.messaging.monitoring.configuration.package-info","org.axonframework.messaging.commandhandling.annotation.package-info"] |
| org.axonframework.common.annotation.Internal | Class | 137 | ["org.axonframework.update.UpdateChecker","org.axonframework.update.UpdateCheckerHttpClient","org.axonframework.update.detection.MachineId","org.axonframework.update.common.DelayedTask","org.axonframework.update.detection.MachineUserName","org.axonframework.update.detection.KotlinVersion","org.axonframework.update.detection.AxonVersionDetector","org.axonframework.update.detection.TestEnvironmentDetector","org.axonframework.update.UpdateCheckerConfigurationEnhancer"] |
| org.jspecify.annotations.Nullable | Field | 75 | ["org.axonframework.update.UpdateChecker.delayedTask","org.axonframework.update.detection.MachineUserName.machineUserName","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.sequencingPolicy","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.eventStream","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorModule.customizedProcessorConfigurationBuilder","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor$SegmentToken.token","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.name","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.tokenStore","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.unitOfWorkFactory"] |
| java.lang.FunctionalInterface | Interface | 69 | ["org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider$EnvironmentVariableSupplier","org.axonframework.messaging.monitoring.configuration.MessageMonitorFactory","org.axonframework.messaging.commandhandling.CommandHandler","org.axonframework.messaging.commandhandling.CommandHandlingExceptionHandler","org.axonframework.messaging.commandhandling.CommandPriorityCalculator","org.axonframework.messaging.eventhandling.EventHandlingExceptionHandler","org.axonframework.messaging.eventhandling.replay.ResetHandler","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.EventHandler"] |
| java.lang.annotation.Retention | Annotation | 47 | ["org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.commandhandling.annotation.Command","org.axonframework.messaging.commandhandling.interception.annotation.CommandHandlerInterceptor","org.axonframework.messaging.eventhandling.annotation.Event","org.axonframework.messaging.eventhandling.annotation.SequenceNumber","org.axonframework.messaging.eventhandling.annotation.EventHandler","org.axonframework.messaging.eventhandling.annotation.Timestamp","org.axonframework.messaging.eventhandling.annotation.ConcludesBatch","org.axonframework.messaging.eventhandling.replay.annotation.AllowReplay"] |
| java.lang.annotation.Target | Annotation | 47 | ["org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.commandhandling.annotation.Command","org.axonframework.messaging.commandhandling.interception.annotation.CommandHandlerInterceptor","org.axonframework.messaging.eventhandling.annotation.Event","org.axonframework.messaging.eventhandling.annotation.SequenceNumber","org.axonframework.messaging.eventhandling.annotation.EventHandler","org.axonframework.messaging.eventhandling.annotation.Timestamp","org.axonframework.messaging.eventhandling.annotation.ConcludesBatch","org.axonframework.messaging.eventhandling.replay.annotation.AllowReplay"] |
| org.springframework.context.annotation.Bean | Method | 45 | ["io.axoniq.framework.springboot.autoconfig.PostgresqlAutoConfiguration.disablePostgresqlConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.persistentStreamScheduledExecutorBuilder","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.persistentStreamEventSourceFactory","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.persistentStreamConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.autoPersistentStreamsDefaultProcessorModePostProcessor","io.axoniq.framework.springboot.autoconfig.DistributedTracingAutoConfiguration.distributedTracingConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration.micrometerTracingDisablingEnhancer","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration.threadLocalContextPropagationTogglingEnhancer","io.axoniq.framework.springboot.autoconfig.JpaDeadLetterQueueAutoConfiguration.jpaDeadLetterQueueFactory"] |
| org.axonframework.common.annotation.Internal | Interface | 33 | ["org.axonframework.update.configuration.UsagePropertyProvider","org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry","org.axonframework.messaging.commandhandling.annotation.CommandHandlingMember","org.axonframework.messaging.eventhandling.annotation.EventHandlingMember","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandlerRegistry","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.replay.ReplayStatusChanged","org.axonframework.messaging.eventhandling.processing.streaming.token.store.LegacyTokenTypeMapper","org.axonframework.messaging.eventhandling.processing.streaming.progress.SegmentProgressContext"] |

[Full data](./AnnotatedCodeElements.csv)

### 4.2 Annotated Code Elements per Artifact

| artifactName | annotationName | languageElement | numberOfAnnotatedElements | examples |
| --- | --- | --- | --- | --- |
| axon-common-5.4.3.jar | org.jspecify.annotations.Nullable | Parameter | 88 | ["org.axonframework.common.annotation.AnnotationUtils.isTypeAnnotatedWithHavingAttributeValue(2)","org.axonframework.common.Assert.notNull(0)","org.axonframework.common.Assert.nonNull(0)","org.axonframework.common.Assert.assertThat(0)","org.axonframework.common.Assert.assertThat(1)","org.axonframework.common.Assert.assertNonNull(0)","org.axonframework.common.Assert.nonEmpty(0)","org.axonframework.common.StringUtils.nonEmptyOrNull(0)","org.axonframework.common.StringUtils.emptyOrNull(0)"] |
| axon-common-5.4.3.jar | org.jspecify.annotations.Nullable | Method | 21 | ["org.axonframework.common.annotation.AnnotationUtils.getAnnotation","org.axonframework.common.StringUtils.capitalize","org.axonframework.common.jdbc.JdbcUtils.nextAndExtract","org.axonframework.common.ReflectionUtils.declaringClass","org.axonframework.common.property.PropertyAccessStrategy.getProperty","org.axonframework.common.property.DirectPropertyAccessStrategy.propertyFor","org.axonframework.common.property.Property.getValue","org.axonframework.common.caching.Cache.get","org.axonframework.common.FutureUtils.joinAndUnwrap"] |
| axon-common-5.4.3.jar | org.jspecify.annotations.NullMarked | Interface | 16 | ["org.axonframework.common.io.package-info","org.axonframework.common.annotation.package-info","org.axonframework.common.jdbc.package-info","org.axonframework.common.package-info","org.axonframework.common.util.package-info","org.axonframework.common.property.package-info","org.axonframework.common.caching.package-info","org.axonframework.common.tx.package-info","org.axonframework.common.digest.package-info"] |
| axon-common-5.4.3.jar | java.lang.FunctionalInterface | Interface | 12 | ["org.axonframework.common.jdbc.JdbcUtils$SqlResultConverter","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.jdbc.JdbcUtils$SqlFunction","org.axonframework.common.util.ExecutorServiceFactory","org.axonframework.common.property.Property","org.axonframework.common.Registration","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.lock.LockFactory","org.axonframework.common.configuration.ConfigurationEnhancer"] |
| axon-common-5.4.3.jar | org.axonframework.common.annotation.Internal | Class | 8 | ["org.axonframework.common.jdbc.JdbcUtils","org.axonframework.common.tx.MaterializingResource","org.axonframework.common.nullability.NullabilityResolverChain","org.axonframework.common.nullability.AnnotationBasedNullabilityResolver","org.axonframework.common.configuration.LazyInitializedComponentDefinition","org.axonframework.common.configuration.ConfigurationExtensions","org.axonframework.common.configuration.InstantiatedComponentDefinition","org.axonframework.common.configuration.Components"] |
| axon-common-5.4.3.jar | org.axonframework.common.annotation.Internal | Interface | 6 | ["org.axonframework.common.tx.MaterializationAware","org.axonframework.common.nullability.NullabilityResolver","org.axonframework.common.configuration.ExtensibleConfigurer","org.axonframework.common.configuration.ConfigurationExtension","org.axonframework.common.configuration.Component","org.axonframework.common.configuration.ExtendedConfiguration"] |
| axon-common-5.4.3.jar | java.lang.annotation.Retention | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.4.3.jar | java.lang.annotation.Target | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.4.3.jar | java.lang.annotation.Documented | Annotation | 2 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope"] |
| axon-common-5.4.3.jar | org.jspecify.annotations.Nullable | Field | 2 | ["org.axonframework.common.configuration.DefaultComponentRegistry$LocalConfiguration.parent","org.axonframework.common.configuration.Component$Identifier.name"] |

[Full data](./AnnotatedCodeElementsPerArtifact.csv)

### 4.3 Deprecated Element Usages

| artifactName | deprecatedElement | numberOfElementsUsingDeprecatedElements | someElementsUsingDeprecatedElements |
| --- | --- | --- | --- |
| axon-eventsourcing-5.4.3.jar | Method | 2 | ["org.axonframework.eventsourcing.snapshot.store.SnapshotStore.loadFirstAcceptable","org.axonframework.eventsourcing.snapshot.store.tracing.TracingSnapshotStore.lambda$load$2"] |
| axon-messaging-5.4.3.jar | Method | 4 | ["org.axonframework.messaging.core.HandlerExecutionException.resolveDetails","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.spawnWorker","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.releaseSegment"] |
| axon-messaging-5.4.3.jar | Field | 12 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.MergeTask.tokenFor","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.mergeSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$releaseSegmentsIfTooManyClaimed$21","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.run","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$advanceReleaseDeadlineFor$46","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$isSegmentBlockedFromClaim$30","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.now","org.axonframework.messaging.eventhandling.processing.streaming.pooled.SplitTask.task","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.describeTo","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.<init>"] |
| axon-messaging-5.4.3.jar | Parameter | 1 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment"] |
| axon-messaging-5.4.3.jar | Class | 2 | ["org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc.JdbcTokenEntry","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.TokenEntry"] |
| axon-server-connector-5.4.3.jar | Method | 4 | ["io.axoniq.framework.axonserver.connector.query.AbstractQueryResponseMessageStream.fetchNext","io.axoniq.framework.axonserver.connector.query.FlowControlledResponseSender.lambda$sendResponses$3","io.axoniq.framework.axonserver.connector.event.ConditionConverter.convertSourcingCondition","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine.aggregateSourceForCriterion"] |
| axon-server-connector-5.4.3.jar | Class | 1 | ["io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$LocalSegmentAdapter"] |

[Full data](./DeprecatedElementUsage.csv)

### 4.4 Reflection Usages

| dependentArtifactName | numberOfReflectionCaller | someReflectionCaller | someReflectionTypes |
| --- | --- | --- | --- |
| axon-update-5.4.3.jar | 29 | ["org.axonframework.update.UpdateCheckerReporter","org.axonframework.update.UpdateChecker","org.axonframework.update.configuration.UsagePropertyProvider","org.axonframework.update.detection.MachineId","org.axonframework.update.api.package-info","org.axonframework.update.LoggingUpdateCheckerReporter","org.axonframework.update.common.DelayedTask","org.axonframework.update.detection.MachineUserName","org.axonframework.update.configuration.CommandLineUsagePropertyProvider","org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider","org.axonframework.update.api.DetectedVulnerability","org.axonframework.update.detection.KotlinVersion","org.axonframework.update.api.UpdateCheckResponse","org.axonframework.update.configuration.package-info","org.axonframework.update.detection.package-info","org.axonframework.update.api.Artifact","org.axonframework.update.UpdateCheckerConfigurationEnhancer","org.axonframework.update.configuration.PropertyFileUsagePropertyProvider","org.axonframework.update.configuration.DefaultUsagePropertyProvider"] | ["java.lang.reflect.Method"] |
| axon-messaging-5.4.3.jar | 686 | ["org.axonframework.messaging.monitoring.interception.MonitoringEventDispatchInterceptor","org.axonframework.messaging.queryhandling.MonoSinkWrapper","org.axonframework.messaging.eventhandling.conversion.package-info","org.axonframework.messaging.core.ConversionCache","org.axonframework.messaging.core.AbstractMessageStream$FetchResult$NotReady","org.axonframework.messaging.commandhandling.CommandHandler","org.axonframework.messaging.queryhandling.configuration.QueryHandlingModule","org.axonframework.messaging.queryhandling.QueryUpdateEmitter","org.axonframework.messaging.core.unitofwork.annotation.package-info","org.axonframework.messaging.eventhandling.SimpleEventHandlingComponent","org.axonframework.messaging.commandhandling.NoHandlerForCommandException","org.axonframework.messaging.eventhandling.processing.streaming.token.store.inmemory.InMemoryTokenStore$ProcessAndSegmentId","org.axonframework.messaging.eventhandling.replay.annotation.ReplayAwareMessageHandlerWrapper$ReplayBlockingMessageHandlingMember","org.axonframework.messaging.commandhandling.gateway.CommandResult","org.axonframework.messaging.eventhandling.InterceptingEventSink$InterceptingPublisher","org.axonframework.messaging.core.sequencing.RoutingKeySequencingPolicy","org.axonframework.messaging.core.annotation.HandlerTypeResolver","org.axonframework.messaging.core.sequencing.MetadataSequencingPolicy","org.axonframework.messaging.core.retry.MaxAttemptsPolicy"] | ["java.lang.reflect.Type","java.lang.reflect.Method","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.InvocationTargetException","java.lang.reflect.Modifier","java.lang.reflect.Constructor","java.lang.reflect.Member","java.lang.reflect.WildcardType"] |
| axon-server-connector-5.4.3.jar | 96 | ["io.axoniq.framework.axonserver.connector.event.EventProcessorControlService$AxonProcessorInstructionHandler","io.axoniq.framework.axonserver.connector.query.AggregatingResponseSender","io.axoniq.framework.axonserver.connector.event.StreamingEventMessageStream","io.axoniq.framework.axonserver.connector.command.CommandConverter","io.axoniq.framework.axonserver.connector.api.ConnectorLifecycle","io.axoniq.framework.axonserver.connector.command.package-info","io.axoniq.framework.axonserver.connector.event.PersistentStreamContextCustomizer","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeInterceptor$1$1","io.axoniq.framework.axonserver.connector.snapshot.AxonServerSnapshotStore","io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$AxonServerUpdateCallback","io.axoniq.framework.axonserver.connector.event.PersistentStreamConnection","io.axoniq.framework.axonserver.connector.query.QueryUpdateMessageStream","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine$AggregateSource","io.axoniq.framework.axonserver.connector.event.SourcingEventMessageStream","io.axoniq.framework.axonserver.connector.event.EventProcessorControlService","io.axoniq.framework.axonserver.connector.event.AxonServerMessageStream","io.axoniq.framework.axonserver.connector.api.query.AxonServerQueryDispatchException","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeInterceptor","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine$1"] | ["java.lang.reflect.Array"] |
| axoniq-spring-boot-autoconfigure-5.4.3.jar | 64 | ["io.axoniq.framework.springboot.WorkflowProperties$SnapshotProperties","io.axoniq.framework.springboot.autoconfig.JdbcDeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.actuator.HealthStatus","io.axoniq.framework.springboot.DistributedTracingProperties","io.axoniq.framework.springboot.service.connection.package-info","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$MultiTenancyDoesNotApply$AxonServerDisabled","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration$1","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$MultiTenancyDoesNotApply","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration$1","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration$MultiTenancyDoesNotApply$MultiTenancyDisabled","io.axoniq.framework.springboot.service.connection.AxonServerConnectionDetails","io.axoniq.framework.springboot.autoconfig.DeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.DeadLetterQueueProcessorProperties$DlqCache","io.axoniq.framework.springboot.autoconfig.PersistentStreamConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration$MultiTenancyApplies$MultiTenancyIsInactive","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ConnectorConfiguration","io.axoniq.framework.springboot.autoconfig.WorkflowAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$NonWebApplicationGuard"] | [] |
| axon-conversion-5.4.3.jar | 42 | ["org.axonframework.conversion.jackson.ObjectNodeToJsonNodeConverter","org.axonframework.conversion.avro.SchemaIncompatibilityChecker","org.axonframework.conversion.jackson2.package-info","org.axonframework.conversion.ChainedConverter$RouteCalculator","org.axonframework.conversion.avro.ByteArrayToGenericRecordConverter","org.axonframework.conversion.Converter","org.axonframework.conversion.avro.AvroConverterConfiguration","org.axonframework.conversion.avro.AvroConverter","org.axonframework.conversion.jackson.JacksonConverter$1","org.axonframework.conversion.converter.ByteArrayToStringConverter","org.axonframework.conversion.jackson2.JsonNodeToObjectNodeConverter","org.axonframework.conversion.jackson.JsonNodeToByteArrayConverter","org.axonframework.conversion.jackson.ByteArrayToJsonNodeConverter","org.axonframework.conversion.ConversionException","org.axonframework.conversion.converter.package-info","org.axonframework.conversion.avro.DefaultSchemaIncompatibilityChecker","org.axonframework.conversion.PassThroughConverter","org.axonframework.conversion.ContentTypeConverter","org.axonframework.conversion.converter.ByteArrayToInputStreamConverter"] | ["java.lang.reflect.Type","java.lang.reflect.InvocationTargetException","java.lang.reflect.Method","java.lang.reflect.Constructor"] |
| axon-common-5.4.3.jar | 185 | ["org.axonframework.common.configuration.AbstractComponent$HandlerRegistration","org.axonframework.common.caching.AbstractCacheAdapter","org.axonframework.common.configuration.ExtensibleConfigurer","org.axonframework.common.annotation.AnnotationUtils","org.axonframework.common.configuration.ComponentFactory","org.axonframework.common.MemberAccessibilityCallback","org.axonframework.common.function.ThrowingConsumer","org.axonframework.common.CollectionUtils","org.axonframework.common.configuration.LifecycleHandler","org.axonframework.common.caching.WeakReferenceCache$Entry","org.axonframework.common.configuration.ModuleBuilder","org.axonframework.common.digest.Digester","org.axonframework.common.configuration.DecoratorDefinition$2","org.axonframework.common.configuration.LazyInitializedComponentDefinition","org.axonframework.common.lifecycle.ShutdownLatch","org.axonframework.common.configuration.DecoratorDefinition","org.axonframework.common.jdbc.Oracle11Utils","org.axonframework.common.tx.package-info","org.axonframework.common.configuration.AxonConfiguration"] | ["java.lang.reflect.AnnotatedElement","java.lang.reflect.AnnotatedType","java.lang.reflect.InvocationTargetException","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Parameter","java.lang.reflect.AccessibleObject","java.lang.reflect.Field","java.lang.reflect.ParameterizedType","java.lang.reflect.Type","java.lang.reflect.TypeVariable","java.lang.reflect.Executable","java.lang.reflect.Constructor","java.lang.reflect.Modifier","java.lang.reflect.Array","java.lang.reflect.GenericArrayType","java.lang.reflect.WildcardType","java.lang.reflect.Proxy"] |
| axon-test-5.4.3.jar | 79 | ["org.axonframework.test.FixtureResourceParameterResolverFactory$FailingParameterResolver","org.axonframework.test.fixture.AxonTestWhen$Command","org.axonframework.test.fixture.AxonTestPhase$When$Command","org.axonframework.test.matchers.Matchers","org.axonframework.test.matchers.NonStaticFieldsFilter","org.axonframework.test.util.RecordingMessageMonitor$1","org.axonframework.test.fixture.MessagesRecordingConfigurationEnhancer","org.axonframework.test.util.CallbackBehavior","org.axonframework.test.util.DefaultCallbackBehavior","org.axonframework.test.extension.AxonFrameworkExtension","org.axonframework.test.matchers.PayloadMatcher","org.axonframework.test.fixture.AxonTestPhase$Then$Nothing","org.axonframework.test.fixture.AxonTestThenEvent","org.axonframework.test.util.MessageMonitorReport$Report","org.axonframework.test.matchers.FieldFilter","org.axonframework.test.fixture.RecordingEventSink","org.axonframework.test.matchers.ExactSequenceMatcher","org.axonframework.test.fixture.AxonTestThenMessage","org.axonframework.test.fixture.AxonTestWhen$Event"] | ["java.lang.reflect.Field","java.lang.reflect.Modifier","java.lang.reflect.Parameter","java.lang.reflect.Executable","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.Method"] |
| axon-eventsourcing-5.4.3.jar | 157 | ["org.axonframework.eventsourcing.eventstore.inmemory.InMemoryEventStorageEngine$MapBackedMessageStream","org.axonframework.eventsourcing.configuration.SnapshotSourcingConfigurationEnhancer","org.axonframework.eventsourcing.snapshot.store.tracing.TracingSnapshotStore","org.axonframework.eventsourcing.handler.tracing.TracingEntityLifecycleHandler","org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine$TokenAndEventBatch","org.axonframework.eventsourcing.snapshot.api.SnapshotQuery","org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine$TokenAndEvent","org.axonframework.eventsourcing.annotation.package-info","org.axonframework.eventsourcing.eventstore.jpa.package-info","org.axonframework.eventsourcing.eventstore.AnnotationBasedTagResolver","org.axonframework.eventsourcing.eventstore.EventTypeResolver","org.axonframework.eventsourcing.snapshot.api.SnapshotPolicy","org.axonframework.eventsourcing.handler.EntityLifecycleHandler","org.axonframework.eventsourcing.eventstore.TooManyTagsOnEventMessageException","org.axonframework.eventsourcing.configuration.package-info","org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine$3","org.axonframework.eventsourcing.handler.package-info","org.axonframework.eventsourcing.annotation.reflection.ForcedEntityCreator","org.axonframework.eventsourcing.snapshot.api.EvolutionResult"] | ["java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Constructor","java.lang.reflect.Executable","java.lang.reflect.InvocationTargetException","java.lang.reflect.Modifier"] |
| axoniq-tracing-micrometer-5.4.3.jar | 15 | ["io.axoniq.framework.tracing.micrometer.MicrometerSpan$MicrometerSpanScope","io.axoniq.framework.tracing.micrometer.MicrometerSpanFactory","io.axoniq.framework.tracing.micrometer.MicrometerTracingConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.propagator.package-info","io.axoniq.framework.tracing.micrometer.threadlocal.package-info","io.axoniq.framework.tracing.micrometer.ProcessingContextAccessor","io.axoniq.framework.tracing.micrometer.RawSpanCarrier","io.axoniq.framework.tracing.micrometer.MicrometerSpan","io.axoniq.framework.tracing.micrometer.package-info","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerThreadLocalContextPropagationConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.threadlocal.ThreadLocalContextPropagatingUnitOfWorkFactory","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorSetter","io.axoniq.framework.tracing.micrometer.MicrometerTracingAxoniqAddon","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorGetter","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerSpanThreadLocalAccessor"] | [] |
| axon-modelling-5.4.3.jar | 120 | ["org.axonframework.modelling.configuration.EntityModule","org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodelFactory","org.axonframework.modelling.entity.annotation.EntityChildModelDefinition","org.axonframework.modelling.entity.annotation.AnnotatedEntityIdResolver","org.axonframework.modelling.entity.child.AbstractEntityChildMetamodel$Builder","org.axonframework.modelling.entity.annotation.AnnotatedEntityIdResolverDefinition","org.axonframework.modelling.configuration.StateBasedEntityModule$PersisterPhase","org.axonframework.modelling.entity.child.EntityChildMetamodel","org.axonframework.modelling.RepositoryAlreadyRegisteredException","org.axonframework.modelling.repository.InMemoryRepository","org.axonframework.modelling.entity.EntityMetamodel","org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel$EntityDispatchHandlingMember","org.axonframework.modelling.entity.annotation.package-info","org.axonframework.modelling.entity.child.ChildEntityFieldDefinition","org.axonframework.modelling.annotation.AnnotationBasedEntityIdResolverDefinition","org.axonframework.modelling.entity.PolymorphicEntityMetamodelBuilder","org.axonframework.modelling.annotation.InjectEntityParameterResolver$MissingEntityStrategy","org.axonframework.modelling.annotation.AnnotationBasedEntityIdResolver","org.axonframework.modelling.tracing.package-info"] | ["java.lang.reflect.Member","java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.Method","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.ParameterizedType","java.lang.reflect.Type","java.lang.reflect.Modifier"] |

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
| axon-common-5.4.3.jar | false | 9 | 108 | 33.333333333333336 | 100 | 84.80531813865146 | 21.764717609150512 | 90 | 2 | 57 | 12.000000000000002 | 17.255433926737396 | 5 | 7.8125 | 72.41379310344827 | 33.858687464390606 | 18.58266630096963 | 33.75796178343949 |
| axon-common-5.4.3.jar | true | 8 | 83 | 33.333333333333336 | 100 | 64.43376068376068 | 22.275901987502884 | 66.66666666666667 | 2 | 44 | 10.375 | 14.262212811682282 | 4 | 13.541666666666668 | 31.666666666666668 | 22.406456414703268 | 5.83509852168604 | 20 |
| axon-conversion-5.4.3.jar | false | 2 | 7 | 7.6923076923076925 | 11.11111111111111 | 9.401709401709402 | 2.4174590809796497 | 7.6923076923076925 | 2 | 5 | 3.5 | 2.1213203435596424 | 2 | 0.8746355685131195 | 1.2738853503184713 | 1.0742604594157954 | 0.2823122281018137 | 0.8746355685131195 |
| axon-conversion-5.4.3.jar | true | 3 | 24 | 22.22222222222222 | 50 | 31.766381766381762 | 15.796558289854095 | 23.076923076923077 | 4 | 15 | 8 | 6.082762530298219 | 5 | 2.5477707006369426 | 8.333333333333334 | 5.570669274685914 | 2.901547043642048 | 5.830903790087464 |
| axon-eventsourcing-5.4.3.jar | true | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 15.625000000000002 | 15.625000000000002 | 15.625000000000002 | 0 | 15.625000000000002 |
| axon-eventsourcing-5.4.3.jar | false | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 11.458333333333334 | 11.458333333333334 | 11.458333333333334 | 0 | 11.458333333333334 |
| axon-messaging-5.4.3.jar | true | 5 | 38 | 50 | 100 | 78.22222222222223 | 20.436592695154797 | 80 | 2 | 17 | 7.6 | 6.024948132556827 | 5 | 35.41666666666667 | 46.66666666666667 | 41.97602058641726 | 4.606925248089838 | 43.333333333333336 |
| axon-messaging-5.4.3.jar | false | 6 | 38 | 33.333333333333336 | 100 | 68.70370370370371 | 26.79982187767107 | 70 | 2 | 16 | 6.333333333333333 | 5.391351098441528 | 3 | 7.8125 | 30.573248407643312 | 19.199136689600188 | 8.758110816510712 | 18.333333333333336 |
| axon-modelling-5.4.3.jar | false | 1 | 4 | 22.22222222222222 | 22.22222222222222 | 22.22222222222222 | 0 | 22.22222222222222 | 4 | 4 | 4 | 0 | 4 | 4.45859872611465 | 4.45859872611465 | 4.45859872611465 | 0 | 4.45859872611465 |
| axon-modelling-5.4.3.jar | true | 1 | 6 | 33.33333333333333 | 33.33333333333333 | 33.33333333333333 | 0 | 33.33333333333333 | 6 | 6 | 6 | 0 | 6 | 12.101910828025478 | 12.101910828025478 | 12.101910828025478 | 0 | 12.101910828025478 |

[Full data](./InternalArtifactUsageSpreadPerDependency.csv)

### 7.2 Spread per Dependent (depends on most others)

| artifactName | dependencyTypeIsInterface | artifactDependencies | artifactDependencyPackages | dependentPackagesRate | minPackageSpread | maxPackageSpread | avgPackageSpread | stdPackageSpread | per5PackageSpread | minPackageCount | maxPackageCount | avgPackageCount | stdPackageCount | per5PackageCount | minTypeSpread | maxTypeSpread | avgTypeSpread | stdTypeSpread | per5TypeSpread |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-conversion-5.4.3.jar | false | 1 | 2 | 80 | 80 | 80 | 80 | 0 | 80 | 4 | 4 | 4 | 0 | 4 | 19.047619047619047 | 19.047619047619047 | 19.047619047619047 | 0 | 19.047619047619047 |
| axon-conversion-5.4.3.jar | true | 1 | 1 | 80 | 80 | 80 | 80 | 0 | 80 | 4 | 4 | 4 | 0 | 4 | 21.428571428571427 | 21.428571428571427 | 21.428571428571427 | 0 | 21.428571428571427 |
| axon-eventsourcing-5.4.3.jar | true | 4 | 28 | 56.94444444444444 | 22.22222222222222 | 94.44444444444444 | 56.94444444444444 | 34.65734680039426 | 33.33333333333333 | 4 | 17 | 10.25 | 6.238322424070967 | 6 | 2.5477707006369426 | 45.22292993630573 | 21.496815286624205 | 18.543493300674914 | 12.101910828025478 |
| axon-eventsourcing-5.4.3.jar | false | 4 | 22 | 48.61111111111111 | 11.11111111111111 | 88.88888888888889 | 48.61111111111111 | 37.78186252426512 | 22.22222222222222 | 2 | 16 | 8.75 | 6.800735254367722 | 4 | 1.2738853503184713 | 33.75796178343949 | 17.515923566878982 | 17.01563080279332 | 4.45859872611465 |
| axon-messaging-5.4.3.jar | false | 2 | 10 | 47.69230769230769 | 7.6923076923076925 | 87.6923076923077 | 47.69230769230769 | 56.568542494923804 | 7.6923076923076925 | 5 | 57 | 31 | 36.76955262170047 | 5 | 0.8746355685131195 | 36.44314868804665 | 18.658892128279884 | 25.15073682354484 | 0.8746355685131195 |
| axon-messaging-5.4.3.jar | true | 2 | 9 | 45.38461538461539 | 23.076923076923077 | 67.6923076923077 | 45.38461538461539 | 31.547841006784427 | 23.076923076923077 | 15 | 44 | 29.5 | 20.506096654409877 | 15 | 5.830903790087464 | 19.387755102040817 | 12.609329446064141 | 9.586141494219959 | 5.830903790087464 |
| axon-modelling-5.4.3.jar | true | 2 | 18 | 100 | 100 | 100 | 100 | 0 | 100 | 10 | 10 | 10 | 0 | 10 | 31.666666666666668 | 43.333333333333336 | 37.5 | 8.249579113843053 | 31.666666666666668 |
| axon-modelling-5.4.3.jar | false | 2 | 11 | 90 | 80 | 100 | 90 | 14.142135623730951 | 80 | 8 | 10 | 9 | 1.4142135623730951 | 8 | 18.333333333333336 | 30.833333333333336 | 24.583333333333336 | 8.838834764831844 | 18.333333333333336 |
| axon-server-connector-5.4.3.jar | false | 3 | 16 | 63.333333333333336 | 30 | 90 | 63.33333333333333 | 30.550504633038933 | 70 | 3 | 9 | 6.333333333333333 | 3.055050463303893 | 7 | 11.458333333333334 | 37.5 | 25.347222222222225 | 13.10735145012283 | 27.083333333333336 |
| axon-server-connector-5.4.3.jar | true | 4 | 19 | 45 | 30 | 50 | 45 | 10 | 50 | 3 | 5 | 4.5 | 1 | 5 | 8.333333333333334 | 35.41666666666667 | 18.229166666666668 | 11.86159086981856 | 13.541666666666668 |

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
