---
title: "External Dependencies Report"
generated: "2026-12-07"
model_version: "v6.0.4"
dataset: "coredns-1.15.0"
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
| github.com/golang/go/src | 101 | 630 | 8506 | 28457 | ["dnsserver","coremain","pb","acl","any","auto","autopath","azure","plugin"] | [] | ["common#Helper()","common#Fatalf()","T","testing","Context","context","common#Errorf()","common#Error()","Port"] |
| github.com/miekg/dns | 74 | 401 | 5389 | 23841 | ["dnsserver","acl","any","auto","autopath","azure","plugin","bufsize","cache"] | [] | ["TypeA","TsigGenerate","WriteMsg","TsigStatus","ResponseWriter","RcodeSuccess","Id","Msg#SetTsig()","Msg#SetReply()"] |
| github.com/coredns/caddy | 68 | 216 | 1029 | 2548 | ["dnsserver","plugin","coremain","acl","any","auto","autopath","azure","bind"] | [] | ["Keys","ServerBlock","caddyfile","Start","ServerListener#LocalAddr()","ServerListener#Addr()","Quiet","Instance#Wait()","StorageMu"] |
| github.com/prometheus/client_golang | 23 | 56 | 346 | 773 | ["dnsserver","acl","autopath","plugin","cache","dns64","dnssec","forward","grpc"] | [] | ["CounterVec#WithLabelValues()","Inc","Subsystem","Namespace","Name","Help","CounterOpts","prometheus","NewCounterVec"] |
| github.com/opentracing/opentracing-go | 6 | 10 | 84 | 171 | ["dnsserver","plugin","forward","grpc","trace"] | [] | ["SpanContext","opentracing-go","Tracer","StartSpan","SpanFromContext","Finish","Context","ContextWithSpan","ChildOf"] |
| github.com/quic-go/quic-go | 4 | 10 | 174 | 467 | ["dnsserver","forward","proxy","test"] | [] | ["TransportError","DialAddr","Conn#Context()","Conn#CloseWithError()","Conn","MaxIncomingUniStreams","MaxIncomingStreams","Config","ApplicationErrorErrorCode"] |
| google.golang.org/grpc | 4 | 7 | 81 | 193 | ["dnsserver","pb","grpc","test"] | [] | ["UnaryInterceptor","ServerOption","Server#Stop()","Server#Serve()","Server#GracefulStop()","Server","NewServer","MaxSendMsgSize","MaxRecvMsgSize"] |
| k8s.io/api | 4 | 22 | 215 | 605 | ["k8s_external","kubernetes","object","test"] | [] | ["ServiceTypeLoadBalancer","ServiceTypeClusterIP","Protocol","Port","Name","ServicePort","Node","v1","ObjectMeta"] |
| github.com/dnstap/golang-dnstap | 3 | 11 | 88 | 262 | ["dnstap","msg","forward"] | [] | ["Dnstap_MESSAGE","Type","Dnstap","golang-dnstap","Message_CLIENT_QUERY","QueryAddress","Message","QueryMessage","Version"] |
| github.com/pires/go-proxyproto | 3 | 13 | 103 | 368 | ["dnsserver","proxyproto"] | [] | ["Listener","ConnPolicy","go-proxyproto","ConnPolicyFunc","Validator","USE","SKIP","Read","REQUIRE"] |
| github.com/prometheus/client_model | 3 | 3 | 44 | 85 | ["object","test"] | [] | ["Metric#GetHistogram()","Metric","Histogram#GetSampleCount()","go","Untyped#GetValue()","Summary#GetSampleSum()","Summary#GetSampleCount()","Summary#GetQuantile()","Quantile#GetValue()"] |
| google.golang.org/protobuf | 3 | 3 | 39 | 73 | ["pb","dnstap","test"] | [] | ["GoPackagePath","NumEnums","NumExtensions","NumMessages","NumServices","RawDescriptor","Builder#Build()","DependencyIndexes","File"] |
| k8s.io/apimachinery | 3 | 20 | 142 | 506 | ["kubernetes","object","test"] | [] | ["Name","ObjectMeta","v1","ParseToLabelSelector","Selector","labels","LabelSelectorAsSelector","Interface","watch"] |
| k8s.io/client-go | 3 | 9 | 159 | 429 | ["kubernetes","object","test"] | [] | ["NewNonInteractiveDeferredLoadingClientConfig","CurrentContext","ConfigOverrides","ExplicitPath","ClientConfigLoadingRules","clientcmd","oidc","ClusterInfo","AuthInfo"] |
| github.com/aws/aws-sdk-go-v2/config | 2 | 3 | 11 | 21 | ["dnssec","route53"] | [] | ["LoadDefaultConfig","config","LoadOptions","WithSharedConfigProfile","WithSharedConfigFiles","WithCredentialsProvider","DefaultSharedConfigFilename"] |
| github.com/expr-lang/expr | 2 | 5 | 32 | 61 | ["template","view"] | [] | ["Env","DisableBuiltin","Compile","expr","Program#Node()","Node","Parse","parser","Index"] |
| golang.org/x/crypto | 2 | 2 | 4 | 8 | ["dnssec","sign"] | [] | ["PrivateKey","ed25519"] |
| golang.org/x/net | 2 | 3 | 7 | 10 | ["dnsserver","tls"] | [] | ["LimitListener","netutil","Profile#ToASCII()","Lookup","idna"] |
| golang.org/x/sys | 2 | 3 | 16 | 41 | ["proxy","reuseport"] | [] | ["SetsockoptInt","SOL_IPV6","SOL_IP","IP_RECVERR","IPV6_RECVERR","unix","GetsockoptInt","SO_REUSEPORT","SOL_SOCKET"] |
| sigs.k8s.io/mcs-api | 2 | 10 | 81 | 217 | ["kubernetes","object"] | [] | ["NewForConfig","MulticlusterV1alpha1Interface","v1alpha1","Protocol","Port","Name","ServicePort","Headless","ClusterSetIP"] |
| github.com/Azure/azure-sdk-for-go | 1 | 3 | 82 | 117 | ["azure"] | [] | ["NewRecordSetsClient","privatedns","dns","Value","Weight","Target","Priority","Port","SerialNumber"] |
| github.com/Azure/go-autorest/autorest | 1 | 2 | 8 | 15 | ["azure"] | [] | ["Authorizer","PublicCloud","EnvironmentFromName","ResourceManagerEndpoint","azure","Sender","RetryDuration","RetryAttempts"] |
| github.com/Azure/go-autorest/autorest/azure/auth | 1 | 1 | 10 | 30 | ["azure"] | [] | ["TenantID","SubscriptionID","Resource","Values","EnvironmentSettings#GetAuthorizer()","Environment","EnvironmentSettings","ClientSecret","ClientID"] |
| github.com/DataDog/dd-trace-go/v2 | 1 | 2 | 26 | 57 | ["trace"] | [] | ["WithService","WithLogger","WithGlobalTag","WithDebugMode","WithAnalyticsRate","WithAgentAddr","Stop","StartSpanFromContext","Start"] |
| github.com/apparentlymart/go-cidr | 1 | 1 | 2 | 3 | ["cidr"] | [] | ["NextSubnet","cidr"] |
| github.com/aws/aws-sdk-go-v2 | 1 | 3 | 12 | 35 | ["route53"] | [] | ["ToString","String","Int64","aws","Region","ToInt64","Int32"] |
| github.com/aws/aws-sdk-go-v2/credentials | 1 | 1 | 2 | 3 | ["route53"] | [] | ["NewStaticCredentialsProvider","credentials"] |
| github.com/aws/aws-sdk-go-v2/feature/ec2/imds | 1 | 1 | 5 | 7 | ["route53"] | [] | ["NewFromConfig","Region","GetRegionInput","Client#GetRegion()","imds"] |
| github.com/aws/aws-sdk-go-v2/service/route53 | 1 | 4 | 53 | 95 | ["route53"] | [] | ["Options","route53","ResourceRecordSets","IsTruncated","ListResourceRecordSetsOutput","HostedZoneId","ListResourceRecordSetsInput","ListHostedZonesByNameOutput","ListHostedZonesByNameInput"] |
| github.com/aws/aws-sdk-go-v2/service/secretsmanager | 1 | 1 | 6 | 8 | ["dnssec"] | [] | ["NewFromConfig","SecretString","SecretId","GetSecretValueInput","Client#GetSecretValue()","secretsmanager"] |
| github.com/caddyserver/certmagic | 1 | 1 | 33 | 54 | ["tls"] | [] | ["NewCache","NewACMEIssuer","New","MatchWildcard","Issuer","Path","FileStorage","DefaultACME","Storage"] |
| github.com/farsightsec/golang-framestream | 1 | 3 | 21 | 38 | ["dnstap"] | [] | ["NewDecoder","ContentType","Bidirectional","DecoderOptions","Decoder#Decode()","golang-framestream","Writer#Flush()","Writer#Close()","NewEncoder"] |
| github.com/go-logr/logr | 1 | 3 | 7 | 13 | ["kubernetes"] | [] | ["New","logr","Info","Error","RuntimeInfo","LogSink"] |
| github.com/grpc-ecosystem/grpc-opentracing | 1 | 1 | 3 | 5 | ["dnsserver"] | [] | ["OpenTracingServerInterceptor","IncludingSpans","otgrpc"] |
| github.com/hashicorp/golang-lru/v2 | 1 | 3 | 7 | 11 | ["proxyproto"] | [] | ["LRU","expirable","NewLRU","LRU#Get()","LRU#Add()","LRU#Len()"] |
| github.com/hashicorp/nomad/api | 1 | 5 | 28 | 59 | ["nomad"] | [] | ["Services#Get()","Address","ServiceRegistration","Namespace","Filter","QueryOptions","QueryMeta","Client#Services()","Client"] |
| github.com/infobloxopen/go-trees | 1 | 2 | 7 | 14 | ["acl"] | [] | ["Tree#GetByIP()","Tree","iptree","NewTree","Tree#InplaceInsertNet()"] |
| github.com/letsencrypt/pebble/v2 | 1 | 1 | 15 | 21 | ["test"] | [] | ["WebFrontEndImpl#Handler()","New","DirectoryPath","wfe","va","NewMemoryStore","db","Certificate#PEM()","ValidityPeriod"] |
| github.com/mholt/acmez/v3 | 1 | 2 | 12 | 19 | ["tls"] | [] | ["Challenge#DNS01TXTRecordName()","Challenge#DNS01KeyAuthorization()","Challenge","acme","Value","Type","Identifier","KeyAuthorization"] |
| github.com/openzipkin-contrib/zipkin-go-opentracing | 1 | 1 | 3 | 6 | ["trace"] | [] | ["Wrap","SpanContext","zipkin-go-opentracing"] |
| github.com/openzipkin/zipkin-go | 1 | 1 | 13 | 24 | ["trace"] | [] | ["WithSharedSpans","WithLocalEndpoint","NewTracer","NewEndpoint","zipkin-go","ReporterOption","NewReporter","MaxBacklog","Logger"] |
| github.com/oschwald/geoip2-golang/v2 | 1 | 3 | 30 | 49 | ["geoip"] | [] | ["AutonomousSystemOrganization","AutonomousSystemNumber","ASN","v2","English","TimeZone","Longitude","Latitude","Names"] |
| github.com/prometheus/common | 1 | 1 | 3 | 4 | ["test"] | [] | ["TextParser#TextToMetricFamilies()","TextParser","expfmt"] |
| github.com/prometheus/exporter-toolkit | 1 | 2 | 9 | 15 | ["metrics"] | [] | ["FlagConfig","web","Validate","Serve","WebSystemdSocket","WebListenAddresses","WebConfigFile"] |
| github.com/stretchr/testify | 1 | 1 | 5 | 13 | ["dnstap"] | [] | ["NotEqual","Less","Eventually","Contains","require"] |
| go.etcd.io/bbolt | 1 | 2 | 26 | 51 | ["dynupdate"] | [] | ["Tx#DeleteBucket()","Tx#CreateBucket()","Tx#Bucket()","Tx","Timeout","Options","Open","DB#Update()","DB#Close()"] |
| go.etcd.io/etcd/api/v3 | 1 | 2 | 10 | 17 | ["etcd"] | [] | ["Value","Lease","Key","KeyValue","mvccpb","KeyValue#GetValue()","KeyValue#GetLease()","KeyValue#GetKey()"] |
| go.etcd.io/etcd/client/v3 | 1 | 2 | 18 | 30 | ["etcd"] | [] | ["WithPrefix","TTL","LeaseID","TimeToLive","Get","GetResponse","Client#Close()","Client","v3"] |
| go.uber.org/automaxprocs | 1 | 1 | 3 | 5 | ["coremain"] | [] | ["Set","Logger","maxprocs"] |
| go.uber.org/zap | 1 | 1 | 24 | 53 | ["tls"] | [] | ["New","Logger","LevelEnablerFunc","zap","WarnLevel","NewTee","NewCore","NewConsoleEncoder","LowercaseLevelEncoder"] |
| google.golang.org/api | 1 | 5 | 40 | 134 | ["clouddns"] | [] | ["ResourceRecordSets","ManagedZones","Service","ResourceRecordSetsService#List()","Rrsets","ResourceRecordSetsListResponse","ResourceRecordSetsListCall#Pages()","ResourceRecordSet","ManagedZonesService#Get()"] |
| k8s.io/klog/v2 | 1 | 1 | 2 | 3 | ["kubernetes"] | [] | ["SetLogger","v2"] |

