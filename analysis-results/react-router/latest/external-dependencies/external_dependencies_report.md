---
title: "External Dependencies Report"
generated: "2026-12-01"
model_version: "v6.0.0"
dataset: "react-router-7.18.7"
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

| externalModuleName | numberOfExternalCallerModules | numberOfExternalCallerElements | numberOfExternalDeclarationCalls | numberOfExternalDeclarationCallsWeighted | allModules | allInternalElements | exampleStories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| node | 22 | 30 | 263 | 422 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <ManifestChunk.file> from external module <node>","<reactRouterVitePlugin> of module <vite> imports <ResolvedConfig.configFile> from external module <node>","<reactRouterVitePlugin> of module <vite> imports <ConfigEnv.isSsrBuild> from external module <node>","<reactRouterVitePlugin> of module <vite> imports <Environment.config> from external module <node>"] |
| @types/process | 19 | 21 | 48 | 139 | 141 | 652 | ["<Context> of module <create-react-router> imports <global.NodeJS.ReadStream> from external module <process>","<Context> of module <create-react-router> imports <global.NodeJS.WriteStream> from external module <process>","<renderLoadingIndicator> of module <loading-indicator> imports <global.NodeJS.ReadStream> from external module <process>","<renderLoadingIndicator> of module <loading-indicator> imports <global.NodeJS.WriteStream> from external module <process>"] |
| dist | 17 | 27 | 104 | 296 | 141 | 652 | ["<Cookie> of module <react-router> imports <ParseOptions> from external module <dist>","<Cookie> of module <react-router> imports <SerializeOptions> from external module <dist>","<Cookie> of module <cookies> imports <ParseOptions> from external module <dist>","<Cookie> of module <cookies> imports <SerializeOptions> from external module <dist>"] |
| @types/path | 14 | 20 | 55 | 122 | 141 | 652 | ["<stripDirectoryFromPath> of module <utils> imports <path.PlatformPath.sep> from external module <path>","<getDirectoryFilesRecursive> of module <utils> imports <path.PlatformPath.sep> from external module <path>","<createFileSessionStorage> of module <react-router-node> imports <path.PlatformPath.dirname> from external module <path>","<createFileSessionStorage> of module <fileStorage> imports <path.PlatformPath.dirname> from external module <path>"] |
| node:fs | 10 | 12 | 26 | 49 | 141 | 652 | ["<ensureDirectory> of module <utils> imports <.promises> from external module <node:fs>","<ensureDirectory> of module <utils> imports <node:fs> from external module <node:fs>","<fileExists> of module <utils> imports <node:fs> from external module <node:fs>","<fileExists> of module <utils> imports <.promises> from external module <node:fs>"] |
| picocolors | 10 | 11 | 14 | 85 | 141 | 652 | ["<color> of module <utils> imports <picocolors> from external module <picocolors>","<reactRouterVitePlugin> of module <vite> imports <picocolors> from external module <picocolors>","<reactRouterVitePlugin> of module <plugin> imports <picocolors> from external module <picocolors>","<reactRouterRSCVitePlugin> of module <plugin> imports <picocolors> from external module <picocolors>"] |
| promises | 9 | 13 | 37 | 59 | 141 | 652 | ["<ensureDirectory> of module <utils> imports <.mkdir> from external module <promises>","<getDirectoryFilesRecursive> of module <utils> imports <readdir> from external module <promises>","<fileExists> of module <utils> imports <.stat> from external module <promises>","<directoryExists> of module <utils> imports <.stat> from external module <promises>"] |
| @types/react | 8 | 24 | 91 | 292 | 141 | 652 | ["<AwaitContextProvider> of module <react-router> imports <React.Context.Provider> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.ProviderProps> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.FunctionComponentElement> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.createElement> from external module <react>"] |
| @types/module | 7 | 8 | 9 | 11 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <global.NodeJS.Require.resolve> from external module <module>","<reactRouterVitePlugin> of module <plugin> imports <global.NodeJS.Require.resolve> from external module <module>","<generateEntry> of module <commands> imports <global.NodeJS.Require.resolve> from external module <module>","<run> of module <run> imports <global.NodeJS.Require.main> from external module <module>"] |
| http | 7 | 6 | 16 | 22 | 141 | 652 | ["<createRequestListener> of module <server> imports <RequestListener> from external module <http>","<createRequestListener> of module <react-router-node> imports <RequestListener> from external module <http>","<createRemixHeaders> of module <server> imports <IncomingHttpHeaders> from external module <http>","<reactRouterVitePlugin> of module <vite> imports <ServerResponse.end> from external module <http>"] |
| node:path | 7 | 11 | 11 | 28 | 141 | 652 | ["<stripDirectoryFromPath> of module <utils> imports <node:path> from external module <node:path>","<getDirectoryFilesRecursive> of module <utils> imports <node:path> from external module <node:path>","<pathContains> of module <utils> imports <node:path> from external module <node:path>","<stop> of module <profiler> imports <node:path> from external module <node:path>"] |
| @types/babel__generator | 6 | 8 | 13 | 15 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <GeneratorResult> from external module <babel__generator>","<reactRouterVitePlugin> of module <vite> imports <GeneratorResult.code> from external module <babel__generator>","<reactRouterVitePlugin> of module <plugin> imports <GeneratorResult> from external module <babel__generator>","<reactRouterVitePlugin> of module <plugin> imports <GeneratorResult.code> from external module <babel__generator>"] |
| @types/buffer | 6 | 4 | 12 | 13 | 141 | 652 | ["<createFileSessionStorage> of module <react-router-node> imports <global.BufferConstructor.from> from external module <buffer>","<createFileSessionStorage> of module <react-router-node> imports <global.Buffer.toString> from external module <buffer>","<createFileSessionStorage> of module <fileStorage> imports <global.BufferConstructor.from> from external module <buffer>","<createFileSessionStorage> of module <fileStorage> imports <global.Buffer.toString> from external module <buffer>"] |
| fs | 6 | 6 | 17 | 27 | 141 | 652 | ["<fileExists> of module <utils> imports <Stats.isFile> from external module <fs>","<directoryExists> of module <utils> imports <Stats.isDirectory> from external module <fs>","<reactRouterVitePlugin> of module <vite> imports <Dirent.parentPath> from external module <fs>","<reactRouterVitePlugin> of module <vite> imports <Dirent.path> from external module <fs>"] |
| readline | 6 | 6 | 10 | 98 | 141 | 652 | ["<ConfirmPrompt> of module <prompts-confirm> imports <Key> from external module <readline>","<MultiSelectPrompt> of module <prompts-multi-select> imports <Key> from external module <readline>","<Prompt> of module <prompts-prompt-base> imports <Interface.close> from external module <readline>","<Prompt> of module <prompts-prompt-base> imports <Key> from external module <readline>"] |
| sisteransi | 6 | 6 | 27 | 270 | 141 | 652 | ["<ConfirmPrompt> of module <prompts-confirm> imports <cursor.to> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <erase> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <erase.line> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <cursor.hide> from external module <sisteransi>"] |
| @babel/lib | 5 | 7 | 65 | 143 | 141 | 652 | ["<transpile> of module <useJavascript> imports <lib> from external module <lib>","<transpile> of module <useJavascript> imports <lib> from external module <lib>","<removeExports> of module <remove-exports> imports <ExportNamedDeclaration.specifiers> from external module <lib>","<removeExports> of module <remove-exports> imports <MemberExpression.object> from external module <lib>"] |
| @types/pick | 5 | 5 | 9 | 9 | 141 | 652 | ["<route> of module <routes> imports <pick> from external module <pick>","<route> of module <routes> imports <pick> from external module <pick>","<layout> of module <routes> imports <pick> from external module <pick>","<layout> of module <routes> imports <pick> from external module <pick>"] |
| lexer | 4 | 3 | 6 | 6 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <init> from external module <lexer>","<reactRouterVitePlugin> of module <plugin> imports <init> from external module <lexer>","<reactRouterRSCVitePlugin> of module <plugin> imports <init> from external module <lexer>","<reactRouterRSCVitePlugin> of module <vite> imports <init> from external module <lexer>"] |
| @cloudflare/workers-types | 3 | 5 | 52 | 68 | 141 | 652 | ["<GetLoadContextFunction> of module <react-router-cloudflare> imports <CfProperties> from external module <workers-types>","<GetLoadContextFunction> of module <react-router-cloudflare> imports <EventContext> from external module <workers-types>","<GetLoadContextFunction> of module <react-router-cloudflare> imports <CacheStorage> from external module <workers-types>","<GetLoadContextFunction> of module <react-router-cloudflare> imports <Request> from external module <workers-types>"] |
| @types/babel__core | 3 | 2 | 8 | 9 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <BabelFileResult.map> from external module <babel__core>","<reactRouterVitePlugin> of module <vite> imports <transformAsync> from external module <babel__core>","<reactRouterVitePlugin> of module <vite> imports <BabelFileResult.code> from external module <babel__core>","<reactRouterVitePlugin> of module <plugin> imports <BabelFileResult.map> from external module <babel__core>"] |
| @types/babel__traverse | 3 | 3 | 17 | 49 | 141 | 652 | ["<removeExports> of module <remove-exports> imports <NodePath.node> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.remove> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.isProgram> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.parentPath> from external module <babel__traverse>"] |
| node:process | 3 | 7 | 7 | 128 | 141 | 652 | ["<Context> of module <create-react-router> imports <node:process> from external module <node:process>","<PromptOptions> of module <prompts-prompt-base> imports <node:process> from external module <node:process>","<Prompt> of module <prompts-prompt-base> imports <node:process> from external module <node:process>","<stderr> of module <utils> imports <node:process> from external module <node:process>"] |
| node:url | 3 | 2 | 4 | 6 | 141 | 652 | ["<copyTemplate> of module <copy-template> imports <.fileURLToPath> from external module <node:url>","<copyTemplate> of module <copy-template> imports <node:url> from external module <node:url>","<reactRouterVitePlugin> of module <vite> imports <.pathToFileURL> from external module <node:url>","<reactRouterVitePlugin> of module <plugin> imports <.pathToFileURL> from external module <node:url>"] |
| @architect/functions | 2 | 1 | 4 | 4 | 141 | 652 | ["<createArcTableSessionStorage> of module <react-router-architect> imports <functions> from external module <functions>","<createArcTableSessionStorage> of module <react-router-architect> imports <tables> from external module <functions>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <functions> from external module <functions>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <tables> from external module <functions>"] |
| @architect/tables | 2 | 1 | 6 | 10 | 141 | 652 | ["<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.put> from external module <tables>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.delete> from external module <tables>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.get> from external module <tables>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.put> from external module <tables>"] |
| @babel/babel-parser | 2 | 2 | 3 | 5 | 141 | 652 | ["<removeExports> of module <remove-exports> imports <ParseResult> from external module <babel-parser>","<decorateComponentExportsWithProps> of module <with-props> imports <ParseResult.program> from external module <babel-parser>","<decorateComponentExportsWithProps> of module <with-props> imports <ParseResult> from external module <babel-parser>"] |
| @mjackson/node-fetch-server | 2 | 2 | 4 | 20 | 141 | 652 | ["<RequestListenerOptions> of module <react-router-node> imports <ClientAddress> from external module <node-fetch-server>","<RequestListenerOptions> of module <server> imports <ClientAddress> from external module <node-fetch-server>","<createRequestListener> of module <server> imports <createRequestListener> from external module <node-fetch-server>","<createRequestListener> of module <react-router-node> imports <createRequestListener> from external module <node-fetch-server>"] |
| @types/api-gateway-proxy | 2 | 5 | 24 | 34 | 141 | 652 | ["<RequestHandler> of module <react-router-architect> imports <APIGatewayProxyEventV2> from external module <api-gateway-proxy>","<RequestHandler> of module <react-router-architect> imports <APIGatewayProxyResultV2> from external module <api-gateway-proxy>","<RequestHandler> of module <react-router-architect> imports <APIGatewayEventRequestContextV2> from external module <api-gateway-proxy>","<RequestHandler> of module <server> imports <APIGatewayProxyEventV2> from external module <api-gateway-proxy>"] |
| @types/express | 2 | 4 | 26 | 30 | 141 | 652 | ["<RequestHandler> of module <react-router-express> imports <e.Response> from external module <express>","<RequestHandler> of module <react-router-express> imports <e.NextFunction> from external module <express>","<RequestHandler> of module <react-router-express> imports <e.Request> from external module <express>","<RequestHandler> of module <server> imports <e.Response> from external module <express>"] |
| @types/express-serve-static-core | 2 | 3 | 6 | 6 | 141 | 652 | ["<RequestHandler> of module <react-router-express> imports <ParamsDictionary> from external module <express-serve-static-core>","<RequestHandler> of module <server> imports <ParamsDictionary> from external module <express-serve-static-core>","<GetLoadContextFunction> of module <server> imports <ParamsDictionary> from external module <express-serve-static-core>","<GetLoadContextFunction> of module <react-router-express> imports <ParamsDictionary> from external module <express-serve-static-core>"] |
| @types/handler | 2 | 1 | 4 | 4 | 141 | 652 | ["<RequestHandler> of module <react-router-architect> imports <Callback> from external module <handler>","<RequestHandler> of module <react-router-architect> imports <Context> from external module <handler>","<RequestHandler> of module <server> imports <Callback> from external module <handler>","<RequestHandler> of module <server> imports <Context> from external module <handler>"] |
| @types/jsesc | 2 | 1 | 2 | 4 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <jsesc> from external module <jsesc>","<reactRouterVitePlugin> of module <plugin> imports <jsesc> from external module <jsesc>"] |
| @types/qs | 2 | 3 | 5 | 5 | 141 | 652 | ["<RequestHandler> of module <react-router-express> imports <QueryString.ParsedQs> from external module <qs>","<RequestHandler> of module <server> imports <QueryString.ParsedQs> from external module <qs>","<GetLoadContextFunction> of module <server> imports <QueryString.ParsedQs> from external module <qs>","<GetLoadContextFunction> of module <react-router-express> imports <QueryString.ParsedQs> from external module <qs>"] |
| @types/stream | 2 | 3 | 14 | 16 | 141 | 652 | ["<createReadableStreamFromReadable> of module <react-router-node> imports <Stream.Readable> from external module <stream>","<createReadableStreamFromReadable> of module <stream> imports <Stream.Readable> from external module <stream>","<writeReadableStreamToWritable> of module <stream> imports <Stream.Writable.write> from external module <stream>","<writeReadableStreamToWritable> of module <stream> imports <Stream.Writable.end> from external module <stream>"] |
| async_hooks | 2 | 4 | 8 | 8 | 141 | 652 | ["<redirect> of module <react-router> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<redirect> of module <server> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<redirectDocument> of module <react-router> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<redirectDocument> of module <server> imports <AsyncLocalStorage.getStore> from external module <async_hooks>"] |
| cli | 2 | 1 | 2 | 4 | 141 | 652 | ["<cloudflareDevProxyVitePlugin> of module <cloudflare> imports <GetPlatformProxyOptions> from external module <cli>","<cloudflareDevProxyVitePlugin> of module <cloudflare-dev-proxy> imports <GetPlatformProxyOptions> from external module <cli>"] |
| crypto | 2 | 1 | 4 | 4 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <Hash.update> from external module <crypto>","<reactRouterVitePlugin> of module <vite> imports <Hash.digest> from external module <crypto>","<reactRouterVitePlugin> of module <plugin> imports <Hash.update> from external module <crypto>","<reactRouterVitePlugin> of module <plugin> imports <Hash.digest> from external module <crypto>"] |
| esm | 2 | 2 | 6 | 7 | 141 | 652 | ["<createConfigLoader> of module <config> imports <esm> from external module <esm>","<createConfigLoader> of module <config> imports <_default.watch> from external module <esm>","<createConfigLoader> of module <config> imports <FSWatcher.add> from external module <esm>","<createConfigLoader> of module <config> imports <FSWatcher.unwatch> from external module <esm>"] |
| module-runner | 2 | 1 | 2 | 2 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <ModuleRunner.import> from external module <module-runner>","<reactRouterVitePlugin> of module <plugin> imports <ModuleRunner.import> from external module <module-runner>"] |
| node:crypto | 2 | 1 | 2 | 2 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <createHash> from external module <node:crypto>","<reactRouterVitePlugin> of module <plugin> imports <createHash> from external module <node:crypto>"] |
| rollup | 2 | 1 | 6 | 10 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <PluginContext.resolve> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <PluginContext.environment> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <ResolvedId.id> from external module <rollup>","<reactRouterVitePlugin> of module <plugin> imports <PluginContext.resolve> from external module <rollup>"] |
| url | 2 | 1 | 2 | 4 | 141 | 652 | ["<reactRouterVitePlugin> of module <vite> imports <URL.href> from external module <url>","<reactRouterVitePlugin> of module <plugin> imports <URL.href> from external module <url>"] |
| @types/APIGatewayProxyEventHeaders."content-type | 1 | 1 | 1 | 1 | 141 | 652 | ["<createReactRouterRequest> of module <server> imports <APIGatewayProxyEventHeaders.\"content-type\"> from external module <APIGatewayProxyEventHeaders.\"content-type>"] |
| @types/APIGatewayProxyEventHeaders."x-forwarded-host | 1 | 1 | 1 | 1 | 141 | 652 | ["<createReactRouterRequest> of module <server> imports <APIGatewayProxyEventHeaders.\"x-forwarded-host\"> from external module <APIGatewayProxyEventHeaders.\"x-forwarded-host>"] |
| @types/events | 1 | 1 | 1 | 1 | 141 | 652 | ["<Prompt> of module <prompts-prompt-base> imports <EventEmitter> from external module <events>"] |
| @types/isEqual | 1 | 1 | 1 | 2 | 141 | 652 | ["<createConfigLoader> of module <config> imports <isEqual> from external module <isEqual>"] |
| @types/kebabCase | 1 | 1 | 1 | 1 | 141 | 652 | ["<getEnvironmentOptionsResolvers> of module <plugin> imports <kebabCase> from external module <kebabCase>"] |
| @types/semver | 1 | 1 | 2 | 2 | 141 | 652 | ["<run> of module <run> imports <major> from external module <semver>","<run> of module <run> imports <semver> from external module <semver>"] |
| @types/timers | 1 | 1 | 1 | 12 | 141 | 652 | ["<SelectPrompt> of module <prompts-select> imports <global.NodeJS.Timeout> from external module <timers>"] |
| arg | 1 | 1 | 2 | 3 | 141 | 652 | ["<run> of module <run> imports <arg.Result._> from external module <arg>","<run> of module <run> imports <arg> from external module <arg>"] |
| arg.Result."--no-typescript | 1 | 1 | 1 | 1 | 141 | 652 | ["<run> of module <run> imports <arg.Result.\"--no-typescript\"> from external module <arg.Result.\"--no-typescript>"] |
| exit-hook | 1 | 1 | 1 | 1 | 141 | 652 | ["<dev> of module <commands> imports <exit-hook> from external module <exit-hook>"] |
| inspector | 1 | 3 | 4 | 6 | 141 | 652 | ["<stop> of module <profiler> imports <Session.post> from external module <inspector>","<getSession> of module <profiler> imports <Session> from external module <inspector>","<start> of module <profiler> imports <Session.post> from external module <inspector>","<start> of module <profiler> imports <Session.connect> from external module <inspector>"] |
| node:child_process | 1 | 1 | 1 | 1 | 141 | 652 | ["<resolveEntryFiles> of module <config> imports <execSync> from external module <node:child_process>"] |
| node:inspector | 1 | 1 | 1 | 1 | 141 | 652 | ["<start> of module <profiler> imports <.Session> from external module <node:inspector>"] |
| node:readline | 1 | 1 | 3 | 48 | 141 | 652 | ["<Prompt> of module <prompts-prompt-base> imports <node:readline> from external module <node:readline>","<Prompt> of module <prompts-prompt-base> imports <.emitKeypressEvents> from external module <node:readline>","<Prompt> of module <prompts-prompt-base> imports <.createInterface> from external module <node:readline>"] |
| p-map | 1 | 1 | 1 | 1 | 141 | 652 | ["<prerender> of module <prerender> imports <p-map> from external module <p-map>"] |
| prettier | 1 | 1 | 2 | 2 | 141 | 652 | ["<transpile> of module <useJavascript> imports <prettier> from external module <prettier>","<transpile> of module <useJavascript> imports <format> from external module <prettier>"] |
| server | 1 | 2 | 4 | 4 | 141 | 652 | ["<createContext> of module <vite-node> imports <ViteNodeServer.getSourceMap> from external module <server>","<createContext> of module <vite-node> imports <ViteNodeServer.fetchModule> from external module <server>","<createContext> of module <vite-node> imports <ViteNodeServer.resolveId> from external module <server>","<Context> of module <vite-node> imports <ViteNodeServer> from external module <server>"] |
| types | 1 | 1 | 1 | 2 | 141 | 652 | ["<color> of module <utils> imports <Formatter> from external module <types>"] |

