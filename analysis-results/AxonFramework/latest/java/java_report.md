---
title: "Java Report"
generated: "2026-12-27"
model_version: "v6.0.7"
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
| /axon-test-5.4.3.jar | 0 | 0 |
| /axon-messaging-5.4.3.jar | 6 | 1618 |
| /axon-modelling-5.4.3.jar | 2 | 82 |
| /axon-server-connector-5.4.3.jar | 1 | 30 |
| /axon-common-5.4.3.jar | 9 | 2246 |
| /axon-conversion-5.4.3.jar | 5 | 138 |
| /axoniq-tracing-micrometer-5.4.3.jar | 1 | 6 |
| /axoniq-spring-boot-autoconfigure-5.4.3.jar | 0 | 0 |
| /axon-eventsourcing-5.4.3.jar | 3 | 152 |
| /axon-update-5.4.3.jar | 0 | 0 |

[Full data](./IncomingDependencies.csv)

### 2.2 Outgoing Artifact Dependencies

| a.fileName | outgoingDependencies | outgoingDependenciesWeight |
| --- | --- | --- |
| /axon-test-5.4.3.jar | 3 | 298 |
| /axon-messaging-5.4.3.jar | 2 | 1306 |
| /axon-modelling-5.4.3.jar | 3 | 656 |
| /axon-server-connector-5.4.3.jar | 5 | 698 |
| /axon-common-5.4.3.jar | 0 | 0 |
| /axon-conversion-5.4.3.jar | 1 | 34 |
| /axoniq-tracing-micrometer-5.4.3.jar | 2 | 80 |
| /axoniq-spring-boot-autoconfigure-5.4.3.jar | 6 | 164 |
| /axon-eventsourcing-5.4.3.jar | 4 | 978 |
| /axon-update-5.4.3.jar | 1 | 58 |

[Full data](./OutgoingDependencies.csv)

### 2.3 Most Used Internal Dependencies

| dependency | usedByPackages | usedByTypes | providesPackages | providesTypes | interfaceRate | someProvidedPackages | someProvidedTypes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-common-5.4.3.jar | 111 | 554 | 13 | 81 | 40.74 | ["org.axonframework.common","org.axonframework.common.io","org.axonframework.common.annotation","org.axonframework.common.jdbc","org.axonframework.common.util"] | ["AxonException","ProcessUtils","DateTimeUtils","ExceptionUtils","ConstructorUtils"] |
| axon-messaging-5.4.3.jar | 44 | 223 | 33 | 119 | 52.1 | ["org.axonframework.messaging.monitoring","org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation","org.axonframework.messaging.commandhandling.configuration","org.axonframework.messaging.eventhandling"] | ["MessageMonitor$MonitorCallback","MessageMonitor","CommandDispatchException","CommandHandler","CommandMessage"] |
| axon-conversion-5.4.3.jar | 28 | 57 | 2 | 6 | 33.33 | ["org.axonframework.conversion","org.axonframework.conversion.jackson"] | ["CachingSupplier","Converter","GeneralConverter","DelegatingGeneralConverter","ConversionException"] |
| axon-modelling-5.4.3.jar | 7 | 20 | 6 | 19 | 57.89 | ["org.axonframework.modelling","org.axonframework.modelling.annotation","org.axonframework.modelling.entity","org.axonframework.modelling.entity.annotation","org.axonframework.modelling.configuration"] | ["EntityIdResolutionException","EntityEvolver","StateManager","EntityIdResolver","ConcurrencyException"] |
| axon-eventsourcing-5.4.3.jar | 6 | 21 | 3 | 27 | 44.44 | ["org.axonframework.eventsourcing.snapshot.store","org.axonframework.eventsourcing.snapshot.api","org.axonframework.eventsourcing.eventstore"] | ["SnapshotStore","Snapshot","SnapshotPolicy","SnapshotQuery","SnapshotMatch"] |
| axon-server-connector-5.4.3.jar | 3 | 9 | 3 | 7 | 28.57 | ["io.axoniq.framework.axonserver.connector.api","io.axoniq.framework.axonserver.connector.event","io.axoniq.framework.axonserver.connector.configuration"] | ["AxonServerConnectionManager","TagsConfiguration","AxonServerConfiguration$PersistentStreamSettings","AxonServerConfiguration","PersistentStreamEventSourceFactory"] |
| axoniq-tracing-micrometer-5.4.3.jar | 1 | 1 | 2 | 3 | 0.0 | ["io.axoniq.framework.tracing.micrometer","io.axoniq.framework.tracing.micrometer.threadlocal"] | ["MicrometerSpanFactory","MicrometerTracingConfigurationEnhancer","MicrometerThreadLocalContextPropagationConfigurationEnhancer"] |

[Full data](./MostUsedDependenciesAcrossArtifacts.csv)

### 2.4 All Artifact Dependencies

