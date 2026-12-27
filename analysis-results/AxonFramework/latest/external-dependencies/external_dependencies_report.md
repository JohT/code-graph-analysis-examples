---
title: "External Dependencies Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "AxonFramework-5.4.3"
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

| externalPackageName | numberOfExternalCallerPackages | numberOfExternalCallerTypes | numberOfExternalTypeCalls | numberOfExternalTypeCallsWeighted | allPackages | allTypes | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| org.jspecify.annotations | 143 | 507 | 512 | 1260 | 143 | 1473 | ["NullMarked","Nullable","NonNull"] |
| org.slf4j | 47 | 104 | 189 | 606 | 143 | 1473 | ["Logger","LoggerFactory"] |
| io.axoniq.axonserver.grpc | 8 | 17 | 38 | 247 | 143 | 1473 | ["ErrorMessage","MetaDataValue$DataCase","MetaDataValue$Builder","SerializedObject","MetaDataValue","SerializedObject$Builder","ErrorMessage$Builder","ProcessingKey","ProcessingInstruction"] |
| com.google.protobuf | 6 | 12 | 12 | 52 | 143 | 1473 | ["ByteString","MessageLite"] |
| io.axoniq.axonserver.connector | 6 | 19 | 28 | 168 | 143 | 1473 | ["AxonServerConnection","ResultStream","ReplyChannel","FlowControl","Registration","AxonServerConnectionFactory","AxonServerConnectionFactory$Builder"] |
| io.grpc | 6 | 10 | 31 | 76 | 143 | 1473 | ["Status","Status$Code","Metadata$Key","StatusRuntimeException","Metadata$AsciiMarshaller","Metadata","ForwardingClientCall$SimpleForwardingClientCall","ClientCall$Listener","ClientCall"] |
| jakarta.persistence | 5 | 16 | 41 | 189 | 143 | 1473 | ["LockModeType","Query","PersistenceException","EntityManager","TypedQuery","Entity","Id","Column","IdClass"] |
| reactor.core.publisher | 5 | 9 | 18 | 63 | 143 | 1473 | ["Flux","Sinks$EmitResult","SignalType","Sinks","Sinks$Empty","MonoSink","Mono","FluxSink"] |
| org.reactivestreams | 4 | 8 | 9 | 35 | 143 | 1473 | ["Publisher","Subscription","Subscriber"] |
| com.fasterxml.jackson.annotation | 3 | 6 | 19 | 33 | 143 | 1473 | ["JsonTypeInfo$Id","JsonTypeInfo","JsonProperty","JsonGetter","JsonCreator","JsonIgnore"] |
| io.axoniq.axonserver.connector.control | 3 | 4 | 4 | 5 | 143 | 1473 | ["ControlChannel","ProcessorInstructionHandler"] |
| io.axoniq.axonserver.connector.event | 3 | 14 | 21 | 91 | 143 | 1473 | ["SnapshotChannel","PersistentStreamSegment","EventStream","EventChannel","AppendEventsTransaction","AggregateEventStream","PersistentStreamProperties","DcbEventChannel$AppendEventsTransaction","DcbEventChannel"] |
| io.axoniq.axonserver.grpc.control | 3 | 6 | 13 | 86 | 143 | 1473 | ["NodeInfo$Builder","NodeInfo","EventProcessorInfo","EventProcessorInfo$SegmentStatus$Builder","EventProcessorInfo$Builder","EventProcessorInfo$SegmentStatus","UpdateType","TopologyChange","QuerySubscription"] |
| io.axoniq.framework.messaging.commandhandling.distributed | 3 | 4 | 7 | 27 | 143 | 1473 | ["CommandBusConnector","PayloadConvertingCommandBusConnector","CommandBusConnector$ResultCallback","CommandBusConnector$Handler","DistributedCommandBusConfiguration"] |
| io.axoniq.framework.messaging.queryhandling.distributed | 3 | 5 | 8 | 28 | 143 | 1473 | ["QueryBusConnector$Handler","QueryBusConnector$UpdateCallback","QueryBusConnector","PayloadConvertingQueryBusConnector","DistributedQueryBusConfiguration"] |
| io.micrometer.tracing | 3 | 8 | 22 | 109 | 143 | 1473 | ["Span$Kind","CurrentTraceContext","Span","Span$Builder","Tracer","TraceContext","TraceContext$Builder","Link","Tracer$SpanInScope"] |
| org.hamcrest | 3 | 22 | 44 | 196 | 143 | 1473 | ["Matcher","StringDescription","Description","CoreMatchers","BaseMatcher","TypeSafeMatcher"] |
| org.springframework.boot.actuate.health | 3 | 4 | 7 | 24 | 143 | 1473 | ["Status","SimpleStatusAggregator","Health$Builder","AbstractHealthIndicator"] |
| org.springframework.boot.context.properties | 3 | 15 | 15 | 15 | 143 | 1473 | ["ConfigurationProperties","EnableConfigurationProperties"] |
| com.fasterxml.jackson.databind | 2 | 6 | 11 | 56 | 143 | 1473 | ["SerializationFeature","JsonNode","ObjectMapper","JavaType"] |
| com.fasterxml.jackson.databind.node | 2 | 3 | 5 | 28 | 143 | 1473 | ["ObjectNode","ArrayNode","JsonNodeType"] |
| io.axoniq.axonserver.connector.impl | 2 | 2 | 2 | 4 | 143 | 1473 | ["ServerAddress","StreamClosedException"] |
| io.axoniq.axonserver.grpc.event.dcb | 2 | 9 | 55 | 197 | 143 | 1473 | ["AddSnapshotRequest$Builder","SequencedSnapshot$Builder","AddSnapshotRequest","Snapshot","GetLastSnapshotRequest","Snapshot$Builder","FindLastSnapshotRequest$Builder","GetLastSnapshotResponse","GetLastSnapshotRequest$Builder"] |
| io.axoniq.framework.postgresql | 2 | 3 | 4 | 8 | 143 | 1473 | ["SchemaInitialization","PostgresqlConfigurationEnhancer","PostgresqlEventStorageEngine"] |
| io.axoniq.framework.springcloud.command | 2 | 3 | 6 | 12 | 143 | 1473 | ["HttpRemoteCommandDispatcher","RemoteCommandDispatcher","IncomingCommandInvoker","SpringCloudCommandController","SpringCloudCommandBusConnector"] |
| io.axoniq.framework.springcloud.discovery | 2 | 2 | 6 | 12 | 143 | 1473 | ["IgnoreListingDiscoveryMode","RestCapabilityDiscoveryMode","MemberCapabilitiesController","CapabilityDiscoveryMode"] |
| io.axoniq.framework.springcloud.query | 2 | 3 | 8 | 22 | 143 | 1473 | ["SpringCloudQueryControllerConfiguration","HttpRemoteQueryDispatcher","SpringCloudQueryController","IncomingQueryInvoker","RemoteQueryDispatcher"] |
| io.axoniq.framework.springcloud.shared | 2 | 2 | 2 | 14 | 143 | 1473 | ["SpringCloudMemberDiscovery"] |
| io.micrometer.context | 2 | 5 | 11 | 44 | 143 | 1473 | ["ContextRegistry","ContextAccessor","ContextSnapshot$Scope","ContextSnapshotFactory","ContextSnapshot","ThreadLocalAccessor","ContextSnapshotFactory$Builder"] |
| io.micrometer.observation | 2 | 3 | 5 | 13 | 143 | 1473 | ["ObservationRegistry","Observation","Observation$Context"] |
| io.micrometer.tracing.propagation | 2 | 5 | 7 | 20 | 143 | 1473 | ["Propagator","Propagator$Getter","Propagator$Setter"] |
| org.springframework.beans | 2 | 4 | 4 | 5 | 143 | 1473 | ["BeansException"] |
| org.springframework.beans.factory.config | 2 | 4 | 5 | 10 | 143 | 1473 | ["BeanPostProcessor","ConfigurableListableBeanFactory","BeanDefinition"] |
| org.springframework.context | 2 | 5 | 9 | 15 | 143 | 1473 | ["ApplicationContext","ApplicationContextAware","SmartLifecycle","ApplicationEvent","ApplicationListener"] |
| reactor.core.scheduler | 2 | 2 | 4 | 7 | 143 | 1473 | ["Scheduler","Schedulers"] |
| IdTypeParameterResolver | 1 | 1 | 1 | 1 | 143 | 1473 | ["IdTypeParameterResolver"] |
| ScannedEntityCreator | 1 | 1 | 1 | 4 | 143 | 1473 | ["ScannedEntityCreator"] |
| WrappedEventCriteriaBuilderMethod | 1 | 1 | 1 | 1 | 143 | 1473 | ["WrappedEventCriteriaBuilderMethod"] |
| com.fasterxml.jackson.core | 1 | 1 | 1 | 2 | 143 | 1473 | ["JsonProcessingException"] |
| io.axoniq.axonserver.connector.admin | 1 | 1 | 1 | 3 | 143 | 1473 | ["AdminChannel"] |
| io.axoniq.axonserver.connector.command | 1 | 1 | 1 | 3 | 143 | 1473 | ["CommandChannel"] |
| io.axoniq.axonserver.connector.query | 1 | 3 | 6 | 19 | 143 | 1473 | ["QueryHandler$UpdateHandler","QueryHandler","QueryChannel","QueryDefinition","SubscriptionQueryResult"] |
| io.axoniq.axonserver.grpc.command | 1 | 3 | 7 | 61 | 143 | 1473 | ["Command","CommandResponse","CommandResponse$Builder","Command$Builder"] |
| io.axoniq.axonserver.grpc.event | 1 | 4 | 7 | 47 | 143 | 1473 | ["Event","EventWithToken","Event$Builder","ConfirmationWithConsistencyMarker"] |
| io.axoniq.axonserver.grpc.query | 1 | 6 | 14 | 114 | 143 | 1473 | ["QueryResponse","SubscriptionQuery","QueryRequest","QueryUpdate","QueryUpdate$Builder","QueryRequest$Builder","QueryResponse$Builder"] |
| io.axoniq.axonserver.grpc.streams | 1 | 3 | 3 | 24 | 143 | 1473 | ["PersistentStreamEvent"] |
| io.axoniq.framework.messaging.deadletter | 1 | 2 | 2 | 2 | 143 | 1473 | ["SequencedDeadLetterQueue"] |
| io.axoniq.framework.messaging.distributed | 1 | 1 | 1 | 1 | 143 | 1473 | ["CallbackHandOff"] |
| io.axoniq.framework.messaging.distributed.tracing | 1 | 1 | 1 | 6 | 143 | 1473 | ["DistributedTracingSettings"] |
| io.axoniq.framework.messaging.eventhandling.deadletter | 1 | 3 | 4 | 15 | 143 | 1473 | ["SequencedDeadLetterQueueFactory","DeadLetterQueueConfiguration"] |
| io.axoniq.framework.messaging.eventhandling.deadletter.jdbc | 1 | 1 | 3 | 12 | 143 | 1473 | ["JdbcSequencedDeadLetterQueue","JdbcSequencedDeadLetterQueue$Builder","DeadLetterSchema"] |
| io.axoniq.framework.messaging.eventhandling.deadletter.jpa | 1 | 1 | 2 | 7 | 143 | 1473 | ["JpaSequencedDeadLetterQueue$Builder","JpaSequencedDeadLetterQueue"] |
| io.axoniq.framework.messaging.multitenancy | 1 | 1 | 1 | 1 | 143 | 1473 | ["MultiTenancyUtils"] |
| io.axoniq.framework.messaging.multitenancy.api | 1 | 1 | 1 | 2 | 143 | 1473 | ["TenantConnectPredicate"] |
| io.axoniq.framework.messaging.multitenancy.axonserver.eventstreaming | 1 | 1 | 1 | 2 | 143 | 1473 | ["MultiTenantPersistentStreamEventSourceFactory"] |
| io.axoniq.framework.messaging.multitenancy.configuration | 1 | 2 | 3 | 3 | 143 | 1473 | ["MultiTenancyConfigurationDefaults","StaticTenantConnectPredicate"] |
| io.axoniq.framework.springcloud | 1 | 1 | 1 | 1 | 143 | 1473 | ["SpringCloudConfigurationEnhancer"] |
| io.axoniq.framework.springcloud.routing | 1 | 1 | 1 | 2 | 143 | 1473 | ["Member"] |
| io.axoniq.framework.testcontainer | 1 | 2 | 2 | 6 | 143 | 1473 | ["AxonServerContainer"] |
| io.axoniq.framework.workflow.configuration | 1 | 2 | 7 | 20 | 143 | 1473 | ["WorkflowModule$WorkflowDefinitionPhase$FinalizedPhase","WorkflowModule","WorkflowModule$OptionalPhase","WorkflowModule$WorkflowDefinitionPhase$DetectionPhase","WorkflowModule$WorkflowDefinitionPhase","AutoDetectionUtils","AutoDetectionUtils$MethodWithWorkflowAttributes"] |
| io.axoniq.framework.workflow.dsl.api | 1 | 2 | 2 | 4 | 143 | 1473 | ["WorkflowContext"] |
| io.axoniq.framework.workflow.runtime.api.execution.context | 1 | 1 | 1 | 3 | 143 | 1473 | ["WorkflowContextFactory"] |
| io.axoniq.framework.workflow.runtime.execution | 1 | 1 | 1 | 1 | 143 | 1473 | ["WorkflowEngine"] |
| io.axoniq.license.entitlement | 1 | 2 | 2 | 3 | 143 | 1473 | ["EntitlementManager","AxoniqAddon"] |
| io.grpc.netty.shaded.io.grpc.netty | 1 | 1 | 1 | 1 | 143 | 1473 | ["GrpcSslContexts"] |
| io.grpc.netty.shaded.io.netty.handler.ssl | 1 | 1 | 1 | 3 | 143 | 1473 | ["SslContextBuilder"] |
| io.grpc.stub | 1 | 1 | 2 | 5 | 143 | 1473 | ["ClientResponseObserver","ClientCallStreamObserver"] |
| io.micrometer.tracing.handler | 1 | 1 | 1 | 4 | 143 | 1473 | ["TracingObservationHandler$TracingContext"] |
| jakarta.validation | 1 | 2 | 5 | 16 | 143 | 1473 | ["ConstraintViolation","Validator","Validation","ValidatorFactory"] |
| javax.cache | 1 | 1 | 1 | 13 | 143 | 1473 | ["Cache"] |
| javax.cache.configuration | 1 | 2 | 3 | 9 | 143 | 1473 | ["Factory","CacheEntryListenerConfiguration"] |
| javax.cache.event | 1 | 1 | 8 | 26 | 143 | 1473 | ["CacheEntryRemovedListener","CacheEntryListenerException","CacheEntryExpiredListener","CacheEntryListener","CacheEntryEvent","CacheEntryEventFilter","CacheEntryCreatedListener","CacheEntryUpdatedListener"] |
| org.apache.avro | 1 | 4 | 16 | 61 | 143 | 1473 | ["SchemaCompatibility","AvroRuntimeException","InvalidAvroMagicException","SchemaCompatibility$SchemaPairCompatibility","SchemaCompatibility$SchemaIncompatibilityType","InvalidNumberEncodingException","SchemaCompatibility$Incompatibility","Schema","SchemaNormalization"] |
| org.apache.avro.generic | 1 | 6 | 7 | 29 | 143 | 1473 | ["GenericRecord","GenericDatumReader","GenericData"] |
| org.apache.avro.io | 1 | 1 | 1 | 3 | 143 | 1473 | ["DecoderFactory"] |
| org.apache.avro.message | 1 | 6 | 8 | 30 | 143 | 1473 | ["SchemaStore","BadHeaderException","BinaryMessageEncoder","BinaryMessageDecoder"] |
| org.apache.avro.specific | 1 | 2 | 4 | 14 | 143 | 1473 | ["SpecificData","SpecificRecordBase"] |
| org.apache.commons.lang3.tuple | 1 | 1 | 1 | 4 | 143 | 1473 | ["Pair"] |
| org.awaitility | 1 | 1 | 1 | 1 | 143 | 1473 | ["Awaitility"] |
| org.awaitility.core | 1 | 1 | 1 | 2 | 143 | 1473 | ["ConditionFactory"] |
| org.axonframework.extension.spring.config | 1 | 1 | 2 | 5 | 143 | 1473 | ["EventProcessorSettings","EventProcessorSettings$MapWrapper"] |
| org.axonframework.extension.springboot | 1 | 1 | 2 | 6 | 143 | 1473 | ["EventProcessorProperties$Mode","EventProcessorProperties$ProcessorSettings"] |
| org.axonframework.extension.springboot.autoconfig | 1 | 1 | 1 | 1 | 143 | 1473 | ["EventProcessingAutoConfiguration"] |
| org.axonframework.extension.springboot.util | 1 | 1 | 1 | 1 | 143 | 1473 | ["RegisterDefaultEntities"] |
| org.ehcache.config | 1 | 1 | 1 | 2 | 143 | 1473 | ["CacheRuntimeConfiguration"] |
| org.ehcache.core | 1 | 1 | 1 | 13 | 143 | 1473 | ["Ehcache"] |
| org.ehcache.event | 1 | 3 | 8 | 30 | 143 | 1473 | ["CacheEvent","CacheEventListener","EventType","EventOrdering","EventFiring"] |
| org.junit.jupiter.api.extension | 1 | 1 | 8 | 29 | 143 | 1473 | ["ParameterContext","BeforeEachCallback","ParameterResolutionException","ExtensionContext$Namespace","ExtensionContext$Store","AfterEachCallback","ParameterResolver","ExtensionContext"] |
| org.springframework.beans.factory | 1 | 5 | 6 | 27 | 143 | 1473 | ["InitializingBean","ObjectProvider","DisposableBean"] |
| org.springframework.beans.factory.annotation | 1 | 1 | 1 | 10 | 143 | 1473 | ["Qualifier"] |
| org.springframework.beans.factory.support | 1 | 1 | 3 | 10 | 143 | 1473 | ["BeanDefinitionRegistry","BeanDefinitionRegistryPostProcessor","BeanDefinitionBuilder"] |
| org.springframework.boot.autoconfigure | 1 | 13 | 14 | 14 | 143 | 1473 | ["AutoConfiguration","AutoConfigureBefore"] |
| org.springframework.boot.autoconfigure.condition | 1 | 23 | 49 | 91 | 143 | 1473 | ["ConditionalOnBean","ConditionalOnClass","ConditionalOnMissingBean","AnyNestedCondition","ConditionalOnProperty","ConditionalOnProperties","ConditionalOnWebApplication","ConditionalOnWebApplication$Type","NoneNestedConditions"] |
| org.springframework.boot.autoconfigure.service.connection | 1 | 3 | 3 | 3 | 143 | 1473 | ["ConnectionDetails"] |
| org.springframework.boot.docker.compose.core | 1 | 1 | 2 | 5 | 143 | 1473 | ["RunningService","ConnectionPorts"] |
| org.springframework.boot.docker.compose.service.connection | 1 | 1 | 2 | 5 | 143 | 1473 | ["DockerComposeConnectionDetailsFactory","DockerComposeConnectionSource"] |
| org.springframework.boot.testcontainers.service.connection | 1 | 2 | 4 | 9 | 143 | 1473 | ["ContainerConnectionSource","ContainerConnectionDetailsFactory","ContainerConnectionDetailsFactory$ContainerConnectionDetails"] |
| org.springframework.cloud.client | 1 | 1 | 1 | 2 | 143 | 1473 | ["ServiceInstance"] |
| org.springframework.cloud.client.discovery | 1 | 2 | 2 | 4 | 143 | 1473 | ["DiscoveryClient"] |
| org.springframework.cloud.client.discovery.event | 1 | 1 | 2 | 2 | 143 | 1473 | ["HeartbeatEvent","InstanceRegisteredEvent"] |
| org.springframework.context.annotation | 1 | 20 | 24 | 59 | 143 | 1473 | ["Bean","Conditional","ConfigurationCondition$ConfigurationPhase","Configuration","Role"] |
| org.springframework.core.env | 1 | 1 | 1 | 6 | 143 | 1473 | ["Environment"] |
| org.springframework.http.client | 1 | 1 | 2 | 6 | 143 | 1473 | ["JdkClientHttpRequestFactory","ClientHttpRequestFactory"] |
| org.springframework.lang | 1 | 1 | 1 | 1 | 143 | 1473 | ["Nullable"] |
| org.springframework.web.client | 1 | 2 | 3 | 24 | 143 | 1473 | ["RestClient$Builder","RestClient"] |
| reactor.util.concurrent | 1 | 2 | 2 | 4 | 143 | 1473 | ["Queues"] |
| tools.jackson.core | 1 | 3 | 3 | 12 | 143 | 1473 | ["JacksonException"] |
| tools.jackson.databind | 1 | 5 | 8 | 39 | 143 | 1473 | ["JsonNode","ObjectMapper","JavaType"] |
| tools.jackson.databind.json | 1 | 1 | 2 | 5 | 143 | 1473 | ["JsonMapper$Builder","JsonMapper"] |
| tools.jackson.databind.node | 1 | 2 | 3 | 12 | 143 | 1473 | ["ObjectNode","JsonNodeType"] |