### 3.2 Most Used External Namespaces

Groups by namespace to reveal declaration-level coupling within npm packages.

| externalNamespaceName | numberOfExternalCallerModules | numberOfExternalCallerElements | numberOfExternalDeclarationCalls | numberOfExternalDeclarationCallsWeighted | allModules | allInternalElements | exampleStories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| no namespace | 53 | 97 | 595 | 1607 | 141 | 652 | ["<copyTemplate> of module <copy-template> imports <.fileURLToPath> from external namespace <>","<copyTemplate> of module <copy-template> imports <node:url> from external namespace <>","<Context> of module <create-react-router> imports <node:process> from external namespace <>","<ConfirmPrompt> of module <prompts-confirm> imports <cursor.to> from external namespace <>"] |
| @types | 51 | 94 | 351 | 778 | 141 | 652 | ["<Context> of module <create-react-router> imports <global.NodeJS.ReadStream> from external namespace <@types>","<Context> of module <create-react-router> imports <global.NodeJS.WriteStream> from external namespace <@types>","<renderLoadingIndicator> of module <loading-indicator> imports <global.NodeJS.ReadStream> from external namespace <@types>","<renderLoadingIndicator> of module <loading-indicator> imports <global.NodeJS.WriteStream> from external namespace <@types>"] |
| @babel | 5 | 7 | 68 | 148 | 141 | 652 | ["<transpile> of module <useJavascript> imports <lib> from external namespace <@babel>","<transpile> of module <useJavascript> imports <lib> from external namespace <@babel>","<removeExports> of module <remove-exports> imports <ExportNamedDeclaration.specifiers> from external namespace <@babel>","<removeExports> of module <remove-exports> imports <MemberExpression.object> from external namespace <@babel>"] |
| @cloudflare | 3 | 5 | 52 | 68 | 141 | 652 | ["<GetLoadContextFunction> of module <react-router-cloudflare> imports <CfProperties> from external namespace <@cloudflare>","<GetLoadContextFunction> of module <react-router-cloudflare> imports <EventContext> from external namespace <@cloudflare>","<GetLoadContextFunction> of module <react-router-cloudflare> imports <CacheStorage> from external namespace <@cloudflare>","<GetLoadContextFunction> of module <react-router-cloudflare> imports <Request> from external namespace <@cloudflare>"] |
| @architect | 2 | 1 | 10 | 14 | 141 | 652 | ["<createArcTableSessionStorage> of module <react-router-architect> imports <functions> from external namespace <@architect>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.put> from external namespace <@architect>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.delete> from external namespace <@architect>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.get> from external namespace <@architect>"] |
| @mjackson | 2 | 2 | 4 | 20 | 141 | 652 | ["<RequestListenerOptions> of module <react-router-node> imports <ClientAddress> from external namespace <@mjackson>","<RequestListenerOptions> of module <server> imports <ClientAddress> from external namespace <@mjackson>","<createRequestListener> of module <server> imports <createRequestListener> from external namespace <@mjackson>","<createRequestListener> of module <react-router-node> imports <createRequestListener> from external namespace <@mjackson>"] |