| artifactName | packagesInArtifactCount | packagesCount | packageSpread | typesInArtifactCount | typesCount | typesSpread | dependencyArtifactName | dependencyTypeIsInterface | dependencyPackagesCount | dependencyTypesCount | someDependencyPackages | someDependencyTypes | someCallingPackages | someCallingTypes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | 65 | 57 | 87.69 | 686 | 250 | 36.44 | axon-common-5.4.3.jar | false | 8 | 40 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["AxonException","ProcessUtils","DateTimeUtils","ExceptionUtils"] | ["org.axonframework.messaging.eventhandling.processing","org.axonframework.messaging.eventhandling"] | ["EventProcessingException","TransactionMethodExecutionException","HandlerExecutionException","MessageHandlerInvocationException"] |
| axon-messaging-5.4.3.jar | 65 | 44 | 67.69 | 686 | 133 | 19.39 | axon-common-5.4.3.jar | true | 8 | 26 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","JdbcUtils$SqlResultConverter","Property","MaterializationAware"] | ["org.axonframework.messaging.eventhandling.tracing","org.axonframework.messaging.eventhandling"] | ["TracingEventBus","InterceptingEventBus","EventSubscribers","SubscribingEventProcessor"] |
| axon-eventsourcing-5.4.3.jar | 18 | 17 | 94.44 | 157 | 71 | 45.22 | axon-messaging-5.4.3.jar | true | 16 | 40 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.configuration"] | ["CommandHandlingComponent","CommandBus","CommandHandlingModule","EventBus"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["SimpleEventSourcedEntityModule","EventSourcingConfigurer","StorageEngineBackedEventStore","EventStore"] |
| axon-eventsourcing-5.4.3.jar | 18 | 16 | 88.89 | 157 | 48 | 30.57 | axon-messaging-5.4.3.jar | false | 11 | 24 | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.annotation"] | ["GenericEventMessage","InterceptingEventBus","SimpleEventBus","EventHandler"] | ["org.axonframework.eventsourcing.eventstore.jpa","org.axonframework.eventsourcing.eventstore"] | ["AggregateBasedJpaEventStorageEngine","TerminalEventMessage","SnapshotEventMessage","InterceptingEventStore"] |
| axon-messaging-5.4.3.jar | 65 | 15 | 23.08 | 686 | 40 | 5.83 | axon-conversion-5.4.3.jar | true | 1 | 2 | ["org.axonframework.conversion"] | ["Converter","GeneralConverter"] | ["org.axonframework.messaging.queryhandling","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc"] | ["QueryResponseMessage","JdbcTokenStore","Message","ReplayContextParameterResolverFactory$ReplayContextParameterResolver"] |
| axon-eventsourcing-5.4.3.jar | 18 | 14 | 77.78 | 157 | 41 | 26.11 | axon-common-5.4.3.jar | true | 6 | 18 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","PersistenceExceptionResolver","TransactionalExecutor","DescribableComponent"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.tracing"] | ["ContinuousMessageStream","TracingEventStore","StorageEngineBackedEventStore","InterceptingEventStore"] |
| axon-eventsourcing-5.4.3.jar | 18 | 13 | 72.22 | 157 | 53 | 33.76 | axon-common-5.4.3.jar | false | 4 | 21 | ["org.axonframework.common","org.axonframework.common.io"] | ["DateTimeUtils","ExceptionUtils","ConstructorUtils","ReflectionUtils"] | ["org.axonframework.eventsourcing.eventstore.jpa","org.axonframework.eventsourcing.configuration"] | ["AggregateEventEntry","AggregateBasedJpaEventStorageEngine","GapAwareTrackingTokenOperations","SQLErrorCodesResolver"] |
| axon-modelling-5.4.3.jar | 10 | 10 | 100.0 | 120 | 52 | 43.33 | axon-messaging-5.4.3.jar | true | 14 | 29 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation"] | ["CommandHandler","CommandMessage","CommandResultMessage","CommandHandlingComponent"] | ["org.axonframework.modelling.entity","org.axonframework.modelling.entity.child"] | ["PolymorphicEntityMetamodel$Builder","ConcreteEntityMetamodel$Builder","PolymorphicEntityMetamodelBuilder","ConcreteEntityMetamodel"] |
| axon-modelling-5.4.3.jar | 10 | 10 | 100.0 | 120 | 37 | 30.83 | axon-common-5.4.3.jar | false | 4 | 15 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["ConstructorUtils","ReflectionUtils","AxonTransientException","AxonConfigurationException"] | ["org.axonframework.modelling.entity.annotation","org.axonframework.modelling.annotation"] | ["AbstractEntityChildModelDefinition","InjectEntityParameterResolverFactory","FieldChildEntityFieldDefinition","RoutingKeyEventTargetMatcherDefinition"] |
| axon-modelling-5.4.3.jar | 10 | 10 | 100.0 | 120 | 38 | 31.67 | axon-common-5.4.3.jar | true | 4 | 15 | ["org.axonframework.common.property","org.axonframework.common.nullability"] | ["Property","NullabilityResolver","DescribableComponent","ComponentDescriptor"] | ["org.axonframework.modelling.entity.annotation","org.axonframework.modelling"] | ["AnnotatedEntityModelRoutingKeyMatcher","PropertyBasedEntityIdResolver","InjectEntityParameterResolverFactory","Repository"] |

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
| axon-common-5.4.3.jar | org.axonframework.common.configuration | 789 | 425 | 307 | 26 | DefaultAxonApplication$AxonConfigurationImpl | invokeLifecycleHandlers | 8 | DefaultComponentRegistry | registerComponent | configuration |
| axon-common-5.4.3.jar | org.axonframework.common | 788 | 481 | 230 | 24 | TypeReflectionUtils | getExactDirectSuperTypesOfParameterizedTypeOrClass | 9 | TypeReflectionUtils | getExactDirectSuperTypesOfParameterizedTypeOrClass | common |
| axon-eventsourcing-5.4.3.jar | org.axonframework.eventsourcing.eventstore | 776 | 489 | 324 | 19 | AnnotationBasedTagResolver | createTagsForValue | 8 | AggregateBasedConsistencyMarker | from | eventstore |
| axon-test-5.4.3.jar | org.axonframework.test.fixture | 776 | 336 | 219 | 45 | Reporter | appendEventOverview | 11 | Reporter | appendEventOverview | fixture |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.core.annotation | 690 | 374 | 241 | 25 | MethodInvokingMessageHandlingMember | <init> | 14 | MessageStreamResolverUtils | resolve | annotation |
| axon-messaging-5.4.3.jar | org.axonframework.messaging.queryhandling | 519 | 284 | 222 | 24 | SimpleQueryBus | emitUpdate | 5 | SimpleQueryBus | emitUpdate | queryhandling |
| axon-eventsourcing-5.4.3.jar | org.axonframework.eventsourcing.eventstore.jpa | 481 | 233 | 148 | 20 | GapAwareTrackingTokenOperations | withGapsCleaned | 8 | GapAwareTrackingTokenOperations | withGapsCleaned | jpa |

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
| org.jspecify.annotations.Nullable | Parameter | 765 | ["org.axonframework.test.fixture.RecordingCommandBus.dispatch(1)","org.axonframework.test.fixture.Reporter.reportWrongEvent(2)","org.axonframework.test.fixture.Reporter.appendProbableCause(0)","org.axonframework.test.fixture.AxonTestThenCommand.<init>(5)","org.axonframework.test.fixture.AxonTestThenNothing.<init>(4)","org.axonframework.test.fixture.RecordingEventSink.publish(0)","org.axonframework.test.fixture.AxonTestThenMessage.<init>(4)","org.axonframework.test.fixture.AxonTestThenMessage.verifyPayloadEquality(0)","org.axonframework.test.fixture.AxonTestThenMessage.verifyPayloadEquality(1)"] |
| org.jspecify.annotations.Nullable | Method | 245 | ["org.axonframework.test.fixture.RecordingComponentsRegistry.commandBus","org.axonframework.test.fixture.RecordingComponentsRegistry.eventSink","org.axonframework.test.fixture.RecordingCommandBus.resultOf","org.axonframework.test.extension.AxonFrameworkExtension.resolveParameter","org.axonframework.messaging.monitoring.MessageMonitor$MonitorCallback.complete","org.axonframework.messaging.monitoring.configuration.MessageMonitorFactory.build","org.axonframework.messaging.commandhandling.annotation.CommandDispatcherParameterResolverFactory.createInstance","org.axonframework.messaging.commandhandling.gateway.CommandGateway.sendAndWait","org.axonframework.messaging.eventhandling.replay.annotation.ReplayParameterResolverFactory.createInstance"] |
| org.jspecify.annotations.NullMarked | Interface | 143 | ["org.axonframework.test.fixture.package-info","org.axonframework.test.extension.package-info","org.axonframework.test.package-info","org.axonframework.test.util.package-info","org.axonframework.test.matchers.package-info","org.axonframework.messaging.monitoring.package-info","org.axonframework.messaging.monitoring.interception.package-info","org.axonframework.messaging.commandhandling.interception.package-info","org.axonframework.messaging.monitoring.configuration.package-info"] |
| org.axonframework.common.annotation.Internal | Class | 137 | ["org.axonframework.test.fixture.RecordingComponentsRegistry","org.axonframework.test.fixture.RecordingCommandBus","org.axonframework.test.fixture.RecordingEventSink","org.axonframework.test.fixture.MessagesRecordingConfigurationEnhancer","org.axonframework.test.util.RecordingCommandBus","org.axonframework.test.fixture.RecordingEventBus","org.axonframework.test.fixture.RecordingEventStore","org.axonframework.test.extension.ProvidedAxonTestFixtureUtils","org.axonframework.messaging.commandhandling.interception.CommandMessageHandlerInterceptorChain"] |
| org.jspecify.annotations.Nullable | Field | 75 | ["org.axonframework.test.fixture.AxonTestThenMessage.actualException","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.sequencingPolicy","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.eventStream","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorModule.customizedProcessorConfigurationBuilder","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor$SegmentToken.token","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.name","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.tokenStore","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.unitOfWorkFactory","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.executorService"] |
| java.lang.FunctionalInterface | Interface | 69 | ["org.axonframework.test.extension.AxonTestFixtureProvider","org.axonframework.test.matchers.FieldFilter","org.axonframework.messaging.monitoring.configuration.MessageMonitorFactory","org.axonframework.messaging.commandhandling.CommandHandler","org.axonframework.messaging.commandhandling.CommandHandlingExceptionHandler","org.axonframework.messaging.commandhandling.CommandPriorityCalculator","org.axonframework.messaging.eventhandling.EventHandlingExceptionHandler","org.axonframework.messaging.eventhandling.EventHandler","org.axonframework.messaging.eventhandling.replay.ResetHandler"] |
| java.lang.annotation.Retention | Annotation | 47 | ["org.axonframework.test.extension.ProvidedAxonTestFixture","org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.commandhandling.annotation.Command","org.axonframework.messaging.commandhandling.interception.annotation.CommandHandlerInterceptor","org.axonframework.messaging.eventhandling.replay.annotation.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.replay.annotation.ResetHandler","org.axonframework.messaging.eventhandling.annotation.SequenceNumber","org.axonframework.messaging.eventhandling.annotation.EventHandler","org.axonframework.messaging.eventhandling.annotation.Timestamp"] |
| java.lang.annotation.Target | Annotation | 47 | ["org.axonframework.test.extension.ProvidedAxonTestFixture","org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.commandhandling.annotation.Command","org.axonframework.messaging.commandhandling.interception.annotation.CommandHandlerInterceptor","org.axonframework.messaging.eventhandling.replay.annotation.AllowReplay","org.axonframework.messaging.eventhandling.replay.annotation.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.replay.annotation.ResetHandler","org.axonframework.messaging.eventhandling.annotation.SequenceNumber","org.axonframework.messaging.eventhandling.annotation.EventHandler"] |
| org.springframework.context.annotation.Bean | Method | 45 | ["io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.persistentStreamScheduledExecutorBuilder","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.persistentStreamEventSourceFactory","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.persistentStreamConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.PersistentStreamAutoConfiguration.autoPersistentStreamsDefaultProcessorModePostProcessor","io.axoniq.framework.springboot.autoconfig.DistributedTracingAutoConfiguration.distributedTracingConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration.micrometerTracingDisablingEnhancer","io.axoniq.framework.springboot.autoconfig.MicrometerTracingAutoConfiguration.threadLocalContextPropagationTogglingEnhancer","io.axoniq.framework.springboot.autoconfig.JpaDeadLetterQueueAutoConfiguration.jpaDeadLetterQueueFactory","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration.disableMultiTenancyConfigurationEnhancer"] |
| org.axonframework.common.annotation.Internal | Interface | 33 | ["org.axonframework.messaging.monitoring.configuration.MessageMonitorRegistry","org.axonframework.messaging.commandhandling.annotation.CommandHandlingMember","org.axonframework.messaging.eventhandling.annotation.EventHandlingMember","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandlerRegistry","org.axonframework.messaging.eventhandling.replay.ReplayStatusChangedHandler","org.axonframework.messaging.eventhandling.replay.ReplayStatusChanged","org.axonframework.messaging.eventhandling.processing.streaming.token.store.LegacyTokenTypeMapper","org.axonframework.messaging.eventhandling.processing.streaming.progress.SegmentProgressStrategyFactory","org.axonframework.messaging.eventhandling.processing.streaming.progress.SegmentProgressStrategy"] |

