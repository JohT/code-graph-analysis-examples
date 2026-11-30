---
title: "Java Report"
generated: "2026-11-30"
model_version: "v5.0.1"
dataset: "AxonFramework-5.1.2"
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
| /axon-update-5.1.2.jar | 0 | 0 |
| /axon-tracing-opentelemetry-5.1.2.jar | 0 | 0 |
| /axon-common-5.1.2.jar | 10 | 1732 |
| /axon-metrics-micrometer-5.1.2.jar | 0 | 0 |
| /axoniq-spring-boot-autoconfigure-5.1.2.jar | 0 | 0 |
| /axon-server-connector-5.1.2.jar | 1 | 16 |
| /axon-eventsourcing-5.1.2.jar | 2 | 92 |
| /axon-messaging-5.1.2.jar | 7 | 1306 |
| /axon-conversion-5.1.2.jar | 5 | 112 |
| /axon-test-5.1.2.jar | 0 | 0 |

[Full data](./IncomingDependencies.csv)

### 2.2 Outgoing Artifact Dependencies

| a.fileName | outgoingDependencies | outgoingDependenciesWeight |
| --- | --- | --- |
| /axon-update-5.1.2.jar | 1 | 54 |
| /axon-tracing-opentelemetry-5.1.2.jar | 2 | 24 |
| /axon-common-5.1.2.jar | 0 | 0 |
| /axon-metrics-micrometer-5.1.2.jar | 2 | 82 |
| /axoniq-spring-boot-autoconfigure-5.1.2.jar | 4 | 58 |
| /axon-server-connector-5.1.2.jar | 5 | 504 |
| /axon-eventsourcing-5.1.2.jar | 4 | 708 |
| /axon-messaging-5.1.2.jar | 2 | 1068 |
| /axon-conversion-5.1.2.jar | 1 | 34 |
| /axon-test-5.1.2.jar | 3 | 290 |

[Full data](./OutgoingDependencies.csv)

### 2.3 Most Used Internal Dependencies

| dependency | usedByPackages | usedByTypes | providesPackages | providesTypes | interfaceRate | someProvidedPackages | someProvidedTypes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-common-5.1.2 | 94 | 460 | 12 | 73 | 39.73 | ["org.axonframework.common","org.axonframework.common.io","org.axonframework.common.annotation","org.axonframework.common.jdbc","org.axonframework.common.util"] | ["ReflectionUtils","ConstructorUtils","ProcessUtils","Priority","StringUtils"] |
| axon-messaging-5.1.2 | 33 | 189 | 31 | 107 | 52.34 | ["org.axonframework.messaging.monitoring","org.axonframework.messaging.monitoring.configuration","org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.annotation","org.axonframework.messaging.commandhandling.configuration"] | ["NoOpMessageMonitorCallback","MultiMessageMonitor","MessageMonitor","NoOpMessageMonitor","MessageMonitor$MonitorCallback"] |
| axon-conversion-5.1.2 | 25 | 48 | 2 | 6 | 33.33 | ["org.axonframework.conversion","org.axonframework.conversion.jackson"] | ["CachingSupplier","ConversionException","DelegatingGeneralConverter","GeneralConverter","Converter"] |
| axon-modelling-5.1.2 | 6 | 18 | 6 | 16 | 68.75 | ["org.axonframework.modelling","org.axonframework.modelling.annotation","org.axonframework.modelling.entity","org.axonframework.modelling.entity.annotation","org.axonframework.modelling.configuration"] | ["EntityIdResolver","StateManager","EntityEvolver","ConcurrencyException","EntityIdResolverDefinition"] |
| axon-eventsourcing-5.1.2 | 5 | 13 | 3 | 20 | 45 | ["org.axonframework.eventsourcing.snapshot.store","org.axonframework.eventsourcing.snapshot.api","org.axonframework.eventsourcing.eventstore"] | ["SnapshotStore","Snapshot","AggregateSequenceNumberPosition","EventStoreException","AppendEventsTransactionRejectedException"] |
| axon-server-connector-5.1.2 | 3 | 5 | 2 | 5 | 20 | ["io.axoniq.framework.axonserver.connector.api","io.axoniq.framework.axonserver.connector.configuration"] | ["TagsConfiguration","AxonServerConnectionManager","AxonServerConfiguration","TopologyChangeListener","AxonServerConfigurationEnhancer"] |

[Full data](./MostUsedDependenciesAcrossArtifacts.csv)

### 2.4 All Artifact Dependencies