#### 5.1.1 Most Used External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| github.com/golang/go/src | 5 | 6 | 29 | 59 | ["pb","deprecated","fuzz","reuseport","upstream"] | [] | ["Context","context","reflect","PkgPath","TypeOf","sync","Once","Once#Do()","New"] |
| github.com/miekg/dns | 3 | 3 | 10 | 18 | ["rrutil","fuzz","upstream"] | [] | ["TypeCovered","RRSIG","RR","dns","Msg#Unpack()","Question","Msg"] |
| github.com/coredns/caddy | 2 | 2 | 5 | 6 | ["plugin","deprecated"] | [] | ["onevent","Controller","caddy","Dispenser#Val()","Dispenser#Next()"] |
| github.com/opentracing/opentracing-go | 1 | 1 | 2 | 4 | ["trace"] | [] | ["Tracer","opentracing-go"] |
| golang.org/x/sys | 1 | 1 | 4 | 7 | ["reuseport"] | [] | ["SetsockoptInt","SO_REUSEPORT","SOL_SOCKET","unix"] |
| google.golang.org/grpc | 1 | 1 | 25 | 43 | ["pb"] | [] | ["UnaryServerInterceptor","Server","FullMethod","UnaryServerInfo","SupportPackageIsVersion7","StreamDesc","RegisterService","ServiceRegistrar","Streams"] |
| google.golang.org/protobuf | 1 | 1 | 35 | 67 | ["pb"] | [] | ["GoPackagePath","NumEnums","NumExtensions","NumMessages","NumServices","RawDescriptor","Builder#Build()","DependencyIndexes","File"] |