[Full data](./AnnotatedCodeElements.csv)

### 4.2 Annotated Code Elements per Artifact

| artifactName | annotationName | languageElement | numberOfAnnotatedElements | examples |
| --- | --- | --- | --- | --- |
| axon-common-5.4.3.jar | org.jspecify.annotations.Nullable | Parameter | 88 | ["org.axonframework.common.AxonException.<init>(1)","org.axonframework.common.annotation.AnnotationUtils.isTypeAnnotatedWithHavingAttributeValue(2)","org.axonframework.common.Assert.notNull(0)","org.axonframework.common.Assert.nonNull(0)","org.axonframework.common.Assert.assertThat(0)","org.axonframework.common.Assert.assertThat(1)","org.axonframework.common.Assert.assertNonNull(0)","org.axonframework.common.Assert.nonEmpty(0)","org.axonframework.common.StringUtils.nonEmptyOrNull(0)"] |
| axon-common-5.4.3.jar | org.jspecify.annotations.Nullable | Method | 21 | ["org.axonframework.common.annotation.AnnotationUtils.getAnnotation","org.axonframework.common.StringUtils.capitalize","org.axonframework.common.jdbc.JdbcUtils.nextAndExtract","org.axonframework.common.ReflectionUtils.declaringClass","org.axonframework.common.property.PropertyAccessStrategy.getProperty","org.axonframework.common.property.DirectPropertyAccessStrategy.propertyFor","org.axonframework.common.property.Property.getValue","org.axonframework.common.caching.Cache.get","org.axonframework.common.FutureUtils.joinAndUnwrap"] |
| axon-common-5.4.3.jar | org.jspecify.annotations.NullMarked | Interface | 16 | ["org.axonframework.common.io.package-info","org.axonframework.common.annotation.package-info","org.axonframework.common.jdbc.package-info","org.axonframework.common.package-info","org.axonframework.common.util.package-info","org.axonframework.common.property.package-info","org.axonframework.common.tx.package-info","org.axonframework.common.digest.package-info","org.axonframework.common.caching.package-info"] |
| axon-common-5.4.3.jar | java.lang.FunctionalInterface | Interface | 12 | ["org.axonframework.common.jdbc.JdbcUtils$SqlResultConverter","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.jdbc.JdbcUtils$SqlFunction","org.axonframework.common.util.ExecutorServiceFactory","org.axonframework.common.property.Property","org.axonframework.common.Registration","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.lock.LockFactory","org.axonframework.common.configuration.ConfigurationEnhancer"] |
| axon-common-5.4.3.jar | org.axonframework.common.annotation.Internal | Class | 8 | ["org.axonframework.common.jdbc.JdbcUtils","org.axonframework.common.tx.MaterializingResource","org.axonframework.common.nullability.NullabilityResolverChain","org.axonframework.common.nullability.AnnotationBasedNullabilityResolver","org.axonframework.common.configuration.LazyInitializedComponentDefinition","org.axonframework.common.configuration.ConfigurationExtensions","org.axonframework.common.configuration.InstantiatedComponentDefinition","org.axonframework.common.configuration.Components"] |
| axon-common-5.4.3.jar | org.axonframework.common.annotation.Internal | Interface | 6 | ["org.axonframework.common.tx.MaterializationAware","org.axonframework.common.nullability.NullabilityResolver","org.axonframework.common.configuration.ExtensibleConfigurer","org.axonframework.common.configuration.ConfigurationExtension","org.axonframework.common.configuration.ExtendedConfiguration","org.axonframework.common.configuration.Component"] |
| axon-common-5.4.3.jar | java.lang.annotation.Retention | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.4.3.jar | java.lang.annotation.Target | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.4.3.jar | java.lang.annotation.Documented | Annotation | 2 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope"] |
| axon-common-5.4.3.jar | org.jspecify.annotations.Nullable | Field | 2 | ["org.axonframework.common.configuration.DefaultComponentRegistry$LocalConfiguration.parent","org.axonframework.common.configuration.Component$Identifier.name"] |