### 3.3 Most Spread External Modules

External modules referenced from the highest number of **different internal TypeScript modules**.

| externalModuleName | numberOfInternalModules | sumNumberOfUsedExternalDeclarations | minNumberOfUsedExternalDeclarations | maxNumberOfUsedExternalDeclarations | medNumberOfUsedExternalDeclarations | avgNumberOfUsedExternalDeclarations | stdNumberOfUsedExternalDeclarations | sumNumberOfInternalElements | minNumberOfInternalElements | maxNumberOfInternalElements | medNumberOfInternalElements | avgNumberOfInternalElements | stdNumberOfInternalElements | minNumberOfInternalElementsPercentage | maxNumberOfInternalElementsPercentage | medNumberOfInternalElementsPercentage | avgNumberOfInternalElementsPercentage | stdNumberOfInternalElementsPercentage | internalModuleExamples |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| node | 20 | 231 | 1 | 76 | 3 | 11.55 | 21.91004335915381 | 33 | 1 | 8 | 1 | 1.65 | 1.7554426642213128 | 0.15337423312883436 | 1.2269938650306749 | 0.15337423312883436 | 0.2530674846625767 | 0.26923967242658176 | ["vite","plugin","commands","config"] |
| @types/process | 17 | 42 | 1 | 5 | 2 | 2.4705882352941178 | 1.5458673560021057 | 24 | 1 | 4 | 1 | 1.411764705882353 | 0.7952062255644573 | 0.15337423312883436 | 0.6134969325153374 | 0.15337423312883436 | 0.2165283291230603 | 0.12196414502522354 | ["create-react-router","loading-indicator","prompts-prompt-base","utils"] |
| dist | 15 | 80 | 1 | 26 | 4 | 5.333333333333334 | 6.309478885734052 | 31 | 1 | 5 | 1 | 2.0666666666666664 | 1.4375905768565218 | 0.15337423312883436 | 0.7668711656441718 | 0.15337423312883436 | 0.3169734151329244 | 0.22048935227860766 | ["react-router","cookies","sessions","routes"] |
| @types/path | 13 | 41 | 1 | 7 | 2 | 3.1538461538461533 | 2.192645048267573 | 22 | 1 | 5 | 1 | 1.6923076923076923 | 1.1821319289469756 | 0.15337423312883436 | 0.7668711656441718 | 0.15337423312883436 | 0.25955639452571966 | 0.1813085780593521 | ["utils","react-router-node","fileStorage","vite"] |
| node:fs | 10 | 21 | 1 | 4 | 2 | 2.1 | 0.9944289260117533 | 14 | 1 | 3 | 1 | 1.4 | 0.8432740427115679 | 0.15337423312883436 | 0.4601226993865031 | 0.15337423312883436 | 0.21472392638036808 | 0.12933650961833862 | ["utils","react-router-node","fileStorage","vite"] |
| picocolors | 9 | 10 | 1 | 2 | 1 | 1.1111111111111114 | 0.33333333333333337 | 13 | 1 | 3 | 1 | 1.4444444444444444 | 0.7264831572567788 | 0.15337423312883436 | 0.4601226993865031 | 0.15337423312883436 | 0.22154055896387184 | 0.11142379712527285 | ["utils","vite","plugin","commands"] |
| promises | 8 | 31 | 2 | 7 | 3.5 | 3.8750000000000004 | 2.100170061141308 | 16 | 1 | 4 | 1.5 | 2 | 1.3093073414159542 | 0.15337423312883436 | 0.6134969325153374 | 0.23006134969325154 | 0.3067484662576687 | 0.20081400941962488 | ["utils","react-router-node","fileStorage","vite"] |
| @types/module | 7 | 7 | 1 | 1 | 1 | 1 | 0 | 9 | 1 | 2 | 1 | 1.2857142857142856 | 0.4879500364742666 | 0.15337423312883436 | 0.3067484662576687 | 0.15337423312883436 | 0.1971954425942156 | 0.0748389626494274 | ["vite","plugin","commands","run"] |
| @types/babel__generator | 6 | 10 | 1 | 2 | 2 | 1.6666666666666667 | 0.5163977794943222 | 9 | 1 | 3 | 1 | 1.5 | 0.8366600265340756 | 0.15337423312883436 | 0.4601226993865031 | 0.15337423312883436 | 0.23006134969325154 | 0.12832208995921404 | ["vite","plugin","generate","babel"] |
| @types/buffer | 6 | 11 | 1 | 3 | 2 | 1.8333333333333335 | 0.752772652709081 | 7 | 1 | 2 | 1 | 1.1666666666666665 | 0.408248290463863 | 0.15337423312883436 | 0.3067484662576687 | 0.15337423312883436 | 0.17893660531697342 | 0.06261476847605262 | ["react-router-node","fileStorage","stream","vite"] |
| @types/react | 6 | 34 | 1 | 12 | 4.5 | 5.666666666666667 | 4.179314138308661 | 38 | 1 | 14 | 4 | 6.333333333333333 | 5.715476066494082 | 0.15337423312883436 | 2.147239263803681 | 0.6134969325153374 | 0.9713701431492842 | 0.8766067586647366 | ["react-router","context","server","utils"] |
| node:path | 6 | 6 | 1 | 1 | 1 | 1 | 0 | 11 | 1 | 3 | 1.5 | 1.8333333333333335 | 0.983192080250175 | 0.15337423312883436 | 0.4601226993865031 | 0.23006134969325154 | 0.28118609406952966 | 0.150796331326714 | ["utils","profiler","prerender","flatRoutes"] |
| readline | 6 | 10 | 1 | 4 | 1 | 1.6666666666666665 | 1.2110601416389966 | 6 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["prompts-confirm","prompts-multi-select","prompts-prompt-base","prompts-select"] |
| sisteransi | 6 | 27 | 3 | 7 | 4 | 4.5 | 1.378404875209022 | 6 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["prompts-confirm","prompts-multi-select","prompts-prompt-base","prompts-select"] |
| @babel/lib | 5 | 49 | 2 | 17 | 8 | 9.8 | 6.496152707564686 | 7 | 1 | 3 | 1 | 1.4 | 0.8944271909999159 | 0.15337423312883436 | 0.4601226993865031 | 0.15337423312883436 | 0.2147239263803681 | 0.13718208450918956 | ["useJavascript","remove-exports","route-chunks","styles"] |
| fs | 5 | 17 | 2 | 5 | 3 | 3.4 | 1.51657508881031 | 8 | 1 | 2 | 2 | 1.6 | 0.5477225575051662 | 0.15337423312883436 | 0.3067484662576687 | 0.3067484662576687 | 0.24539877300613497 | 0.08400652722471873 | ["utils","vite","plugin","config"] |
| http | 5 | 11 | 1 | 3 | 2 | 2.2 | 0.8366600265340756 | 9 | 1 | 2 | 2 | 1.8 | 0.4472135954999579 | 0.15337423312883436 | 0.3067484662576687 | 0.3067484662576687 | 0.27607361963190186 | 0.06859104225459478 | ["server","react-router-node","vite","plugin"] |
| @types/pick | 4 | 4 | 1 | 1 | 1 | 1 | 0 | 6 | 1 | 3 | 1 | 1.5 | 1 | 0.15337423312883436 | 0.4601226993865031 | 0.15337423312883436 | 0.23006134969325154 | 0.15337423312883436 | ["routes","vite","plugin","config"] |
| @cloudflare/workers-types | 3 | 44 | 4 | 22 | 18 | 14.666666666666668 | 9.451631252505218 | 10 | 1 | 5 | 4 | 3.333333333333333 | 2.0816659994661326 | 0.15337423312883436 | 0.7668711656441718 | 0.6134969325153374 | 0.5112474437627812 | 0.3192739262984866 | ["react-router-cloudflare","worker","workersKVStorage"] |
| @types/babel__core | 3 | 8 | 2 | 3 | 3 | 2.6666666666666665 | 0.5773502691896257 | 3 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin","useJavascript"] |
| @types/babel__traverse | 3 | 17 | 2 | 11 | 4 | 5.666666666666666 | 4.725815626252609 | 3 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["remove-exports","styles","with-props"] |
| lexer | 3 | 4 | 1 | 2 | 1 | 1.3333333333333333 | 0.5773502691896258 | 5 | 1 | 2 | 2 | 1.6666666666666667 | 0.5773502691896258 | 0.15337423312883436 | 0.3067484662576687 | 0.3067484662576687 | 0.2556237218813906 | 0.08855065478368494 | ["vite","plugin","virtual-route-modules"] |
| node:process | 3 | 3 | 1 | 1 | 1 | 1 | 0 | 7 | 1 | 4 | 2 | 2.3333333333333335 | 1.5275252316519465 | 0.15337423312883436 | 0.6134969325153374 | 0.3067484662576687 | 0.35787321063394684 | 0.2342830109895624 | ["create-react-router","prompts-prompt-base","utils"] |
| node:url | 3 | 4 | 1 | 2 | 1 | 1.3333333333333333 | 0.5773502691896257 | 3 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["copy-template","vite","plugin"] |
| @architect/functions | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["react-router-architect","arcTableSessionStorage"] |
| @architect/tables | 2 | 6 | 3 | 3 | 3 | 3 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["react-router-architect","arcTableSessionStorage"] |
| @babel/babel-parser | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["remove-exports","with-props"] |
| @mjackson/node-fetch-server | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 4 | 2 | 2 | 2 | 2 | 0 | 0.3067484662576687 | 0.3067484662576687 | 0.3067484662576687 | 0.3067484662576687 | 0 | ["react-router-node","server"] |
| @types/api-gateway-proxy | 2 | 18 | 3 | 15 | 9 | 9 | 8.48528137423857 | 7 | 2 | 5 | 3.5 | 3.5 | 2.1213203435596424 | 0.3067484662576687 | 0.7668711656441718 | 0.5368098159509203 | 0.5368098159509203 | 0.3253558809140556 | ["react-router-architect","server"] |
| @types/express | 2 | 19 | 3 | 16 | 9.5 | 9.5 | 9.192388155425117 | 6 | 2 | 4 | 3 | 3 | 1.4142135623730951 | 0.3067484662576687 | 0.6134969325153374 | 0.4601226993865031 | 0.4601226993865031 | 0.21690392060937042 | ["react-router-express","server"] |
| @types/express-serve-static-core | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.3067484662576687 | 0.4601226993865031 | 0.3834355828220859 | 0.3834355828220859 | 0.10845196030468521 | ["react-router-express","server"] |
| @types/handler | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["react-router-architect","server"] |
| @types/jsesc | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin"] |
| @types/qs | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.3067484662576687 | 0.4601226993865031 | 0.3834355828220859 | 0.3834355828220859 | 0.10845196030468521 | ["react-router-express","server"] |
| @types/stream | 2 | 8 | 4 | 4 | 4 | 4 | 0 | 6 | 3 | 3 | 3 | 3 | 0 | 0.4601226993865031 | 0.4601226993865031 | 0.4601226993865031 | 0.4601226993865031 | 0 | ["react-router-node","stream"] |
| async_hooks | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 8 | 4 | 4 | 4 | 4 | 0 | 0.6134969325153374 | 0.6134969325153374 | 0.6134969325153374 | 0.6134969325153374 | 0 | ["react-router","server"] |
| cli | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["cloudflare","cloudflare-dev-proxy"] |
| crypto | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin"] |
| esm | 2 | 6 | 1 | 5 | 3 | 3 | 2.8284271247461903 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["config","flatRoutes"] |
| module-runner | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin"] |
| node:crypto | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin"] |
| rollup | 2 | 6 | 3 | 3 | 3 | 3 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin"] |
| url | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["vite","plugin"] |
| @types/APIGatewayProxyEventHeaders."content-type | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["server"] |
| @types/APIGatewayProxyEventHeaders."x-forwarded-host | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["server"] |
| @types/events | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["prompts-prompt-base"] |
| @types/isEqual | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["config"] |
| @types/kebabCase | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["plugin"] |
| @types/semver | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["run"] |
| @types/timers | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["prompts-select"] |
| arg | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["run"] |
| arg.Result."--no-typescript | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["run"] |
| exit-hook | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["commands"] |
| inspector | 1 | 3 | 3 | 3 | 3 | 3 | 0 | 3 | 3 | 3 | 3 | 3 | 0 | 0.4601226993865031 | 0.4601226993865031 | 0.4601226993865031 | 0.4601226993865031 | 0 | ["profiler"] |
| node:child_process | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["config"] |
| node:inspector | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["profiler"] |
| node:readline | 1 | 3 | 3 | 3 | 3 | 3 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["prompts-prompt-base"] |
| p-map | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["prerender"] |
| prettier | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["useJavascript"] |
| server | 1 | 4 | 4 | 4 | 4 | 4 | 0 | 2 | 2 | 2 | 2 | 2 | 0 | 0.3067484662576687 | 0.3067484662576687 | 0.3067484662576687 | 0.3067484662576687 | 0 | ["vite-node"] |
| types | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0.15337423312883436 | 0 | ["utils"] |