#### 5.1.2 Most Used External Artifacts - Normalized Names

Groups by `packageId` (slashes replaced with dots) instead of `module`. Resolves ambiguous single-segment names such as `core` → `reactor.core`.

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| github.com.golang.go.src | 101 | 630 | 8506 | 28457 | ["dnsserver","coremain","pb","acl","any","auto","autopath","azure","plugin"] | [] | ["common#Helper()","common#Fatalf()","T","testing","Context","context","common#Errorf()","common#Error()","Port"] |
| github.com.miekg.dns | 74 | 401 | 5389 | 23841 | ["dnsserver","acl","any","auto","autopath","azure","plugin","bufsize","cache"] | [] | ["TypeA","TsigGenerate","WriteMsg","TsigStatus","ResponseWriter","RcodeSuccess","Id","Msg#SetTsig()","Msg#SetReply()"] |
| github.com.coredns.caddy | 68 | 216 | 1029 | 2548 | ["dnsserver","plugin","coremain","acl","any","auto","autopath","azure","bind"] | [] | ["Keys","ServerBlock","caddyfile","Start","ServerListener#LocalAddr()","ServerListener#Addr()","Quiet","Instance#Wait()","StorageMu"] |
| github.com.prometheus.client_golang | 23 | 56 | 346 | 773 | ["dnsserver","acl","autopath","plugin","cache","dns64","dnssec","forward","grpc"] | [] | ["CounterVec#WithLabelValues()","Inc","Subsystem","Namespace","Name","Help","CounterOpts","prometheus","NewCounterVec"] |
| github.com.opentracing.opentracing-go | 6 | 10 | 84 | 171 | ["dnsserver","plugin","forward","grpc","trace"] | [] | ["SpanContext","opentracing-go","Tracer","StartSpan","SpanFromContext","Finish","Context","ContextWithSpan","ChildOf"] |
| github.com.quic-go.quic-go | 4 | 10 | 174 | 467 | ["dnsserver","forward","proxy","test"] | [] | ["TransportError","DialAddr","Conn#Context()","Conn#CloseWithError()","Conn","MaxIncomingUniStreams","MaxIncomingStreams","Config","ApplicationErrorErrorCode"] |
| google.golang.org.grpc | 4 | 7 | 81 | 193 | ["dnsserver","pb","grpc","test"] | [] | ["UnaryInterceptor","ServerOption","Server#Stop()","Server#Serve()","Server#GracefulStop()","Server","NewServer","MaxSendMsgSize","MaxRecvMsgSize"] |
| k8s.io.api | 4 | 22 | 215 | 605 | ["k8s_external","kubernetes","object","test"] | [] | ["ServiceTypeLoadBalancer","ServiceTypeClusterIP","Protocol","Port","Name","ServicePort","Node","v1","ObjectMeta"] |
| github.com.dnstap.golang-dnstap | 3 | 11 | 88 | 262 | ["dnstap","msg","forward"] | [] | ["Dnstap_MESSAGE","Type","Dnstap","golang-dnstap","Message_CLIENT_QUERY","QueryAddress","Message","QueryMessage","Version"] |
| github.com.pires.go-proxyproto | 3 | 13 | 103 | 368 | ["dnsserver","proxyproto"] | [] | ["Listener","ConnPolicy","go-proxyproto","ConnPolicyFunc","Validator","USE","SKIP","Read","REQUIRE"] |
| github.com.prometheus.client_model | 3 | 3 | 44 | 85 | ["object","test"] | [] | ["Metric#GetHistogram()","Metric","Histogram#GetSampleCount()","go","Untyped#GetValue()","Summary#GetSampleSum()","Summary#GetSampleCount()","Summary#GetQuantile()","Quantile#GetValue()"] |
| google.golang.org.protobuf | 3 | 3 | 39 | 73 | ["pb","dnstap","test"] | [] | ["GoPackagePath","NumEnums","NumExtensions","NumMessages","NumServices","RawDescriptor","Builder#Build()","DependencyIndexes","File"] |
| k8s.io.apimachinery | 3 | 20 | 142 | 506 | ["kubernetes","object","test"] | [] | ["Name","ObjectMeta","v1","ParseToLabelSelector","Selector","labels","LabelSelectorAsSelector","Interface","watch"] |
| k8s.io.client-go | 3 | 9 | 159 | 429 | ["kubernetes","object","test"] | [] | ["NewNonInteractiveDeferredLoadingClientConfig","CurrentContext","ConfigOverrides","ExplicitPath","ClientConfigLoadingRules","clientcmd","oidc","ClusterInfo","AuthInfo"] |
| github.com.aws.aws-sdk-go-v2.config | 2 | 3 | 11 | 21 | ["dnssec","route53"] | [] | ["LoadDefaultConfig","config","LoadOptions","WithSharedConfigProfile","WithSharedConfigFiles","WithCredentialsProvider","DefaultSharedConfigFilename"] |
| github.com.expr-lang.expr | 2 | 5 | 32 | 61 | ["template","view"] | [] | ["Env","DisableBuiltin","Compile","expr","Program#Node()","Node","Parse","parser","Index"] |
| golang.org.x.crypto | 2 | 2 | 4 | 8 | ["dnssec","sign"] | [] | ["PrivateKey","ed25519"] |
| golang.org.x.net | 2 | 3 | 7 | 10 | ["dnsserver","tls"] | [] | ["LimitListener","netutil","Profile#ToASCII()","Lookup","idna"] |
| golang.org.x.sys | 2 | 3 | 16 | 41 | ["proxy","reuseport"] | [] | ["SetsockoptInt","SOL_IPV6","SOL_IP","IP_RECVERR","IPV6_RECVERR","unix","GetsockoptInt","SO_REUSEPORT","SOL_SOCKET"] |
| sigs.k8s.io.mcs-api | 2 | 10 | 81 | 217 | ["kubernetes","object"] | [] | ["NewForConfig","MulticlusterV1alpha1Interface","v1alpha1","Protocol","Port","Name","ServicePort","Headless","ClusterSetIP"] |
| github.com.Azure.azure-sdk-for-go | 1 | 3 | 82 | 117 | ["azure"] | [] | ["NewRecordSetsClient","privatedns","dns","Value","Weight","Target","Priority","Port","SerialNumber"] |
| github.com.Azure.go-autorest.autorest | 1 | 2 | 8 | 15 | ["azure"] | [] | ["Authorizer","PublicCloud","EnvironmentFromName","ResourceManagerEndpoint","azure","Sender","RetryDuration","RetryAttempts"] |
| github.com.Azure.go-autorest.autorest.azure.auth | 1 | 1 | 10 | 30 | ["azure"] | [] | ["TenantID","SubscriptionID","Resource","Values","EnvironmentSettings#GetAuthorizer()","Environment","EnvironmentSettings","ClientSecret","ClientID"] |
| github.com.DataDog.dd-trace-go.v2 | 1 | 2 | 26 | 57 | ["trace"] | [] | ["WithService","WithLogger","WithGlobalTag","WithDebugMode","WithAnalyticsRate","WithAgentAddr","Stop","StartSpanFromContext","Start"] |
| github.com.apparentlymart.go-cidr | 1 | 1 | 2 | 3 | ["cidr"] | [] | ["NextSubnet","cidr"] |
| github.com.aws.aws-sdk-go-v2 | 1 | 3 | 12 | 35 | ["route53"] | [] | ["ToString","String","Int64","aws","Region","ToInt64","Int32"] |
| github.com.aws.aws-sdk-go-v2.credentials | 1 | 1 | 2 | 3 | ["route53"] | [] | ["NewStaticCredentialsProvider","credentials"] |
| github.com.aws.aws-sdk-go-v2.feature.ec2.imds | 1 | 1 | 5 | 7 | ["route53"] | [] | ["NewFromConfig","Region","GetRegionInput","Client#GetRegion()","imds"] |
| github.com.aws.aws-sdk-go-v2.service.route53 | 1 | 4 | 53 | 95 | ["route53"] | [] | ["Options","route53","ResourceRecordSets","IsTruncated","ListResourceRecordSetsOutput","HostedZoneId","ListResourceRecordSetsInput","ListHostedZonesByNameOutput","ListHostedZonesByNameInput"] |
| github.com.aws.aws-sdk-go-v2.service.secretsmanager | 1 | 1 | 6 | 8 | ["dnssec"] | [] | ["NewFromConfig","SecretString","SecretId","GetSecretValueInput","Client#GetSecretValue()","secretsmanager"] |
| github.com.caddyserver.certmagic | 1 | 1 | 33 | 54 | ["tls"] | [] | ["NewCache","NewACMEIssuer","New","MatchWildcard","Issuer","Path","FileStorage","DefaultACME","Storage"] |
| github.com.farsightsec.golang-framestream | 1 | 3 | 21 | 38 | ["dnstap"] | [] | ["NewDecoder","ContentType","Bidirectional","DecoderOptions","Decoder#Decode()","golang-framestream","Writer#Flush()","Writer#Close()","NewEncoder"] |
| github.com.go-logr.logr | 1 | 3 | 7 | 13 | ["kubernetes"] | [] | ["New","logr","Info","Error","RuntimeInfo","LogSink"] |
| github.com.grpc-ecosystem.grpc-opentracing | 1 | 1 | 3 | 5 | ["dnsserver"] | [] | ["OpenTracingServerInterceptor","IncludingSpans","otgrpc"] |
| github.com.hashicorp.golang-lru.v2 | 1 | 3 | 7 | 11 | ["proxyproto"] | [] | ["LRU","expirable","NewLRU","LRU#Get()","LRU#Add()","LRU#Len()"] |
| github.com.hashicorp.nomad.api | 1 | 5 | 28 | 59 | ["nomad"] | [] | ["Services#Get()","Address","ServiceRegistration","Namespace","Filter","QueryOptions","QueryMeta","Client#Services()","Client"] |
| github.com.infobloxopen.go-trees | 1 | 2 | 7 | 14 | ["acl"] | [] | ["Tree#GetByIP()","Tree","iptree","NewTree","Tree#InplaceInsertNet()"] |
| github.com.letsencrypt.pebble.v2 | 1 | 1 | 15 | 21 | ["test"] | [] | ["WebFrontEndImpl#Handler()","New","DirectoryPath","wfe","va","NewMemoryStore","db","Certificate#PEM()","ValidityPeriod"] |
| github.com.mholt.acmez.v3 | 1 | 2 | 12 | 19 | ["tls"] | [] | ["Challenge#DNS01TXTRecordName()","Challenge#DNS01KeyAuthorization()","Challenge","acme","Value","Type","Identifier","KeyAuthorization"] |
| github.com.openzipkin-contrib.zipkin-go-opentracing | 1 | 1 | 3 | 6 | ["trace"] | [] | ["Wrap","SpanContext","zipkin-go-opentracing"] |
| github.com.openzipkin.zipkin-go | 1 | 1 | 13 | 24 | ["trace"] | [] | ["WithSharedSpans","WithLocalEndpoint","NewTracer","NewEndpoint","zipkin-go","ReporterOption","NewReporter","MaxBacklog","Logger"] |
| github.com.oschwald.geoip2-golang.v2 | 1 | 3 | 30 | 49 | ["geoip"] | [] | ["AutonomousSystemOrganization","AutonomousSystemNumber","ASN","v2","English","TimeZone","Longitude","Latitude","Names"] |
| github.com.prometheus.common | 1 | 1 | 3 | 4 | ["test"] | [] | ["TextParser#TextToMetricFamilies()","TextParser","expfmt"] |
| github.com.prometheus.exporter-toolkit | 1 | 2 | 9 | 15 | ["metrics"] | [] | ["FlagConfig","web","Validate","Serve","WebSystemdSocket","WebListenAddresses","WebConfigFile"] |
| github.com.stretchr.testify | 1 | 1 | 5 | 13 | ["dnstap"] | [] | ["NotEqual","Less","Eventually","Contains","require"] |
| go.etcd.io.bbolt | 1 | 2 | 26 | 51 | ["dynupdate"] | [] | ["Tx#DeleteBucket()","Tx#CreateBucket()","Tx#Bucket()","Tx","Timeout","Options","Open","DB#Update()","DB#Close()"] |
| go.etcd.io.etcd.api.v3 | 1 | 2 | 10 | 17 | ["etcd"] | [] | ["Value","Lease","Key","KeyValue","mvccpb","KeyValue#GetValue()","KeyValue#GetLease()","KeyValue#GetKey()"] |
| go.etcd.io.etcd.client.v3 | 1 | 2 | 18 | 30 | ["etcd"] | [] | ["WithPrefix","TTL","LeaseID","TimeToLive","Get","GetResponse","Client#Close()","Client","v3"] |
| go.uber.org.automaxprocs | 1 | 1 | 3 | 5 | ["coremain"] | [] | ["Set","Logger","maxprocs"] |
| go.uber.org.zap | 1 | 1 | 24 | 53 | ["tls"] | [] | ["New","Logger","LevelEnablerFunc","zap","WarnLevel","NewTee","NewCore","NewConsoleEncoder","LowercaseLevelEncoder"] |
| google.golang.org.api | 1 | 5 | 40 | 134 | ["clouddns"] | [] | ["ResourceRecordSets","ManagedZones","Service","ResourceRecordSetsService#List()","Rrsets","ResourceRecordSetsListResponse","ResourceRecordSetsListCall#Pages()","ResourceRecordSet","ManagedZonesService#Get()"] |
| k8s.io.klog.v2 | 1 | 1 | 2 | 3 | ["kubernetes"] | [] | ["SetLogger","v2"] |