### 2.2 Most Used External Packages - Second-Level Grouping

Second-level package names (e.g. `javax.xml` from `javax.xml.stream`) reveal **framework-level** coupling that is hidden when viewing full package names.

| externalSecondLevelPackageName | numberOfExternalCallerPackages | numberOfExternalCallerTypes | numberOfExternalTypeCalls | numberOfExternalTypeCallsWeighted | allPackages | allTypes | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| org.jspecify | 143 | 507 | 512 | 1260 | 143 | 1473 | ["NullMarked","Nullable","NonNull"] |
| org.slf4j | 47 | 104 | 189 | 606 | 143 | 1473 | ["Logger","LoggerFactory"] |
| io.axoniq | 15 | 76 | 277 | 1283 | 143 | 1473 | ["ErrorMessage","MetaDataValue$DataCase","MetaDataValue$Builder","SerializedObject","MetaDataValue","SerializedObject$Builder","ErrorMessage$Builder","AddSnapshotRequest$Builder","SequencedSnapshot$Builder"] |
| org.springframework | 7 | 46 | 160 | 347 | 143 | 1473 | ["ConfigurationProperties","ConnectionDetails","RunningService","ConnectionPorts","DockerComposeConnectionDetailsFactory","DockerComposeConnectionSource","ContainerConnectionSource","ContainerConnectionDetailsFactory","ContainerConnectionDetailsFactory$ContainerConnectionDetails"] |
| com.google | 6 | 12 | 12 | 52 | 143 | 1473 | ["ByteString","MessageLite"] |
| io.grpc | 6 | 11 | 35 | 85 | 143 | 1473 | ["Status","Status$Code","Metadata$Key","StatusRuntimeException","Metadata$AsciiMarshaller","Metadata","ForwardingClientCall$SimpleForwardingClientCall","ClientCall$Listener","ClientCall"] |
| reactor.core | 6 | 10 | 22 | 70 | 143 | 1473 | ["Flux","Sinks$EmitResult","SignalType","Sinks","Sinks$Empty","MonoSink","Mono","FluxSink","Scheduler"] |
| com.fasterxml | 5 | 12 | 36 | 119 | 143 | 1473 | ["JsonTypeInfo$Id","JsonTypeInfo","JsonProperty","JsonGetter","JsonCreator","JsonIgnore","ObjectNode","SerializationFeature","JsonNode"] |
| jakarta.persistence | 5 | 16 | 41 | 189 | 143 | 1473 | ["LockModeType","Query","PersistenceException","EntityManager","TypedQuery","Entity","Id","Column","IdClass"] |
| io.micrometer | 4 | 12 | 46 | 190 | 143 | 1473 | ["Span$Kind","CurrentTraceContext","Span","Propagator","Span$Builder","Tracer","TraceContext","TraceContext$Builder","Link"] |
| org.reactivestreams | 4 | 8 | 9 | 35 | 143 | 1473 | ["Publisher","Subscription","Subscriber"] |
| org.hamcrest | 3 | 22 | 44 | 196 | 143 | 1473 | ["Matcher","StringDescription","Description","CoreMatchers","BaseMatcher","TypeSafeMatcher"] |
| IdTypeParameterResolver | 1 | 1 | 1 | 1 | 143 | 1473 | ["IdTypeParameterResolver"] |
| ScannedEntityCreator | 1 | 1 | 1 | 4 | 143 | 1473 | ["ScannedEntityCreator"] |
| WrappedEventCriteriaBuilderMethod | 1 | 1 | 1 | 1 | 143 | 1473 | ["WrappedEventCriteriaBuilderMethod"] |
| jakarta.validation | 1 | 2 | 5 | 16 | 143 | 1473 | ["ConstraintViolation","Validator","Validation","ValidatorFactory"] |
| javax.cache | 1 | 2 | 12 | 48 | 143 | 1473 | ["Factory","CacheEntryRemovedListener","CacheEntryListenerConfiguration","CacheEntryListenerException","CacheEntryExpiredListener","CacheEntryListener","CacheEntryEvent","CacheEntryEventFilter","CacheEntryCreatedListener"] |
| org.apache | 1 | 9 | 37 | 141 | 143 | 1473 | ["GenericRecord","DecoderFactory","SchemaStore","GenericDatumReader","SpecificData","SchemaCompatibility","GenericData","AvroRuntimeException","InvalidAvroMagicException"] |
| org.awaitility | 1 | 1 | 2 | 3 | 143 | 1473 | ["ConditionFactory","Awaitility"] |
| org.axonframework | 1 | 3 | 6 | 13 | 143 | 1473 | ["EventProcessorSettings","EventProcessorProperties$Mode","EventProcessorProperties$ProcessorSettings","EventProcessorSettings$MapWrapper","EventProcessingAutoConfiguration","RegisterDefaultEntities"] |
| org.ehcache | 1 | 3 | 10 | 45 | 143 | 1473 | ["CacheEvent","CacheEventListener","EventType","EventOrdering","EventFiring","CacheRuntimeConfiguration","Ehcache"] |
| org.junit | 1 | 1 | 8 | 29 | 143 | 1473 | ["ParameterContext","BeforeEachCallback","ParameterResolutionException","ExtensionContext$Namespace","ExtensionContext$Store","AfterEachCallback","ParameterResolver","ExtensionContext"] |
| reactor.util | 1 | 2 | 2 | 4 | 143 | 1473 | ["Queues"] |
| tools.jackson | 1 | 5 | 16 | 68 | 143 | 1473 | ["ObjectNode","JsonNode","JsonMapper$Builder","JacksonException","JsonMapper","ObjectMapper","JavaType","JsonNodeType"] |