### 3.4 External Module Usage per Internal Module (Sorted)

Which internal TypeScript modules depend on the most external modules?

| internalModuleName | externalModuleName | numberOfExternalDeclarationCaller | numberOfExternalDeclarationCalls | numberOfAllElementsInInternalModule | numberOfAllExternalDeclarationsUsedInInternalModule | numberOfAllExternalModulesUsedInInternalModule | externalDeclarationRate | externalDeclarationNames |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| remove-exports | @babel/lib | 16 | 56 | 1 | 23 | 4 | 2300 | ["ExportNamedDeclaration.specifiers","MemberExpression.object","Expression.type","Identifier.name","ClassDeclaration.id","AssignmentExpression.left","VariableDeclarator.id","FunctionDeclaration.id","VariableDeclaration.declarations","ExportSpecifier.exported","ExportSpecifier.local","ExportDefaultDeclaration.declaration","LVal.type","ExpressionStatement.expression","ExportDeclaration.type","ExportNamedDeclaration.declaration"] |
| remove-exports | @types/babel__traverse | 4 | 24 | 1 | 23 | 4 | 2300 | ["NodePath.node","NodePath.remove","NodePath.isProgram","NodePath.parentPath"] |
| remove-exports | dist | 2 | 2 | 1 | 23 | 4 | 2300 | ["deadCodeElimination","findReferencedIdentifiers"] |
| remove-exports | @babel/babel-parser | 1 | 2 | 1 | 23 | 4 | 2300 | ["ParseResult"] |
| vite | node | 84 | 148 | 6 | 129 | 25 | 2150 | ["ManifestChunk.file","ResolvedConfig.configFile","ConfigEnv.isSsrBuild","Environment.config","ResolvedConfig.mode","ModuleNode.file","ResolvedConfig.build","DevEnvironment.name","createServer","UserConfig.plugins","Logger.info","ConfigEnv.mode","ResolvedServerOptions.watch","defaultClientConditions","UserConfig.root","UserConfig.logLevel","ConfigEnv.command","EnvironmentOptions.resolve","ViteDevServer.ssrFixStacktrace","Logger.error","HotUpdatePluginContext.environment","createLogger","UserConfig.environments","PluginContainer.buildStart","ViteDevServer.ssrLoadModule","ResolvedServerOptions.middlewareMode","ResolvedConfig.root","ModuleNode.url","PreviewServer.middlewares","Plugin.name","loadConfigFromFile","Plugin","UserConfig.base","Environment.name","isRunnableDevEnvironment","ResolvedConfig","HotBroadcaster.send","DevEnvironment.moduleGraph","ViteDevServer","PreviewServer","UserConfig.build","DevEnvironment.reloadModule","EnvironmentOptions","Connect.IncomingMessage.url","EnvironmentOptions.optimizeDeps","ResolvedConfig.logger","ViteBuilder.build","ViteDevServer.middlewares","ResolvedConfig.command","ViteBuilder.environments","ResolvedConfig.server","ViteDevServer.environments","RunnableDevEnvironment.runner","ViteDevServer.pluginContainer","Logger.warn","ManifestChunk.css","ManifestChunk.assets","normalizePath","ResolvedBuildOptions.assetsDir","ViteDevServer.transformRequest","UserConfig.server","ViteDevServer.config","ViteDevServer.hot","Connect.Server.use","transformWithEsbuild","PluginOption","ResolvedEnvironmentOptions.build","ResolvedConfig.base","ResolvedBuildEnvironmentOptions.outDir","ResolvedConfig.environments","version","node","ESBuildOptions"] |
| vite | @types/process | 7 | 15 | 6 | 129 | 25 | 2150 | ["global.NodeJS.Process.env","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.exit","global.NodeJS.Process.cwd"] |
| vite | dist | 7 | 23 | 6 | 129 | 25 | 2150 | ["path.normalize","resolve","path.join","dist","path.extname","join","relative"] |
| vite | promises | 7 | 14 | 6 | 129 | 25 | 2150 | ["rename","readdir","readFile","cp","mkdir","rm"] |
| vite | @types/path | 6 | 25 | 6 | 129 | 25 | 2150 | ["path.PlatformPath.dirname","path.PlatformPath.relative","path.PlatformPath.resolve","path.PlatformPath.posix","path.PlatformPath.basename","path.PlatformPath.join"] |
| vite | fs | 5 | 10 | 6 | 129 | 25 | 2150 | ["Dirent.parentPath","Dirent.path","Dirent.isFile","Dirent.name","existsSync"] |
| vite | http | 5 | 8 | 6 | 129 | 25 | 2150 | ["ServerResponse.end","ServerResponse.setHeader","ServerResponse.statusCode"] |
| vite | @types/babel__core | 3 | 3 | 6 | 129 | 25 | 2150 | ["BabelFileResult.map","transformAsync","BabelFileResult.code"] |
| vite | node:fs | 3 | 8 | 6 | 129 | 25 | 2150 | ["existsSync","rmSync","readdirSync"] |
| vite | rollup | 3 | 5 | 6 | 129 | 25 | 2150 | ["PluginContext.resolve","PluginContext.environment","ResolvedId.id"] |
| vite | @types/babel__generator | 2 | 2 | 6 | 129 | 25 | 2150 | ["GeneratorResult","GeneratorResult.code"] |
| vite | crypto | 2 | 2 | 6 | 129 | 25 | 2150 | ["Hash.update","Hash.digest"] |
| vite | lexer | 2 | 2 | 6 | 129 | 25 | 2150 | ["init"] |
| vite | picocolors | 2 | 14 | 6 | 129 | 25 | 2150 | ["picocolors"] |
| vite | @types/buffer | 1 | 1 | 6 | 129 | 25 | 2150 | ["global.NonSharedBuffer.toString"] |
| vite | @types/jsesc | 1 | 2 | 6 | 129 | 25 | 2150 | ["jsesc"] |
| vite | @types/module | 1 | 2 | 6 | 129 | 25 | 2150 | ["global.NodeJS.Require.resolve"] |
| vite | @types/pick | 1 | 1 | 6 | 129 | 25 | 2150 | ["pick"] |
| vite | module-runner | 1 | 1 | 6 | 129 | 25 | 2150 | ["ModuleRunner.import"] |
| vite | node:crypto | 1 | 1 | 6 | 129 | 25 | 2150 | ["createHash"] |
| vite | node:url | 1 | 2 | 6 | 129 | 25 | 2150 | [".pathToFileURL"] |
| vite | url | 1 | 2 | 6 | 129 | 25 | 2150 | ["URL.href"] |
| with-props | @types/babel__traverse | 11 | 23 | 1 | 21 | 4 | 2100 | ["NodePath.isExportDefaultDeclaration","NodePath.isVariableDeclaration","NodePath.isIdentifier","NodePath.node","NodePath.isFunctionDeclaration","NodePath.isExpression","NodePath.replaceWith","NodePath.get","Scope.generateUidIdentifier","NodePath.scope","NodePath.isExportNamedDeclaration"] |
| with-props | @babel/lib | 8 | 11 | 1 | 21 | 4 | 2100 | ["importSpecifier","callExpression","variableDeclarator","importDeclaration","variableDeclaration","identifier","Program.body","stringLiteral"] |
| with-props | @babel/babel-parser | 2 | 3 | 1 | 21 | 4 | 2100 | ["ParseResult.program","ParseResult"] |
| cloudflare | node | 13 | 18 | 1 | 15 | 4 | 1500 | ["EnvironmentResolveOptions.externalConditions","ViteDevServer.config","ResolvedConfig.plugins","EnvironmentOptions.resolve","ConfigEnv.mode","ViteDevServer.ssrLoadModule","ResolvedConfig.server","ViteDevServer.middlewares","UserConfig.root","ResolvedServerOptions.middlewareMode","Connect.Server.use","Plugin","Plugin.name"] |
| cloudflare | @types/process | 1 | 1 | 1 | 15 | 4 | 1500 | ["global.NodeJS.Process.cwd"] |
| cloudflare | cli | 1 | 2 | 1 | 15 | 4 | 1500 | ["GetPlatformProxyOptions"] |
| cloudflare-dev-proxy | node | 13 | 18 | 1 | 15 | 4 | 1500 | ["EnvironmentResolveOptions.externalConditions","ViteDevServer.config","ResolvedConfig.plugins","EnvironmentOptions.resolve","ConfigEnv.mode","ViteDevServer.ssrLoadModule","ResolvedConfig.server","ViteDevServer.middlewares","UserConfig.root","ResolvedServerOptions.middlewareMode","Connect.Server.use","Plugin","Plugin.name"] |
| cloudflare-dev-proxy | @types/process | 1 | 1 | 1 | 15 | 4 | 1500 | ["global.NodeJS.Process.cwd"] |
| cloudflare-dev-proxy | cli | 1 | 2 | 1 | 15 | 4 | 1500 | ["GetPlatformProxyOptions"] |
| warn-on-client-source-maps | node | 11 | 12 | 1 | 12 | 2 | 1200 | ["ResolvedConfig.logger","ResolvedBuildOptions.sourcemap","ResolvedConfig.environments","ResolvedEnvironmentOptions.build","ResolvedConfig.mode","ResolvedBuildOptions.ssr","ResolvedConfig.build","ConfigEnv.command","Logger.warn","ResolvedBuildEnvironmentOptions.sourcemap","Plugin"] |
| warn-on-client-source-maps | picocolors | 1 | 2 | 1 | 12 | 2 | 1200 | ["picocolors"] |
| run | @types/process | 2 | 4 | 1 | 8 | 5 | 800 | ["global.NodeJS.Process.versions","global.NodeJS.ProcessVersions.node"] |
| run | @types/semver | 2 | 2 | 1 | 8 | 5 | 800 | ["major","semver"] |
| run | arg | 2 | 3 | 1 | 8 | 5 | 800 | ["arg.Result._","arg"] |
| run | @types/module | 1 | 1 | 1 | 8 | 5 | 800 | ["global.NodeJS.Require.main"] |
| run | arg.Result."--no-typescript | 1 | 1 | 1 | 8 | 5 | 800 | ["arg.Result.\"--no-typescript\""] |
| plugin | node | 96 | 165 | 18 | 135 | 26 | 750 | ["UserConfig","ResolvedConfig","ViteDevServer","ModuleNode","UserConfig.build","UserConfig.environments","defaultServerConditions","ManifestChunk.file","ResolvedConfig.configFile","ConfigEnv.isSsrBuild","Environment.config","ResolvedConfig.mode","ModuleNode.file","ResolvedConfig.build","DevEnvironment.name","createServer","UserConfig.plugins","Logger.info","ConfigEnv.mode","ResolvedServerOptions.watch","defaultClientConditions","UserConfig.root","UserConfig.logLevel","ConfigEnv.command","EnvironmentOptions.resolve","ViteDevServer.ssrFixStacktrace","Logger.error","HotUpdatePluginContext.environment","createLogger","PluginContainer.buildStart","ViteDevServer.ssrLoadModule","ResolvedServerOptions.middlewareMode","ResolvedConfig.root","ModuleNode.url","PreviewServer.middlewares","Plugin.name","loadConfigFromFile","Plugin","UserConfig.base","Environment.name","isRunnableDevEnvironment","HotBroadcaster.send","DevEnvironment.moduleGraph","PreviewServer","DevEnvironment.reloadModule","EnvironmentOptions","Connect.IncomingMessage.url","EnvironmentOptions.optimizeDeps","ResolvedConfig.logger","ViteBuilder.build","ViteDevServer.middlewares","ResolvedConfig.command","ViteBuilder.environments","ResolvedConfig.server","ViteDevServer.environments","RunnableDevEnvironment.runner","ViteDevServer.pluginContainer","Logger.warn","ManifestChunk.css","ManifestChunk.assets","normalizePath","ResolvedBuildOptions.assetsDir","ViteDevServer.transformRequest","UserConfig.server","ViteDevServer.config","ViteDevServer.hot","Connect.Server.use","ResolvedBuildOptions.emptyOutDir","resolveConfig","ResolvedBuildOptions.manifest","transformWithEsbuild","PluginOption","ResolvedEnvironmentOptions.build","ResolvedConfig.base","ResolvedBuildEnvironmentOptions.outDir","ResolvedConfig.environments"] |
| plugin | @types/path | 17 | 41 | 18 | 135 | 26 | 750 | ["path.PlatformPath.resolve","path.PlatformPath.posix","path.PlatformPath.dirname","path.PlatformPath.join","path.PlatformPath.relative","path.PlatformPath.basename","path.PlatformPath.isAbsolute"] |
| plugin | promises | 10 | 18 | 18 | 135 | 26 | 750 | ["rm","readdir","rename","readFile","cp","mkdir"] |
| plugin | @types/process | 7 | 15 | 18 | 135 | 26 | 750 | ["global.NodeJS.Process.env","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.exit","global.NodeJS.Process.cwd"] |
| plugin | dist | 7 | 23 | 18 | 135 | 26 | 750 | ["path.normalize","resolve","path.join","dist","path.extname","join","relative"] |
| plugin | fs | 5 | 10 | 18 | 135 | 26 | 750 | ["Dirent.parentPath","Dirent.path","Dirent.isFile","Dirent.name","existsSync"] |
| plugin | http | 5 | 8 | 18 | 135 | 26 | 750 | ["ServerResponse.end","ServerResponse.setHeader","ServerResponse.statusCode"] |
| plugin | node:fs | 5 | 10 | 18 | 135 | 26 | 750 | ["readFileSync","existsSync","rmSync","readdirSync"] |
| plugin | @types/babel__core | 3 | 3 | 18 | 135 | 26 | 750 | ["BabelFileResult.map","transformAsync","BabelFileResult.code"] |
| plugin | picocolors | 3 | 15 | 18 | 135 | 26 | 750 | ["picocolors"] |
| plugin | rollup | 3 | 5 | 18 | 135 | 26 | 750 | ["PluginContext.resolve","PluginContext.environment","ResolvedId.id"] |
| plugin | @types/babel__generator | 2 | 2 | 18 | 135 | 26 | 750 | ["GeneratorResult","GeneratorResult.code"] |
| plugin | @types/module | 2 | 3 | 18 | 135 | 26 | 750 | ["global.NodeJS.Require.resolve"] |
| plugin | crypto | 2 | 2 | 18 | 135 | 26 | 750 | ["Hash.update","Hash.digest"] |
| plugin | lexer | 2 | 2 | 18 | 135 | 26 | 750 | ["init"] |
| plugin | @types/buffer | 1 | 1 | 18 | 135 | 26 | 750 | ["global.NonSharedBuffer.toString"] |
| plugin | @types/jsesc | 1 | 2 | 18 | 135 | 26 | 750 | ["jsesc"] |
| plugin | @types/kebabCase | 1 | 1 | 18 | 135 | 26 | 750 | ["kebabCase"] |
| plugin | @types/pick | 1 | 1 | 18 | 135 | 26 | 750 | ["pick"] |
| plugin | module-runner | 1 | 1 | 18 | 135 | 26 | 750 | ["ModuleRunner.import"] |
| plugin | node:crypto | 1 | 1 | 18 | 135 | 26 | 750 | ["createHash"] |
| plugin | node:url | 1 | 2 | 18 | 135 | 26 | 750 | [".pathToFileURL"] |
| plugin | url | 1 | 2 | 18 | 135 | 26 | 750 | ["URL.href"] |
| prompts-prompt-base | @types/process | 4 | 48 | 2 | 14 | 6 | 700 | ["global.NodeJS.WriteStream","global.NodeJS.ReadStream","global.NodeJS.Process.stdin","global.NodeJS.Process.stdout"] |
| prompts-prompt-base | node:readline | 3 | 48 | 2 | 14 | 6 | 700 | ["node:readline",".emitKeypressEvents",".createInterface"] |
| prompts-prompt-base | sisteransi | 3 | 36 | 2 | 14 | 6 | 700 | ["cursor.show","beep","cursor"] |
| prompts-prompt-base | node:process | 2 | 72 | 2 | 14 | 6 | 700 | ["node:process"] |
| prompts-prompt-base | readline | 2 | 24 | 2 | 14 | 6 | 700 | ["Interface.close","Key"] |
| prompts-prompt-base | @types/events | 1 | 1 | 2 | 14 | 6 | 700 | ["EventEmitter"] |
| vite-node | node | 8 | 9 | 2 | 13 | 4 | 650 | ["PluginContainer.buildStart","createServer","ResolvedConfig.root","Logger","ViteDevServer.config","ViteDevServer.pluginContainer","ResolvedConfig.base","ViteDevServer"] |
| vite-node | server | 4 | 4 | 2 | 13 | 4 | 650 | ["ViteNodeServer.getSourceMap","ViteNodeServer.fetchModule","ViteNodeServer.resolveId","ViteNodeServer"] |
| vite-node | dist | 1 | 1 | 2 | 13 | 4 | 650 | ["ViteNodeRunner"] |
| useJavascript | @babel/lib | 2 | 2 | 1 | 6 | 5 | 600 | ["lib"] |
| useJavascript | @types/babel__core | 2 | 3 | 1 | 6 | 5 | 600 | ["transformSync","BabelFileResult.code"] |
| useJavascript | prettier | 2 | 2 | 1 | 6 | 5 | 600 | ["prettier","format"] |
| arcTableSessionStorage | @architect/tables | 3 | 5 | 1 | 5 | 2 | 500 | ["ArcTable.put","ArcTable.delete","ArcTable.get"] |
| arcTableSessionStorage | @architect/functions | 2 | 2 | 1 | 5 | 2 | 500 | ["functions","tables"] |
| is-react-router-repo | dist | 4 | 6 | 1 | 5 | 2 | 500 | ["path.basename","path.resolve","path.dirname","dist"] |
| is-react-router-repo | @types/module | 1 | 1 | 1 | 5 | 2 | 500 | ["global.NodeJS.Require.resolve"] |
| react-router-fs-routes | @types/path | 2 | 2 | 1 | 5 | 3 | 500 | ["path.PlatformPath.resolve","path.PlatformPath.relative"] |
| react-router-fs-routes | node:fs | 2 | 2 | 1 | 5 | 3 | 500 | [".existsSync","node:fs"] |
| react-router-fs-routes | node:path | 1 | 2 | 1 | 5 | 3 | 500 | ["node:path"] |
| resolve-file-url | @types/path | 4 | 6 | 1 | 5 | 2 | 500 | ["path.PlatformPath.relative","path.PlatformPath.posix","path.PlatformPath.isAbsolute","path.PlatformPath.join"] |
| resolve-file-url | node | 1 | 3 | 1 | 5 | 2 | 500 | ["normalizePath"] |
| fileStorage | promises | 4 | 7 | 2 | 9 | 5 | 450 | [".readFile",".writeFile",".mkdir",".unlink"] |
| fileStorage | @types/buffer | 2 | 2 | 2 | 9 | 5 | 450 | ["global.BufferConstructor.from","global.Buffer.toString"] |
| fileStorage | @types/path | 2 | 3 | 2 | 9 | 5 | 450 | ["path.PlatformPath.join","path.PlatformPath.dirname"] |
| fileStorage | node:fs | 1 | 7 | 2 | 9 | 5 | 450 | ["promises"] |
| load-dotenv | node | 3 | 3 | 1 | 4 | 2 | 400 | ["loadEnv","UserConfig.envDir","UserConfig"] |
| load-dotenv | @types/process | 1 | 1 | 1 | 4 | 2 | 400 | ["global.NodeJS.Process.env"] |
| prompts-text | sisteransi | 7 | 84 | 2 | 8 | 2 | 400 | ["erase.line","cursor.down","cursor.to","cursor.restore","cursor.move","cursor.save","erase"] |
| prompts-text | readline | 1 | 12 | 2 | 8 | 2 | 400 | ["Key"] |
| workersKVStorage | @cloudflare/workers-types | 4 | 6 | 1 | 4 | 1 | 400 | ["KVNamespace.delete","KVNamespace.put","Crypto.getRandomValues","KVNamespace.get"] |
| react-router-cloudflare | @cloudflare/workers-types | 26 | 34 | 6 | 22 | 2 | 366.6666666666667 | ["CfProperties","EventContext","CacheStorage","Request","IncomingRequestCfProperties","Response","EventContext.env","Request.url","Response.status","Request.headers","Headers.delete","EventContext.request","Request.clone","Console.error","Response.body","KVNamespace.delete","KVNamespace.put","Crypto.getRandomValues","KVNamespace.get","Request.cf","EventContext.waitUntil","EventContext.passThroughOnException"] |
| worker | @cloudflare/workers-types | 22 | 28 | 5 | 18 | 2 | 360 | ["Response","EventContext","CfProperties","CacheStorage","Request","IncomingRequestCfProperties","EventContext.env","Request.url","Response.status","Request.headers","Headers.delete","EventContext.request","Request.clone","Console.error","Response.body","Request.cf","EventContext.waitUntil","EventContext.passThroughOnException"] |
| has-rsc-plugin | node | 3 | 3 | 1 | 3 | 2 | 300 | ["ResolvedConfig.plugins","Plugin.name","resolveConfig"] |
| optimize-deps-entries | node | 2 | 2 | 1 | 3 | 2 | 300 | ["version","normalizePath"] |
| optimize-deps-entries | dist | 1 | 1 | 1 | 3 | 2 | 300 | ["escapePath"] |
| profiler | inspector | 4 | 6 | 3 | 9 | 6 | 300 | ["Session.post","Session","Session.connect"] |
| profiler | node:fs | 2 | 2 | 3 | 9 | 6 | 300 | [".writeFileSync","node:fs"] |
| profiler | @types/path | 1 | 1 | 3 | 9 | 6 | 300 | ["path.PlatformPath.resolve"] |
| profiler | node:inspector | 1 | 1 | 3 | 9 | 6 | 300 | [".Session"] |
| profiler | node:path | 1 | 1 | 3 | 9 | 6 | 300 | ["node:path"] |
| profiler | picocolors | 1 | 3 | 3 | 9 | 6 | 300 | ["picocolors"] |
| resolve-relative-route-file-path | dist | 2 | 2 | 1 | 3 | 2 | 300 | ["path.resolve","dist"] |
| resolve-relative-route-file-path | node | 1 | 1 | 1 | 3 | 2 | 300 | ["normalizePath"] |
| styles | @babel/lib | 6 | 8 | 4 | 12 | 5 | 300 | ["Identifier.name","StringLiteral.value","VariableDeclarator.init","VariableDeclarator.id","VariableDeclaration.declarations","LVal.type"] |
| styles | @types/babel__traverse | 2 | 2 | 4 | 12 | 5 | 300 | ["NodePath.node","NodePath.stop"] |
| styles | @types/path | 2 | 3 | 4 | 12 | 5 | 300 | ["path.PlatformPath.resolve","path.PlatformPath.relative"] |
| styles | @types/process | 1 | 1 | 4 | 12 | 5 | 300 | ["global.NodeJS.Process.cwd"] |
| styles | node | 1 | 2 | 4 | 12 | 5 | 300 | ["ViteDevServer"] |
| validate-plugin-order | node | 3 | 3 | 1 | 3 | 1 | 300 | ["Plugin","ResolvedConfig.plugins","Plugin.name"] |
| dev | node | 9 | 14 | 5 | 14 | 5 | 280 | ["ResolvedConfig.plugins","ViteDevServer.config","ViteDevServer.listen","ViteDevServer.printUrls","createServer","Logger.info","Plugin.name","ResolvedConfig.logger","ViteDevServer.bindCLIShortcuts"] |
| dev | @types/process | 4 | 5 | 5 | 14 | 5 | 280 | ["global.NodeJS.ProcessEnv.hasOwnProperty","global.NodeJS.Process.env","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.exit"] |
| dev | picocolors | 1 | 1 | 5 | 14 | 5 | 280 | ["picocolors"] |
| node-adapter | node | 4 | 6 | 2 | 5 | 2 | 250 | ["Connect.IncomingMessage","Connect.IncomingMessage.originalUrl","Connect.IncomingMessage.url"] |
| node-adapter | http | 3 | 3 | 2 | 5 | 2 | 250 | ["ServerResponse","IncomingMessage"] |
| prompts-multi-select | sisteransi | 4 | 48 | 2 | 5 | 2 | 250 | ["erase","cursor.hide","cursor.to","erase.line"] |
| prompts-multi-select | readline | 1 | 12 | 2 | 5 | 2 | 250 | ["Key"] |
| react-router-architect | @types/api-gateway-proxy | 5 | 5 | 4 | 10 | 4 | 250 | ["APIGatewayProxyEventV2","APIGatewayProxyResultV2","APIGatewayEventRequestContextV2"] |
| react-router-architect | @architect/tables | 3 | 5 | 4 | 10 | 4 | 250 | ["ArcTable.put","ArcTable.delete","ArcTable.get"] |
| react-router-architect | @architect/functions | 2 | 2 | 4 | 10 | 4 | 250 | ["functions","tables"] |
| react-router-architect | @types/handler | 2 | 2 | 4 | 10 | 4 | 250 | ["Callback","Context"] |
| commands | @types/path | 3 | 9 | 5 | 12 | 9 | 240 | ["path.PlatformPath.dirname","path.PlatformPath.relative","path.PlatformPath.resolve"] |
| commands | picocolors | 2 | 6 | 5 | 12 | 9 | 240 | ["picocolors"] |
| commands | promises | 2 | 3 | 5 | 12 | 9 | 240 | ["copyFile","writeFile"] |
| commands | @types/module | 1 | 1 | 5 | 12 | 9 | 240 | ["global.NodeJS.Require.resolve"] |
| commands | @types/process | 1 | 1 | 5 | 12 | 9 | 240 | ["global.NodeJS.Process.exit"] |
| commands | dist | 1 | 1 | 5 | 12 | 9 | 240 | ["PackageJson.dependencies"] |
| commands | exit-hook | 1 | 1 | 5 | 12 | 9 | 240 | ["exit-hook"] |
| commands | node | 1 | 1 | 5 | 12 | 9 | 240 | ["createLogger"] |
| commands | node:fs | 1 | 1 | 5 | 12 | 9 | 240 | ["existsSync"] |
| react-router-node | @types/stream | 7 | 8 | 7 | 16 | 8 | 228.57142857142858 | ["Stream.Readable","Stream.Writable.write","Stream.Writable.end","Stream.Writable"] |
| react-router-node | @types/buffer | 4 | 4 | 7 | 16 | 8 | 228.57142857142858 | ["global.BufferConstructor.from","global.Buffer.toString","global.BufferConstructor.concat"] |
| react-router-node | promises | 4 | 7 | 7 | 16 | 8 | 228.57142857142858 | [".readFile",".writeFile",".mkdir",".unlink"] |
| react-router-node | @mjackson/node-fetch-server | 2 | 10 | 7 | 16 | 8 | 228.57142857142858 | ["ClientAddress","createRequestListener"] |
| react-router-node | @types/path | 1 | 2 | 7 | 16 | 8 | 228.57142857142858 | ["path.PlatformPath.dirname"] |
| react-router-node | http | 1 | 1 | 7 | 16 | 8 | 228.57142857142858 | ["RequestListener"] |
| react-router-node | node:fs | 1 | 7 | 7 | 16 | 8 | 228.57142857142858 | ["promises"] |
| config | dist | 15 | 43 | 14 | 31 | 15 | 221.42857142857144 | ["path.dirname","dist","path.resolve","PackageJson.dependencies","path.join","ModuleCacheMap.clear","path.relative","ViteNodeRunner.moduleCache","path.normalize"] |
| config | esm | 5 | 6 | 14 | 31 | 15 | 221.42857142857144 | ["esm","_default.watch","FSWatcher.add","FSWatcher.unwatch","FSWatcher.on"] |
| config | node | 5 | 8 | 14 | 31 | 15 | 221.42857142857144 | ["ModuleGraph.invalidateAll","ModuleGraph.getModuleById","ViteDevServer.close","ViteDevServer.moduleGraph","createLogger"] |
| config | @types/process | 3 | 3 | 14 | 31 | 15 | 221.42857142857144 | ["global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.Process.cwd","global.NodeJS.Process.env"] |
| config | @types/module | 2 | 2 | 14 | 31 | 15 | 221.42857142857144 | ["global.NodeJS.Require.resolve"] |
| config | fs | 2 | 2 | 14 | 31 | 15 | 221.42857142857144 | ["Stats.isDirectory","Stats.isFile"] |
| config | node:fs | 2 | 2 | 14 | 31 | 15 | 221.42857142857144 | ["node:fs",".statSync"] |
| config | @types/isEqual | 1 | 2 | 14 | 31 | 15 | 221.42857142857144 | ["isEqual"] |
| config | @types/pick | 1 | 1 | 14 | 31 | 15 | 221.42857142857144 | ["pick"] |
| config | node:child_process | 1 | 1 | 14 | 31 | 15 | 221.42857142857144 | ["execSync"] |
| config | picocolors | 1 | 1 | 14 | 31 | 15 | 221.42857142857144 | ["picocolors"] |
| loading-indicator | @types/process | 2 | 2 | 1 | 2 | 1 | 200 | ["global.NodeJS.ReadStream","global.NodeJS.WriteStream"] |
| prerender | @types/path | 3 | 3 | 6 | 12 | 6 | 200 | ["path.PlatformPath.dirname","path.PlatformPath.join","path.PlatformPath.relative"] |
| prerender | node | 3 | 3 | 6 | 12 | 6 | 200 | ["Plugin","PreviewServer.close","ResolvedConfig.root"] |
| prerender | @types/process | 2 | 6 | 6 | 12 | 6 | 200 | ["global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.env"] |
| prerender | promises | 2 | 2 | 6 | 12 | 6 | 200 | ["mkdir","writeFile"] |
| prerender | node:path | 1 | 3 | 6 | 12 | 6 | 200 | ["node:path"] |
| prerender | p-map | 1 | 1 | 6 | 12 | 6 | 200 | ["p-map"] |
| prompts-select | sisteransi | 4 | 48 | 3 | 6 | 3 | 200 | ["erase.line","cursor.to","erase","cursor.hide"] |
| prompts-select | @types/timers | 1 | 12 | 3 | 6 | 3 | 200 | ["global.NodeJS.Timeout"] |
| prompts-select | readline | 1 | 12 | 3 | 6 | 3 | 200 | ["Key"] |
| virtual-route-config | dist | 2 | 2 | 1 | 2 | 1 | 200 | ["dist","path.resolve"] |
| prompts-confirm | sisteransi | 4 | 48 | 3 | 5 | 2 | 166.66666666666669 | ["cursor.to","erase","erase.line","cursor.hide"] |
| prompts-confirm | readline | 1 | 12 | 3 | 5 | 2 | 166.66666666666669 | ["Key"] |
| react-router-express | @types/express | 5 | 5 | 3 | 5 | 3 | 166.66666666666669 | ["e.Response","e.NextFunction","e.Request"] |
| react-router-express | @types/express-serve-static-core | 2 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["ParamsDictionary"] |
| react-router-express | @types/qs | 2 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["QueryString.ParsedQs"] |
| typegen | promises | 4 | 4 | 3 | 5 | 3 | 166.66666666666669 | [".rm","promises"] |
| typegen | picocolors | 2 | 4 | 3 | 5 | 3 | 166.66666666666669 | ["green","red"] |
| typegen | node | 1 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["node"] |
| create-react-router | @types/process | 2 | 24 | 2 | 3 | 2 | 150 | ["global.NodeJS.ReadStream","global.NodeJS.WriteStream"] |
| create-react-router | node:process | 1 | 48 | 2 | 3 | 2 | 150 | ["node:process"] |
| normalizeSlashes | @types/path | 4 | 4 | 2 | 3 | 2 | 150 | ["path.PlatformPath.sep","path.PlatformPath.win32"] |
| normalizeSlashes | node:path | 2 | 2 | 2 | 3 | 2 | 150 | ["node:path"] |
| routes | dist | 30 | 96 | 18 | 27 | 4 | 150 | ["resolve","string","BaseIssue","notValue","array","OptionalSchema","custom","ObjectSchema","ArraySchema","CustomIssue","SchemaWithPipe","optional","StringSchema","object","LazySchema","CustomSchema","lazy","BaseSchema","boolean","pipe","NotValueAction","BooleanSchema","isAbsolute","relative","flatten","safeParse"] |
| routes | @types/pick | 3 | 3 | 18 | 27 | 4 | 150 | ["pick"] |
| stream | @types/stream | 7 | 8 | 4 | 6 | 3 | 150 | ["Stream.Readable","Stream.Writable.write","Stream.Writable.end","Stream.Writable"] |
| stream | @types/buffer | 2 | 2 | 4 | 6 | 3 | 150 | ["global.Buffer.toString","global.BufferConstructor.concat"] |
| route-chunks | @babel/lib | 33 | 66 | 13 | 19 | 3 | 146.15384615384616 | ["isClassDeclaration","isExportDeclaration","isExportAllDeclaration","isFunctionDeclaration","ExportNamedDeclaration.specifiers","isNodesEquivalent","isVariableDeclaration","ImportDeclaration.specifiers","isExportNamedDeclaration","File.program","Identifier.name","Program.body","ExportNamedDeclaration.declaration","isImportDeclaration","VariableDeclaration.declarations","isExportDefaultDeclaration","File"] |
| route-chunks | @types/babel__generator | 5 | 5 | 13 | 19 | 3 | 146.15384615384616 | ["GeneratorResult","GeneratorOptions"] |
| server | @types/express | 21 | 25 | 41 | 53 | 14 | 129.2682926829268 | ["e.Response","e.Request","e.Response.on","e.Request.protocol","e.Request.method","e.Request.get","e.Request.headers","e.Request.hostname","e.Request.originalUrl","e.Request.app","e.NextFunction","e.Response.end","e.Response.status","e.Response.flushHeaders","e.Response.append","e.Response.statusMessage"] |
| server | @types/api-gateway-proxy | 19 | 29 | 41 | 53 | 14 | 129.2682926829268 | ["APIGatewayEventRequestContextV2","APIGatewayProxyEventHeaders.host","APIGatewayProxyEventV2.cookies","APIGatewayProxyEventV2.headers","APIGatewayProxyEventV2.isBase64Encoded","APIGatewayProxyEventV2.rawPath","APIGatewayEventRequestContextV2.domainName","APIGatewayProxyEventV2.body","APIGatewayProxyEventV2.requestContext","APIGatewayEventRequestContextV2.http","APIGatewayProxyEventV2.rawQueryString","APIGatewayProxyEventV2","APIGatewayProxyResultV2","APIGatewayProxyEventHeaders","APIGatewayProxyStructuredResultV2"] |
| server | @types/react | 6 | 22 | 41 | 53 | 14 | 129.2682926829268 | ["React.Fragment","React.createElement","React.ReactElement","React.ReactNode","React.ComponentClass","React.FunctionComponent"] |
| server | @types/express-serve-static-core | 4 | 4 | 41 | 53 | 14 | 129.2682926829268 | ["ParamsDictionary","Application.enabled"] |
| server | async_hooks | 4 | 4 | 41 | 53 | 14 | 129.2682926829268 | ["AsyncLocalStorage.getStore"] |
| server | @types/qs | 3 | 3 | 41 | 53 | 14 | 129.2682926829268 | ["QueryString.ParsedQs"] |
| server | @mjackson/node-fetch-server | 2 | 10 | 41 | 53 | 14 | 129.2682926829268 | ["createRequestListener","ClientAddress"] |
| server | @types/buffer | 2 | 3 | 41 | 53 | 14 | 129.2682926829268 | ["global.BufferConstructor.from","global.Buffer.toString"] |
| server | @types/handler | 2 | 2 | 41 | 53 | 14 | 129.2682926829268 | ["Callback","Context"] |
| server | @types/process | 2 | 2 | 41 | 53 | 14 | 129.2682926829268 | ["global.NodeJS.ProcessEnv.ARC_SANDBOX","global.NodeJS.Process.env"] |
| server | http | 2 | 2 | 41 | 53 | 14 | 129.2682926829268 | ["RequestListener","IncomingHttpHeaders"] |
| server | @types/APIGatewayProxyEventHeaders."content-type | 1 | 1 | 41 | 53 | 14 | 129.2682926829268 | ["APIGatewayProxyEventHeaders.\"content-type\""] |
| server | @types/APIGatewayProxyEventHeaders."x-forwarded-host | 1 | 1 | 41 | 53 | 14 | 129.2682926829268 | ["APIGatewayProxyEventHeaders.\"x-forwarded-host\""] |
| flatRoutes | @types/path | 8 | 18 | 13 | 15 | 5 | 115.38461538461539 | ["path.PlatformPath.win32","path.PlatformPath.sep","path.PlatformPath.join","path.PlatformPath.dirname","path.PlatformPath.extname","path.PlatformPath.relative","path.PlatformPath.posix"] |
| flatRoutes | fs | 3 | 3 | 13 | 15 | 5 | 115.38461538461539 | ["Dirent.name","Dirent.isDirectory","Dirent.isFile"] |
| flatRoutes | node:fs | 3 | 4 | 13 | 15 | 5 | 115.38461538461539 | [".existsSync",".readdirSync","node:fs"] |
| flatRoutes | node:path | 3 | 13 | 13 | 15 | 5 | 115.38461538461539 | ["node:path"] |
| flatRoutes | esm | 1 | 1 | 13 | 15 | 5 | 115.38461538461539 | ["makeRe"] |
| cookies | dist | 7 | 19 | 6 | 6 | 2 | 100 | ["ParseOptions","StringifyOptions","parse","serialize","Cookies.name","SerializeOptions"] |
| copy-template | node:url | 2 | 2 | 2 | 2 | 1 | 100 | [".fileURLToPath","node:url"] |
| detectPackageManager | @types/process | 1 | 1 | 1 | 1 | 1 | 100 | ["global.NodeJS.Process.env"] |
| has-dependency | @types/module | 1 | 1 | 1 | 1 | 1 | 100 | ["global.NodeJS.Require.resolve"] |
| virtual-route-modules | @types/babel__generator | 2 | 2 | 4 | 4 | 2 | 100 | ["GeneratorResult.code","GeneratorResult"] |
| virtual-route-modules | lexer | 2 | 2 | 4 | 4 | 2 | 100 | ["parse","init"] |
| babel | @types/babel__generator | 1 | 1 | 2 | 1 | 1 | 50 | ["generate"] |
| sessions | dist | 6 | 32 | 11 | 5 | 1 | 45.45454545454546 | ["ParseOptions","StringifyOptions","SerializeOptions.maxAge","SerializeOptions.expires","SerializeOptions"] |
| context | @types/react | 27 | 51 | 21 | 9 | 1 | 42.857142857142854 | ["React.createContext","React.Context","React.ReactElement","React.ReactNode","React.useContext","React.Context.Provider","React.ProviderProps","React.FunctionComponentElement","React.createElement"] |
| generate | dist | 4 | 4 | 5 | 2 | 2 | 40 | ["join"] |
| generate | @types/babel__generator | 1 | 3 | 5 | 2 | 2 | 40 | ["GeneratorResult.code"] |
| utils | @types/process | 7 | 9 | 149 | 29 | 12 | 19.46308724832215 | ["global.NodeJS.Process.stderr","global.NodeJS.WriteStream","global.NodeJS.ProcessEnv.TERM","global.NodeJS.Process.stdout","global.NodeJS.Process.env"] |
| utils | @types/react | 6 | 27 | 149 | 29 | 12 | 19.46308724832215 | ["React.FunctionComponent","React.ComponentClass","React.ReactNode"] |
| utils | node:fs | 6 | 6 | 149 | 29 | 12 | 19.46308724832215 | [".promises","node:fs"] |
| utils | sisteransi | 5 | 6 | 149 | 29 | 12 | 19.46308724832215 | ["cursor.to","erase.lines","erase.line","cursor","erase"] |
| utils | node:process | 4 | 8 | 149 | 29 | 12 | 19.46308724832215 | ["node:process"] |
| utils | promises | 4 | 4 | 149 | 29 | 12 | 19.46308724832215 | [".mkdir","readdir",".stat"] |
| utils | readline | 4 | 26 | 149 | 29 | 12 | 19.46308724832215 | ["Key.name","Key.meta","Key","Key.ctrl"] |
| utils | node:path | 3 | 7 | 149 | 29 | 12 | 19.46308724832215 | ["node:path"] |
| utils | @types/path | 2 | 5 | 149 | 29 | 12 | 19.46308724832215 | ["path.PlatformPath.sep"] |
| utils | fs | 2 | 2 | 149 | 29 | 12 | 19.46308724832215 | ["Stats.isFile","Stats.isDirectory"] |
| utils | picocolors | 1 | 39 | 149 | 29 | 12 | 19.46308724832215 | ["picocolors"] |
| utils | types | 1 | 2 | 149 | 29 | 12 | 19.46308724832215 | ["Formatter"] |
| build | node | 1 | 1 | 7 | 1 | 1 | 14.285714285714286 | ["version"] |
| routeModules | @types/react | 12 | 86 | 21 | 3 | 1 | 14.285714285714285 | ["React.ReactElement","React.ComponentClass","React.FunctionComponent"] |
| fog-of-war | @types/react | 1 | 1 | 9 | 1 | 1 | 11.11111111111111 | ["React.useEffect"] |
| react-router | @types/react | 31 | 79 | 178 | 19 | 4 | 10.674157303370787 | ["React.Context.Provider","React.ProviderProps","React.FunctionComponentElement","React.createElement","React.ComponentClass","React.FunctionComponent","React.Fragment","React.ReactElement","React.ReactNode","React.createContext","React.Context","React.useEffect"] |
| react-router | dist | 7 | 19 | 178 | 19 | 4 | 10.674157303370787 | ["ParseOptions","SerializeOptions","parse","serialize","Cookies.name","StringifyOptions"] |
| react-router | async_hooks | 4 | 4 | 178 | 19 | 4 | 10.674157303370787 | ["AsyncLocalStorage.getStore"] |