### 5.2 Most Spread External Artifacts

External artifacts referenced from the highest number of distinct internal artifacts. High spread is a candidate for an Anti-Corruption Layer.

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| github.com/golang/go/src | 1 | 101 | 630 | 28457 |
| github.com/miekg/dns | 1 | 74 | 401 | 23841 |
| github.com/coredns/caddy | 1 | 68 | 216 | 2548 |
| github.com/prometheus/client_golang | 1 | 23 | 56 | 773 |
| github.com/opentracing/opentracing-go | 1 | 6 | 10 | 171 |
| k8s.io/api | 1 | 4 | 22 | 605 |
| github.com/quic-go/quic-go | 1 | 4 | 10 | 467 |
| google.golang.org/grpc | 1 | 4 | 7 | 193 |
| k8s.io/client-go | 1 | 3 | 9 | 429 |
| k8s.io/apimachinery | 1 | 3 | 20 | 506 |
| github.com/prometheus/client_model | 1 | 3 | 3 | 85 |
| github.com/dnstap/golang-dnstap | 1 | 3 | 11 | 262 |
| github.com/pires/go-proxyproto | 1 | 3 | 13 | 368 |
| google.golang.org/protobuf | 1 | 3 | 3 | 73 |
| sigs.k8s.io/mcs-api | 1 | 2 | 10 | 217 |
| github.com/expr-lang/expr | 1 | 2 | 5 | 61 |
| golang.org/x/crypto | 1 | 2 | 2 | 8 |
| golang.org/x/sys | 1 | 2 | 3 | 41 |
| golang.org/x/net | 1 | 2 | 3 | 10 |
| github.com/aws/aws-sdk-go-v2/config | 1 | 2 | 3 | 21 |
| github.com/infobloxopen/go-trees | 1 | 1 | 2 | 14 |
| github.com/Azure/go-autorest/autorest/azure/auth | 1 | 1 | 1 | 30 |
| github.com/Azure/go-autorest/autorest | 1 | 1 | 2 | 15 |
| github.com/Azure/azure-sdk-for-go | 1 | 1 | 3 | 117 |
| k8s.io/klog/v2 | 1 | 1 | 1 | 3 |
| github.com/go-logr/logr | 1 | 1 | 3 | 13 |
| google.golang.org/api | 1 | 1 | 5 | 134 |
| go.uber.org/automaxprocs | 1 | 1 | 1 | 5 |
| github.com/prometheus/exporter-toolkit | 1 | 1 | 2 | 15 |
| github.com/hashicorp/nomad/api | 1 | 1 | 5 | 59 |
| github.com/grpc-ecosystem/grpc-opentracing | 1 | 1 | 1 | 5 |
| github.com/apparentlymart/go-cidr | 1 | 1 | 1 | 3 |
| go.etcd.io/etcd/api/v3 | 1 | 1 | 2 | 17 |
| go.etcd.io/etcd/client/v3 | 1 | 1 | 2 | 30 |
| github.com/openzipkin/zipkin-go | 1 | 1 | 1 | 24 |
| github.com/openzipkin-contrib/zipkin-go-opentracing | 1 | 1 | 1 | 6 |
| github.com/DataDog/dd-trace-go/v2 | 1 | 1 | 2 | 57 |
| go.etcd.io/bbolt | 1 | 1 | 2 | 51 |
| github.com/prometheus/common | 1 | 1 | 1 | 4 |
| github.com/oschwald/geoip2-golang/v2 | 1 | 1 | 3 | 49 |
| github.com/aws/aws-sdk-go-v2/service/route53 | 1 | 1 | 4 | 95 |
| github.com/aws/aws-sdk-go-v2 | 1 | 1 | 3 | 35 |
| github.com/aws/aws-sdk-go-v2/feature/ec2/imds | 1 | 1 | 1 | 7 |
| github.com/aws/aws-sdk-go-v2/credentials | 1 | 1 | 1 | 3 |
| github.com/hashicorp/golang-lru/v2 | 1 | 1 | 3 | 11 |
| github.com/aws/aws-sdk-go-v2/service/secretsmanager | 1 | 1 | 1 | 8 |
| github.com/stretchr/testify | 1 | 1 | 1 | 13 |
| github.com/farsightsec/golang-framestream | 1 | 1 | 3 | 38 |
| github.com/letsencrypt/pebble/v2 | 1 | 1 | 1 | 21 |
| go.uber.org/zap | 1 | 1 | 1 | 53 |
| github.com/mholt/acmez/v3 | 1 | 1 | 2 | 19 |
| github.com/caddyserver/certmagic | 1 | 1 | 1 | 54 |