[Full data](./AnnotatedCodeElementsPerArtifact.csv)

### 4.3 Deprecated Element Usages

| artifactName | deprecatedElement | numberOfElementsUsingDeprecatedElements | someElementsUsingDeprecatedElements |
| --- | --- | --- | --- |
| axon-eventsourcing-5.4.3.jar | Method | 2 | ["org.axonframework.eventsourcing.snapshot.store.tracing.TracingSnapshotStore.lambda$load$2","org.axonframework.eventsourcing.snapshot.store.SnapshotStore.loadFirstAcceptable"] |
| axon-messaging-5.4.3.jar | Method | 4 | ["org.axonframework.messaging.core.HandlerExecutionException.resolveDetails","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.spawnWorker","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.releaseSegment"] |
| axon-messaging-5.4.3.jar | Field | 12 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.MergeTask.tokenFor","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.now","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.mergeSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$advanceReleaseDeadlineFor$46","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.run","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$releaseSegmentsIfTooManyClaimed$21","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$isSegmentBlockedFromClaim$30","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.SplitTask.task","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.describeTo"] |
| axon-messaging-5.4.3.jar | Parameter | 2 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.mergeSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator.splitSegment"] |
| axon-messaging-5.4.3.jar | Class | 2 | ["org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc.JdbcTokenEntry","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.TokenEntry"] |
| axon-server-connector-5.4.3.jar | Class | 1 | ["io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$LocalSegmentAdapter"] |
| axon-server-connector-5.4.3.jar | Method | 4 | ["io.axoniq.framework.axonserver.connector.query.FlowControlledResponseSender.lambda$sendResponses$3","io.axoniq.framework.axonserver.connector.query.AbstractQueryResponseMessageStream.fetchNext","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine.aggregateSourceForCriterion","io.axoniq.framework.axonserver.connector.event.ConditionConverter.convertSourcingCondition"] |