| artifactName | packagesInArtifactCount | packagesCount | packageSpread | typesInArtifactCount | typesCount | typesSpread | dependencyArtifactName | dependencyTypeIsInterface | dependencyPackagesCount | dependencyTypesCount | someDependencyPackages | someDependencyTypes | someCallingPackages | someCallingTypes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.1.2 | 57 | 50 | 87.72 | 633 | 214 | 33.81 | axon-common-5.1.2 | false | 7 | 36 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["ReflectionUtils","ProcessUtils","Priority","StringUtils"] | ["org.axonframework.messaging.commandhandling.annotation","org.axonframework.messaging.core.annotation"] | ["AnnotationRoutingStrategy$RoutingKeyResolver","AnnotationRoutingStrategy","HandlerTypeResolver","MethodQueryHandlerDefinition$MethodQueryHandlingMember"] |
| axon-messaging-5.1.2 | 57 | 37 | 64.91 | 633 | 108 | 17.06 | axon-common-5.1.2 | true | 8 | 24 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","JdbcUtils$SqlResultConverter","Property","TransactionalExecutor"] | ["org.axonframework.messaging.core","org.axonframework.messaging.eventhandling.processing.subscribing"] | ["SubscribableEventSource","SubscribingEventProcessor","InterceptingEventBus","SimpleEventBus"] |
| axon-messaging-5.1.2 | 57 | 14 | 24.56 | 633 | 36 | 5.69 | axon-conversion-5.1.2 | true | 1 | 2 | ["org.axonframework.conversion"] | ["GeneralConverter","Converter"] | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled","org.axonframework.messaging.core.configuration"] | ["PooledStreamingEventProcessor","MessagingConfigurationDefaults","CommandMessage","ReplayStatusChanged"] |
| axon-eventsourcing-5.1.2 | 11 | 10 | 90.91 | 130 | 38 | 29.23 | axon-messaging-5.1.2 | false | 8 | 20 | ["org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.annotation"] | ["SimpleEventBus","InterceptingEventBus","GenericEventMessage","EventHandler"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["EventSourcingConfigurationDefaults","InterceptingEventStore","TerminalEventMessage","GapAwareTrackingTokenOperations"] |
| axon-eventsourcing-5.1.2 | 11 | 9 | 81.82 | 130 | 54 | 41.54 | axon-messaging-5.1.2 | true | 13 | 30 | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.configuration"] | ["CommandHandlingComponent","CommandBus","CommandHandlingModule","EventMessage"] | ["org.axonframework.eventsourcing.configuration","org.axonframework.eventsourcing.eventstore"] | ["SimpleEventSourcedEntityModule","EventSourcingConfigurer","TaggedEventMessage","SimpleEntityLifecycleHandler"] |
| axon-server-connector-5.1.2 | 10 | 8 | 80 | 79 | 27 | 34.18 | axon-common-5.1.2 | false | 5 | 16 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["StringUtils","FutureUtils","BuilderUtils","AxonException"] | ["io.axoniq.framework.axonserver.connector.event","io.axoniq.framework.axonserver.connector.configuration"] | ["AxonServerMessageStream","AxonServerConfigurationEnhancer","AxonServerQueryBusConnector","AxonServerQueryBusConnector$LocalSegmentAdapter"] |
| axon-eventsourcing-5.1.2 | 11 | 8 | 72.73 | 130 | 29 | 22.31 | axon-common-5.1.2 | true | 6 | 17 | ["org.axonframework.common","org.axonframework.common.jdbc"] | ["Registration","PersistenceExceptionResolver","TransactionalExecutor","DescribableComponent"] | ["org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.jpa"] | ["ContinuousMessageStream","StorageEngineBackedEventStore","AggregateBasedJpaEventStorageEngine","InterceptingEventStore"] |
| axon-modelling-5.1.2 | 7 | 7 | 100 | 99 | 23 | 23.23 | axon-common-5.1.2 | false | 4 | 13 | ["org.axonframework.common","org.axonframework.common.annotation"] | ["ReflectionUtils","ConstructorUtils","StringUtils","FutureUtils"] | ["org.axonframework.modelling.entity.child","org.axonframework.modelling.entity.annotation"] | ["FieldChildEntityFieldDefinition","RoutingKeyEventTargetMatcherDefinition","ListEntityChildModelDefinition","AbstractEntityChildModelDefinition"] |
| axon-eventsourcing-5.1.2 | 11 | 7 | 63.64 | 130 | 42 | 32.31 | axon-common-5.1.2 | false | 4 | 17 | ["org.axonframework.common","org.axonframework.common.io"] | ["ReflectionUtils","ConstructorUtils","StringUtils","AxonNonTransientException"] | ["org.axonframework.eventsourcing.annotation.reflection","org.axonframework.eventsourcing.eventstore"] | ["AnnotationBasedEventSourcedEntityFactory$ScannedEntityCreator","AnnotationBasedTagResolver","AnnotationBasedEventCriteriaResolver$WrappedEventCriteriaBuilderMethod","AnnotationBasedEventSourcedEntityFactory"] |
| axon-modelling-5.1.2 | 7 | 7 | 100 | 99 | 30 | 30.3 | axon-common-5.1.2 | true | 3 | 14 | ["org.axonframework.common.property","org.axonframework.common.infra"] | ["Property","DescribableComponent","ComponentDescriptor","AxonConfiguration"] | ["org.axonframework.modelling","org.axonframework.modelling.entity.annotation"] | ["PropertyBasedEntityIdResolver","AnnotatedEntityModelRoutingKeyMatcher","PolymorphicEntityMetamodel","EntityCommandHandlingComponent"] |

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
| axon-common-5.1.2.jar | 1 | 392 |
| axon-common-5.1.2.jar | 2 | 152 |
| axon-common-5.1.2.jar | 3 | 101 |
| axon-common-5.1.2.jar | 4 | 37 |
| axon-common-5.1.2.jar | 5 | 38 |
| axon-common-5.1.2.jar | 6 | 38 |
| axon-common-5.1.2.jar | 7 | 19 |
| axon-common-5.1.2.jar | 8 | 18 |
| axon-common-5.1.2.jar | 9 | 12 |
| axon-common-5.1.2.jar | 10 | 6 |

[Full data](./EffectiveMethodLineCountDistribution.csv)

### 3.2 Top Types by Effective LOC

| artifactName | packageName | typeName | sumEffectiveLinesOfMethodCode | maxEffectiveLinesOfMethodCode | methodWithMaxEffectiveLinesOfMethodCode | maxCyclomaticComplexity | methodWithMaxCyclomaticComplexity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | Coordinator$CoordinationTask | 398 | 111 | run | 25 | run |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc | JdbcTokenStore | 305 | 25 | updateToken | 8 | updateToken |
| axon-test-5.1.2 | org.axonframework.test.fixture | Reporter | 224 | 45 | appendEventOverview | 11 | appendEventOverview |
| axon-eventsourcing-5.1.2 | org.axonframework.eventsourcing.eventstore.jpa | AggregateBasedJpaEventStorageEngine | 197 | 18 | <init> | 6 | lambda$queryBatch$16 |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | WorkPackage | 190 | 25 | processEvents | 7 | processEvents |
| axon-common-5.1.2 | org.axonframework.common.configuration | DefaultComponentRegistry | 185 | 18 | invokeEnhancers | 8 | registerComponent |
| axon-common-5.1.2 | org.axonframework.common | ReflectionUtils | 177 | 17 | fieldNameFromMember | 9 | fieldNameFromMember |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessor | 175 | 37 | <init> | 3 | lambda$new$0 |
| axon-modelling-5.1.2 | org.axonframework.modelling.entity.annotation | AnnotatedEntityMetamodel | 166 | 18 | createOptionalChildForMember | 6 | getExpectedRepresentation |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | PooledStreamingEventProcessorConfiguration | 160 | 18 | describeTo | 2 | ignoredMessageHandler |

[Full data](./EffectiveLinesOfMethodCodePerType.csv)

### 3.3 Top Packages by Effective LOC

| artifactName | fullPackageName | linesInPackage | complexityInPackage | methodCount | maxLinesMethod | maxLinesMethodType | maxLinesMethodName | maxComplexity | maxComplexityType | maxComplexityMethod | packageName |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.pooled | 1496 | 586 | 428 | 111 | Coordinator$CoordinationTask | run | 25 | Coordinator$CoordinationTask | run | pooled |
| axon-messaging-5.1.2 | org.axonframework.messaging.core | 1187 | 740 | 520 | 23 | AbstractMessageStream | next | 11 | QueueMessageStream | fetchNext | core |
| axon-common-5.1.2 | org.axonframework.common.configuration | 766 | 411 | 303 | 26 | DefaultAxonApplication$AxonConfigurationImpl | invokeLifecycleHandlers | 8 | DefaultComponentRegistry | registerComponent | configuration |
| axon-test-5.1.2 | org.axonframework.test.fixture | 752 | 324 | 211 | 45 | Reporter | appendEventOverview | 11 | Reporter | appendEventOverview | fixture |
| axon-messaging-5.1.2 | org.axonframework.messaging.core.annotation | 714 | 379 | 239 | 23 | MethodInvokingMessageHandlingMember | <init> | 13 | MessageStreamResolverUtils | resolveToStream | annotation |
| axon-eventsourcing-5.1.2 | org.axonframework.eventsourcing.eventstore | 684 | 438 | 281 | 19 | AnnotationBasedTagResolver | createTagsForValue | 8 | AggregateBasedConsistencyMarker | from | eventstore |
| axon-common-5.1.2 | org.axonframework.common | 654 | 408 | 194 | 24 | TypeReflectionUtils | getExactDirectSuperTypesOfParameterizedTypeOrClass | 9 | ReflectionUtils | fieldNameFromMember | common |
| axon-server-connector-5.1.2 | io.axoniq.framework.axonserver.connector.event | 542 | 217 | 161 | 22 | AggregateBasedAxonServerEventStorageEngine | lambda$appendEvents$0 | 4 | AggregateBasedAxonServerEventStorageEngine | appendEvents | event |
| axon-eventsourcing-5.1.2 | org.axonframework.eventsourcing.eventstore.jpa | 452 | 219 | 144 | 20 | GapAwareTrackingTokenOperations | withGapsCleaned | 8 | GapAwareTrackingTokenOperations | withGapsCleaned | jpa |
| axon-messaging-5.1.2 | org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc | 443 | 194 | 109 | 25 | JdbcTokenStore | updateToken | 8 | JdbcTokenStore | updateToken | jdbc |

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
| org.jspecify.annotations.NullMarked | Interface | 124 | ["org.axonframework.update.detection.package-info","org.axonframework.update.common.package-info","org.axonframework.update.package-info","org.axonframework.update.api.package-info","org.axonframework.update.configuration.package-info","org.axonframework.extension.tracing.opentelemetry.package-info","org.axonframework.common.io.package-info","org.axonframework.common.annotation.package-info","org.axonframework.common.jdbc.package-info"] |
| org.axonframework.common.annotation.Internal | Class | 91 | ["org.axonframework.update.UpdateChecker","org.axonframework.update.UpdateCheckerHttpClient","org.axonframework.update.detection.MachineId","org.axonframework.update.common.DelayedTask","org.axonframework.update.detection.KotlinVersion","org.axonframework.update.detection.AxonVersionDetector","org.axonframework.update.detection.TestEnvironmentDetector","org.axonframework.update.UpdateCheckerConfigurationEnhancer","org.axonframework.update.configuration.CommandLineUsagePropertyProvider"] |
| java.lang.FunctionalInterface | Interface | 58 | ["org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider$EnvironmentVariableSupplier","org.axonframework.common.jdbc.JdbcUtils$SqlResultConverter","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.jdbc.JdbcUtils$SqlFunction","org.axonframework.common.util.ExecutorServiceFactory","org.axonframework.common.property.Property","org.axonframework.common.Registration","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.lock.LockFactory"] |
| java.lang.annotation.Target | Annotation | 43 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority","org.axonframework.eventsourcing.annotation.EventSourcedEntity","org.axonframework.eventsourcing.annotation.EventTag","org.axonframework.eventsourcing.annotation.reflection.EntityCreator","org.axonframework.eventsourcing.annotation.EventTags","org.axonframework.eventsourcing.annotation.reflection.InjectEntityId","org.axonframework.eventsourcing.annotation.EventSourcingHandler"] |
| java.lang.annotation.Retention | Annotation | 43 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority","org.axonframework.eventsourcing.annotation.EventSourcedEntity","org.axonframework.eventsourcing.annotation.EventTag","org.axonframework.eventsourcing.annotation.reflection.EntityCreator","org.axonframework.eventsourcing.annotation.EventTags","org.axonframework.eventsourcing.annotation.reflection.InjectEntityId","org.axonframework.eventsourcing.annotation.EventSourcingHandler"] |
| org.axonframework.common.annotation.Internal | Interface | 26 | ["org.axonframework.update.configuration.UsagePropertyProvider","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.tx.TransactionalExecutor","org.axonframework.common.jpa.EntityManagerProvider","org.axonframework.common.configuration.ExtensibleConfigurer","org.axonframework.common.configuration.ConfigurationExtension","org.axonframework.common.configuration.Component","org.axonframework.common.configuration.ExtendedConfiguration","org.axonframework.eventsourcing.eventstore.EventCoordinator"] |
| org.axonframework.common.annotation.Internal | Constructor | 19 | ["org.axonframework.eventsourcing.eventstore.AggregateSequenceNumberPosition.<init>","org.axonframework.eventsourcing.eventstore.InterceptingEventStore.<init>","org.axonframework.eventsourcing.eventstore.GlobalIndexPosition.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorsConfigurer.<init>","org.axonframework.messaging.eventhandling.processing.streaming.segmenting.SequenceCachingEventHandlingComponent.<init>","org.axonframework.messaging.eventhandling.processing.subscribing.SubscribingEventProcessorConfiguration.<init>","org.axonframework.messaging.eventhandling.InterceptingEventBus.<init>","org.axonframework.messaging.eventhandling.configuration.EventProcessorConfiguration.<init>"] |
| java.lang.annotation.Documented | Annotation | 15 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.eventsourcing.annotation.EventSourcingHandler","org.axonframework.eventsourcing.annotation.Snapshotting","org.axonframework.messaging.commandhandling.annotation.CommandHandler","org.axonframework.messaging.eventhandling.annotation.EventHandler","org.axonframework.messaging.eventhandling.replay.annotation.AllowReplay","org.axonframework.messaging.eventhandling.replay.annotation.DisallowReplay","org.axonframework.messaging.queryhandling.annotation.QueryHandler"] |
| org.springframework.context.annotation.Bean | Method | 14 | ["org.axonframework.extension.metrics.micrometer.springboot.MicrometerMetricsAutoConfiguration.disableMetricsConfigurationEnhancer","org.axonframework.extension.metrics.micrometer.springboot.MicrometerMetricsAutoConfiguration.meterRegistry","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration.disableAxonServerConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.DeadLetterQueueAutoConfiguration.dlqCustomization","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration.axonServerConfigurationEnhancer","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration.axonServerConfigurationWithConnectionDetails","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration.tagsConfiguration","io.axoniq.framework.springboot.autoconfig.AxonServerAutoConfiguration.topologyChangeListenerConfigurerModule","io.axoniq.framework.springboot.autoconfig.PostgresqlAutoConfiguration.disablePostgresqlConfigurationEnhancer"] |
| org.axonframework.common.annotation.Internal | Method | 13 | ["org.axonframework.common.configuration.DefaultComponentRegistry.create","org.axonframework.common.configuration.DefaultComponentRegistry.createLocalConfiguration","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc.JdbcTokenStore.converter","org.axonframework.messaging.eventhandling.conversion.DelegatingEventConverter.delegate","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore.converter","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorsConfigurer.build","org.axonframework.messaging.eventhandling.processing.subscribing.SubscribingEventProcessorsConfigurer.build","org.axonframework.messaging.core.annotation.MessageHandlingMember.handleSync","org.axonframework.messaging.core.interception.annotation.MessageHandlerInterceptorMemberChain.handleSync"] |

[Full data](./AnnotatedCodeElements.csv)

### 4.2 Annotated Code Elements per Artifact

| artifactName | annotationName | languageElement | numberOfAnnotatedElements | examples |
| --- | --- | --- | --- | --- |
| axon-common-5.1.2 | org.jspecify.annotations.NullMarked | Interface | 15 | ["org.axonframework.common.io.package-info","org.axonframework.common.annotation.package-info","org.axonframework.common.jdbc.package-info","org.axonframework.common.package-info","org.axonframework.common.util.package-info","org.axonframework.common.property.package-info","org.axonframework.common.caching.package-info","org.axonframework.common.tx.package-info","org.axonframework.common.digest.package-info"] |
| axon-common-5.1.2 | java.lang.FunctionalInterface | Interface | 12 | ["org.axonframework.common.jdbc.JdbcUtils$SqlResultConverter","org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.jdbc.JdbcUtils$SqlFunction","org.axonframework.common.util.ExecutorServiceFactory","org.axonframework.common.property.Property","org.axonframework.common.Registration","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.lock.LockFactory","org.axonframework.common.configuration.LifecycleHandler"] |
| axon-common-5.1.2 | org.axonframework.common.annotation.Internal | Class | 7 | ["org.axonframework.common.jdbc.ConnectionExecutor","org.axonframework.common.jdbc.JdbcUtils","org.axonframework.common.jpa.EntityManagerExecutor","org.axonframework.common.configuration.LazyInitializedComponentDefinition","org.axonframework.common.configuration.ConfigurationExtensions","org.axonframework.common.configuration.InstantiatedComponentDefinition","org.axonframework.common.configuration.Components"] |
| axon-common-5.1.2 | org.axonframework.common.annotation.Internal | Interface | 7 | ["org.axonframework.common.jdbc.ConnectionProvider","org.axonframework.common.tx.TransactionalExecutor","org.axonframework.common.jpa.EntityManagerProvider","org.axonframework.common.configuration.ExtensibleConfigurer","org.axonframework.common.configuration.ConfigurationExtension","org.axonframework.common.configuration.Component","org.axonframework.common.configuration.ExtendedConfiguration"] |
| axon-common-5.1.2 | java.lang.annotation.Target | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.1.2 | java.lang.annotation.Retention | Annotation | 3 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope","org.axonframework.common.Priority"] |
| axon-common-5.1.2 | java.lang.annotation.Documented | Annotation | 2 | ["org.axonframework.common.annotation.Internal","org.axonframework.common.annotation.RegistrationScope"] |
| axon-common-5.1.2 | org.axonframework.common.annotation.Internal | Method | 2 | ["org.axonframework.common.configuration.DefaultComponentRegistry.create","org.axonframework.common.configuration.DefaultComponentRegistry.createLocalConfiguration"] |
| axon-common-5.1.2 | java.lang.annotation.Inherited | Annotation | 1 | ["org.axonframework.common.Priority"] |
| axon-conversion-5.1.2 | org.jspecify.annotations.NullMarked | Interface | 5 | ["org.axonframework.conversion.package-info","org.axonframework.conversion.jackson.package-info","org.axonframework.conversion.converter.package-info","org.axonframework.conversion.jackson2.package-info","org.axonframework.conversion.avro.package-info"] |

[Full data](./AnnotatedCodeElementsPerArtifact.csv)

### 4.3 Deprecated Element Usages

| artifactName | deprecatedElement | numberOfElementsUsingDeprecatedElements | someElementsUsingDeprecatedElements |
| --- | --- | --- | --- |
| axon-eventsourcing-5.1.2 | Field | 2 | ["org.axonframework.eventsourcing.handler.SnapshottingEntityLifecycleHandler.storeSnapshot","org.axonframework.eventsourcing.eventstore.jpa.GapAwareTrackingTokenOperations.gapTimeoutThreshold"] |
| axon-messaging-5.1.2 | Class | 1 | ["org.axonframework.messaging.core.interception.annotation.MessageHandlerInterceptorMemberChain"] |
| axon-messaging-5.1.2 | Method | 3 | ["org.axonframework.messaging.core.annotation.WrappedMessageHandlingMember.handleSync","org.axonframework.messaging.core.annotation.ChainedMessageHandlerInterceptorMember.doHandleSync","org.axonframework.messaging.core.interception.annotation.MessageHandlerInterceptorMemberChain.handle"] |
| axon-messaging-5.1.2 | Field | 8 | ["org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$Builder.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessor.releaseSegment","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$Builder.<init>","org.axonframework.messaging.eventhandling.processing.streaming.pooled.Coordinator$CoordinationTask.lambda$releaseSegmentsIfTooManyClaimed$13","org.axonframework.messaging.eventhandling.processing.streaming.pooled.PooledStreamingEventProcessorConfiguration.<init>","org.axonframework.messaging.eventhandling.gateway.EventPublishingUtils.lambda$asEventMessage$1","org.axonframework.messaging.eventhandling.gateway.EventPublishingUtils.lambda$asEventMessage$0","org.axonframework.messaging.eventhandling.GenericEventMessage.<init>"] |
| axon-server-connector-5.1.2 | Method | 2 | ["io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine.aggregateSourceForCriterion","io.axoniq.framework.axonserver.connector.event.ConditionConverter.convertSourcingCondition"] |

[Full data](./DeprecatedElementUsage.csv)

### 4.4 Reflection Usages

| dependentArtifactName | numberOfReflectionCaller | someReflectionCaller | someReflectionTypes |
| --- | --- | --- | --- |
| axon-update-5.1.2 | 28 | ["org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider$EnvironmentVariableSupplier","org.axonframework.update.UpdateCheckerConfigurationEnhancer","org.axonframework.update.api.UpdateCheckResponse","org.axonframework.update.detection.KotlinVersion","org.axonframework.update.UpdateCheckerReporter","org.axonframework.update.common.DelayedTask","org.axonframework.update.common.package-info","org.axonframework.update.configuration.EnvironmentVariableUsagePropertyProvider","org.axonframework.update.api.Artifact","org.axonframework.update.api.DetectedVulnerability","org.axonframework.update.detection.package-info","org.axonframework.update.UpdateChecker","org.axonframework.update.configuration.PropertyFileUsagePropertyProvider","org.axonframework.update.package-info","org.axonframework.update.api.package-info","org.axonframework.update.configuration.HierarchicalUsagePropertyProvider","org.axonframework.update.UpdateCheckerHttpClient","org.axonframework.update.configuration.package-info","org.axonframework.update.api.DetectedVulnerabilitySeverity"] | ["java.lang.reflect.Method"] |
| axon-tracing-opentelemetry-5.1.2 | 6 | ["org.axonframework.extension.tracing.opentelemetry.MetadataContextSetter","org.axonframework.extension.tracing.opentelemetry.OpenTelemetrySpan","org.axonframework.extension.tracing.opentelemetry.OpenTelemetrySpanFactory$Builder","org.axonframework.extension.tracing.opentelemetry.MetadataContextGetter","org.axonframework.extension.tracing.opentelemetry.OpenTelemetrySpanFactory","org.axonframework.extension.tracing.opentelemetry.package-info"] | [] |
| axon-common-5.1.2 | 175 | ["org.axonframework.common.ProcessUtils","org.axonframework.common.lifecycle.ShutdownLatch","org.axonframework.common.lifecycle.Phase","org.axonframework.common.DefaultIdentifierFactory","org.axonframework.common.infra.ComponentDescriptorException","org.axonframework.common.DateTimeUtils","org.axonframework.common.infra.DescribableComponent","org.axonframework.common.configuration.ComponentDefinition$2","org.axonframework.common.caching.AbstractCacheAdapter","org.axonframework.common.configuration.AbstractComponent","org.axonframework.common.configuration.ModuleBuilder","org.axonframework.common.configuration.Configuration","org.axonframework.common.configuration.ComponentDefinition$IncompleteComponentDefinition","org.axonframework.common.jdbc.PersistenceExceptionResolver","org.axonframework.common.IdentifierFactory","org.axonframework.common.configuration.LifecycleHandler","org.axonframework.common.annotation.package-info","org.axonframework.common.configuration.DefaultComponentRegistry","org.axonframework.common.util.ExecutorServiceFactory"] | ["java.lang.reflect.Type","java.lang.reflect.Array","java.lang.reflect.GenericArrayType","java.lang.reflect.ParameterizedType","java.lang.reflect.TypeVariable","java.lang.reflect.WildcardType","java.lang.reflect.Field","java.lang.reflect.InvocationTargetException","java.lang.reflect.Method","java.lang.reflect.Constructor","java.lang.reflect.AccessibleObject","java.lang.reflect.Executable","java.lang.reflect.Member","java.lang.reflect.Modifier","java.lang.reflect.AnnotatedElement","java.lang.reflect.Proxy"] |
| axon-metrics-micrometer-5.1.2 | 19 | ["org.axonframework.extension.metrics.micrometer.package-info","org.axonframework.extension.metrics.micrometer.TagsUtil","org.axonframework.extension.metrics.micrometer.MessageTimerMonitor$1","org.axonframework.extension.metrics.micrometer.MetricsConfigurationEnhancer","org.axonframework.extension.metrics.micrometer.springboot.MicrometerMetricsAutoConfiguration","org.axonframework.extension.metrics.micrometer.EventProcessorLatencyMonitor","org.axonframework.extension.metrics.micrometer.reservoir.package-info","org.axonframework.extension.metrics.micrometer.springboot.MetricsProperties","org.axonframework.extension.metrics.micrometer.MessageCountingMonitor","org.axonframework.extension.metrics.micrometer.CapacityMonitor","org.axonframework.extension.metrics.micrometer.EventProcessorLatencyMonitor$Builder","org.axonframework.extension.metrics.micrometer.springboot.MicrometerMetricsAutoConfiguration$1","org.axonframework.extension.metrics.micrometer.reservoir.SlidingTimeWindowReservoir","org.axonframework.extension.metrics.micrometer.springboot.MetricsProperties$Micrometer","org.axonframework.extension.metrics.micrometer.MessageTimerMonitor","org.axonframework.extension.metrics.micrometer.CapacityMonitor$1","org.axonframework.extension.metrics.micrometer.MessageTimerMonitor$Builder","org.axonframework.extension.metrics.micrometer.MessageCountingMonitor$1","org.axonframework.extension.metrics.micrometer.springboot.package-info"] | [] |
| axoniq-spring-boot-autoconfigure-5.1.2 | 26 | ["io.axoniq.framework.springboot.service.connection.AxonServerConnectionDetails","io.axoniq.framework.springboot.TagsConfigurationProperties","io.axoniq.framework.springboot.DeadLetterQueueProcessorProperties$DlqCache","io.axoniq.framework.springboot.actuator.axonserver.AxonServerHealthIndicator","io.axoniq.framework.springboot.autoconfig.PostgresqlAutoConfiguration$1","io.axoniq.framework.springboot.service.connection.package-info","io.axoniq.framework.springboot.DeadLetterQueueProcessorProperties","io.axoniq.framework.springboot.service.connection.AxonServerTestContainerConnectionDetailsFactory$AxonServerContainerConnectionDetails","io.axoniq.framework.springboot.package-info","io.axoniq.framework.springboot.DeadLetterQueueProcessorProperties$DlqProcessorSettings","io.axoniq.framework.springboot.PostgresqlProperties","io.axoniq.framework.springboot.actuator.HealthStatus","io.axoniq.framework.springboot.actuator.axonserver.package-info","io.axoniq.framework.springboot.service.connection.AxonServerDockerComposeConnectionDetailsFactory","io.axoniq.framework.springboot.autoconfig.package-info","io.axoniq.framework.springboot.actuator.axonserver.AxonServerStatusAggregator","io.axoniq.framework.springboot.autoconfig.JdbcDeadLetterQueueAutoConfiguration","io.axoniq.framework.springboot.autoconfig.AxonServerActuatorAutoConfiguration","io.axoniq.framework.springboot.autoconfig.DeadLetterQueueAutoConfiguration"] | [] |
| axon-server-connector-5.1.2 | 79 | ["io.axoniq.framework.axonserver.connector.event.StreamingEventMessageStream","io.axoniq.framework.axonserver.connector.configuration.TopologyChange","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeInterceptor","io.axoniq.framework.axonserver.connector.shared.ExceptionFactory$1","io.axoniq.framework.axonserver.connector.command.AxonServerCommandBusConnector$FutureResultCallback","io.axoniq.framework.axonserver.connector.util.GrpcMessageSizeWarningThresholdReachedException","io.axoniq.framework.axonserver.connector.util.package-info","io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$AxonServerUpdateCallback","io.axoniq.framework.axonserver.connector.api.TagsConfiguration","io.axoniq.framework.axonserver.connector.api.AxonServerException","io.axoniq.framework.axonserver.connector.api.query.AxonServerNonTransientRemoteQueryHandlingException","io.axoniq.framework.axonserver.connector.command.AxonServerCommandBusConnector","io.axoniq.framework.axonserver.connector.query.QueryConverter","io.axoniq.framework.axonserver.connector.event.AggregateBasedAxonServerEventStorageEngine","io.axoniq.framework.axonserver.connector.query.AxonServerQueryBusConnector$LocalSegmentAdapter","io.axoniq.framework.axonserver.connector.event.AxonServerEventStorageEngineFactory","io.axoniq.framework.axonserver.connector.api.command.AxonServerNonTransientRemoteCommandHandlingException","io.axoniq.framework.axonserver.connector.shared.package-info","io.axoniq.framework.axonserver.connector.api.command.AxonServerCommandDispatchException"] | [] |
| axon-eventsourcing-5.1.2 | 130 | ["org.axonframework.eventsourcing.eventstore.ConsistencyMarkers$OriginConsistencyMarker","org.axonframework.eventsourcing.snapshot.inmemory.package-info","org.axonframework.eventsourcing.eventstore.MultiTagResolver","org.axonframework.eventsourcing.eventstore.inmemory.package-info","org.axonframework.eventsourcing.eventstore.inmemory.InMemoryEventStorageEngine$MapBackedStreamingEventMessageStream","org.axonframework.eventsourcing.eventstore.AppendCondition","org.axonframework.eventsourcing.handler.package-info","org.axonframework.eventsourcing.package-info","org.axonframework.eventsourcing.eventstore.jpa.package-info","org.axonframework.eventsourcing.handler.SimpleEntityLifecycleHandler","org.axonframework.eventsourcing.eventstore.EventStore","org.axonframework.eventsourcing.snapshot.inmemory.InMemorySnapshotStore","org.axonframework.eventsourcing.eventstore.AppendEventsTransactionRejectedException","org.axonframework.eventsourcing.configuration.SimpleEventSourcedEntityModule$5","org.axonframework.eventsourcing.snapshot.store.SnapshotStore","org.axonframework.eventsourcing.eventstore.AggregateBasedConsistencyMarker$AggregateSequencer","org.axonframework.eventsourcing.eventstore.InterceptingEventStore$InterceptingAppender","org.axonframework.eventsourcing.eventstore.GlobalIndexConsistencyMarker","org.axonframework.eventsourcing.annotation.reflection.InjectEntityId"] | ["java.lang.reflect.Constructor","java.lang.reflect.Executable","java.lang.reflect.Method","java.lang.reflect.InvocationTargetException","java.lang.reflect.Modifier","java.lang.reflect.AnnotatedElement","java.lang.reflect.Field","java.lang.reflect.Member"] |
| axon-messaging-5.1.2 | 633 | ["org.axonframework.messaging.core.timeout.TimeoutWrappedMessageHandlingMember","org.axonframework.messaging.eventhandling.EventMessage","org.axonframework.messaging.core.QualifiedName","org.axonframework.messaging.core.interception.DispatchInterceptorFactory","org.axonframework.messaging.core.DelayedMessageStream$Single","org.axonframework.messaging.core.HierarchicalMessageTypeResolver","org.axonframework.messaging.core.annotation.MultiHandlerDefinition","org.axonframework.messaging.commandhandling.CommandHandlingComponent","org.axonframework.messaging.eventhandling.replay.annotation.ReplayContextParameterResolverFactory","org.axonframework.messaging.eventstreaming.Tag","org.axonframework.messaging.queryhandling.QueryHandler","org.axonframework.messaging.eventhandling.configuration.EventHandlingComponentsConfigurer$CompletePhase","org.axonframework.messaging.core.sequencing.ExtractionSequencingPolicy","org.axonframework.messaging.eventhandling.annotation.TimestampParameterResolverFactory","org.axonframework.messaging.eventstreaming.EventTypeRestrictableOrEventCriteria","org.axonframework.messaging.tracing.SpanScope","org.axonframework.messaging.eventhandling.processing.streaming.pooled.WorkPackage$BatchProcessor","org.axonframework.messaging.commandhandling.retry.package-info","org.axonframework.messaging.core.GenericResultMessage"] | ["java.lang.reflect.Type","java.lang.reflect.Method","java.lang.reflect.Executable","java.lang.reflect.Parameter","java.lang.reflect.Member","java.lang.reflect.Modifier","java.lang.reflect.Constructor","java.lang.reflect.AnnotatedElement","java.lang.reflect.InvocationTargetException","java.lang.reflect.Field","java.lang.reflect.WildcardType"] |
| axon-conversion-5.1.2 | 41 | ["org.axonframework.conversion.jackson.ByteArrayToJsonNodeConverter","org.axonframework.conversion.converter.StringToByteArrayConverter","org.axonframework.conversion.avro.AvroConverterStrategyConfiguration","org.axonframework.conversion.ChainedConverter$RouteCalculator","org.axonframework.conversion.jackson2.ObjectNodeToJsonNodeConverter","org.axonframework.conversion.converter.BlobToInputStreamConverter","org.axonframework.conversion.ConversionException","org.axonframework.conversion.converter.package-info","org.axonframework.conversion.DelegatingGeneralConverter","org.axonframework.conversion.jackson2.JsonNodeToByteArrayConverter","org.axonframework.conversion.jackson2.package-info","org.axonframework.conversion.jackson2.ByteArrayToJsonNodeConverter","org.axonframework.conversion.jackson.package-info","org.axonframework.conversion.GeneralConverter","org.axonframework.conversion.jackson2.Jackson2Converter","org.axonframework.conversion.converter.ByteArrayToInputStreamConverter","org.axonframework.conversion.jackson.JacksonConverter","org.axonframework.conversion.jackson.JsonNodeToByteArrayConverter","org.axonframework.conversion.avro.SchemaIncompatibilityChecker"] | ["java.lang.reflect.Type","java.lang.reflect.Constructor","java.lang.reflect.InvocationTargetException","java.lang.reflect.Method"] |
| axon-test-5.1.2 | 79 | ["org.axonframework.test.fixture.AxonTestPhase$Then$Event","org.axonframework.test.extension.ProvidedAxonTestFixture","org.axonframework.test.util.DefaultCallbackBehavior","org.axonframework.test.extension.AxonFrameworkExtension","org.axonframework.test.fixture.AxonTestWhen$Event","org.axonframework.test.matchers.EqualsMatcher","org.axonframework.test.matchers.IgnoreField","org.axonframework.test.fixture.AxonTestGiven","org.axonframework.test.matchers.ListWithAnyOfMatcher","org.axonframework.test.fixture.AxonTestPhase$Then","org.axonframework.test.fixture.AxonTestThenEvent","org.axonframework.test.matchers.ExactClassMatcher","org.axonframework.test.fixture.AxonTestPhase$Given","org.axonframework.test.extension.ProvidedAxonTestFixtureUtils","org.axonframework.test.util.RecordingCommandBus","org.axonframework.test.extension.package-info","org.axonframework.test.matchers.PayloadsMatcher","org.axonframework.test.fixture.Reporter","org.axonframework.test.matchers.ListMatcher"] | ["java.lang.reflect.Parameter","java.lang.reflect.Field","java.lang.reflect.AnnotatedElement","java.lang.reflect.Constructor","java.lang.reflect.Method","java.lang.reflect.Modifier","java.lang.reflect.Executable"] |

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
| axon-common-5.1.2 | false | 7 | 86 | 63.63636363636364 | 100 | 87.3365231259968 | 13.847888884820795 | 87.71929824561403 | 4 | 50 | 12.285714285714286 | 16.690459207925603 | 7 | 18.9873417721519 | 71.42857142857143 | 33.35037229074085 | 18.03744051894984 | 32.30769230769231 |
| axon-common-5.1.2 | true | 7 | 64 | 40 | 100 | 66.32946001367054 | 21.40920350674398 | 66.66666666666667 | 2 | 37 | 9.142857142857142 | 12.495713550768405 | 4 | 11.39240506329114 | 30.303030303030305 | 19.684682002425557 | 6.000944141988609 | 18.9873417721519 |
| axon-conversion-5.1.2 | false | 1 | 5 | 8.771929824561402 | 8.771929824561402 | 8.771929824561402 | 0 | 8.771929824561402 | 5 | 5 | 5 | 0 | 5 | 0.7898894154818326 | 0.7898894154818326 | 0.7898894154818326 | 0 | 0.7898894154818326 |
| axon-conversion-5.1.2 | true | 3 | 21 | 24.561403508771928 | 40 | 30.6113769271664 | 8.243027449975816 | 27.272727272727273 | 3 | 14 | 7 | 6.082762530298219 | 4 | 2.307692307692308 | 5.687203791469194 | 4.352729079467336 | 1.7983181859272792 | 5.063291139240507 |
| axon-eventsourcing-5.1.2 | true | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 11.39240506329114 | 11.39240506329114 | 11.39240506329114 | 0 | 11.39240506329114 |
| axon-eventsourcing-5.1.2 | false | 1 | 3 | 30 | 30 | 30 | 0 | 30 | 3 | 3 | 3 | 0 | 3 | 11.39240506329114 | 11.39240506329114 | 11.39240506329114 | 0 | 11.39240506329114 |
| axon-messaging-5.1.2 | true | 4 | 24 | 40 | 100 | 75.45454545454545 | 25.302576660785583 | 80 | 4 | 9 | 6 | 2.449489742783178 | 4 | 30.37974683544304 | 43.43434343434344 | 38.33180883813795 | 5.764295545747308 | 37.9746835443038 |
| axon-messaging-5.1.2 | false | 4 | 26 | 40 | 100 | 75.22727272727273 | 26.632640136891368 | 70 | 2 | 10 | 6.5 | 3.3166247903554 | 7 | 11.39240506329114 | 29.230769230769234 | 21.851868244273312 | 7.936147876923812 | 20.202020202020204 |
| axon-modelling-5.1.2 | true | 1 | 5 | 45.45454545454546 | 45.45454545454546 | 45.45454545454546 | 0 | 45.45454545454546 | 5 | 5 | 5 | 0 | 5 | 13.076923076923078 | 13.076923076923078 | 13.076923076923078 | 0 | 13.076923076923078 |
| axon-modelling-5.1.2 | false | 1 | 2 | 18.181818181818183 | 18.181818181818183 | 18.181818181818183 | 0 | 18.181818181818183 | 2 | 2 | 2 | 0 | 2 | 3.076923076923077 | 3.076923076923077 | 3.076923076923077 | 0 | 3.076923076923077 |

[Full data](./InternalArtifactUsageSpreadPerDependency.csv)

### 7.2 Spread per Dependent (depends on most others)

| artifactName | dependencyTypeIsInterface | artifactDependencies | artifactDependencyPackages | dependentPackagesRate | minPackageSpread | maxPackageSpread | avgPackageSpread | stdPackageSpread | per5PackageSpread | minPackageCount | maxPackageCount | avgPackageCount | stdPackageCount | per5PackageCount | minTypeSpread | maxTypeSpread | avgTypeSpread | stdTypeSpread | per5TypeSpread |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-conversion-5.1.2 | false | 1 | 2 | 80 | 80 | 80 | 80 | 0 | 80 | 4 | 4 | 4 | 0 | 4 | 19.51219512195122 | 19.51219512195122 | 19.51219512195122 | 0 | 19.51219512195122 |
| axon-conversion-5.1.2 | true | 1 | 1 | 80 | 80 | 80 | 80 | 0 | 80 | 4 | 4 | 4 | 0 | 4 | 21.95121951219512 | 21.95121951219512 | 21.95121951219512 | 0 | 21.95121951219512 |
| axon-eventsourcing-5.1.2 | false | 3 | 15 | 57.57575757575758 | 18.181818181818183 | 90.90909090909092 | 57.57575757575758 | 36.74047167570346 | 63.63636363636364 | 2 | 10 | 6.333333333333334 | 4.041451884327381 | 7 | 3.076923076923077 | 32.30769230769231 | 21.53846153846154 | 16.06201001370854 | 29.230769230769234 |
| axon-eventsourcing-5.1.2 | true | 4 | 25 | 56.81818181818182 | 27.272727272727273 | 81.81818181818183 | 56.81818181818182 | 25.03441157857319 | 45.45454545454546 | 3 | 9 | 6.25 | 2.753785273643051 | 5 | 2.307692307692308 | 41.53846153846154 | 19.807692307692307 | 16.63359638200968 | 13.076923076923078 |
| axon-messaging-5.1.2 | false | 2 | 9 | 48.24561403508772 | 8.771929824561402 | 87.71929824561403 | 48.24561403508771 | 55.82421956735901 | 8.771929824561402 | 5 | 50 | 27.5 | 31.81980515339464 | 5 | 0.7898894154818326 | 33.80726698262244 | 17.298578199052134 | 23.346811574721713 | 0.7898894154818326 |
| axon-messaging-5.1.2 | true | 2 | 9 | 44.73684210526316 | 24.561403508771928 | 64.91228070175438 | 44.73684210526316 | 28.532378889983498 | 24.561403508771928 | 14 | 37 | 25.5 | 16.263455967290593 | 14 | 5.687203791469194 | 17.061611374407583 | 11.374407582938389 | 8.042920733875421 | 5.687203791469194 |
| axon-metrics-micrometer-5.1.2 | true | 1 | 1 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 0 | 66.66666666666667 | 2 | 2 | 2 | 0 | 2 | 15.789473684210527 | 15.789473684210527 | 15.789473684210527 | 0 | 15.789473684210527 |
| axon-modelling-5.1.2 | false | 2 | 9 | 100 | 100 | 100 | 100 | 0 | 100 | 7 | 7 | 7 | 0 | 7 | 20.202020202020204 | 23.232323232323235 | 21.71717171717172 | 2.142747821777417 | 20.202020202020204 |
| axon-modelling-5.1.2 | true | 2 | 14 | 100 | 100 | 100 | 100 | 0 | 100 | 7 | 7 | 7 | 0 | 7 | 30.303030303030305 | 43.43434343434344 | 36.86868686868687 | 9.285240561035476 | 30.303030303030305 |
| axon-server-connector-5.1.2 | false | 3 | 16 | 60 | 30 | 80 | 60 | 26.457513110645905 | 70 | 3 | 8 | 6 | 2.6457513110645907 | 7 | 11.39240506329114 | 34.17721518987342 | 24.050632911392405 | 11.601457455584406 | 26.58227848101266 |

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