#### 5.2.1 Most Spread External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| github.com/golang/go/src | 1 | 5 | 6 | 59 |
| github.com/miekg/dns | 1 | 3 | 3 | 18 |
| github.com/coredns/caddy | 1 | 2 | 2 | 6 |
| google.golang.org/grpc | 1 | 1 | 1 | 43 |
| google.golang.org/protobuf | 1 | 1 | 1 | 67 |
| golang.org/x/sys | 1 | 1 | 1 | 7 |
| github.com/opentracing/opentracing-go | 1 | 1 | 1 | 4 |

#### 5.2.2 Most Spread External Artifacts - Normalized Names

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| github.com.golang.go.src | 1 | 101 | 630 | 28457 |
| github.com.miekg.dns | 1 | 74 | 401 | 23841 |
| github.com.coredns.caddy | 1 | 68 | 216 | 2548 |
| github.com.prometheus.client_golang | 1 | 23 | 56 | 773 |
| github.com.opentracing.opentracing-go | 1 | 6 | 10 | 171 |
| k8s.io.api | 1 | 4 | 22 | 605 |
| github.com.quic-go.quic-go | 1 | 4 | 10 | 467 |
| google.golang.org.grpc | 1 | 4 | 7 | 193 |
| k8s.io.client-go | 1 | 3 | 9 | 429 |
| k8s.io.apimachinery | 1 | 3 | 20 | 506 |
| github.com.prometheus.client_model | 1 | 3 | 3 | 85 |
| github.com.dnstap.golang-dnstap | 1 | 3 | 11 | 262 |
| github.com.pires.go-proxyproto | 1 | 3 | 13 | 368 |
| google.golang.org.protobuf | 1 | 3 | 3 | 73 |
| sigs.k8s.io.mcs-api | 1 | 2 | 10 | 217 |
| github.com.expr-lang.expr | 1 | 2 | 5 | 61 |
| golang.org.x.crypto | 1 | 2 | 2 | 8 |
| golang.org.x.sys | 1 | 2 | 3 | 41 |
| golang.org.x.net | 1 | 2 | 3 | 10 |
| github.com.aws.aws-sdk-go-v2.config | 1 | 2 | 3 | 21 |
| github.com.infobloxopen.go-trees | 1 | 1 | 2 | 14 |
| github.com.Azure.go-autorest.autorest.azure.auth | 1 | 1 | 1 | 30 |
| github.com.Azure.go-autorest.autorest | 1 | 1 | 2 | 15 |
| github.com.Azure.azure-sdk-for-go | 1 | 1 | 3 | 117 |
| k8s.io.klog.v2 | 1 | 1 | 1 | 3 |
| github.com.go-logr.logr | 1 | 1 | 3 | 13 |
| google.golang.org.api | 1 | 1 | 5 | 134 |
| go.uber.org.automaxprocs | 1 | 1 | 1 | 5 |
| github.com.prometheus.exporter-toolkit | 1 | 1 | 2 | 15 |
| github.com.hashicorp.nomad.api | 1 | 1 | 5 | 59 |
| github.com.grpc-ecosystem.grpc-opentracing | 1 | 1 | 1 | 5 |
| github.com.apparentlymart.go-cidr | 1 | 1 | 1 | 3 |
| go.etcd.io.etcd.api.v3 | 1 | 1 | 2 | 17 |
| go.etcd.io.etcd.client.v3 | 1 | 1 | 2 | 30 |
| github.com.openzipkin.zipkin-go | 1 | 1 | 1 | 24 |
| github.com.openzipkin-contrib.zipkin-go-opentracing | 1 | 1 | 1 | 6 |
| github.com.DataDog.dd-trace-go.v2 | 1 | 1 | 2 | 57 |
| go.etcd.io.bbolt | 1 | 1 | 2 | 51 |
| github.com.prometheus.common | 1 | 1 | 1 | 4 |
| github.com.oschwald.geoip2-golang.v2 | 1 | 1 | 3 | 49 |
| github.com.aws.aws-sdk-go-v2.service.route53 | 1 | 1 | 4 | 95 |
| github.com.aws.aws-sdk-go-v2 | 1 | 1 | 3 | 35 |
| github.com.aws.aws-sdk-go-v2.feature.ec2.imds | 1 | 1 | 1 | 7 |
| github.com.aws.aws-sdk-go-v2.credentials | 1 | 1 | 1 | 3 |
| github.com.hashicorp.golang-lru.v2 | 1 | 1 | 3 | 11 |
| github.com.aws.aws-sdk-go-v2.service.secretsmanager | 1 | 1 | 1 | 8 |
| github.com.stretchr.testify | 1 | 1 | 1 | 13 |
| github.com.farsightsec.golang-framestream | 1 | 1 | 3 | 38 |
| github.com.letsencrypt.pebble.v2 | 1 | 1 | 1 | 21 |
| go.uber.org.zap | 1 | 1 | 1 | 53 |
| github.com.mholt.acmez.v3 | 1 | 1 | 2 | 19 |
| github.com.caddyserver.certmagic | 1 | 1 | 1 | 54 |