### 3.5 TypeScript Charts


![Typescript_Top_external_modules_by_elements_above_threshold](./Typescript_Top_external_modules_by_elements_above_threshold.svg)

![Typescript_Top_external_modules_by_elements_others_drilldown](./Typescript_Top_external_modules_by_elements_others_drilldown.svg)

![Typescript_Top_external_modules_by_modules_above_threshold](./Typescript_Top_external_modules_by_modules_above_threshold.svg)

![Typescript_Top_external_namespaces_by_elements_above_threshold](./Typescript_Top_external_namespaces_by_elements_above_threshold.svg)

![Typescript_Top_external_namespaces_by_modules_above_threshold](./Typescript_Top_external_namespaces_by_modules_above_threshold.svg)

![Typescript_Most_spread_modules_by_declarations_above_threshold](./Typescript_Most_spread_modules_by_declarations_above_threshold.svg)

![Typescript_Most_spread_modules_by_modules_above_threshold](./Typescript_Most_spread_modules_by_modules_above_threshold.svg)

![Typescript_Most_spread_namespaces_by_declarations_above_threshold](./Typescript_Most_spread_namespaces_by_declarations_above_threshold.svg)

![Typescript_Most_spread_namespaces_by_modules_above_threshold](./Typescript_Most_spread_namespaces_by_modules_above_threshold.svg)