[Full data](./DeprecatedElementUsage.csv)

### 4.4 Reflection Usages

| dependentArtifactName | numberOfReflectionCaller | someReflectionCaller | someReflectionTypes |
| --- | --- | --- | --- |
| axon-test-5.4.3.jar | 79 | ["org.axonframework.test.util.MessageMonitorReport","org.axonframework.test.util.package-info","org.axonframework.test.matchers.EmptyCollectionMatcher","org.axonframework.test.fixture.AxonTestWhen$Event","org.axonframework.test.matchers.NonStaticFieldsFilter","org.axonframework.test.util.RecordingMessageMonitor","org.axonframework.test.fixture.RecordingEventStore","org.axonframework.test.fixture.AxonTestPhase$Then$MessageAssertions","org.axonframework.test.fixture.MessagesRecordingConfigurationEnhancer","org.axonframework.test.matchers.DeepEqualsMatcher","org.axonframework.test.fixture.Reporter","org.axonframework.test.matchers.MatcherExecutionException","org.axonframework.test.extension.AxonTestFixtureProvider","org.axonframework.test.fixture.AxonTestPhase$Then$Message","org.axonframework.test.fixture.AxonTestWhen","org.axonframework.test.fixture.AxonTestThenNothing","org.axonframework.test.matchers.NullOrVoidMatcher","org.axonframework.test.fixture.AxonTestPhase$Then$Event","org.axonframework.test.util.MessageMonitorReport$Report"] | ["java.lang.reflect.Field","java.lang.reflect.Modifier","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.Method"] |
| axon-messaging-5.4.3.jar | 686 | ["org.axonframework.messaging.eventhandling.EventHandlerRegistry","org.axonframework.messaging.core.configuration.MessagingConfigurationDefaults","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder","org.axonframework.messaging.eventhandling.InterceptingEventBus","org.axonframework.messaging.core.annotation.DefaultParameterResolverFactory$MessageParameterResolver","org.axonframework.messaging.core.RemoteNonTransientHandlingException","org.axonframework.messaging.commandhandling.CommandHandlingExceptionHandler","org.axonframework.messaging.eventhandling.processing.errorhandling.package-info","org.axonframework.messaging.core.annotation.SourceId","org.axonframework.messaging.core.interception.DispatchInterceptorRegistry","org.axonframework.messaging.eventhandling.processing.ProcessorEventHandlingComponents","org.axonframework.messaging.commandhandling.DuplicateCommandHandlerSubscriptionException","org.axonframework.messaging.core.configuration.MessagingConfigurer","org.axonframework.messaging.eventhandling.interception.EventMessageHandlerInterceptorChain$InterceptingHandler","org.axonframework.messaging.eventhandling.processing.streaming.segmenting.AddedTrackerStatus","org.axonframework.messaging.eventhandling.configuration.EventProcessorModule$CustomizationPhase","org.axonframework.messaging.eventhandling.processing.streaming.token.LatestTrackingToken","org.axonframework.messaging.eventhandling.annotation.TimestampParameterResolverFactory","org.axonframework.messaging.commandhandling.package-info"] | ["java.lang.reflect.Method","java.lang.reflect.Parameter","java.lang.reflect.Executable","java.lang.reflect.Type","java.lang.reflect.Field","java.lang.reflect.InvocationTargetException","java.lang.reflect.Modifier","java.lang.reflect.AnnotatedElement","java.lang.reflect.Member","java.lang.reflect.Constructor","java.lang.reflect.WildcardType"] |
| axon-modelling-5.4.3.jar | 120 | ["org.axonframework.modelling.annotation.AnnotationBasedEntityEvolvingComponent","org.axonframework.modelling.FallbackEntityIdResolver","org.axonframework.modelling.annotation.package-info","org.axonframework.modelling.entity.child.ListEntityChildMetamodel","org.axonframework.modelling.entity.child.MapEntityChildMetamodel","org.axonframework.modelling.entity.child.SingleEntityChildMetamodel","org.axonframework.modelling.entity.ConcreteEntityMetamodel$Builder","org.axonframework.modelling.repository.tracing.package-info","org.axonframework.modelling.entity.ChildEntityNotFoundException","org.axonframework.modelling.entity.annotation.CommandTargetResolverDefinition","org.axonframework.modelling.annotation.AnnotationBasedEntityIdResolverDefinition","org.axonframework.modelling.MissingRepositoryException","org.axonframework.modelling.tracing.configuration.ModellingTracingSettings$SpanAttributesProviders","org.axonframework.modelling.annotation.InjectEntityParameterResolverFactory$EntityTypeInfo","org.axonframework.modelling.PayloadBasedEntityEvolver","org.axonframework.modelling.repository.ManagedEntity","org.axonframework.modelling.configuration.SimpleStateBasedEntityModule$1","org.axonframework.modelling.MetadataEntityIdResolver","org.axonframework.modelling.entity.annotation.SingleEntityChildModelDefinition"] | ["java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.ParameterizedType","java.lang.reflect.Type","java.lang.reflect.AnnotatedElement","java.lang.reflect.Modifier","java.lang.reflect.Field"] |
| axon-server-connector-5.4.3.jar | 96 | ["io.axoniq.framework.axonserver.connector.query.QueryConverter","io.axoniq.framework.axonserver.connector.event.EventProcessorInfoUtils","io.axoniq.framework.axonserver.connector.event.PersistentStreamEventSourceFactory","io.axoniq.framework.axonserver.connector.snapshot.AxonServerSnapshotStore","io.axoniq.framework.axonserver.connector.shared.ErrorCode","io.axoniq.framework.axonserver.connector.api.package-info","io.axoniq.framework.axonserver.connector.api.TagsConfiguration","io.axoniq.framework.axonserver.connector.shared.ExceptionFactory$1","io.axoniq.framework.axonserver.connector.util.ProcessingInstructionUtils","io.axoniq.framework.axonserver.connector.query.AggregatingResponseSender","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeInterceptor$1$1","io.axoniq.framework.axonserver.connector.configuration.ManagedChannelCustomizer","io.axoniq.framework.axonserver.connector.util.package-info","io.axoniq.framework.axonserver.connector.event.EventProcessorControlService$AxonProcessorInstructionHandler","io.axoniq.framework.axonserver.connector.api.AxonServerConnectionManager","io.axoniq.framework.axonserver.connector.event.PersistentStreamConnection$SegmentState","io.axoniq.framework.axonserver.connector.event.PersistentStreamConnection$SegmentConnection$RetryState","io.axoniq.framework.axonserver.connector.api.command.AxonServerCommandDispatchException","io.axoniq.framework.axonserver.connector.api.command.AxonServerNonTransientRemoteCommandHandlingException"] | ["java.lang.reflect.Array"] |
| axon-common-5.4.3.jar | 185 | ["org.axonframework.common.jdbc.package-info","org.axonframework.common.property.Property","org.axonframework.common.infra.package-info","org.axonframework.common.lock.NullLockFactory","org.axonframework.common.function.ThrowingFunction","org.axonframework.common.configuration.ComponentOverrideException","org.axonframework.common.configuration.ComponentNotFoundException","org.axonframework.common.util.PriorityCallable","org.axonframework.common.ListUtils","org.axonframework.common.Registration","org.axonframework.common.ProcessRetriesExhaustedException","org.axonframework.common.nullability.AnnotationBasedNullabilityResolver","org.axonframework.common.lifecycle.ShutdownLatch","org.axonframework.common.caching.Cache$EntryListenerAdapter","org.axonframework.common.configuration.DefaultComponentRegistry$1","org.axonframework.common.infra.JacksonComponentDescriptor","org.axonframework.common.jpa.EntityManagerProvider","org.axonframework.common.property.DirectlyAccessedProperty","org.axonframework.common.tx.MaterializationAware"] | ["java.lang.reflect.Parameter","java.lang.reflect.Field","java.lang.reflect.Type","java.lang.reflect.AccessibleObject","java.lang.reflect.Executable","java.lang.reflect.InvocationTargetException","java.lang.reflect.Member","java.lang.reflect.Method","java.lang.reflect.Modifier","java.lang.reflect.ParameterizedType","java.lang.reflect.Array","java.lang.reflect.GenericArrayType","java.lang.reflect.TypeVariable","java.lang.reflect.WildcardType","java.lang.reflect.AnnotatedElement","java.lang.reflect.AnnotatedType","java.lang.reflect.Constructor","java.lang.reflect.Proxy"] |
| axon-conversion-5.4.3.jar | 42 | ["org.axonframework.conversion.ChainedConverter","org.axonframework.conversion.avro.GenericRecordToByteArrayConverter","org.axonframework.conversion.jackson2.JsonNodeToByteArrayConverter","org.axonframework.conversion.package-info","org.axonframework.conversion.GeneralConverter","org.axonframework.conversion.avro.AvroConverterConfiguration","org.axonframework.conversion.avro.AvroConverter","org.axonframework.conversion.converter.StringToByteArrayConverter","org.axonframework.conversion.avro.AvroUtil","org.axonframework.conversion.ChainingContentTypeConverter","org.axonframework.conversion.avro.ByteArrayToGenericRecordConverter","org.axonframework.conversion.DelegatingGeneralConverter","org.axonframework.conversion.jackson2.ObjectNodeToJsonNodeConverter","org.axonframework.conversion.avro.DefaultSchemaIncompatibilityChecker","org.axonframework.conversion.jackson2.package-info","org.axonframework.conversion.jackson.package-info","org.axonframework.conversion.ContentTypeConverter","org.axonframework.conversion.jackson2.Jackson2Converter","org.axonframework.conversion.CachingSupplier"] | ["java.lang.reflect.Type","java.lang.reflect.InvocationTargetException","java.lang.reflect.Method","java.lang.reflect.Constructor"] |
| axoniq-tracing-micrometer-5.4.3.jar | 15 | ["io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorSetter","io.axoniq.framework.tracing.micrometer.RawSpanCarrier","io.axoniq.framework.tracing.micrometer.package-info","io.axoniq.framework.tracing.micrometer.MicrometerSpan","io.axoniq.framework.tracing.micrometer.MicrometerSpanFactory","io.axoniq.framework.tracing.micrometer.MicrometerTracingAxoniqAddon","io.axoniq.framework.tracing.micrometer.threadlocal.ThreadLocalContextPropagatingUnitOfWorkFactory","io.axoniq.framework.tracing.micrometer.threadlocal.package-info","io.axoniq.framework.tracing.micrometer.MicrometerTracingConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerThreadLocalContextPropagationConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerSpanThreadLocalAccessor","io.axoniq.framework.tracing.micrometer.propagator.package-info","io.axoniq.framework.tracing.micrometer.MicrometerSpan$MicrometerSpanScope","io.axoniq.framework.tracing.micrometer.ProcessingContextAccessor","io.axoniq.framework.tracing.micrometer.propagator.MetadataPropagatorGetter"] | [] |
| axoniq-spring-boot-autoconfigure-5.4.3.jar | 64 | ["io.axoniq.framework.springboot.workflow.WorkflowDefinitionLookup","io.axoniq.framework.springboot.workflow.WorkflowModuleConfigurer","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration$MultiTenancyApplies","io.axoniq.framework.springboot.WorkflowProperties$SnapshotPolicyProperties","io.axoniq.framework.springboot.autoconfig.PostgresqlAutoConfiguration","io.axoniq.framework.springboot.package-info","io.axoniq.framework.springboot.autoconfig.MultiTenancyPersistentStreamAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudAutoConfiguration$ReactiveWebApplicationGuard","io.axoniq.framework.springboot.DistributedTracingProperties$QueryBusConnector","io.axoniq.framework.springboot.DistributedTracingProperties$CommandBusConnector","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration","io.axoniq.framework.springboot.autoconfig.JpaDeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.workflow.BadWorkflowConfigurationException","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration","io.axoniq.framework.springboot.WorkflowProperties$SnapshotProperties","io.axoniq.framework.springboot.actuator.package-info","io.axoniq.framework.springboot.workflow.package-info","io.axoniq.framework.springboot.workflow.WorkflowDefinitionLookupUtils","io.axoniq.framework.springboot.autoconfig.JdbcDeadLetterQueueAutoConfiguration"] | [] |
| axon-eventsourcing-5.4.3.jar | 157 | ["org.axonframework.eventsourcing.configuration.EventSourcingConfigurationDefaults","org.axonframework.eventsourcing.configuration.package-info","org.axonframework.eventsourcing.eventstore.jpa.JpaPollingEventCoordinator","org.axonframework.eventsourcing.eventstore.ConsistencyMarkers","org.axonframework.eventsourcing.configuration.AnnotatedEventSourcedEntityModule","org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine$AggregateSource","org.axonframework.eventsourcing.tracing.configuration.EventSourcingTracingSettings$SpanAttributesProviders","org.axonframework.eventsourcing.snapshot.inmemory.InMemorySnapshotStore","org.axonframework.eventsourcing.snapshot.api.package-info","org.axonframework.eventsourcing.eventstore.StartPosition","org.axonframework.eventsourcing.eventstore.tracing.package-info","org.axonframework.eventsourcing.eventstore.AggregateBasedEventStorageEngineUtils","org.axonframework.eventsourcing.package-info","org.axonframework.eventsourcing.annotation.reflection.AnnotationBasedEventSourcedEntityFactory","org.axonframework.eventsourcing.configuration.SimpleEventSourcedEntityModule$1","org.axonframework.eventsourcing.annotation.EventSourcedEntity","org.axonframework.eventsourcing.eventstore.EmptyAppendTransaction","org.axonframework.eventsourcing.configuration.EventSourcedEntityModule$CriteriaResolverPhase","org.axonframework.eventsourcing.annotation.AnnotationBasedEventCriteriaResolver$WrappedEventCriteriaBuilderMethod"] | ["java.lang.reflect.Constructor","java.lang.reflect.Executable","java.lang.reflect.Method","java.lang.reflect.Modifier","java.lang.reflect.InvocationTargetException","java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.Member"] |
| axon-update-5.4.3.jar | 29 | ["org.axonframework.update.api.UpdateCheckRequest","org.axonframework.update.UpdateChecker","org.axonframework.update.detection.MachineId","org.axonframework.update.api.ArtifactAvailableUpgrade","org.axonframework.update.UpdateCheckerHttpClient","org.axonframework.update.UpdateCheckerConfigurationEnhancer","org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider","org.axonframework.update.detection.TestEnvironmentDetector","org.axonframework.update.common.package-info","org.axonframework.update.detection.package-info","org.axonframework.update.LoggingUpdateCheckerReporter","org.axonframework.update.configuration.UsagePropertyProvider","org.axonframework.update.UpdateCheckerReporter","org.axonframework.update.api.package-info","org.axonframework.update.configuration.package-info","org.axonframework.update.detection.MachineUserName","org.axonframework.update.configuration.CommandLineUsagePropertyProvider","org.axonframework.update.detection.AxonVersionDetector","org.axonframework.update.configuration.DefaultUsagePropertyProvider"] | ["java.lang.reflect.Method"] |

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
| axon-common-5.4.3.jar | false | 9 | 108 | 33.333333333333336 | 100.0 | 84.80531813865147 | 21.764717609150512 | 90.0 | 2 | 57 | 12.0 | 17.255433926737396 | 5 | 7.8125 | 72.41379310344827 | 33.858687464390606 | 18.582666300969628 | 33.75796178343949 |
| axon-common-5.4.3.jar | true | 8 | 83 | 33.333333333333336 | 100.0 | 64.43376068376068 | 22.275901987502884 | 66.66666666666667 | 2 | 44 | 10.375 | 14.262212811682282 | 4 | 13.541666666666668 | 31.666666666666668 | 22.40645641470327 | 5.835098521686039 | 20.0 |
| axon-conversion-5.4.3.jar | false | 2 | 7 | 7.6923076923076925 | 11.11111111111111 | 9.401709401709402 | 2.417459080979649 | 7.6923076923076925 | 2 | 5 | 3.5 | 2.1213203435596424 | 2 | 0.8746355685131195 | 1.2738853503184713 | 1.0742604594157954 | 0.2823122281018137 | 0.8746355685131195 |
| axon-conversion-5.4.3.jar | true | 3 | 24 | 22.22222222222222 | 50.0 | 31.76638176638177 | 15.796558289854097 | 23.076923076923077 | 4 | 15 | 8.0 | 6.082762530298219 | 5 | 2.5477707006369426 | 8.333333333333334 | 5.570669274685914 | 2.901547043642048 | 5.830903790087464 |
| axon-eventsourcing-5.4.3.jar | true | 1 | 3 | 30.0 | 30.0 | 30.0 | 0.0 | 30.0 | 3 | 3 | 3.0 | 0.0 | 3 | 15.625000000000002 | 15.625000000000002 | 15.625000000000002 | 0.0 | 15.625000000000002 |
| axon-eventsourcing-5.4.3.jar | false | 1 | 3 | 30.0 | 30.0 | 30.0 | 0.0 | 30.0 | 3 | 3 | 3.0 | 0.0 | 3 | 11.458333333333334 | 11.458333333333334 | 11.458333333333334 | 0.0 | 11.458333333333334 |
| axon-messaging-5.4.3.jar | true | 5 | 38 | 50.0 | 100.0 | 78.22222222222223 | 20.436592695154797 | 80.0 | 2 | 17 | 7.6 | 6.024948132556827 | 5 | 35.41666666666667 | 46.66666666666667 | 41.97602058641726 | 4.606925248089838 | 43.333333333333336 |
| axon-messaging-5.4.3.jar | false | 6 | 38 | 33.333333333333336 | 100.0 | 68.70370370370371 | 26.79982187767107 | 70.0 | 2 | 16 | 6.333333333333333 | 5.391351098441528 | 3 | 7.8125 | 30.573248407643312 | 19.199136689600188 | 8.75811081651071 | 18.333333333333336 |
| axon-modelling-5.4.3.jar | false | 1 | 4 | 22.22222222222222 | 22.22222222222222 | 22.22222222222222 | 0.0 | 22.22222222222222 | 4 | 4 | 4.0 | 0.0 | 4 | 4.45859872611465 | 4.45859872611465 | 4.45859872611465 | 0.0 | 4.45859872611465 |
| axon-modelling-5.4.3.jar | true | 1 | 6 | 33.33333333333333 | 33.33333333333333 | 33.33333333333333 | 0.0 | 33.33333333333333 | 6 | 6 | 6.0 | 0.0 | 6 | 12.101910828025478 | 12.101910828025478 | 12.101910828025478 | 0.0 | 12.101910828025478 |