### 5.3 External Artifact Usage per Internal Artifact (Top)

Internal artifacts ranked by the rate of modules with external dependencies.

| internalArtifactName | artifactModules | numberOfModulesUsingExternal | numberOfExternalArtifacts | modulesUsingExternalRate |
| --- | --- | --- | --- | --- |
| coredns | 106 | 104 | 52 | 0.9811320754716981 |

### 5.4 External Artifact Usage per Internal Module

Internal modules ranked by the number of distinct external artifacts they depend on.

| internalModuleName | internalArtifactName | numberOfExternalArtifacts | numberOfExternalTypes | totalReferenceCount |
| --- | --- | --- | --- | --- |
| test | coredns | 13 | 710 | 6569 |
| dnsserver | coredns | 10 | 538 | 4645 |
| kubernetes | coredns | 10 | 412 | 3827 |
| route53 | coredns | 8 | 142 | 508 |
| dnssec | coredns | 7 | 180 | 1336 |
| dnstap | coredns | 7 | 178 | 821 |
| forward | coredns | 7 | 316 | 2078 |
| object | coredns | 7 | 223 | 628 |
| tls | coredns | 7 | 224 | 880 |
| trace | coredns | 7 | 141 | 495 |
| azure | coredns | 6 | 273 | 1209 |
| grpc | coredns | 6 | 173 | 611 |
| acl | coredns | 5 | 60 | 388 |
| etcd | coredns | 5 | 89 | 205 |
| metrics | coredns | 5 | 204 | 647 |
| nomad | coredns | 5 | 115 | 450 |
| plugin | coredns | 5 | 135 | 1052 |
| proxy | coredns | 5 | 340 | 2442 |
| proxyproto | coredns | 5 | 141 | 1126 |
| template | coredns | 5 | 150 | 1394 |
| autopath | coredns | 4 | 68 | 211 |
| cache | coredns | 4 | 194 | 3546 |
| clouddns | coredns | 4 | 112 | 514 |
| dns64 | coredns | 4 | 99 | 997 |
| dynupdate | coredns | 4 | 240 | 1961 |
| geoip | coredns | 4 | 77 | 238 |
| hosts | coredns | 4 | 149 | 600 |
| k8s_external | coredns | 4 | 99 | 788 |
| local | coredns | 4 | 80 | 444 |
| shed | coredns | 4 | 109 | 447 |
| sign | coredns | 4 | 138 | 647 |
| siit | coredns | 4 | 102 | 1811 |
| view | coredns | 4 | 34 | 125 |
| any | coredns | 3 | 47 | 113 |
| auto | coredns | 3 | 109 | 581 |
| bufsize | coredns | 3 | 30 | 85 |
| cancel | coredns | 3 | 31 | 83 |
| chaos | coredns | 3 | 52 | 129 |
| cidr | coredns | 3 | 23 | 61 |
| coremain | coredns | 3 | 79 | 296 |
| debug | coredns | 3 | 30 | 85 |
| erratic | coredns | 3 | 68 | 229 |
| errors | coredns | 3 | 64 | 294 |
| file | coredns | 3 | 224 | 2485 |
| header | coredns | 3 | 29 | 131 |
| health | coredns | 3 | 121 | 285 |
| loadbalance | coredns | 3 | 120 | 673 |
| log | coredns | 3 | 162 | 923 |
| loop | coredns | 3 | 50 | 176 |
| metadata | coredns | 3 | 24 | 94 |
| minimal | coredns | 3 | 35 | 119 |
| msg | coredns | 3 | 102 | 428 |
| nsid | coredns | 3 | 39 | 169 |
| parse | coredns | 3 | 34 | 118 |
| pb | coredns | 3 | 68 | 134 |
| ready | coredns | 3 | 72 | 304 |
| reload | coredns | 3 | 72 | 210 |
| rewrite | coredns | 3 | 183 | 3299 |
| secondary | coredns | 3 | 74 | 450 |
| transfer | coredns | 3 | 98 | 567 |
| tsig | coredns | 3 | 113 | 597 |
| vars | coredns | 3 | 59 | 187 |
| whoami | coredns | 3 | 47 | 122 |
| bind | coredns | 2 | 35 | 69 |
| catalog | coredns | 2 | 34 | 100 |
| deprecated | coredns | 2 | 6 | 8 |
| dnstest | coredns | 2 | 38 | 182 |
| dnsutil | coredns | 2 | 56 | 248 |
| doh | coredns | 2 | 48 | 171 |
| edns | coredns | 2 | 32 | 84 |
| expression | coredns | 2 | 14 | 28 |
| fuzz | coredns | 2 | 6 | 8 |
| grpc_server | coredns | 2 | 24 | 53 |
| https | coredns | 2 | 26 | 62 |
| https3 | coredns | 2 | 24 | 53 |
| multisocket | coredns | 2 | 17 | 38 |
| nonwriter | coredns | 2 | 10 | 22 |
| pprof | coredns | 2 | 68 | 176 |
| quic | coredns | 2 | 24 | 72 |
| rcode | coredns | 2 | 8 | 13 |
| replacer | coredns | 2 | 52 | 191 |
| request | coredns | 2 | 102 | 622 |
| response | coredns | 2 | 44 | 176 |
| reuseport | coredns | 2 | 16 | 29 |
| root | coredns | 2 | 27 | 55 |
| timeouts | coredns | 2 | 20 | 41 |
| tree | coredns | 2 | 62 | 272 |
| upstream | coredns | 2 | 7 | 10 |
| durations | coredns | 1 | 14 | 29 |
| fall | coredns | 1 | 5 | 22 |
| freq | coredns | 1 | 18 | 63 |
| rand | coredns | 1 | 23 | 60 |
| rrutil | coredns | 1 | 4 | 10 |
| singleflight | coredns | 1 | 23 | 48 |
| uniq | coredns | 1 | 9 | 16 |
| up | coredns | 1 | 18 | 46 |