---

## 4. Package Management

### 4.1 Maven POM Declared Dependencies

Java dependencies declared in Maven `pom.xml` files.



### 4.2 package.json Declared Dependencies

Node.js dependencies declared in `package.json` files, ranked by occurrence across repository packages.

| dependencyName | usingPackageCount | dependencyVersionCount | packageNameExamples | dependencyVersionExamples | packageDirectory |
| --- | --- | --- | --- | --- | --- |
| react-router | 29 | 0 | ["@playground/split-route-modules-spa","@playground/framework-express","@playground/middleware","@playground/framework-vite-5","@playground/rsc-vite-7-framework","@playground/framework-spa","integration-rsc-vite-framework","integration-vite-7-beta-template","integration-rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-vite-5"] |
| react | 26 | 0 | ["@playground/split-route-modules-spa","@playground/framework-express","@playground/middleware","@playground/framework-vite-5","@playground/rsc-vite-7-framework","@playground/framework-spa","integration-rsc-vite-framework","integration-vite-7-beta-template","integration-rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-vite-5"] |
| react-dom | 26 | 0 | ["@playground/split-route-modules-spa","@playground/framework-express","@playground/middleware","@playground/framework-vite-5","@playground/rsc-vite-7-framework","@playground/framework-spa","integration-rsc-vite-framework","integration-vite-7-beta-template","integration-rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-vite-5"] |
| isbot | 22 | 0 | ["@playground/split-route-modules-spa","@playground/framework-express","@playground/middleware","@playground/framework-vite-5","@playground/framework-spa","integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-plugin-cloudflare-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-vite-5"] |
| @react-router/node | 21 | 0 | ["@playground/split-route-modules-spa","@playground/framework-express","@playground/middleware","@playground/framework-vite-5","@playground/framework-spa","integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-8-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-vite-5"] |
| express | 15 | 0 | ["@playground/framework-express","@playground/middleware","@playground/rsc-vite-7-framework","integration-rsc-vite-framework","integration-vite-7-beta-template","integration-rsc-vite","integration-vite-6-template","@playground/rsc-vite-framework","integration-vite-5-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-7-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite-framework"] |
| @react-router/serve | 13 | 0 | ["@playground/framework-vite-5","integration-rsc-vite-framework","integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-8-template","@playground/perf-routes","@playground/split-route-modules","@playground/framework-vite-6"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-vite-5","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-7-beta-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-6-template"] |
| compression | 8 | 0 | ["@playground/framework-express","@playground/middleware","@playground/rsc-vite-7-framework","integration-rsc-vite-framework","integration-rsc-vite","@playground/rsc-vite-framework","@react-router/serve","@playground/rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-7-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite-framework"] |
| @react-router/express | 8 | 0 | ["@playground/framework-express","@playground/middleware","integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-8-template","integration","@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-7-beta-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-6-template"] |
| @mjackson/node-fetch-server | 7 | 0 | ["@playground/rsc-vite-7-framework","integration-rsc-vite-framework","integration-rsc-vite","@playground/rsc-vite-framework","@react-router/node","@react-router/serve","@playground/rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-7-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-framework"] |
| serialize-javascript | 7 | 0 | ["integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-plugin-cloudflare-template","integration-vite-8-template","integration","@playground/vite-plugin-cloudflare"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-7-beta-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-6-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-5-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-plugin-cloudflare-template"] |
| react-server-dom-webpack | 6 | 0 | ["@playground/rsc-vite-7-framework","integration-rsc-vite-framework","integration-rsc-vite","@playground/rsc-vite-framework","integration","@playground/rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-7-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-framework"] |
| @vanilla-extract/vite-plugin | 5 | 0 | ["integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-8-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-7-beta-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-6-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-5-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-8-template"] |
| @vanilla-extract/css | 5 | 0 | ["integration-vite-7-beta-template","integration-vite-6-template","integration-vite-5-template","integration-vite-8-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-7-beta-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-6-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-5-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/vite-8-template"] |
| semver | 5 | 0 | ["integration","create-react-router","@react-router/dev","@remix-run/react-router","react-router-scripts"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| morgan | 3 | 0 | ["@playground/framework-express","@playground/middleware","@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-serve"] |
| prettier | 3 | 0 | ["integration","@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| picocolors | 3 | 0 | ["create-react-router","@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| cross-env | 2 | 0 | ["@playground/middleware","integration-rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/rsc-vite"] |
| remix-utils | 2 | 0 | ["@playground/rsc-vite-7-framework","@playground/rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-7-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/playground/rsc-vite-framework"] |
| typescript | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| strip-ansi | 2 | 0 | ["integration","create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| dedent | 2 | 0 | ["integration","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| get-port | 2 | 0 | ["integration","@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-serve"] |
| pathe | 2 | 0 | ["integration","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| execa | 2 | 0 | ["integration","create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| @playwright/test | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| vite | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @mdx-js/rollup | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| arg | 2 | 0 | ["create-react-router","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| @babel/preset-typescript | 2 | 0 | ["@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @babel/core | 2 | 0 | ["@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @react-router/cloudflare | 1 | 0 | ["integration-cloudflare-dev-proxy-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/cloudflare-dev-proxy-template"] |
| miniflare | 1 | 0 | ["integration-cloudflare-dev-proxy-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration/helpers/cloudflare-dev-proxy-template"] |
| @types/express | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| cheerio | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @types/shelljs | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| postcss-import | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| vite-env-only | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| strip-indent | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @types/dedent | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| postcss | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| vite-tsconfig-paths | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @types/cross-spawn | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| shelljs | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @types/glob | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| glob | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| wait-on | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| cross-spawn | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @react-router/dev | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| type-fest | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @types/semver | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| @types/wait-on | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/integration"] |
| tar-fs | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| log-update | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| @remix-run/web-fetch | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| sort-package-json | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| sisteransi | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| gunzip-maybe | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| proxy-agent | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router"] |
| react-router-dom | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router/__tests__/fixtures/basic"] |
| not-react-router | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/create-react-router/__tests__/fixtures/basic"] |
| cookie | 1 | 0 | ["react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router"] |
| set-cookie-parser | 1 | 0 | ["react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router"] |
| source-map-support | 1 | 0 | ["@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-serve"] |
| @babel/plugin-syntax-jsx | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| es-module-lexer | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| p-map | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| vite-node | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| pkg-types | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| exit-hook | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| babel-dead-code-elimination | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| @remix-run/node-fetch-server | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| @babel/parser | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| @babel/types | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| tinyglobby | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| jsesc | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| @babel/generator | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| react-refresh | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| valibot | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| @babel/traverse | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| lodash | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| chokidar | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-dev"] |
| minimatch | 1 | 0 | ["@react-router/fs-routes"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-fs-routes"] |
| @types/aws-lambda | 1 | 0 | ["@react-router/architect"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-architect"] |
| @architect/functions | 1 | 0 | ["@react-router/architect"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/packages/react-router-architect"] |
| eslint-plugin-jsx-a11y | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @typescript-eslint/parser | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @babel/preset-env | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-plugin-import | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @types/react-test-renderer | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-plugin-react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| unist-util-remove | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| remark-parse | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| remark-stringify | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @types/jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| unified | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| vitest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| fast-glob | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @manypkg/get-packages | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @types/jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-plugin-react-hooks | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-config-react-app | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @babel/preset-react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| remark-gfm | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @types/react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| typedoc | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| babel-jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-plugin-jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-plugin-jsdoc | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| dox | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @types/react-dom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @typescript-eslint/eslint-plugin | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| eslint-plugin-flowtype | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| prompts | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| jsonfile | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| @eslint/compat | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| babel-plugin-dev-expression | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7"] |
| match-sorter | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/tutorials/address-book"] |
| tiny-invariant | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/tutorials/address-book"] |
| sort-by | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/tutorials/address-book"] |
| @octokit/request | 1 | 0 | ["react-router-scripts"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-7.18.7/./source/react-router-7.18.7/scripts"] |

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