[Full data](./InternalArtifactUsageSpreadPerDependency.csv)

### 7.2 Spread per Dependent (depends on most others)

| artifactName | dependencyTypeIsInterface | artifactDependencies | artifactDependencyPackages | dependentPackagesRate | minPackageSpread | maxPackageSpread | avgPackageSpread | stdPackageSpread | per5PackageSpread | minPackageCount | maxPackageCount | avgPackageCount | stdPackageCount | per5PackageCount | minTypeSpread | maxTypeSpread | avgTypeSpread | stdTypeSpread | per5TypeSpread |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-conversion-5.4.3.jar | false | 1 | 2 | 80.0 | 80.0 | 80.0 | 80.0 | 0.0 | 80.0 | 4 | 4 | 4.0 | 0.0 | 4 | 19.047619047619047 | 19.047619047619047 | 19.047619047619047 | 0.0 | 19.047619047619047 |
| axon-conversion-5.4.3.jar | true | 1 | 1 | 80.0 | 80.0 | 80.0 | 80.0 | 0.0 | 80.0 | 4 | 4 | 4.0 | 0.0 | 4 | 21.428571428571427 | 21.428571428571427 | 21.428571428571427 | 0.0 | 21.428571428571427 |
| axon-eventsourcing-5.4.3.jar | true | 4 | 28 | 56.94444444444444 | 22.22222222222222 | 94.44444444444444 | 56.94444444444444 | 34.657346800394265 | 33.33333333333333 | 4 | 17 | 10.25 | 6.238322424070967 | 6 | 2.5477707006369426 | 45.22292993630573 | 21.496815286624205 | 18.543493300674914 | 12.101910828025478 |
| axon-eventsourcing-5.4.3.jar | false | 4 | 22 | 48.61111111111111 | 11.11111111111111 | 88.88888888888889 | 48.61111111111111 | 37.78186252426512 | 22.22222222222222 | 2 | 16 | 8.75 | 6.800735254367722 | 4 | 1.2738853503184713 | 33.75796178343949 | 17.515923566878982 | 17.01563080279332 | 4.45859872611465 |
| axon-messaging-5.4.3.jar | false | 2 | 10 | 47.69230769230769 | 7.6923076923076925 | 87.6923076923077 | 47.69230769230769 | 56.568542494923804 | 7.6923076923076925 | 5 | 57 | 31.0 | 36.76955262170047 | 5 | 0.8746355685131195 | 36.44314868804665 | 18.658892128279884 | 25.15073682354484 | 0.8746355685131195 |
| axon-messaging-5.4.3.jar | true | 2 | 9 | 45.38461538461539 | 23.076923076923077 | 67.6923076923077 | 45.38461538461539 | 31.547841006784427 | 23.076923076923077 | 15 | 44 | 29.5 | 20.506096654409877 | 15 | 5.830903790087464 | 19.387755102040817 | 12.609329446064141 | 9.586141494219959 | 5.830903790087464 |
| axon-modelling-5.4.3.jar | true | 2 | 18 | 100.0 | 100.0 | 100.0 | 100.0 | 0.0 | 100.0 | 10 | 10 | 10.0 | 0.0 | 10 | 31.666666666666668 | 43.333333333333336 | 37.5 | 8.249579113843053 | 31.666666666666668 |
| axon-modelling-5.4.3.jar | false | 2 | 11 | 90.0 | 80.0 | 100.0 | 90.0 | 14.142135623730951 | 80.0 | 8 | 10 | 9.0 | 1.4142135623730951 | 8 | 18.333333333333336 | 30.833333333333336 | 24.583333333333336 | 8.838834764831844 | 18.333333333333336 |
| axon-server-connector-5.4.3.jar | false | 3 | 16 | 63.333333333333336 | 30.0 | 90.0 | 63.33333333333333 | 30.550504633038933 | 70.0 | 3 | 9 | 6.333333333333333 | 3.055050463303893 | 7 | 11.458333333333334 | 37.5 | 25.347222222222225 | 13.10735145012283 | 27.083333333333336 |
| axon-server-connector-5.4.3.jar | true | 4 | 19 | 45.0 | 30.0 | 50.0 | 45.0 | 10.0 | 50.0 | 3 | 5 | 4.5 | 1.0 | 5 | 8.333333333333334 | 35.41666666666667 | 18.229166666666668 | 11.86159086981856 | 13.541666666666668 |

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