### 5.5 SCIP Charts


![Scip_Top_external_artifacts_by_symbols_above_threshold](./Scip_Top_external_artifacts_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_by_symbols_others_drilldown](./Scip_Top_external_artifacts_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_by_modules_above_threshold](./Scip_Top_external_artifacts_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_by_modules_others_drilldown](./Scip_Top_external_artifacts_by_modules_others_drilldown.svg)

![Scip_Most_spread_artifacts_by_symbols_above_threshold](./Scip_Most_spread_artifacts_by_symbols_above_threshold.svg)

![Scip_Most_spread_artifacts_by_modules_above_threshold](./Scip_Most_spread_artifacts_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_symbols_above_threshold](./Scip_Top_external_artifacts_excluding_tests_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_modules_above_threshold](./Scip_Top_external_artifacts_excluding_tests_by_modules_above_threshold.svg)

![Scip_Most_spread_artifacts_excluding_tests_by_symbols_above_threshold](./Scip_Most_spread_artifacts_excluding_tests_by_symbols_above_threshold.svg)

![Scip_Most_spread_artifacts_excluding_tests_by_modules_above_threshold](./Scip_Most_spread_artifacts_excluding_tests_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_normalized_by_symbols_above_threshold](./Scip_Top_external_artifacts_normalized_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_normalized_by_symbols_others_drilldown](./Scip_Top_external_artifacts_normalized_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_normalized_by_modules_above_threshold](./Scip_Top_external_artifacts_normalized_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_normalized_by_modules_others_drilldown](./Scip_Top_external_artifacts_normalized_by_modules_others_drilldown.svg)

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