### 2.3 Most Spread External Packages

Packages referenced from the highest number of **different internal packages**.  
High spread indicates a pervasive cross-cutting dependency that is hard to replace.

| externalPackageName | numberOfArtifacts | sumNumberOfPackages | minNumberOfPackages | maxNumberOfPackages | medNumberOfPackages | avgNumberOfPackages | stdNumberOfPackages | minNumberOfPackagesPercentage | maxNumberOfPackagesPercentage | medNumberOfPackagesPercentage | avgNumberOfPackagesPercentage | stdNumberOfPackagesPercentage | sumNumberOfTypes | minNumberOfTypes | maxNumberOfTypes | medNumberOfTypes | avgNumberOfTypes | stdNumberOfTypes | minNumberOfTypesPercentage | maxNumberOfTypesPercentage | medNumberOfTypesPercentage | avgNumberOfTypesPercentage | stdNumberOfTypesPercentage | someArtifactNames |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| org.slf4j | 10 | 47 | 1 | 17 | 3.5 | 4.7 | 4.571651780264984 | 20.0 | 80.0 | 40.625 | 43.62927350427351 | 22.270365731842702 | 104 | 1 | 36 | 6.5 | 10.399999999999999 | 10.926013810067136 | 1.2658227848101267 | 27.586206896551722 | 7.0909633757961785 | 11.633598477324785 | 10.271987174414251 | ["axon-test-5.4.3.jar","axon-messaging-5.4.3.jar","axon-modelling-5.4.3.jar","axon-server-connector-5.4.3.jar"] |
| jakarta.persistence | 4 | 5 | 1 | 2 | 1.0 | 1.25 | 0.5 | 3.076923076923077 | 16.666666666666668 | 5.902777777777778 | 7.887286324786325 | 6.0092924889512656 | 15 | 1 | 6 | 4.0 | 3.75 | 2.0615528128088303 | 0.8746355685131195 | 2.5477707006369426 | 1.8623310810810811 | 1.7867671078280563 | 0.7308277489151453 | ["axon-messaging-5.4.3.jar","axon-common-5.4.3.jar","axoniq-spring-boot-autoconfigure-5.4.3.jar","axon-eventsourcing-5.4.3.jar"] |
| com.fasterxml.jackson.databind | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 6.25 | 20.0 | 13.125 | 13.125 | 9.722718241315029 | 6 | 1 | 5 | 3.0 | 3.0 | 2.8284271247461903 | 0.5405405405405406 | 11.904761904761905 | 6.222651222651223 | 6.222651222651223 | 8.035717989545965 | ["axon-common-5.4.3.jar","axon-conversion-5.4.3.jar"] |
| com.fasterxml.jackson.databind.node | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 6.25 | 20.0 | 13.125 | 13.125 | 9.722718241315029 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 0.5405405405405406 | 4.761904761904762 | 2.651222651222651 | 2.6512226512226515 | 2.984955266784911 | ["axon-common-5.4.3.jar","axon-conversion-5.4.3.jar"] |
| io.axoniq.axonserver.connector.event | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 16.666666666666668 | 20.0 | 18.333333333333336 | 18.333333333333336 | 2.357022603955159 | 14 | 1 | 13 | 7.0 | 7.0 | 8.48528137423857 | 1.5625 | 13.541666666666668 | 7.552083333333334 | 7.552083333333334 | 8.47054998296385 | ["axon-server-connector-5.4.3.jar","axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.commandhandling.distributed | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 16.666666666666668 | 20.0 | 18.333333333333336 | 18.333333333333336 | 2.357022603955159 | 4 | 1 | 3 | 2.0 | 2.0 | 1.4142135623730951 | 1.5625 | 3.125 | 2.34375 | 2.34375 | 1.1048543456039805 | ["axon-server-connector-5.4.3.jar","axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.queryhandling.distributed | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 16.666666666666668 | 20.0 | 18.333333333333336 | 18.333333333333336 | 2.357022603955159 | 5 | 1 | 4 | 2.5 | 2.5 | 2.1213203435596424 | 1.5625 | 4.166666666666667 | 2.8645833333333335 | 2.8645833333333335 | 1.8414239093399678 | ["axon-server-connector-5.4.3.jar","axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.micrometer.tracing | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 16.666666666666668 | 66.66666666666667 | 41.66666666666667 | 41.66666666666667 | 35.35533905932738 | 8 | 1 | 7 | 4.0 | 4.0 | 4.242640687119285 | 1.5625 | 46.66666666666667 | 24.114583333333336 | 24.114583333333336 | 31.89346210976824 | ["axoniq-tracing-micrometer-5.4.3.jar","axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| reactor.core.scheduler | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 1.5384615384615385 | 10.0 | 5.769230769230769 | 5.769230769230769 | 5.983211225424633 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.1457725947521866 | 1.0416666666666667 | 0.5937196307094267 | 0.5937196307094267 | 0.6334927734755573 | ["axon-messaging-5.4.3.jar","axon-server-connector-5.4.3.jar"] |
| IdTypeParameterResolver | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 5.555555555555555 | 5.555555555555555 | 5.555555555555555 | 5.555555555555555 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.6369426751592356 | 0.6369426751592356 | 0.6369426751592356 | 0.6369426751592356 | 0.0 | ["axon-eventsourcing-5.4.3.jar"] |
| ScannedEntityCreator | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 5.555555555555555 | 5.555555555555555 | 5.555555555555555 | 5.555555555555555 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.6369426751592356 | 0.6369426751592356 | 0.6369426751592356 | 0.6369426751592356 | 0.0 | ["axon-eventsourcing-5.4.3.jar"] |
| WrappedEventCriteriaBuilderMethod | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 5.555555555555555 | 5.555555555555555 | 5.555555555555555 | 5.555555555555555 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.6369426751592356 | 0.6369426751592356 | 0.6369426751592356 | 0.6369426751592356 | 0.0 | ["axon-eventsourcing-5.4.3.jar"] |
| com.fasterxml.jackson.annotation | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5384615384615385 | 1.5384615384615385 | 1.5384615384615385 | 1.5384615384615385 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 0.2915451895043732 | 0.2915451895043732 | 0.2915451895043732 | 0.2915451895043732 | 0.0 | ["axon-messaging-5.4.3.jar"] |
| com.fasterxml.jackson.core | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| com.google.protobuf | 1 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 60.0 | 60.0 | 60.0 | 60.0 | 0.0 | 12 | 12 | 12 | 12 | 12.0 | 0.0 | 12.5 | 12.5 | 12.5 | 12.5 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.connector | 1 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 60.0 | 60.0 | 60.0 | 60.0 | 0.0 | 19 | 19 | 19 | 19 | 19.0 | 0.0 | 19.791666666666668 | 19.791666666666668 | 19.791666666666668 | 19.791666666666668 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.connector.admin | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.connector.command | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.connector.control | 1 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 30.0 | 30.0 | 30.0 | 30.0 | 0.0 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 4.166666666666667 | 4.166666666666667 | 4.166666666666667 | 4.166666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.connector.impl | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 2.0833333333333335 | 2.0833333333333335 | 2.0833333333333335 | 2.0833333333333335 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.connector.query | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc | 1 | 8 | 8 | 8 | 8 | 8.0 | 0.0 | 80.0 | 80.0 | 80.0 | 80.0 | 0.0 | 17 | 17 | 17 | 17 | 17.0 | 0.0 | 17.708333333333336 | 17.708333333333336 | 17.708333333333336 | 17.708333333333336 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc.command | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc.control | 1 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 30.0 | 30.0 | 30.0 | 30.0 | 0.0 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc.event | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 4.166666666666667 | 4.166666666666667 | 4.166666666666667 | 4.166666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc.event.dcb | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 9 | 9 | 9 | 9 | 9.0 | 0.0 | 9.375 | 9.375 | 9.375 | 9.375 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc.query | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.axonserver.grpc.streams | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.framework.messaging.deadletter | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.distributed | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.axoniq.framework.messaging.distributed.tracing | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.eventhandling.deadletter | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 4.6875 | 4.6875 | 4.6875 | 4.6875 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.eventhandling.deadletter.jdbc | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.eventhandling.deadletter.jpa | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.multitenancy | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.multitenancy.api | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.multitenancy.axonserver.eventstreaming | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.messaging.multitenancy.configuration | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.postgresql | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 4.6875 | 4.6875 | 4.6875 | 4.6875 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.springcloud | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.springcloud.command | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 4.6875 | 4.6875 | 4.6875 | 4.6875 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.springcloud.discovery | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.springcloud.query | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 4.6875 | 4.6875 | 4.6875 | 4.6875 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.springcloud.routing | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.springcloud.shared | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.testcontainer | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.workflow.configuration | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.workflow.dsl.api | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.workflow.runtime.api.execution.context | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.framework.workflow.runtime.execution | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| io.axoniq.license.entitlement | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 13.333333333333334 | 13.333333333333334 | 13.333333333333334 | 13.333333333333334 | 0.0 | ["axoniq-tracing-micrometer-5.4.3.jar"] |
| io.grpc | 1 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 60.0 | 60.0 | 60.0 | 60.0 | 0.0 | 10 | 10 | 10 | 10 | 10.0 | 0.0 | 10.416666666666668 | 10.416666666666668 | 10.416666666666668 | 10.416666666666668 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.grpc.netty.shaded.io.grpc.netty | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.grpc.netty.shaded.io.netty.handler.ssl | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.grpc.stub | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 1.0416666666666667 | 0.0 | ["axon-server-connector-5.4.3.jar"] |
| io.micrometer.context | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 0.0 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | ["axoniq-tracing-micrometer-5.4.3.jar"] |
| io.micrometer.observation | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | ["axoniq-tracing-micrometer-5.4.3.jar"] |
| io.micrometer.tracing.handler | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.666666666666667 | 6.666666666666667 | 6.666666666666667 | 6.666666666666667 | 0.0 | ["axoniq-tracing-micrometer-5.4.3.jar"] |
| io.micrometer.tracing.propagation | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 66.66666666666667 | 0.0 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | ["axoniq-tracing-micrometer-5.4.3.jar"] |
| jakarta.validation | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5384615384615385 | 1.5384615384615385 | 1.5384615384615385 | 1.5384615384615385 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 0.2915451895043732 | 0.2915451895043732 | 0.2915451895043732 | 0.2915451895043732 | 0.0 | ["axon-messaging-5.4.3.jar"] |
| javax.cache | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.0 | ["axon-common-5.4.3.jar"] |
| javax.cache.configuration | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 1.0810810810810811 | 1.0810810810810811 | 1.0810810810810811 | 1.0810810810810811 | 0.0 | ["axon-common-5.4.3.jar"] |
| javax.cache.event | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.0 | ["axon-common-5.4.3.jar"] |
| org.apache.avro | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 9.523809523809524 | 9.523809523809524 | 9.523809523809524 | 9.523809523809524 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| org.apache.avro.generic | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 14.285714285714285 | 14.285714285714285 | 14.285714285714285 | 14.285714285714285 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| org.apache.avro.io | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| org.apache.avro.message | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 6 | 6 | 6 | 6 | 6.0 | 0.0 | 14.285714285714285 | 14.285714285714285 | 14.285714285714285 | 14.285714285714285 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| org.apache.avro.specific | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 4.761904761904762 | 4.761904761904762 | 4.761904761904762 | 4.761904761904762 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| org.apache.commons.lang3.tuple | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| org.awaitility | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.2658227848101267 | 1.2658227848101267 | 1.2658227848101267 | 1.2658227848101267 | 0.0 | ["axon-test-5.4.3.jar"] |
| org.awaitility.core | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.2658227848101267 | 1.2658227848101267 | 1.2658227848101267 | 1.2658227848101267 | 0.0 | ["axon-test-5.4.3.jar"] |
| org.axonframework.extension.spring.config | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.axonframework.extension.springboot | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.axonframework.extension.springboot.autoconfig | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.ehcache.config | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.0 | ["axon-common-5.4.3.jar"] |
| org.ehcache.core | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.5405405405405406 | 0.0 | ["axon-common-5.4.3.jar"] |
| org.ehcache.event | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 1.6216216216216217 | 1.6216216216216217 | 1.6216216216216217 | 1.6216216216216217 | 0.0 | ["axon-common-5.4.3.jar"] |
| org.hamcrest | 1 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 60.0 | 60.0 | 60.0 | 60.0 | 0.0 | 22 | 22 | 22 | 22 | 22.0 | 0.0 | 27.848101265822788 | 27.848101265822788 | 27.848101265822788 | 27.848101265822788 | 0.0 | ["axon-test-5.4.3.jar"] |
| org.junit.jupiter.api.extension | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.2658227848101267 | 1.2658227848101267 | 1.2658227848101267 | 1.2658227848101267 | 0.0 | ["axon-test-5.4.3.jar"] |
| org.reactivestreams | 1 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 6.153846153846154 | 6.153846153846154 | 6.153846153846154 | 6.153846153846154 | 0.0 | 8 | 8 | 8 | 8 | 8.0 | 0.0 | 1.1661807580174928 | 1.1661807580174928 | 1.1661807580174928 | 1.1661807580174928 | 0.0 | ["axon-messaging-5.4.3.jar"] |
| org.springframework.beans | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.beans.factory | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 7.8125 | 7.8125 | 7.8125 | 7.8125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.beans.factory.config | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.beans.factory.support | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.boot.actuate.health | 1 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 50.0 | 50.0 | 50.0 | 50.0 | 0.0 | 4 | 4 | 4 | 4 | 4.0 | 0.0 | 6.25 | 6.25 | 6.25 | 6.25 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.boot.autoconfigure.condition | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 7.8125 | 7.8125 | 7.8125 | 7.8125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.boot.autoconfigure.service.connection | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 4.6875 | 4.6875 | 4.6875 | 4.6875 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.boot.docker.compose.core | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.boot.docker.compose.service.connection | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.boot.testcontainers.service.connection | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.cloud.client | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.cloud.client.discovery | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.cloud.client.discovery.event | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.context | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 33.333333333333336 | 0.0 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 7.8125 | 7.8125 | 7.8125 | 7.8125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.context.annotation | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 4.6875 | 4.6875 | 4.6875 | 4.6875 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.core.env | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.http.client | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5625 | 1.5625 | 1.5625 | 1.5625 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| org.springframework.web.client | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 16.666666666666668 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 3.125 | 3.125 | 3.125 | 3.125 | 0.0 | ["axoniq-spring-boot-autoconfigure-5.4.3.jar"] |
| reactor.core.publisher | 1 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 7.6923076923076925 | 7.6923076923076925 | 7.6923076923076925 | 7.6923076923076925 | 0.0 | 9 | 9 | 9 | 9 | 9.0 | 0.0 | 1.3119533527696794 | 1.3119533527696794 | 1.3119533527696794 | 1.3119533527696794 | 0.0 | ["axon-messaging-5.4.3.jar"] |
| reactor.util.concurrent | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1.5384615384615385 | 1.5384615384615385 | 1.5384615384615385 | 1.5384615384615385 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 0.2915451895043732 | 0.2915451895043732 | 0.2915451895043732 | 0.2915451895043732 | 0.0 | ["axon-messaging-5.4.3.jar"] |
| tools.jackson.core | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 7.142857142857142 | 7.142857142857142 | 7.142857142857142 | 7.142857142857142 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| tools.jackson.databind | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 11.904761904761905 | 11.904761904761905 | 11.904761904761905 | 11.904761904761905 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| tools.jackson.databind.json | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 2.380952380952381 | 0.0 | ["axon-conversion-5.4.3.jar"] |
| tools.jackson.databind.node | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 4.761904761904762 | 4.761904761904762 | 4.761904761904762 | 4.761904761904762 | 0.0 | ["axon-conversion-5.4.3.jar"] |

### 2.4 External Package Usage per Artifact (Top)

Artifacts ranked by number of internal packages with external dependencies.

| artifactName | numberOfTypesInArtifact | numberOfExternalTypesInArtifact | numberOfExternalPackagesInArtifact | externalTypeRate | numberOfExternalTypeCaller | numberOfExternalTypeCalls | numberOfExternalPackages | top5ExternalPackages | someExternalTypes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axoniq-tracing-micrometer-5.4.3.jar | 15 | 29 | 8 | 193.33333333333334 | 64 | 244 | 8 | ["io.micrometer.tracing","io.micrometer.context","org.jspecify.annotations","org.slf4j"] | ["Span","Tracer","Span$Builder","TraceContext","Span$Kind","CurrentTraceContext","TraceContext$Builder","Link","Tracer$SpanInScope"] |
| axoniq-spring-boot-autoconfigure-5.4.3.jar | 64 | 117 | 54 | 182.8125 | 246 | 557 | 54 | ["org.springframework.boot.autoconfigure.condition","org.springframework.context.annotation","org.springframework.boot.context.properties","org.springframework.boot.autoconfigure"] | ["NoneNestedConditions","ConditionalOnClass","ConditionalOnProperty","ConditionalOnMissingBean","ConditionalOnWebApplication$Type","ConditionalOnWebApplication","ConditionalOnBean","ConditionalOnProperties","ConditionalOnNotWebApplication"] |
| axon-server-connector-5.4.3.jar | 96 | 145 | 26 | 151.04166666666669 | 331 | 1459 | 26 | ["io.axoniq.axonserver.grpc.event.dcb","io.axoniq.axonserver.grpc","org.slf4j","org.jspecify.annotations"] | ["AddSnapshotRequest$Builder","SequencedSnapshot$Builder","AddSnapshotRequest","Snapshot","GetLastSnapshotRequest","Snapshot$Builder","FindLastSnapshotRequest$Builder","GetLastSnapshotResponse","GetLastSnapshotRequest$Builder"] |
| axon-conversion-5.4.3.jar | 42 | 40 | 15 | 95.23809523809524 | 104 | 391 | 15 | ["org.jspecify.annotations","org.apache.avro","org.apache.avro.message","com.fasterxml.jackson.databind"] | ["Nullable","NullMarked","SchemaCompatibility","AvroRuntimeException","InvalidAvroMagicException","SchemaCompatibility$SchemaPairCompatibility","SchemaCompatibility$SchemaIncompatibilityType","InvalidNumberEncodingException","SchemaCompatibility$Incompatibility"] |
| axon-test-5.4.3.jar | 79 | 21 | 6 | 26.58227848101266 | 73 | 265 | 6 | ["org.hamcrest","org.jspecify.annotations","org.junit.jupiter.api.extension","org.slf4j"] | ["BaseMatcher","Description","Matcher","TypeSafeMatcher","StringDescription","CoreMatchers","NullMarked","Nullable","NonNull"] |
| axon-common-5.4.3.jar | 185 | 29 | 11 | 15.675675675675677 | 102 | 319 | 11 | ["org.jspecify.annotations","org.slf4j","org.ehcache.event","javax.cache.event"] | ["NullMarked","Nullable","LoggerFactory","Logger","CacheEvent","CacheEventListener","EventType","EventOrdering","EventFiring"] |
| axon-update-5.4.3.jar | 29 | 4 | 2 | 13.793103448275861 | 26 | 60 | 2 | ["org.slf4j","org.jspecify.annotations"] | ["Logger","LoggerFactory","Nullable","NullMarked"] |
| axon-eventsourcing-5.4.3.jar | 157 | 20 | 6 | 12.738853503184712 | 89 | 247 | 6 | ["org.jspecify.annotations","org.slf4j","jakarta.persistence","ScannedEntityCreator"] | ["NullMarked","Nullable","Logger","LoggerFactory","TypedQuery","EntityManager","EntityExistsException","GeneratedValue","Lob"] |
| axon-messaging-5.4.3.jar | 686 | 42 | 9 | 6.122448979591837 | 408 | 1189 | 9 | ["org.jspecify.annotations","org.slf4j","jakarta.persistence","com.fasterxml.jackson.annotation"] | ["Nullable","NullMarked","NonNull","LoggerFactory","Logger","Entity","Id","Column","IdClass"] |
| axon-modelling-5.4.3.jar | 120 | 4 | 2 | 3.3333333333333335 | 41 | 74 | 2 | ["org.jspecify.annotations","org.slf4j"] | ["Nullable","NullMarked","LoggerFactory","Logger"] |

### 2.5 Aggregated External Package Usage per Artifact

Per-artifact: how many internal packages use external ones and their percentage.

| artifactName | leidenCommunityId | artifactPackages | artifactTypes | numberOfExternalPackages | minNumberOfPackages | maxNumberOfPackages | medNumberOfPackages | avgNumberOfPackages | stdNumberOfPackages | minNumberOfPackagesPercentage | maxNumberOfPackagesPercentage | medNumberOfPackagesPercentage | avgNumberOfPackagesPercentage | stdNumberOfPackagesPercentage | minNumberOfTypes | maxNumberOfTypes | medNumberOfTypes | avgNumberOfTypes | stdNumberOfTypes | minNumberOfTypesPercentage | maxNumberOfTypesPercentage | medNumberOfTypesPercentage | avgNumberOfTypesPercentage | stdNumberOfTypesPercentage | top10ExternalPackageNamesByUsageDescending | somePackageNames | someTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| axon-messaging-5.4.3.jar | 0 | 65 | 686 | 8 | 1 | 17 | 1.5 | 4.0 | 5.477225575051661 | 1.5384615384615385 | 26.153846153846157 | 2.307692307692308 | 6.153846153846153 | 8.426500884694866 | 1 | 36 | 4.0 | 8.25 | 11.622023428449479 | 0.1457725947521866 | 5.247813411078718 | 0.5830903790087464 | 1.2026239067055393 | 1.694172511435784 | ["org.slf4j","reactor.core.publisher","org.reactivestreams","jakarta.persistence","com.fasterxml.jackson.annotation","reactor.util.concurrent","reactor.core.scheduler","jakarta.validation"] | ["org.axonframework.messaging.commandhandling","org.axonframework.messaging.commandhandling.interception","org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.processing.streaming.token.store","org.axonframework.messaging.eventhandling.processing.streaming.token.store.inmemory","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa","org.axonframework.messaging.eventhandling.processing.streaming.pooled","org.axonframework.messaging.eventhandling.processing.streaming.segmenting"] | ["org.axonframework.messaging.commandhandling.SimpleCommandBus","org.axonframework.messaging.commandhandling.interception.CommandSequencingInterceptor","org.axonframework.messaging.eventhandling.SimpleEventHandlingComponent","org.axonframework.messaging.eventhandling.EventSubscribers","org.axonframework.messaging.eventhandling.processing.streaming.token.store.LegacyTokenTypes","org.axonframework.messaging.eventhandling.processing.streaming.token.store.inmemory.InMemoryTokenStore","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jdbc.JdbcTokenStore","org.axonframework.messaging.eventhandling.processing.streaming.token.store.jpa.JpaTokenStore","org.axonframework.messaging.eventhandling.processing.streaming.pooled.SplitTask"] |
| axon-server-connector-5.4.3.jar | 0 | 10 | 96 | 24 | 1 | 8 | 1.5 | 2.500000000000001 | 2.1669453555438465 | 10.0 | 80.0 | 15.0 | 25.0 | 21.669453555438455 | 1 | 23 | 3.5 | 6.166666666666667 | 6.349711850132267 | 1.0416666666666667 | 23.958333333333336 | 3.6458333333333335 | 6.423611111111113 | 6.614283177221115 | ["io.axoniq.axonserver.grpc","io.grpc","com.google.protobuf","org.slf4j","io.axoniq.axonserver.connector","io.axoniq.axonserver.connector.control","io.axoniq.axonserver.grpc.control","io.axoniq.axonserver.grpc.event.dcb","io.axoniq.axonserver.connector.event"] | ["io.axoniq.framework.axonserver.connector.shared","io.axoniq.framework.axonserver.connector.util","io.axoniq.framework.axonserver.connector.query","io.axoniq.framework.axonserver.connector.api","io.axoniq.framework.axonserver.connector.api.query","io.axoniq.framework.axonserver.connector.api.command","io.axoniq.framework.axonserver.connector.event","io.axoniq.framework.axonserver.connector.command"] | ["io.axoniq.framework.axonserver.connector.shared.ExceptionFactory","io.axoniq.framework.axonserver.connector.shared.MetadataConverter$1","io.axoniq.framework.axonserver.connector.shared.MetadataConverter","io.axoniq.framework.axonserver.connector.shared.ExceptionConverter","io.axoniq.framework.axonserver.connector.util.ProcessingInstructionUtils","io.axoniq.framework.axonserver.connector.query.QueryResponseMessageStream","io.axoniq.framework.axonserver.connector.query.QueryConverter","io.axoniq.framework.axonserver.connector.api.AxonServerException","io.axoniq.framework.axonserver.connector.api.query.AxonServerNonTransientRemoteQueryHandlingException"] |
| axon-common-5.4.3.jar | 0 | 16 | 185 | 10 | 1 | 5 | 1.0 | 1.4 | 1.2649110640673518 | 6.25 | 31.25 | 6.25 | 8.75 | 7.905694150420948 | 1 | 10 | 1.0 | 2.5 | 2.8382310609877335 | 0.5405405405405406 | 5.405405405405405 | 0.5405405405405406 | 1.3513513513513515 | 1.5341789518852615 | ["org.slf4j","org.ehcache.event","javax.cache.configuration","javax.cache.event","javax.cache","org.ehcache.config","org.ehcache.core","com.fasterxml.jackson.databind.node","com.fasterxml.jackson.databind"] | ["org.axonframework.common","org.axonframework.common.property","org.axonframework.common.nullability","org.axonframework.common.lifecycle","org.axonframework.common.configuration"] | ["org.axonframework.common.ProcessUtils","org.axonframework.common.TypeReflectionUtils","org.axonframework.common.TypeReflectionUtils$VarMap","org.axonframework.common.IdentifierFactory","org.axonframework.common.property.AbstractMethodPropertyAccessStrategy","org.axonframework.common.nullability.NullabilityResolverChain","org.axonframework.common.lifecycle.ShutdownLatch","org.axonframework.common.configuration.DefaultComponentRegistry","org.axonframework.common.configuration.DefaultAxonApplication$AxonConfigurationImpl"] |
| axon-conversion-5.4.3.jar | 0 | 5 | 42 | 14 | 1 | 4 | 1.0 | 1.2142857142857142 | 0.8017837257372732 | 20.0 | 80.0 | 20.0 | 24.28571428571429 | 16.035674514745462 | 1 | 6 | 2.5 | 3.0714285714285716 | 1.8999710813299528 | 2.380952380952381 | 14.285714285714285 | 5.9523809523809526 | 7.312925170068027 | 4.52374066983322 | ["org.slf4j","tools.jackson.databind.node","tools.jackson.databind","tools.jackson.databind.json","tools.jackson.core","com.fasterxml.jackson.databind","com.fasterxml.jackson.databind.node","com.fasterxml.jackson.core","org.apache.avro.generic"] | ["org.axonframework.conversion","org.axonframework.conversion.jackson","org.axonframework.conversion.jackson2","org.axonframework.conversion.avro"] | ["org.axonframework.conversion.ChainingContentTypeConverter","org.axonframework.conversion.jackson.JacksonConverter","org.axonframework.conversion.jackson2.Jackson2Converter","org.axonframework.conversion.avro.AvroConverter"] |
| axon-eventsourcing-5.4.3.jar | 0 | 18 | 157 | 5 | 1 | 4 | 1 | 1.6 | 1.3416407864998738 | 5.555555555555555 | 22.22222222222222 | 5.555555555555555 | 8.888888888888888 | 7.453559924999299 | 1 | 10 | 1 | 3.4 | 3.9115214431215892 | 0.6369426751592356 | 6.369426751592356 | 0.6369426751592356 | 2.1656050955414012 | 2.491414931924579 | ["org.slf4j","WrappedEventCriteriaBuilderMethod","ScannedEntityCreator","IdTypeParameterResolver","jakarta.persistence"] | ["org.axonframework.eventsourcing.handler","org.axonframework.eventsourcing.eventstore","org.axonframework.eventsourcing.eventstore.inmemory","org.axonframework.eventsourcing.eventstore.jpa"] | ["org.axonframework.eventsourcing.handler.SnapshottingEntityLifecycleHandler","org.axonframework.eventsourcing.eventstore.DefaultEventStoreTransaction","org.axonframework.eventsourcing.eventstore.SnapshotCapableEventStorageEngine","org.axonframework.eventsourcing.eventstore.inmemory.InMemoryEventStorageEngine","org.axonframework.eventsourcing.eventstore.inmemory.InMemoryEventStorageEngine$1","org.axonframework.eventsourcing.eventstore.jpa.GapAwareTrackingTokenOperations","org.axonframework.eventsourcing.eventstore.jpa.JpaPollingEventCoordinator","org.axonframework.eventsourcing.eventstore.jpa.JpaPollingEventCoordinator$1","org.axonframework.eventsourcing.eventstore.jpa.AggregateBasedJpaEventStorageEngine"] |
| axon-test-5.4.3.jar | 0 | 5 | 79 | 5 | 1 | 3 | 1 | 1.4 | 0.8944271909999159 | 20.0 | 60.0 | 20.0 | 28.0 | 17.88854381999832 | 1 | 22 | 1 | 5.2 | 9.391485505499118 | 1.2658227848101267 | 27.848101265822788 | 1.2658227848101267 | 6.582278481012659 | 11.887956336074833 | ["org.hamcrest","org.awaitility.core","org.awaitility","org.junit.jupiter.api.extension","org.slf4j"] | ["org.axonframework.test.fixture","org.axonframework.test.util","org.axonframework.test.matchers"] | ["org.axonframework.test.fixture.AxonTestThenMessage","org.axonframework.test.fixture.CommandValidator","org.axonframework.test.fixture.Reporter","org.axonframework.test.fixture.AxonTestThenCommand","org.axonframework.test.fixture.AxonTestThenEvent","org.axonframework.test.util.DescriptionUtils","org.axonframework.test.matchers.Matchers","org.axonframework.test.matchers.DeepEqualsMatcher","org.axonframework.test.matchers.PredicateMatcher"] |
| axon-update-5.4.3.jar | 0 | 5 | 29 | 1 | 3 | 3 | 3 | 3.0 | 0.0 | 60.0 | 60.0 | 60.0 | 60.0 | 0.0 | 8 | 8 | 8 | 8.0 | 0.0 | 27.586206896551722 | 27.586206896551722 | 27.586206896551722 | 27.586206896551722 | 0.0 | ["org.slf4j"] | ["org.axonframework.update","org.axonframework.update.detection","org.axonframework.update.configuration"] | ["org.axonframework.update.LoggingUpdateCheckerReporter","org.axonframework.update.UpdateCheckerConfigurationEnhancer","org.axonframework.update.UpdateChecker","org.axonframework.update.UpdateCheckerHttpClient","org.axonframework.update.detection.AxonVersionDetector","org.axonframework.update.detection.MachineUserName","org.axonframework.update.detection.MachineId","org.axonframework.update.configuration.PropertyFileUsagePropertyProvider"] |
| axoniq-spring-boot-autoconfigure-5.4.3.jar | 0 | 6 | 64 | 48 | 1 | 3 | 1.0 | 1.25 | 0.5259237061407778 | 16.666666666666668 | 50.0 | 16.666666666666668 | 20.833333333333336 | 8.765395102346297 | 1 | 5 | 1.0 | 1.9791666666666676 | 1.2963054429487058 | 1.5625 | 7.8125 | 1.5625 | 3.0924479166666665 | 2.025477254607352 | ["org.slf4j","org.springframework.boot.actuate.health","io.axoniq.framework.springcloud.query","io.axoniq.framework.springcloud.discovery","io.axoniq.framework.springcloud.shared","io.axoniq.framework.springcloud.command","io.axoniq.framework.postgresql","org.springframework.context","org.springframework.beans"] | ["io.axoniq.framework.springboot.service.connection","io.axoniq.framework.springboot.autoconfig","io.axoniq.framework.springboot.workflow"] | ["io.axoniq.framework.springboot.service.connection.AxonServerDockerComposeConnectionDetailsFactory","io.axoniq.framework.springboot.autoconfig.MultiTenancyAutoConfiguration","io.axoniq.framework.springboot.autoconfig.SpringCloudShutdownLifecycle","io.axoniq.framework.springboot.autoconfig.PersistentStreamConfigurationEnhancer","io.axoniq.framework.springboot.workflow.WorkflowDefinitionLookup"] |
| axon-modelling-5.4.3.jar | 0 | 10 | 120 | 1 | 2 | 2 | 2 | 2.0 | 0.0 | 20.0 | 20.0 | 20.0 | 20.0 | 0.0 | 3 | 3 | 3 | 3.0 | 0.0 | 2.5 | 2.5 | 2.5 | 2.5 | 0.0 | ["org.slf4j"] | ["org.axonframework.modelling","org.axonframework.modelling.entity.annotation"] | ["org.axonframework.modelling.FallbackEntityIdResolver","org.axonframework.modelling.SimpleEntityEvolvingComponent","org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel"] |
| axoniq-tracing-micrometer-5.4.3.jar | 0 | 3 | 15 | 7 | 1 | 2 | 2 | 1.7142857142857142 | 0.48795003647426655 | 33.333333333333336 | 66.66666666666667 | 66.66666666666667 | 57.142857142857146 | 16.265001215808887 | 1 | 7 | 4 | 3.8571428571428568 | 2.0354009783964293 | 6.666666666666667 | 46.66666666666667 | 26.666666666666668 | 25.714285714285715 | 13.569339855976196 | ["io.micrometer.tracing","io.micrometer.tracing.propagation","org.slf4j","io.micrometer.context","io.micrometer.observation","io.axoniq.license.entitlement","io.micrometer.tracing.handler"] | ["io.axoniq.framework.tracing.micrometer","io.axoniq.framework.tracing.micrometer.threadlocal"] | ["io.axoniq.framework.tracing.micrometer.MicrometerSpanFactory","io.axoniq.framework.tracing.micrometer.MicrometerTracingConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.MicrometerSpan","io.axoniq.framework.tracing.micrometer.RawSpanCarrier","io.axoniq.framework.tracing.micrometer.MicrometerSpan$MicrometerSpanScope","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerThreadLocalContextPropagationConfigurationEnhancer","io.axoniq.framework.tracing.micrometer.threadlocal.MicrometerSpanThreadLocalAccessor"] |

### 2.6 Java Charts


![Java_Top_external_packages_by_types_above_threshold](./Java_Top_external_packages_by_types_above_threshold.svg)

![Java_Top_external_packages_by_types_others_drilldown](./Java_Top_external_packages_by_types_others_drilldown.svg)

![Java_Top_external_packages_by_packages_above_threshold](./Java_Top_external_packages_by_packages_above_threshold.svg)

![Java_Top_external_packages_by_packages_others_drilldown](./Java_Top_external_packages_by_packages_others_drilldown.svg)

![Java_Top_second_level_packages_by_types_above_threshold](./Java_Top_second_level_packages_by_types_above_threshold.svg)

![Java_Top_second_level_packages_by_packages_above_threshold](./Java_Top_second_level_packages_by_packages_above_threshold.svg)

![Java_Most_spread_packages_by_types_above_threshold](./Java_Most_spread_packages_by_types_above_threshold.svg)

![Java_Most_spread_packages_by_packages_above_threshold](./Java_Most_spread_packages_by_packages_above_threshold.svg)

![Java_Most_spread_second_level_packages_by_types_above_threshold](./Java_Most_spread_second_level_packages_by_types_above_threshold.svg)

![Java_Most_spread_second_level_packages_by_packages_above_threshold](./Java_Most_spread_second_level_packages_by_packages_above_threshold.svg)

![Java_External_package_usage_per_artifact_stacked](./Java_External_package_usage_per_artifact_stacked.svg)

![Java_External_second_level_package_usage_per_artifact_stacked](./Java_External_second_level_package_usage_per_artifact_stacked.svg)

![Java_External_package_usage_max_internal_packages_percent](./Java_External_package_usage_max_internal_packages_percent.svg)

![Java_External_package_usage_median_internal_packages_percent](./Java_External_package_usage_median_internal_packages_percent.svg)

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

| pom.artifactId | pom.name | scope | dependency.optional | dependentArtifact.group | dependentArtifact.name |
| --- | --- | --- | --- | --- | --- |
| axon-common | Axon Framework - Common | default | true | org.hibernate.orm | hibernate-core |
| axon-common | Axon Framework - Common | default | false | com.fasterxml.jackson.core | jackson-databind |
| axon-common | Axon Framework - Common | test | false | org.springframework | spring-test |
| axon-common | Axon Framework - Common | default | true | io.projectreactor | reactor-core |
| axon-common | Axon Framework - Common | default | true | jakarta.persistence | jakarta.persistence-api |
| axon-common | Axon Framework - Common | default | true | jakarta.validation | jakarta.validation-api |
| axon-common | Axon Framework - Common | default | true | com.fasterxml.jackson.datatype | jackson-datatype-jsr310 |
| axon-common | Axon Framework - Common | default | true | javax.cache | cache-api |
| axon-common | Axon Framework - Common | default | true | org.ehcache | ehcache |
| axon-common | Axon Framework - Common | provided | false | com.google.code.findbugs | jsr305 |
| axon-common | Axon Framework - Common | test | false | org.springframework | spring-context-support |
| axon-common | Axon Framework - Common | test | false | org.springframework.security | spring-security-config |
| axon-common | Axon Framework - Common | test | false | org.springframework | spring-tx |
| axon-common | Axon Framework - Common | test | false | org.hibernate.validator | hibernate-validator |
| axon-common | Axon Framework - Common | test | false | org.glassfish.expressly | expressly |
| axon-common | Axon Framework - Common | test | false | io.projectreactor | reactor-test |
| axon-common | Axon Framework - Common | default | true | jakarta.annotation | jakarta.annotation-api |
| axon-common | Axon Framework - Common | default | false | com.fasterxml.jackson.core | jackson-core |
| axon-common | Axon Framework - Common | test | false | org.springframework | spring-orm |
| axon-common | Axon Framework - Common | default | false | org.reactivestreams | reactive-streams |
| axon-common | Axon Framework - Common | default | false | org.slf4j | slf4j-api |
| axon-conversion | Axon Framework - Conversion | default | true | jakarta.annotation | jakarta.annotation-api |
| axon-conversion | Axon Framework - Conversion | default | false | tools.jackson.core | jackson-core |
| axon-conversion | Axon Framework - Conversion | test | false | org.axonframework | axon-common |
| axon-conversion | Axon Framework - Conversion | test | false | com.fasterxml.jackson.dataformat | jackson-dataformat-cbor |
| axon-conversion | Axon Framework - Conversion | test | false | com.fasterxml.jackson.module | jackson-module-parameter-names |
| axon-conversion | Axon Framework - Conversion | default | false | com.fasterxml.jackson.core | jackson-databind |
| axon-conversion | Axon Framework - Conversion | default | false | tools.jackson.core | jackson-databind |
| axon-conversion | Axon Framework - Conversion | default | false | com.fasterxml.jackson.core | jackson-core |
| axon-conversion | Axon Framework - Conversion | default | true | com.fasterxml.jackson.datatype | jackson-datatype-jsr310 |
| axon-conversion | Axon Framework - Conversion | test | false | tools.jackson.dataformat | jackson-dataformat-cbor |
| axon-conversion | Axon Framework - Conversion | default | true | org.apache.avro | avro |
| axon-conversion | Axon Framework - Conversion | default | false | org.axonframework | axon-common |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.springframework.security | spring-security-config |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.springframework | spring-tx |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.ehcache | ehcache |
| axon-eventsourcing | Axon Framework - Event Sourcing | default | false | org.reactivestreams | reactive-streams |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | com.tngtech.archunit | archunit-junit5 |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | jakarta.el | jakarta.el-api |
| axon-eventsourcing | Axon Framework - Event Sourcing | default | true | io.projectreactor | reactor-core |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.springframework | spring-orm |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | com.fasterxml.jackson.datatype | jackson-datatype-jsr310 |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | com.fasterxml.jackson.core | jackson-databind |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.testcontainers | testcontainers-mysql |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.axonframework | axon-common |
| axon-eventsourcing | Axon Framework - Event Sourcing | provided | false | com.google.code.findbugs | jsr305 |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | io.projectreactor | reactor-test |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.hibernate.orm | hibernate-core |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.testcontainers | testcontainers-junit-jupiter |
| axon-eventsourcing | Axon Framework - Event Sourcing | default | true | jakarta.persistence | jakarta.persistence-api |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | nl.jqno.equalsverifier | equalsverifier |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.springframework | spring-context-support |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.springframework | spring-test |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | com.fasterxml.jackson.dataformat | jackson-dataformat-cbor |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.axonframework | axon-messaging |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | com.mysql | mysql-connector-j |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.hsqldb | hsqldb |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.hibernate.validator | hibernate-validator |
| axon-eventsourcing | Axon Framework - Event Sourcing | default | false | org.axonframework | axon-modelling |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | tools.jackson.core | jackson-databind |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | com.fasterxml.jackson.core | jackson-core |
| axon-eventsourcing | Axon Framework - Event Sourcing | test | false | org.glassfish.expressly | expressly |
| axon-eventsourcing | Axon Framework - Event Sourcing | default | true | jakarta.validation | jakarta.validation-api |
| axon-eventsourcing | Axon Framework - Event Sourcing | default | false | org.axonframework | axon-messaging |
| axon-messaging | Axon Framework - Messaging | default | false | org.slf4j | slf4j-api |
| axon-messaging | Axon Framework - Messaging | test | false | com.fasterxml.jackson.module | jackson-module-parameter-names |
| axon-messaging | Axon Framework - Messaging | default | true | org.hibernate.orm | hibernate-core |
| axon-messaging | Axon Framework - Messaging | test | false | org.springframework | spring-test |
| axon-messaging | Axon Framework - Messaging | test | false | tools.jackson.dataformat | jackson-dataformat-cbor |
| axon-messaging | Axon Framework - Messaging | default | false | org.axonframework | axon-common |
| axon-messaging | Axon Framework - Messaging | default | false | org.reactivestreams | reactive-streams |
| axon-messaging | Axon Framework - Messaging | test | false | org.hibernate.validator | hibernate-validator |
| axon-messaging | Axon Framework - Messaging | test | false | org.springframework | spring-orm |
| axon-messaging | Axon Framework - Messaging | test | false | org.axonframework | axon-conversion |
| axon-messaging | Axon Framework - Messaging | default | true | org.ehcache | ehcache |
| axon-messaging | Axon Framework - Messaging | default | true | javax.cache | cache-api |
| axon-messaging | Axon Framework - Messaging | test | false | org.glassfish.expressly | expressly |
| axon-messaging | Axon Framework - Messaging | default | true | jakarta.validation | jakarta.validation-api |
| axon-messaging | Axon Framework - Messaging | default | true | jakarta.persistence | jakarta.persistence-api |
| axon-messaging | Axon Framework - Messaging | default | false | org.axonframework | axon-update |
| axon-messaging | Axon Framework - Messaging | test | false | io.projectreactor | reactor-test |
| axon-messaging | Axon Framework - Messaging | test | false | org.springframework | spring-tx |
| axon-messaging | Axon Framework - Messaging | default | false | org.axonframework | axon-conversion |
| axon-messaging | Axon Framework - Messaging | test | false | io.micrometer | context-propagation |
| axon-messaging | Axon Framework - Messaging | default | true | com.fasterxml.jackson.datatype | jackson-datatype-jsr310 |
| axon-messaging | Axon Framework - Messaging | test | false | com.fasterxml.jackson.dataformat | jackson-dataformat-cbor |
| axon-messaging | Axon Framework - Messaging | default | true | io.projectreactor | reactor-core |
| axon-messaging | Axon Framework - Messaging | test | false | org.springframework | spring-context-support |
| axon-messaging | Axon Framework - Messaging | provided | false | com.google.code.findbugs | jsr305 |
| axon-messaging | Axon Framework - Messaging | test | false | org.axonframework | axon-common |
| axon-messaging | Axon Framework - Messaging | test | false | org.hsqldb | hsqldb |
| axon-messaging | Axon Framework - Messaging | default | true | tools.jackson.core | jackson-databind |
| axon-messaging | Axon Framework - Messaging | test | false | org.springframework.security | spring-security-config |
| axon-modelling | Axon Framework - Modelling | provided | false | com.google.code.findbugs | jsr305 |
| axon-modelling | Axon Framework - Modelling | test | false | org.springframework | spring-context-support |
| axon-modelling | Axon Framework - Modelling | test | false | org.hsqldb | hsqldb |
| axon-modelling | Axon Framework - Modelling | default | true | com.fasterxml.jackson.core | jackson-databind |
| axon-modelling | Axon Framework - Modelling | test | false | org.hibernate.orm | hibernate-core |
| axon-modelling | Axon Framework - Modelling | test | false | org.springframework | spring-tx |
| axon-modelling | Axon Framework - Modelling | test | false | org.springframework.security | spring-security-config |
| axon-modelling | Axon Framework - Modelling | test | false | org.hibernate.validator | hibernate-validator |
| axon-modelling | Axon Framework - Modelling | default | true | jakarta.persistence | jakarta.persistence-api |
| axon-modelling | Axon Framework - Modelling | test | false | org.springframework | spring-orm |
| axon-modelling | Axon Framework - Modelling | test | false | org.postgresql | postgresql |
| axon-modelling | Axon Framework - Modelling | test | false | org.axonframework | axon-messaging |
| axon-modelling | Axon Framework - Modelling | default | true | org.ehcache | ehcache |
| axon-modelling | Axon Framework - Modelling | test | false | com.mysql | mysql-connector-j |
| axon-modelling | Axon Framework - Modelling | default | false | org.slf4j | slf4j-api |
| axon-modelling | Axon Framework - Modelling | test | false | org.springframework | spring-test |
| axon-modelling | Axon Framework - Modelling | default | false | org.axonframework | axon-messaging |
| axon-modelling | Axon Framework - Modelling | default | true | javax.cache | cache-api |
| axon-modelling | Axon Framework - Modelling | test | false | org.glassfish.expressly | expressly |
| axon-modelling | Axon Framework - Modelling | test | false | org.axonframework | axon-common |
| axon-modelling | Axon Framework - Modelling | test | true | com.fasterxml.jackson.datatype | jackson-datatype-jsr310 |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | org.axonframework | axon-test |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | io.axoniq.framework | axoniq-testcontainer |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | true | org.axonframework | axon-eventsourcing |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | true | io.projectreactor | reactor-core |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | false | io.axoniq.framework | axoniq-distributed-messaging |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | org.axonframework | axon-eventsourcing |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | org.testcontainers | testcontainers |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | false | io.axoniq | axonserver-connector-java |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | true | org.springframework | spring-context |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | org.axonframework | axon-messaging |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | true | org.springframework.boot | spring-boot-starter |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | io.projectreactor | reactor-test |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | true | org.springframework.boot | spring-boot-configuration-processor |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | org.axonframework | axon-common |
| axon-server-connector | Axoniq Framework - Axon Server Connector | test | false | org.testcontainers | testcontainers-junit-jupiter |
| axon-server-connector | Axoniq Framework - Axon Server Connector | default | true | org.axonframework | axon-messaging |
| axon-test | Axon Framework - Test Fixtures | compile | false | org.awaitility | awaitility |
| axon-test | Axon Framework - Test Fixtures | default | false | org.axonframework | axon-eventsourcing |
| axon-test | Axon Framework - Test Fixtures | compile | false | org.hamcrest | hamcrest-library |
| axon-test | Axon Framework - Test Fixtures | compile | false | org.hamcrest | hamcrest |
| axon-test | Axon Framework - Test Fixtures | test | false | com.fasterxml.jackson.core | jackson-databind |
| axon-test | Axon Framework - Test Fixtures | test | false | com.fasterxml.jackson.datatype | jackson-datatype-jsr310 |
| axon-test | Axon Framework - Test Fixtures | test | false | jakarta.inject | jakarta.inject-api |
| axon-test | Axon Framework - Test Fixtures | test | false | org.axonframework | axon-common |
| axon-test | Axon Framework - Test Fixtures | test | false | jakarta.persistence | jakarta.persistence-api |
| axon-test | Axon Framework - Test Fixtures | compile | false | org.junit.jupiter | junit-jupiter |
| axon-test | Axon Framework - Test Fixtures | test | false | com.fasterxml.jackson.core | jackson-core |
| axon-test | Axon Framework - Test Fixtures | test | false | com.fasterxml.jackson.module | jackson-module-parameter-names |
| axon-update | Axon Framework - Update | default | false | jakarta.annotation | jakarta.annotation-api |
| axon-update | Axon Framework - Update | default | false | org.axonframework | axon-common |
| axon-update | Axon Framework - Update | test | false | org.axonframework | axon-common |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.axonframework | axon-common |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.springframework.boot | spring-boot-docker-compose |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | false | org.axonframework.extensions.spring | axon-spring-boot-starter |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-multi-tenancy |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-distributed-messaging |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | jakarta.persistence | jakarta.persistence-api |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | compile | false | io.axoniq.framework | axoniq-testcontainer |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.springframework | spring-web |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.springframework.boot | spring-boot-autoconfigure |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.springframework.boot | spring-boot-starter-test |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | io.axoniq.framework | axoniq-workflow-test |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.springframework.boot | spring-boot-actuator |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.hibernate.orm | hibernate-core |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-tracing-micrometer |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | io.axoniq.framework | axoniq-multi-tenancy |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-dead-letter |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-workflow-engine |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.hsqldb | hsqldb |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.micrometer | context-propagation |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.axonframework | axon-messaging |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.springframework.boot | spring-boot-starter-data-jpa |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | io.axoniq.framework | axoniq-dead-letter |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.springframework.boot | spring-boot-starter-web |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-postgresql |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.testcontainers | testcontainers-junit-jupiter |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.micrometer | micrometer-tracing |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axon-server-connector |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | io.axoniq.framework | axoniq-springcloud |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | test | false | org.springframework | spring-webflux |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.testcontainers | testcontainers |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.springframework.boot | spring-boot-testcontainers |
| axoniq-spring-boot-autoconfigure | Axoniq Framework - Spring Boot Autoconfigure | default | true | org.springframework.cloud | spring-cloud-commons |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | test | false | org.axonframework | axon-messaging |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | default | false | io.micrometer | micrometer-tracing |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | default | false | io.micrometer | context-propagation |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | test | false | io.micrometer | micrometer-tracing-test |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | test | false | io.opentelemetry | opentelemetry-sdk-testing |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | test | false | io.micrometer | micrometer-tracing-bridge-otel |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | default | false | io.axoniq.license | entitlement-manager |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | default | false | org.axonframework | axon-messaging |
| axoniq-tracing-micrometer | Axoniq Framework - Tracing Micrometer | test | false | io.projectreactor | reactor-core |

### 4.2 package.json Declared Dependencies

Node.js dependencies declared in `package.json` files, ranked by occurrence across repository packages.



---

## 5. SCIP External Dependencies

Language-agnostic external dependency analysis based on SCIP index data. Groups by external artifact (`module` property). Applicable to any language with a SCIP indexer.

### 5.1 Most Used External Artifacts

External artifacts ranked by the number of distinct internal caller modules.



#### 5.1.1 Most Used External Artifacts - Excluding Tests



#### 5.1.2 Most Used External Artifacts - Normalized Names

Groups by `packageId` (slashes replaced with dots) instead of `module`. Resolves ambiguous single-segment names such as `core` → `reactor.core`.



### 5.2 Most Spread External Artifacts

External artifacts referenced from the highest number of distinct internal artifacts. High spread is a candidate for an Anti-Corruption Layer.



#### 5.2.1 Most Spread External Artifacts - Excluding Tests



#### 5.2.2 Most Spread External Artifacts - Normalized Names



### 5.3 External Artifact Usage per Internal Artifact (Top)

Internal artifacts ranked by the rate of modules with external dependencies.



### 5.4 External Artifact Usage per Internal Module

Internal modules ranked by the number of distinct external artifacts they depend on.



### 5.5 SCIP Charts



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
