---
title: "External Dependencies Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "react-router-8.5.3"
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
| @types/path | 20 | 29 | 77 | 183 | 147 | 697 | ["<createFileSessionStorage> of module <react-router-node> imports <path.PlatformPath.dirname> from external module <path>","<createFileSessionStorage> of module <react-router-node> imports <path.PlatformPath.join> from external module <path>","<createFileSessionStorage> of module <fileStorage> imports <path.PlatformPath.dirname> from external module <path>","<createFileSessionStorage> of module <fileStorage> imports <path.PlatformPath.join> from external module <path>"] |
| node | 20 | 32 | 261 | 418 | 147 | 697 | ["<reactRouterRSCVitePlugin> of module <vite> imports <Connect.Server.use> from external module <node>","<reactRouterRSCVitePlugin> of module <vite> imports <ResolvedConfig.environments> from external module <node>","<reactRouterRSCVitePlugin> of module <vite> imports <transformWithEsbuild> from external module <node>","<reactRouterRSCVitePlugin> of module <vite> imports <Connect.IncomingMessage.url> from external module <node>"] |
| @types/process | 19 | 23 | 61 | 108 | 147 | 697 | ["<createReactRouterRequest> of module <server> imports <global.NodeJS.ProcessEnv.ARC_SANDBOX> from external module <process>","<createReactRouterRequest> of module <server> imports <global.NodeJS.Process.env> from external module <process>","<getBuildTimeHeader> of module <dev> imports <global.NodeJS.ProcessEnv.hasOwnProperty> from external module <process>","<getBuildTimeHeader> of module <dev> imports <global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST> from external module <process>"] |
| dist | 18 | 28 | 89 | 306 | 147 | 697 | ["<createCookie> of module <react-router> imports <serialize> from external module <dist>","<createCookie> of module <react-router> imports <parse> from external module <dist>","<createCookie> of module <react-router> imports <Cookies.name> from external module <dist>","<createCookie> of module <react-router> imports <serialize> from external module <dist>"] |
| node:fs | 11 | 13 | 26 | 61 | 147 | 697 | ["<createFileSessionStorage> of module <react-router-node> imports <promises> from external module <node:fs>","<createFileSessionStorage> of module <fileStorage> imports <promises> from external module <node:fs>","<flatRoutes> of module <flatRoutes> imports <.readdirSync> from external module <node:fs>","<flatRoutes> of module <flatRoutes> imports <node:fs> from external module <node:fs>"] |
| picocolors | 10 | 11 | 13 | 77 | 147 | 697 | ["<color> of module <utils> imports <picocolors> from external module <picocolors>","<reactRouterRSCVitePlugin> of module <vite> imports <picocolors> from external module <picocolors>","<reactRouterRSCVitePlugin> of module <plugin> imports <picocolors> from external module <picocolors>","<reactRouterVitePlugin> of module <vite> imports <picocolors> from external module <picocolors>"] |
| promises | 10 | 14 | 52 | 76 | 147 | 697 | ["<createFileSessionStorage> of module <react-router-node> imports <.readFile> from external module <promises>","<createFileSessionStorage> of module <react-router-node> imports <.writeFile> from external module <promises>","<createFileSessionStorage> of module <react-router-node> imports <.rename> from external module <promises>","<createFileSessionStorage> of module <react-router-node> imports <.unlink> from external module <promises>"] |
| @types/react | 9 | 32 | 129 | 539 | 147 | 697 | ["<AwaitContextProvider> of module <react-router> imports <React.createElement> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.Context.Provider> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.ProviderProps> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.FunctionComponentElement> from external module <react>"] |
| fs | 8 | 7 | 19 | 29 | 147 | 697 | ["<createFileSessionStorage> of module <react-router-node> imports <Stats.mode> from external module <fs>","<createFileSessionStorage> of module <fileStorage> imports <Stats.mode> from external module <fs>","<flatRoutes> of module <flatRoutes> imports <Dirent.isDirectory> from external module <fs>","<flatRoutes> of module <flatRoutes> imports <Dirent.isFile> from external module <fs>"] |
| node:path | 8 | 12 | 12 | 29 | 147 | 697 | ["<flatRoutes> of module <flatRoutes> imports <node:path> from external module <node:path>","<flatRoutesUniversal> of module <flatRoutes> imports <node:path> from external module <node:path>","<isSegmentSeparator> of module <flatRoutes> imports <node:path> from external module <node:path>","<flatRoutes> of module <react-router-fs-routes> imports <node:path> from external module <node:path>"] |
| http | 7 | 6 | 16 | 26 | 147 | 697 | ["<createRequestListener> of module <server> imports <RequestListener> from external module <http>","<createRequestListener> of module <react-router-node> imports <RequestListener> from external module <http>","<createRemixHeaders> of module <server> imports <IncomingHttpHeaders> from external module <http>","<reactRouterRSCVitePlugin> of module <vite> imports <ServerResponse.setHeader> from external module <http>"] |
| @types/babel__generator | 6 | 8 | 15 | 18 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <GeneratorResult> from external module <babel__generator>","<reactRouterVitePlugin> of module <vite> imports <GeneratorResult.code> from external module <babel__generator>","<reactRouterVitePlugin> of module <plugin> imports <GeneratorResult> from external module <babel__generator>","<reactRouterVitePlugin> of module <plugin> imports <GeneratorResult.code> from external module <babel__generator>"] |
| @types/buffer | 6 | 5 | 13 | 13 | 147 | 697 | ["<readableStreamToString> of module <stream> imports <global.Buffer.toString> from external module <buffer>","<readableStreamToString> of module <stream> imports <global.BufferConstructor.concat> from external module <buffer>","<readableStreamToString> of module <react-router-node> imports <global.Buffer.toString> from external module <buffer>","<readableStreamToString> of module <react-router-node> imports <global.BufferConstructor.concat> from external module <buffer>"] |
| @types/module | 6 | 7 | 8 | 12 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <global.NodeJS.Require.resolve> from external module <module>","<reactRouterVitePlugin> of module <plugin> imports <global.NodeJS.Require.resolve> from external module <module>","<generateEntry> of module <commands> imports <global.NodeJS.Require.resolve> from external module <module>","<resolveRSCEntryFiles> of module <config> imports <global.NodeJS.Require.resolve> from external module <module>"] |
| readline | 6 | 6 | 10 | 44 | 147 | 697 | ["<ConfirmPrompt> of module <prompts-confirm> imports <Key> from external module <readline>","<MultiSelectPrompt> of module <prompts-multi-select> imports <Key> from external module <readline>","<Prompt> of module <prompts-prompt-base> imports <Key> from external module <readline>","<Prompt> of module <prompts-prompt-base> imports <Interface.close> from external module <readline>"] |
| sisteransi | 6 | 6 | 27 | 72 | 147 | 697 | ["<ConfirmPrompt> of module <prompts-confirm> imports <cursor.to> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <erase> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <erase.line> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <cursor.hide> from external module <sisteransi>"] |
| @babel/lib | 5 | 7 | 73 | 164 | 147 | 697 | ["<transpile> of module <useJavascript> imports <lib> from external module <lib>","<transpile> of module <useJavascript> imports <lib> from external module <lib>","<removeExports> of module <remove-exports> imports <ExportNamedDeclaration.specifiers> from external module <lib>","<removeExports> of module <remove-exports> imports <ExportDeclaration.type> from external module <lib>"] |
| @remix-run/dist | 5 | 3 | 5 | 7 | 147 | 697 | ["<createRequestListener> of module <server> imports <createRequestListener> from external module <dist>","<createRequestListener> of module <react-router-node> imports <createRequestListener> from external module <dist>","<reactRouterVitePlugin> of module <vite> imports <sendResponse> from external module <dist>","<reactRouterVitePlugin> of module <plugin> imports <sendResponse> from external module <dist>"] |
| @types/pick | 5 | 5 | 9 | 9 | 147 | 697 | ["<index> of module <routes> imports <pick> from external module <pick>","<index> of module <routes> imports <pick> from external module <pick>","<route> of module <routes> imports <pick> from external module <pick>","<route> of module <routes> imports <pick> from external module <pick>"] |
| @types/babel__traverse | 4 | 4 | 23 | 67 | 147 | 697 | ["<traverse> of module <babel> imports <traverse> from external module <babel__traverse>","<traverse> of module <babel> imports <babel__traverse> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.isProgram> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.parentPath> from external module <babel__traverse>"] |
| @types/client | 4 | 2 | 8 | 8 | 147 | 697 | ["<DecodeFormStateFunction> of module <react-router> imports <ReactFormState> from external module <client>","<DecodeFormStateFunction> of module <react-router> imports <ReactFormState> from external module <client>","<DecodeFormStateFunction> of module <server> imports <ReactFormState> from external module <client>","<DecodeFormStateFunction> of module <dom-export> imports <ReactFormState> from external module <client>"] |
| lexer | 4 | 3 | 6 | 6 | 147 | 697 | ["<reactRouterRSCVitePlugin> of module <vite> imports <init> from external module <lexer>","<reactRouterRSCVitePlugin> of module <plugin> imports <init> from external module <lexer>","<reactRouterVitePlugin> of module <vite> imports <init> from external module <lexer>","<reactRouterVitePlugin> of module <plugin> imports <init> from external module <lexer>"] |
| module-runner | 4 | 3 | 4 | 4 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <ModuleRunner.import> from external module <module-runner>","<reactRouterVitePlugin> of module <plugin> imports <ModuleRunner.import> from external module <module-runner>","<createConfigLoader> of module <config> imports <ModuleRunner.clearCache> from external module <module-runner>","<Context> of module <vite-runner> imports <ModuleRunner> from external module <module-runner>"] |
| node:process | 4 | 8 | 8 | 47 | 147 | 697 | ["<Context> of module <create-react-router> imports <node:process> from external module <node:process>","<PromptOptions> of module <prompts-prompt-base> imports <node:process> from external module <node:process>","<Prompt> of module <prompts-prompt-base> imports <node:process> from external module <node:process>","<stderr> of module <utils> imports <node:process> from external module <node:process>"] |
| rollup | 4 | 3 | 13 | 21 | 147 | 697 | ["<reactRouterRSCVitePlugin> of module <vite> imports <PluginContext.environment> from external module <rollup>","<reactRouterRSCVitePlugin> of module <plugin> imports <PluginContext.environment> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <TransformPluginContext.environment> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <PluginContext.resolve> from external module <rollup>"] |
| @cloudflare/workers-types | 3 | 5 | 52 | 68 | 147 | 697 | ["<createRequestHandler> of module <react-router-cloudflare> imports <EventContext.request> from external module <workers-types>","<createRequestHandler> of module <react-router-cloudflare> imports <EventContext.waitUntil> from external module <workers-types>","<createRequestHandler> of module <react-router-cloudflare> imports <Request.cf> from external module <workers-types>","<createRequestHandler> of module <react-router-cloudflare> imports <EventContext.passThroughOnException> from external module <workers-types>"] |
| @types/babel__core | 3 | 2 | 8 | 9 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <BabelFileResult.code> from external module <babel__core>","<reactRouterVitePlugin> of module <vite> imports <BabelFileResult.map> from external module <babel__core>","<reactRouterVitePlugin> of module <vite> imports <transformAsync> from external module <babel__core>","<reactRouterVitePlugin> of module <plugin> imports <BabelFileResult.code> from external module <babel__core>"] |
| node:url | 3 | 2 | 4 | 6 | 147 | 697 | ["<copyTemplate> of module <copy-template> imports <.fileURLToPath> from external module <node:url>","<copyTemplate> of module <copy-template> imports <node:url> from external module <node:url>","<reactRouterVitePlugin> of module <vite> imports <.pathToFileURL> from external module <node:url>","<reactRouterVitePlugin> of module <plugin> imports <.pathToFileURL> from external module <node:url>"] |
| @architect/functions | 2 | 1 | 4 | 4 | 147 | 697 | ["<createArcTableSessionStorage> of module <react-router-architect> imports <functions> from external module <functions>","<createArcTableSessionStorage> of module <react-router-architect> imports <tables> from external module <functions>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <functions> from external module <functions>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <tables> from external module <functions>"] |
| @architect/tables | 2 | 1 | 6 | 10 | 147 | 697 | ["<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.get> from external module <tables>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.put> from external module <tables>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.delete> from external module <tables>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.get> from external module <tables>"] |
| @babel/babel-parser | 2 | 2 | 3 | 6 | 147 | 697 | ["<removeExports> of module <remove-exports> imports <ParseResult> from external module <babel-parser>","<decorateComponentExportsWithProps> of module <with-props> imports <ParseResult> from external module <babel-parser>","<decorateComponentExportsWithProps> of module <with-props> imports <ParseResult.program> from external module <babel-parser>"] |
| @remix-run/fetch-handler | 2 | 1 | 2 | 24 | 147 | 697 | ["<RequestListenerOptions> of module <react-router-node> imports <ClientAddress> from external module <fetch-handler>","<RequestListenerOptions> of module <server> imports <ClientAddress> from external module <fetch-handler>"] |
| @types/api-gateway-proxy | 2 | 5 | 24 | 29 | 147 | 697 | ["<GetLoadContextFunction> of module <react-router-architect> imports <APIGatewayEventRequestContextV2> from external module <api-gateway-proxy>","<GetLoadContextFunction> of module <react-router-architect> imports <APIGatewayProxyEventV2> from external module <api-gateway-proxy>","<GetLoadContextFunction> of module <server> imports <APIGatewayEventRequestContextV2> from external module <api-gateway-proxy>","<GetLoadContextFunction> of module <server> imports <APIGatewayProxyEventV2> from external module <api-gateway-proxy>"] |
| @types/express | 2 | 4 | 26 | 30 | 147 | 697 | ["<GetLoadContextFunction> of module <react-router-express> imports <e.Request> from external module <express>","<GetLoadContextFunction> of module <react-router-express> imports <e.Response> from external module <express>","<GetLoadContextFunction> of module <server> imports <e.Request> from external module <express>","<GetLoadContextFunction> of module <server> imports <e.Response> from external module <express>"] |
| @types/express-serve-static-core | 2 | 3 | 6 | 6 | 147 | 697 | ["<GetLoadContextFunction> of module <react-router-express> imports <ParamsDictionary> from external module <express-serve-static-core>","<GetLoadContextFunction> of module <server> imports <ParamsDictionary> from external module <express-serve-static-core>","<RequestHandler> of module <server> imports <ParamsDictionary> from external module <express-serve-static-core>","<RequestHandler> of module <react-router-express> imports <ParamsDictionary> from external module <express-serve-static-core>"] |
| @types/handler | 2 | 1 | 4 | 4 | 147 | 697 | ["<RequestHandler> of module <react-router-architect> imports <Context> from external module <handler>","<RequestHandler> of module <react-router-architect> imports <Callback> from external module <handler>","<RequestHandler> of module <server> imports <Context> from external module <handler>","<RequestHandler> of module <server> imports <Callback> from external module <handler>"] |
| @types/jsesc | 2 | 1 | 2 | 4 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <jsesc> from external module <jsesc>","<reactRouterVitePlugin> of module <plugin> imports <jsesc> from external module <jsesc>"] |
| @types/qs | 2 | 3 | 5 | 5 | 147 | 697 | ["<GetLoadContextFunction> of module <react-router-express> imports <QueryString.ParsedQs> from external module <qs>","<GetLoadContextFunction> of module <server> imports <QueryString.ParsedQs> from external module <qs>","<RequestHandler> of module <server> imports <QueryString.ParsedQs> from external module <qs>","<RequestHandler> of module <react-router-express> imports <QueryString.ParsedQs> from external module <qs>"] |
| @types/stream | 2 | 3 | 14 | 16 | 147 | 697 | ["<createReadableStreamFromReadable> of module <stream> imports <Stream.Readable> from external module <stream>","<createReadableStreamFromReadable> of module <react-router-node> imports <Stream.Readable> from external module <stream>","<writeAsyncIterableToWritable> of module <stream> imports <Stream.Writable> from external module <stream>","<writeAsyncIterableToWritable> of module <stream> imports <Stream.Writable.write> from external module <stream>"] |
| async_hooks | 2 | 4 | 8 | 8 | 147 | 697 | ["<getRequest> of module <react-router> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<getRequest> of module <server> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<redirect> of module <server> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<redirect> of module <react-router> imports <AsyncLocalStorage.getStore> from external module <async_hooks>"] |
| crypto | 2 | 1 | 4 | 4 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <Hash.digest> from external module <crypto>","<reactRouterVitePlugin> of module <vite> imports <Hash.update> from external module <crypto>","<reactRouterVitePlugin> of module <plugin> imports <Hash.digest> from external module <crypto>","<reactRouterVitePlugin> of module <plugin> imports <Hash.update> from external module <crypto>"] |
| node:child_process | 2 | 2 | 2 | 2 | 147 | 697 | ["<restartWithMergedOptions> of module <restart-with-conditions> imports <spawn> from external module <node:child_process>","<resolveEntryFiles> of module <config> imports <execSync> from external module <node:child_process>"] |
| node:crypto | 2 | 1 | 2 | 2 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <createHash> from external module <node:crypto>","<reactRouterVitePlugin> of module <plugin> imports <createHash> from external module <node:crypto>"] |
| url | 2 | 1 | 2 | 4 | 147 | 697 | ["<reactRouterVitePlugin> of module <vite> imports <URL.href> from external module <url>","<reactRouterVitePlugin> of module <plugin> imports <URL.href> from external module <url>"] |
| @remix-run/match | 1 | 1 | 2 | 40 | 147 | 697 | ["<RoutePatternDataRouteMatcher> of module <matcher-route-pattern> imports <createMultiMatcher> from external module <match>","<RoutePatternDataRouteMatcher> of module <matcher-route-pattern> imports <MultiMatcher.add> from external module <match>"] |
| @types/events | 1 | 1 | 1 | 1 | 147 | 697 | ["<Prompt> of module <prompts-prompt-base> imports <EventEmitter> from external module <events>"] |
| @types/globals | 1 | 1 | 1 | 1 | 147 | 697 | ["<createLock> of module <lock> imports <NodeJS.ErrnoException.code> from external module <globals>"] |
| @types/isEqual | 1 | 1 | 1 | 2 | 147 | 697 | ["<createConfigLoader> of module <config> imports <isEqual> from external module <isEqual>"] |
| @types/kebabCase | 1 | 1 | 1 | 1 | 147 | 697 | ["<getEnvironmentOptionsResolvers> of module <plugin> imports <kebabCase> from external module <kebabCase>"] |
| @types/semver | 1 | 1 | 2 | 2 | 147 | 697 | ["<run> of module <run> imports <lt> from external module <semver>","<run> of module <run> imports <semver> from external module <semver>"] |
| @types/timers | 1 | 1 | 1 | 3 | 147 | 697 | ["<SelectPrompt> of module <prompts-select> imports <global.NodeJS.Timeout> from external module <timers>"] |
| child_process | 1 | 1 | 2 | 3 | 147 | 697 | ["<restartWithMergedOptions> of module <restart-with-conditions> imports <ChildProcess.on> from external module <child_process>","<restartWithMergedOptions> of module <restart-with-conditions> imports <ChildProcess.kill> from external module <child_process>"] |
| chokidar | 1 | 1 | 5 | 6 | 147 | 697 | ["<createConfigLoader> of module <config> imports <_default.watch> from external module <chokidar>","<createConfigLoader> of module <config> imports <FSWatcher.on> from external module <chokidar>","<createConfigLoader> of module <config> imports <chokidar> from external module <chokidar>","<createConfigLoader> of module <config> imports <FSWatcher.add> from external module <chokidar>"] |
| esm | 1 | 1 | 1 | 1 | 147 | 697 | ["<flatRoutes> of module <flatRoutes> imports <makeRe> from external module <esm>"] |
| exit-hook | 1 | 1 | 1 | 1 | 147 | 697 | ["<dev> of module <commands> imports <exit-hook> from external module <exit-hook>"] |
| inspector | 1 | 3 | 4 | 6 | 147 | 697 | ["<start> of module <profiler> imports <Session.connect> from external module <inspector>","<start> of module <profiler> imports <Session.post> from external module <inspector>","<getSession> of module <profiler> imports <Session> from external module <inspector>","<stop> of module <profiler> imports <Session.post> from external module <inspector>"] |
| mjs | 1 | 1 | 2 | 2 | 147 | 697 | ["<createLock> of module <lock> imports <onExit> from external module <mjs>","<createLock> of module <lock> imports <signals> from external module <mjs>"] |
| net | 1 | 1 | 3 | 6 | 147 | 697 | ["<getResolvedUrl> of module <prerender> imports <AddressInfo.port> from external module <net>","<getResolvedUrl> of module <prerender> imports <AddressInfo.family> from external module <net>","<getResolvedUrl> of module <prerender> imports <AddressInfo.address> from external module <net>"] |
| node:inspector | 1 | 1 | 1 | 1 | 147 | 697 | ["<start> of module <profiler> imports <.Session> from external module <node:inspector>"] |
| node:readline | 1 | 1 | 3 | 12 | 147 | 697 | ["<Prompt> of module <prompts-prompt-base> imports <.emitKeypressEvents> from external module <node:readline>","<Prompt> of module <prompts-prompt-base> imports <.createInterface> from external module <node:readline>","<Prompt> of module <prompts-prompt-base> imports <node:readline> from external module <node:readline>"] |
| node:util | 1 | 1 | 1 | 1 | 147 | 697 | ["<run> of module <run> imports <parseArgs> from external module <node:util>"] |
| p-map | 1 | 1 | 1 | 1 | 147 | 697 | ["<prerender> of module <prerender> imports <p-map> from external module <p-map>"] |
| prettier | 1 | 1 | 2 | 2 | 147 | 697 | ["<transpile> of module <useJavascript> imports <format> from external module <prettier>","<transpile> of module <useJavascript> imports <prettier> from external module <prettier>"] |
| types | 1 | 1 | 1 | 2 | 147 | 697 | ["<color> of module <utils> imports <Formatter> from external module <types>"] |

### 3.2 Most Used External Namespaces

Groups by namespace to reveal declaration-level coupling within npm packages.

| externalNamespaceName | numberOfExternalCallerModules | numberOfExternalCallerElements | numberOfExternalDeclarationCalls | numberOfExternalDeclarationCallsWeighted | allModules | allInternalElements | exampleStories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types | 55 | 110 | 439 | 1070 | 147 | 697 | ["<createReadableStreamFromReadable> of module <stream> imports <Stream.Readable> from external namespace <@types>","<createReadableStreamFromReadable> of module <react-router-node> imports <Stream.Readable> from external namespace <@types>","<writeAsyncIterableToWritable> of module <stream> imports <Stream.Writable> from external namespace <@types>","<writeAsyncIterableToWritable> of module <stream> imports <Stream.Writable.write> from external namespace <@types>"] |
| no namespace | 53 | 99 | 605 | 1286 | 147 | 697 | ["<createRequestListener> of module <server> imports <RequestListener> from external namespace <>","<createRequestListener> of module <react-router-node> imports <RequestListener> from external namespace <>","<createFileSessionStorage> of module <react-router-node> imports <.readFile> from external namespace <>","<createFileSessionStorage> of module <react-router-node> imports <.writeFile> from external namespace <>"] |
| @remix-run | 6 | 5 | 9 | 71 | 147 | 697 | ["<createRequestListener> of module <server> imports <createRequestListener> from external namespace <@remix-run>","<createRequestListener> of module <react-router-node> imports <createRequestListener> from external namespace <@remix-run>","<RequestListenerOptions> of module <react-router-node> imports <ClientAddress> from external namespace <@remix-run>","<RequestListenerOptions> of module <server> imports <ClientAddress> from external namespace <@remix-run>"] |
| @babel | 5 | 7 | 76 | 170 | 147 | 697 | ["<transpile> of module <useJavascript> imports <lib> from external namespace <@babel>","<transpile> of module <useJavascript> imports <lib> from external namespace <@babel>","<removeExports> of module <remove-exports> imports <ExportNamedDeclaration.specifiers> from external namespace <@babel>","<removeExports> of module <remove-exports> imports <ExportDeclaration.type> from external namespace <@babel>"] |
| @cloudflare | 3 | 5 | 52 | 68 | 147 | 697 | ["<createRequestHandler> of module <react-router-cloudflare> imports <EventContext.request> from external namespace <@cloudflare>","<createRequestHandler> of module <react-router-cloudflare> imports <EventContext.waitUntil> from external namespace <@cloudflare>","<createRequestHandler> of module <react-router-cloudflare> imports <Request.cf> from external namespace <@cloudflare>","<createRequestHandler> of module <react-router-cloudflare> imports <EventContext.passThroughOnException> from external namespace <@cloudflare>"] |
| @architect | 2 | 1 | 10 | 14 | 147 | 697 | ["<createArcTableSessionStorage> of module <react-router-architect> imports <functions> from external namespace <@architect>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.get> from external namespace <@architect>","<createArcTableSessionStorage> of module <react-router-architect> imports <tables> from external namespace <@architect>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.put> from external namespace <@architect>"] |

### 3.3 Most Spread External Modules

External modules referenced from the highest number of **different internal TypeScript modules**.

| externalModuleName | numberOfInternalModules | sumNumberOfUsedExternalDeclarations | minNumberOfUsedExternalDeclarations | maxNumberOfUsedExternalDeclarations | medNumberOfUsedExternalDeclarations | avgNumberOfUsedExternalDeclarations | stdNumberOfUsedExternalDeclarations | sumNumberOfInternalElements | minNumberOfInternalElements | maxNumberOfInternalElements | medNumberOfInternalElements | avgNumberOfInternalElements | stdNumberOfInternalElements | minNumberOfInternalElementsPercentage | maxNumberOfInternalElementsPercentage | medNumberOfInternalElementsPercentage | avgNumberOfInternalElementsPercentage | stdNumberOfInternalElementsPercentage | internalModuleExamples |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| @types/path | 18 | 57 | 1 | 9 | 2 | 3.166666666666666 | 2.50293944839921 | 32 | 1 | 6 | 1 | 1.7777777777777775 | 1.3527990831890462 | 0.14347202295552366 | 0.860832137733142 | 0.14347202295552366 | 0.2550613741431532 | 0.19408882111751022 | ["react-router-node","fileStorage","flatRoutes","react-router-fs-routes"] |
| node | 18 | 223 | 1 | 80 | 3 | 12.388888888888893 | 24.617399128853577 | 34 | 1 | 9 | 1 | 1.8888888888888888 | 2.138963159732493 | 0.14347202295552366 | 1.291248206599713 | 0.14347202295552366 | 0.27100271002710036 | 0.30688137155415973 | ["vite","plugin","commands","config"] |
| @types/process | 17 | 55 | 1 | 9 | 2 | 3.2352941176470593 | 2.250816845189372 | 25 | 1 | 4 | 1 | 1.4705882352941175 | 0.7998161553463028 | 0.14347202295552366 | 0.5738880918220947 | 0.14347202295552366 | 0.2109882690522407 | 0.11475124180004345 | ["server","dev","create-react-router","loading-indicator"] |
| dist | 15 | 68 | 1 | 26 | 2 | 4.533333333333334 | 6.3004157081289565 | 32 | 1 | 5 | 2 | 2.1333333333333324 | 1.3020130933435712 | 0.14347202295552366 | 0.7173601147776183 | 0.28694404591104733 | 0.3060736489717838 | 0.18680245241658125 | ["react-router","cookies","sessions","routes"] |
| node:fs | 11 | 21 | 1 | 3 | 2 | 1.909090909090909 | 0.7006490497453707 | 15 | 1 | 3 | 1 | 1.3636363636363635 | 0.8090398349558905 | 0.14347202295552366 | 0.430416068866571 | 0.14347202295552366 | 0.1956436676666232 | 0.11607458177272462 | ["react-router-node","fileStorage","flatRoutes","react-router-fs-routes"] |
| picocolors | 9 | 9 | 1 | 1 | 1 | 1 | 0 | 13 | 1 | 3 | 1 | 1.4444444444444444 | 0.7264831572567788 | 0.14347202295552366 | 0.430416068866571 | 0.14347202295552366 | 0.20723736649131197 | 0.1042300082147459 | ["utils","vite","plugin","commands"] |
| promises | 9 | 46 | 2 | 9 | 5 | 5.111111111111112 | 2.976761849915292 | 17 | 1 | 4 | 1 | 1.8888888888888888 | 1.2692955176439846 | 0.14347202295552366 | 0.5738880918220947 | 0.14347202295552366 | 0.27100271002710025 | 0.18210839564476108 | ["react-router-node","fileStorage","utils","vite"] |
| @types/react | 7 | 52 | 1 | 19 | 6 | 7.428571428571428 | 6.078847008469694 | 51 | 1 | 19 | 3 | 7.285714285714286 | 7.761320457119087 | 0.14347202295552366 | 2.7259684361549494 | 0.430416068866571 | 1.0452961672473868 | 1.1135323467889653 | ["react-router","context","server","route-discovery"] |
| fs | 7 | 19 | 1 | 5 | 2 | 2.714285714285714 | 1.7043362064926935 | 10 | 1 | 2 | 1 | 1.4285714285714286 | 0.5345224838248488 | 0.14347202295552366 | 0.28694404591104733 | 0.14347202295552366 | 0.20496003279360522 | 0.07668902206956224 | ["react-router-node","fileStorage","flatRoutes","utils"] |
| node:path | 7 | 7 | 1 | 1 | 1 | 1 | 0 | 12 | 1 | 3 | 1 | 1.7142857142857142 | 0.9511897312113418 | 0.14347202295552366 | 0.430416068866571 | 0.14347202295552366 | 0.24595203935232626 | 0.13646911495141203 | ["flatRoutes","react-router-fs-routes","normalizeSlashes","utils"] |
| @types/babel__generator | 6 | 10 | 1 | 2 | 2 | 1.6666666666666667 | 0.5163977794943223 | 9 | 1 | 3 | 1 | 1.5 | 0.8366600265340756 | 0.14347202295552366 | 0.430416068866571 | 0.14347202295552366 | 0.2152080344332855 | 0.12003730653286593 | ["vite","plugin","generate","babel"] |
| @types/buffer | 6 | 11 | 1 | 3 | 2 | 1.8333333333333333 | 0.752772652709081 | 8 | 1 | 2 | 1 | 1.3333333333333333 | 0.5163977794943222 | 0.14347202295552366 | 0.28694404591104733 | 0.14347202295552366 | 0.1912960306073649 | 0.07408863407379085 | ["stream","react-router-node","fileStorage","server"] |
| @types/module | 6 | 6 | 1 | 1 | 1 | 1 | 0 | 8 | 1 | 2 | 1 | 1.3333333333333333 | 0.5163977794943222 | 0.14347202295552366 | 0.28694404591104733 | 0.14347202295552366 | 0.1912960306073649 | 0.07408863407379085 | ["vite","plugin","commands","config"] |
| readline | 6 | 10 | 1 | 4 | 1 | 1.6666666666666665 | 1.2110601416389966 | 6 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prompts-confirm","prompts-multi-select","prompts-prompt-base","prompts-select"] |
| sisteransi | 6 | 27 | 3 | 7 | 4 | 4.5 | 1.378404875209022 | 6 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prompts-confirm","prompts-multi-select","prompts-prompt-base","prompts-select"] |
| @babel/lib | 5 | 57 | 2 | 18 | 15 | 11.4 | 7.368853370776216 | 7 | 1 | 3 | 1 | 1.4 | 0.8944271909999159 | 0.14347202295552366 | 0.430416068866571 | 0.14347202295552366 | 0.20086083213773315 | 0.12832527847918448 | ["useJavascript","remove-exports","route-chunks","styles"] |
| @remix-run/dist | 5 | 5 | 1 | 1 | 1 | 1 | 0 | 5 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["server","react-router-node","vite","plugin"] |
| http | 5 | 11 | 1 | 3 | 2 | 2.2 | 0.8366600265340756 | 9 | 1 | 2 | 2 | 1.8 | 0.4472135954999579 | 0.14347202295552366 | 0.28694404591104733 | 0.28694404591104733 | 0.2582496413199426 | 0.06416263923959224 | ["server","react-router-node","vite","plugin"] |
| @types/babel__traverse | 4 | 23 | 2 | 15 | 3 | 5.75 | 6.238322424070968 | 4 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["babel","remove-exports","styles","with-props"] |
| @types/pick | 4 | 4 | 1 | 1 | 1 | 1 | 0 | 6 | 1 | 3 | 1 | 1.5 | 1 | 0.14347202295552366 | 0.430416068866571 | 0.14347202295552366 | 0.2152080344332855 | 0.14347202295552366 | ["routes","vite","plugin","config"] |
| module-runner | 4 | 4 | 1 | 1 | 1 | 1 | 0 | 4 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["vite","plugin","config","vite-runner"] |
| node:process | 4 | 4 | 1 | 1 | 1 | 1 | 0 | 8 | 1 | 4 | 1.5 | 2 | 1.4142135623730951 | 0.14347202295552366 | 0.5738880918220947 | 0.2152080344332855 | 0.28694404591104733 | 0.20290008068480558 | ["create-react-router","prompts-prompt-base","utils","restart-with-conditions"] |
| @cloudflare/workers-types | 3 | 44 | 4 | 22 | 18 | 14.666666666666668 | 9.451631252505218 | 10 | 1 | 5 | 4 | 3.333333333333333 | 2.0816659994661326 | 0.14347202295552366 | 0.7173601147776183 | 0.5738880918220947 | 0.47824007651841216 | 0.2986608320611381 | ["react-router-cloudflare","worker","workersKVStorage"] |
| @types/babel__core | 3 | 8 | 2 | 3 | 3 | 2.6666666666666665 | 0.5773502691896257 | 3 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["vite","plugin","useJavascript"] |
| @types/client | 3 | 3 | 1 | 1 | 1 | 1 | 0 | 6 | 2 | 2 | 2 | 2 | 0 | 0.28694404591104733 | 0.28694404591104733 | 0.28694404591104733 | 0.28694404591104733 | 0 | ["react-router","server","dom-export"] |
| lexer | 3 | 4 | 1 | 2 | 1 | 1.3333333333333333 | 0.5773502691896258 | 5 | 1 | 2 | 2 | 1.6666666666666667 | 0.5773502691896258 | 0.14347202295552366 | 0.28694404591104733 | 0.28694404591104733 | 0.2391200382592061 | 0.08283361107455176 | ["vite","plugin","virtual-route-modules"] |
| node:url | 3 | 4 | 1 | 2 | 1 | 1.3333333333333333 | 0.5773502691896257 | 3 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["copy-template","vite","plugin"] |
| @architect/functions | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["react-router-architect","arcTableSessionStorage"] |
| @architect/tables | 2 | 6 | 3 | 3 | 3 | 3 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["react-router-architect","arcTableSessionStorage"] |
| @babel/babel-parser | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["remove-exports","with-props"] |
| @remix-run/fetch-handler | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["react-router-node","server"] |
| @types/api-gateway-proxy | 2 | 18 | 3 | 15 | 9 | 9 | 8.48528137423857 | 7 | 2 | 5 | 3.5 | 3.5 | 2.1213203435596424 | 0.28694404591104733 | 0.7173601147776183 | 0.5021520803443328 | 0.5021520803443328 | 0.3043501210272084 | ["react-router-architect","server"] |
| @types/express | 2 | 19 | 3 | 16 | 9.5 | 9.5 | 9.192388155425117 | 6 | 2 | 4 | 3 | 3 | 1.4142135623730951 | 0.28694404591104733 | 0.5738880918220947 | 0.430416068866571 | 0.430416068866571 | 0.20290008068480556 | ["react-router-express","server"] |
| @types/express-serve-static-core | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.28694404591104733 | 0.430416068866571 | 0.35868005738880915 | 0.35868005738880915 | 0.10145004034240283 | ["react-router-express","server"] |
| @types/handler | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["react-router-architect","server"] |
| @types/jsesc | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["vite","plugin"] |
| @types/qs | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.28694404591104733 | 0.430416068866571 | 0.35868005738880915 | 0.35868005738880915 | 0.10145004034240283 | ["react-router-express","server"] |
| @types/stream | 2 | 8 | 4 | 4 | 4 | 4 | 0 | 6 | 3 | 3 | 3 | 3 | 0 | 0.430416068866571 | 0.430416068866571 | 0.430416068866571 | 0.430416068866571 | 0 | ["stream","react-router-node"] |
| async_hooks | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 8 | 4 | 4 | 4 | 4 | 0 | 0.5738880918220947 | 0.5738880918220947 | 0.5738880918220947 | 0.5738880918220947 | 0 | ["react-router","server"] |
| crypto | 2 | 4 | 2 | 2 | 2 | 2 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["vite","plugin"] |
| node:child_process | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["restart-with-conditions","config"] |
| node:crypto | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["vite","plugin"] |
| rollup | 2 | 11 | 5 | 6 | 5.5 | 5.5 | 0.7071067811865476 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.28694404591104733 | 0.430416068866571 | 0.35868005738880915 | 0.35868005738880915 | 0.10145004034240279 | ["vite","plugin"] |
| url | 2 | 2 | 1 | 1 | 1 | 1 | 0 | 2 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["vite","plugin"] |
| @remix-run/match | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["matcher-route-pattern"] |
| @types/events | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prompts-prompt-base"] |
| @types/globals | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["lock"] |
| @types/isEqual | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["config"] |
| @types/kebabCase | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["plugin"] |
| @types/semver | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["run"] |
| @types/timers | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prompts-select"] |
| child_process | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["restart-with-conditions"] |
| chokidar | 1 | 5 | 5 | 5 | 5 | 5 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["config"] |
| esm | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["flatRoutes"] |
| exit-hook | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["commands"] |
| inspector | 1 | 3 | 3 | 3 | 3 | 3 | 0 | 3 | 3 | 3 | 3 | 3 | 0 | 0.430416068866571 | 0.430416068866571 | 0.430416068866571 | 0.430416068866571 | 0 | ["profiler"] |
| mjs | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["lock"] |
| net | 1 | 3 | 3 | 3 | 3 | 3 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prerender"] |
| node:inspector | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["profiler"] |
| node:readline | 1 | 3 | 3 | 3 | 3 | 3 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prompts-prompt-base"] |
| node:util | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["run"] |
| p-map | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["prerender"] |
| prettier | 1 | 2 | 2 | 2 | 2 | 2 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["useJavascript"] |
| types | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0.14347202295552366 | 0 | ["utils"] |

### 3.4 External Module Usage per Internal Module (Sorted)

Which internal TypeScript modules depend on the most external modules?

| internalModuleName | externalModuleName | numberOfExternalDeclarationCaller | numberOfExternalDeclarationCalls | numberOfAllElementsInInternalModule | numberOfAllExternalDeclarationsUsedInInternalModule | numberOfAllExternalModulesUsedInInternalModule | externalDeclarationRate | externalDeclarationNames |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| with-props | @babel/lib | 18 | 35 | 1 | 35 | 4 | 3500 | ["identifier","ExportNamedDeclaration.source","exportSpecifier","variableDeclarator","variableDeclaration","exportNamedDeclaration","importSpecifier","importDeclaration","StringLiteral.value","stringLiteral","ExportSpecifier.local","ExportSpecifier.exported","callExpression","isIdentifier","Identifier.name","importDefaultSpecifier","Program.body","ExportNamedDeclaration.specifiers"] |
| with-props | @types/babel__traverse | 15 | 39 | 1 | 35 | 4 | 3500 | ["NodePath.isIdentifier","Scope.generateUidIdentifier","NodePath.isExportDefaultDeclaration","NodePath.get","NodePath.isExportNamedDeclaration","NodePath.remove","NodePath.replaceWith","NodePath.isFunctionDeclaration","NodePath.isExpression","NodePath.scope","NodePath.replaceWithMultiple","NodePath.insertAfter","NodePath.node","NodePath.isVariableDeclaration","NodePath.isExportSpecifier"] |
| with-props | @babel/babel-parser | 2 | 4 | 1 | 35 | 4 | 3500 | ["ParseResult","ParseResult.program"] |
| remove-exports | @babel/lib | 15 | 54 | 1 | 22 | 4 | 2200 | ["ExportNamedDeclaration.specifiers","ExportDeclaration.type","ExportDefaultDeclaration.declaration","VariableDeclaration.declarations","AssignmentExpression.left","ExportSpecifier.exported","ClassDeclaration.id","MemberExpression.object","VariableDeclarator.id","FunctionDeclaration.id","ExpressionStatement.expression","Expression.type","ExportSpecifier.local","Identifier.name","ExportNamedDeclaration.declaration"] |
| remove-exports | @types/babel__traverse | 4 | 24 | 1 | 22 | 4 | 2200 | ["NodePath.isProgram","NodePath.parentPath","NodePath.remove","NodePath.node"] |
| remove-exports | dist | 2 | 2 | 1 | 22 | 4 | 2200 | ["deadCodeElimination","findReferencedIdentifiers"] |
| remove-exports | @babel/babel-parser | 1 | 2 | 1 | 22 | 4 | 2200 | ["ParseResult"] |
| vite | node | 93 | 164 | 7 | 138 | 26 | 1971.4285714285716 | ["Connect.Server.use","ResolvedConfig.environments","transformWithEsbuild","Connect.IncomingMessage.url","UserConfig.server","UserConfig.logLevel","Logger.info","ResolvedEnvironmentOptions.build","normalizePath","ResolvedBuildEnvironmentOptions.outDir","Environment.name","UserConfig.base","createLogger","ResolvedConfig.plugins","PreviewServer.middlewares","Logger.error","Plugin.name","ResolvedConfig.base","PluginOption","ViteDevServer.ssrFixStacktrace","createServer","ManifestChunk.css","ModuleNode.url","ViteDevServer.middlewares","PluginContainer.buildStart","ModuleNode.file","DevEnvironment.moduleGraph","ViteDevServer.environments","Logger.warn","UserConfig.root","PreviewServer","ResolvedConfig.mode","ManifestChunk.assets","ResolvedConfig.command","defaultClientConditions","EnvironmentOptions.resolve","Environment.getTopLevelConfig","ViteBuilder.build","ViteDevServer.hot","Connect.IncomingMessage.originalUrl","ResolvedConfig.build","EnvironmentOptions.optimizeDeps","ResolvedConfig.root","ResolvedConfig","ManifestChunk.file","ResolvedServerOptions.middlewareMode","UserConfig.plugins","ViteDevServer","ResolvedConfig.logger","EnvironmentOptions","ViteDevServer.pluginContainer","ViteBuilder.environments","ViteBuilder","loadConfigFromFile","ConfigEnv.isPreview","UserConfig","ConfigEnv.mode","ViteDevServer.config","UserConfig.environments","ResolvedConfig.configFile","ResolvedServerOptions.watch","Plugin","ViteDevServer.transformRequest","ResolvedBuildOptions.assetsDir","NormalizedHotChannel.send","UserConfig.build","RunnableDevEnvironment.runner","PreviewServer.config","ResolvedConfig.server","DevEnvironment.reloadModule","Environment.config","ConfigEnv.command","isRunnableDevEnvironment","node","ESBuildOptions","version","EnvironmentOptions.build","BuildEnvironmentOptions","BuildEnvironmentOptions.rollupOptions"] |
| vite | @types/path | 9 | 40 | 7 | 138 | 26 | 1971.4285714285716 | ["path.PlatformPath.normalize","path.PlatformPath.join","path.PlatformPath.extname","path.PlatformPath.dirname","path.PlatformPath.resolve","path.PlatformPath.relative","path.PlatformPath.basename","path.PlatformPath.posix"] |
| vite | @types/process | 8 | 19 | 7 | 138 | 26 | 1971.4285714285716 | ["global.NodeJS.Process.env","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.cwd","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.ProcessEnv.hasOwnProperty","global.NodeJS.Process.exit"] |
| vite | promises | 7 | 15 | 7 | 138 | 26 | 1971.4285714285716 | ["readFile","rename","readdir","rm","cp","mkdir"] |
| vite | rollup | 7 | 11 | 7 | 138 | 26 | 1971.4285714285716 | ["PluginContext.environment","TransformPluginContext.environment","PluginContext.resolve","SourceDescription","ResolvedId.id","RollupOptions"] |
| vite | fs | 5 | 10 | 7 | 138 | 26 | 1971.4285714285716 | ["existsSync","Dirent.name","Dirent.path","Dirent.isFile","Dirent.parentPath"] |
| vite | http | 5 | 10 | 7 | 138 | 26 | 1971.4285714285716 | ["ServerResponse.setHeader","ServerResponse.end","ServerResponse.statusCode"] |
| vite | dist | 4 | 16 | 7 | 138 | 26 | 1971.4285714285716 | ["dist","resolve","relative","join"] |
| vite | @types/babel__core | 3 | 3 | 7 | 138 | 26 | 1971.4285714285716 | ["BabelFileResult.code","BabelFileResult.map","transformAsync"] |
| vite | @types/babel__generator | 2 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["GeneratorResult","GeneratorResult.code"] |
| vite | crypto | 2 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["Hash.digest","Hash.update"] |
| vite | lexer | 2 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["init"] |
| vite | node:fs | 2 | 8 | 7 | 138 | 26 | 1971.4285714285716 | ["existsSync","readdirSync"] |
| vite | picocolors | 2 | 12 | 7 | 138 | 26 | 1971.4285714285716 | ["picocolors"] |
| vite | @remix-run/dist | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["sendResponse"] |
| vite | @types/buffer | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["global.NonSharedBuffer.toString"] |
| vite | @types/jsesc | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["jsesc"] |
| vite | @types/module | 1 | 3 | 7 | 138 | 26 | 1971.4285714285716 | ["global.NodeJS.Require.resolve"] |
| vite | @types/pick | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["pick"] |
| vite | module-runner | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["ModuleRunner.import"] |
| vite | node:crypto | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["createHash"] |
| vite | node:url | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | [".pathToFileURL"] |
| vite | url | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["URL.href"] |
| lock | promises | 5 | 6 | 1 | 16 | 8 | 1600 | ["FileHandle.close","FileHandle.write","promises",".open",".mkdir"] |
| lock | @types/process | 4 | 5 | 1 | 16 | 8 | 1600 | ["global.NodeJS.Process.off","global.NodeJS.Process.listeners","global.NodeJS.Process.pid","global.NodeJS.Process.prependListener"] |
| lock | mjs | 2 | 2 | 1 | 16 | 8 | 1600 | ["onExit","signals"] |
| lock | node:fs | 2 | 2 | 1 | 16 | 8 | 1600 | [".rmSync","node:fs"] |
| lock | @types/globals | 1 | 1 | 1 | 16 | 8 | 1600 | ["NodeJS.ErrnoException.code"] |
| lock | @types/path | 1 | 1 | 1 | 16 | 8 | 1600 | ["path.PlatformPath.dirname"] |
| lock | node:path | 1 | 1 | 1 | 16 | 8 | 1600 | ["node:path"] |
| warn-on-client-source-maps | node | 11 | 12 | 1 | 12 | 2 | 1200 | ["ResolvedConfig.logger","ResolvedConfig.build","ResolvedBuildOptions.sourcemap","ConfigEnv.command","ResolvedConfig.environments","Plugin","ResolvedBuildEnvironmentOptions.sourcemap","Logger.warn","ResolvedConfig.mode","ResolvedEnvironmentOptions.build","ResolvedBuildOptions.ssr"] |
| warn-on-client-source-maps | picocolors | 1 | 2 | 1 | 12 | 2 | 1200 | ["picocolors"] |
| plugin | node | 103 | 174 | 17 | 143 | 28 | 841.1764705882354 | ["UserConfig.environments","defaultExternalConditions","defaultServerConditions","UserConfig.build","ModuleNode","ViteDevServer","ResolvedConfig","UserConfig","BuildEnvironment","resolveConfig","Plugin","ResolvedBuildOptions.manifest","ResolvedConfig.build","ViteDevServer.ssrFixStacktrace","createServer","ManifestChunk.css","ModuleNode.url","ViteDevServer.middlewares","Logger.error","PluginContainer.buildStart","ModuleNode.file","DevEnvironment.moduleGraph","ViteDevServer.environments","Logger.warn","UserConfig.root","PreviewServer","ResolvedConfig.mode","ManifestChunk.assets","ResolvedConfig.command","defaultClientConditions","EnvironmentOptions.resolve","Environment.getTopLevelConfig","ViteBuilder.build","ViteDevServer.hot","Connect.IncomingMessage.originalUrl","EnvironmentOptions.optimizeDeps","ResolvedConfig.root","ManifestChunk.file","ResolvedServerOptions.middlewareMode","UserConfig.plugins","UserConfig.base","ResolvedConfig.logger","normalizePath","EnvironmentOptions","ViteDevServer.pluginContainer","ViteBuilder.environments","ViteBuilder","UserConfig.logLevel","loadConfigFromFile","Plugin.name","ConfigEnv.isPreview","ConfigEnv.mode","ViteDevServer.config","Connect.IncomingMessage.url","ResolvedConfig.configFile","Environment.name","Logger.info","ResolvedServerOptions.watch","Connect.Server.use","ViteDevServer.transformRequest","ResolvedBuildOptions.assetsDir","NormalizedHotChannel.send","RunnableDevEnvironment.runner","createLogger","PreviewServer.config","ResolvedConfig.server","DevEnvironment.reloadModule","Environment.config","ConfigEnv.command","PreviewServer.middlewares","isRunnableDevEnvironment","UserConfig.server","ResolvedBuildOptions.emptyOutDir","ResolvedConfig.environments","transformWithEsbuild","ResolvedEnvironmentOptions.build","ResolvedBuildEnvironmentOptions.outDir","ResolvedConfig.plugins","ResolvedConfig.base","PluginOption"] |
| plugin | @types/path | 20 | 56 | 17 | 143 | 28 | 841.1764705882354 | ["path.PlatformPath.dirname","path.PlatformPath.resolve","path.PlatformPath.join","path.PlatformPath.posix","path.PlatformPath.relative","path.PlatformPath.basename","path.PlatformPath.isAbsolute","path.PlatformPath.normalize","path.PlatformPath.extname"] |
| plugin | promises | 10 | 19 | 17 | 143 | 28 | 841.1764705882354 | ["readdir","rm","readFile","rename","cp","mkdir"] |
| plugin | @types/process | 8 | 19 | 17 | 143 | 28 | 841.1764705882354 | ["global.NodeJS.Process.cwd","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.Process.env","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.ProcessEnv.hasOwnProperty","global.NodeJS.Process.exit"] |
| plugin | dist | 6 | 18 | 17 | 143 | 28 | 841.1764705882354 | ["readPackageJSON","PackageJson.dependencies","dist","resolve","relative","join"] |
| plugin | rollup | 6 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["TransformPluginContext.environment","PluginContext.resolve","SourceDescription","PluginContext.environment","ResolvedId.id"] |
| plugin | fs | 5 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["Dirent.name","Dirent.path","Dirent.isFile","Dirent.parentPath","existsSync"] |
| plugin | http | 5 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["ServerResponse.end","ServerResponse.setHeader","ServerResponse.statusCode"] |
| plugin | node:fs | 4 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["readFileSync","existsSync","readdirSync"] |
| plugin | @types/babel__core | 3 | 3 | 17 | 143 | 28 | 841.1764705882354 | ["BabelFileResult.code","BabelFileResult.map","transformAsync"] |
| plugin | picocolors | 3 | 13 | 17 | 143 | 28 | 841.1764705882354 | ["picocolors"] |
| plugin | @types/babel__generator | 2 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["GeneratorResult","GeneratorResult.code"] |
| plugin | @types/module | 2 | 4 | 17 | 143 | 28 | 841.1764705882354 | ["global.NodeJS.Require.resolve"] |
| plugin | crypto | 2 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["Hash.digest","Hash.update"] |
| plugin | lexer | 2 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["init"] |
| plugin | @remix-run/dist | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["sendResponse"] |
| plugin | @types/buffer | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["global.NonSharedBuffer.toString"] |
| plugin | @types/jsesc | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["jsesc"] |
| plugin | @types/kebabCase | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["kebabCase"] |
| plugin | @types/pick | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["pick"] |
| plugin | module-runner | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["ModuleRunner.import"] |
| plugin | node:crypto | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["createHash"] |
| plugin | node:url | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | [".pathToFileURL"] |
| plugin | url | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["URL.href"] |
| fileStorage | promises | 9 | 12 | 2 | 15 | 6 | 750 | [".readFile",".writeFile",".rename",".unlink",".mkdtemp",".chmod",".mkdir",".rm",".stat"] |
| fileStorage | @types/path | 3 | 6 | 2 | 15 | 6 | 750 | ["path.PlatformPath.dirname","path.PlatformPath.join"] |
| fileStorage | @types/buffer | 2 | 2 | 2 | 15 | 6 | 750 | ["global.Buffer.toString","global.BufferConstructor.from"] |
| fileStorage | fs | 1 | 1 | 2 | 15 | 6 | 750 | ["Stats.mode"] |
| fileStorage | node:fs | 1 | 12 | 2 | 15 | 6 | 750 | ["promises"] |
| prompts-prompt-base | @types/process | 4 | 12 | 2 | 14 | 6 | 700 | ["global.NodeJS.WriteStream","global.NodeJS.ReadStream","global.NodeJS.Process.stdout","global.NodeJS.Process.stdin"] |
| prompts-prompt-base | node:readline | 3 | 12 | 2 | 14 | 6 | 700 | [".emitKeypressEvents",".createInterface","node:readline"] |
| prompts-prompt-base | sisteransi | 3 | 9 | 2 | 14 | 6 | 700 | ["beep","cursor","cursor.show"] |
| prompts-prompt-base | node:process | 2 | 18 | 2 | 14 | 6 | 700 | ["node:process"] |
| prompts-prompt-base | readline | 2 | 6 | 2 | 14 | 6 | 700 | ["Key","Interface.close"] |
| prompts-prompt-base | @types/events | 1 | 1 | 2 | 14 | 6 | 700 | ["EventEmitter"] |
| restart-with-conditions | @types/process | 9 | 12 | 2 | 13 | 4 | 650 | ["global.NodeJS.ProcessEnv","global.NodeJS.Process.pid","global.NodeJS.Process.env","global.NodeJS.ProcessEnv.REACT_ROUTER_DEV_RESTARTED","global.NodeJS.Process.argv","global.NodeJS.Process.on","global.NodeJS.Process.kill","global.NodeJS.Process.exit","global.NodeJS.Process.off"] |
| restart-with-conditions | child_process | 2 | 3 | 2 | 13 | 4 | 650 | ["ChildProcess.on","ChildProcess.kill"] |
| restart-with-conditions | node:child_process | 1 | 1 | 2 | 13 | 4 | 650 | ["spawn"] |
| restart-with-conditions | node:process | 1 | 9 | 2 | 13 | 4 | 650 | ["node:process"] |
| run | @types/process | 2 | 4 | 1 | 6 | 4 | 600 | ["global.NodeJS.Process.versions","global.NodeJS.ProcessVersions.node"] |
| run | @types/semver | 2 | 2 | 1 | 6 | 4 | 600 | ["lt","semver"] |
| run | node:util | 1 | 1 | 1 | 6 | 4 | 600 | ["parseArgs"] |
| run | picocolors | 1 | 1 | 1 | 6 | 4 | 600 | ["picocolors"] |
| useJavascript | @babel/lib | 2 | 2 | 1 | 6 | 5 | 600 | ["lib"] |
| useJavascript | @types/babel__core | 2 | 3 | 1 | 6 | 5 | 600 | ["BabelFileResult.code","transformSync"] |
| useJavascript | prettier | 2 | 2 | 1 | 6 | 5 | 600 | ["format","prettier"] |
| arcTableSessionStorage | @architect/tables | 3 | 5 | 1 | 5 | 2 | 500 | ["ArcTable.get","ArcTable.put","ArcTable.delete"] |
| arcTableSessionStorage | @architect/functions | 2 | 2 | 1 | 5 | 2 | 500 | ["functions","tables"] |
| is-react-router-repo | @types/path | 3 | 3 | 1 | 5 | 3 | 500 | ["path.PlatformPath.resolve","path.PlatformPath.basename","path.PlatformPath.dirname"] |
| is-react-router-repo | @types/module | 1 | 1 | 1 | 5 | 3 | 500 | ["global.NodeJS.Require.resolve"] |
| is-react-router-repo | dist | 1 | 3 | 1 | 5 | 3 | 500 | ["dist"] |
| react-router-fs-routes | @types/path | 2 | 2 | 1 | 5 | 3 | 500 | ["path.PlatformPath.relative","path.PlatformPath.resolve"] |
| react-router-fs-routes | node:fs | 2 | 2 | 1 | 5 | 3 | 500 | ["node:fs",".existsSync"] |
| react-router-fs-routes | node:path | 1 | 2 | 1 | 5 | 3 | 500 | ["node:path"] |
| resolve-file-url | @types/path | 4 | 6 | 1 | 5 | 2 | 500 | ["path.PlatformPath.isAbsolute","path.PlatformPath.relative","path.PlatformPath.posix","path.PlatformPath.join"] |
| resolve-file-url | node | 1 | 3 | 1 | 5 | 2 | 500 | ["normalizePath"] |
| vite-runner | node | 9 | 9 | 2 | 10 | 3 | 500 | ["ViteDevServer.close","ViteDevServer.environments","RunnableDevEnvironment.runner","createServer","Logger","isRunnableDevEnvironment","createRunnableDevEnvironment","RunnableDevEnvironment","ViteDevServer"] |
| vite-runner | module-runner | 1 | 1 | 2 | 10 | 3 | 500 | ["ModuleRunner"] |
| load-dotenv | node | 3 | 3 | 1 | 4 | 2 | 400 | ["UserConfig.envDir","UserConfig","loadEnv"] |
| load-dotenv | @types/process | 1 | 1 | 1 | 4 | 2 | 400 | ["global.NodeJS.Process.env"] |
| prompts-text | sisteransi | 7 | 21 | 2 | 8 | 2 | 400 | ["erase.line","cursor.move","erase","cursor.save","cursor.restore","cursor.to","cursor.down"] |
| prompts-text | readline | 1 | 3 | 2 | 8 | 2 | 400 | ["Key"] |
| workersKVStorage | @cloudflare/workers-types | 4 | 6 | 1 | 4 | 1 | 400 | ["KVNamespace.put","Crypto.getRandomValues","KVNamespace.delete","KVNamespace.get"] |
| react-router-cloudflare | @cloudflare/workers-types | 26 | 34 | 6 | 22 | 2 | 366.6666666666667 | ["EventContext.request","EventContext.waitUntil","Request.cf","EventContext.passThroughOnException","EventContext","CfProperties","CacheStorage","IncomingRequestCfProperties","Request","Response","Request.headers","EventContext.env","Headers.delete","Request.url","Response.status","Console.error","Request.clone","Response.body","KVNamespace.put","Crypto.getRandomValues","KVNamespace.delete","KVNamespace.get"] |
| worker | @cloudflare/workers-types | 22 | 28 | 5 | 18 | 2 | 360 | ["Request.headers","EventContext.env","EventContext.request","Response","Headers.delete","Request.url","Response.status","EventContext","Console.error","Request.clone","Response.body","EventContext.waitUntil","Request.cf","EventContext.passThroughOnException","CfProperties","CacheStorage","IncomingRequestCfProperties","Request"] |
| react-router-node | promises | 9 | 12 | 7 | 23 | 10 | 328.5714285714286 | [".readFile",".writeFile",".rename",".unlink",".mkdtemp",".chmod",".mkdir",".rm",".stat"] |
| react-router-node | @types/stream | 7 | 8 | 7 | 23 | 10 | 328.5714285714286 | ["Stream.Readable","Stream.Writable","Stream.Writable.write","Stream.Writable.end"] |
| react-router-node | @types/buffer | 4 | 4 | 7 | 23 | 10 | 328.5714285714286 | ["global.Buffer.toString","global.BufferConstructor.concat","global.BufferConstructor.from"] |
| react-router-node | @types/path | 2 | 5 | 7 | 23 | 10 | 328.5714285714286 | ["path.PlatformPath.dirname","path.PlatformPath.join"] |
| react-router-node | @remix-run/dist | 1 | 1 | 7 | 23 | 10 | 328.5714285714286 | ["createRequestListener"] |
| react-router-node | @remix-run/fetch-handler | 1 | 12 | 7 | 23 | 10 | 328.5714285714286 | ["ClientAddress"] |
| react-router-node | fs | 1 | 1 | 7 | 23 | 10 | 328.5714285714286 | ["Stats.mode"] |
| react-router-node | http | 1 | 1 | 7 | 23 | 10 | 328.5714285714286 | ["RequestListener"] |
| react-router-node | node:fs | 1 | 12 | 7 | 23 | 10 | 328.5714285714286 | ["promises"] |
| has-rsc-plugin | node | 3 | 3 | 1 | 3 | 2 | 300 | ["resolveConfig","Plugin.name","ResolvedConfig.plugins"] |
| node-adapter | node | 4 | 6 | 2 | 6 | 3 | 300 | ["Connect.IncomingMessage.url","Connect.IncomingMessage","Connect.IncomingMessage.originalUrl"] |
| node-adapter | http | 3 | 3 | 2 | 6 | 3 | 300 | ["ServerResponse","IncomingMessage"] |
| node-adapter | @remix-run/dist | 1 | 1 | 2 | 6 | 3 | 300 | ["createRequest"] |
| profiler | inspector | 4 | 6 | 3 | 9 | 6 | 300 | ["Session.connect","Session.post","Session"] |
| profiler | node:fs | 2 | 2 | 3 | 9 | 6 | 300 | ["node:fs",".writeFileSync"] |
| profiler | @types/path | 1 | 1 | 3 | 9 | 6 | 300 | ["path.PlatformPath.resolve"] |
| profiler | node:inspector | 1 | 1 | 3 | 9 | 6 | 300 | [".Session"] |
| profiler | node:path | 1 | 1 | 3 | 9 | 6 | 300 | ["node:path"] |
| profiler | picocolors | 1 | 3 | 3 | 9 | 6 | 300 | ["picocolors"] |
| resolve-relative-route-file-path | @types/path | 1 | 1 | 1 | 3 | 3 | 300 | ["path.PlatformPath.resolve"] |
| resolve-relative-route-file-path | dist | 1 | 1 | 1 | 3 | 3 | 300 | ["dist"] |
| resolve-relative-route-file-path | node | 1 | 1 | 1 | 3 | 3 | 300 | ["normalizePath"] |
| validate-plugin-order | node | 3 | 3 | 1 | 3 | 1 | 300 | ["ResolvedConfig.plugins","Plugin","Plugin.name"] |
| dev | node | 9 | 14 | 5 | 14 | 4 | 280 | ["createServer","ViteDevServer.printUrls","ResolvedConfig.plugins","ViteDevServer.bindCLIShortcuts","ResolvedConfig.logger","Plugin.name","ViteDevServer.config","ViteDevServer.listen","Logger.info"] |
| dev | @types/process | 4 | 5 | 5 | 14 | 4 | 280 | ["global.NodeJS.ProcessEnv.hasOwnProperty","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.env","global.NodeJS.Process.exit"] |
| dev | picocolors | 1 | 1 | 5 | 14 | 4 | 280 | ["picocolors"] |
| styles | @babel/lib | 5 | 7 | 4 | 11 | 5 | 275 | ["VariableDeclaration.declarations","StringLiteral.value","VariableDeclarator.id","VariableDeclarator.init","Identifier.name"] |
| styles | @types/babel__traverse | 2 | 2 | 4 | 11 | 5 | 275 | ["NodePath.stop","NodePath.node"] |
| styles | @types/path | 2 | 3 | 4 | 11 | 5 | 275 | ["path.PlatformPath.resolve","path.PlatformPath.relative"] |
| styles | @types/process | 1 | 1 | 4 | 11 | 5 | 275 | ["global.NodeJS.Process.cwd"] |
| styles | node | 1 | 2 | 4 | 11 | 5 | 275 | ["ViteDevServer"] |
| prerender | node | 7 | 7 | 7 | 19 | 7 | 271.42857142857144 | ["Plugin","PreviewServer.close","ResolvedConfig.root","PreviewServer.resolvedUrls","PreviewServer.httpServer","HttpServer.address","PreviewServer"] |
| prerender | @types/path | 3 | 3 | 7 | 19 | 7 | 271.42857142857144 | ["path.PlatformPath.relative","path.PlatformPath.dirname","path.PlatformPath.join"] |
| prerender | net | 3 | 6 | 7 | 19 | 7 | 271.42857142857144 | ["AddressInfo.port","AddressInfo.family","AddressInfo.address"] |
| prerender | @types/process | 2 | 6 | 7 | 19 | 7 | 271.42857142857144 | ["global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.env"] |
| prerender | promises | 2 | 2 | 7 | 19 | 7 | 271.42857142857144 | ["writeFile","mkdir"] |
| prerender | node:path | 1 | 3 | 7 | 19 | 7 | 271.42857142857144 | ["node:path"] |
| prerender | p-map | 1 | 1 | 7 | 19 | 7 | 271.42857142857144 | ["p-map"] |
| commands | @types/path | 3 | 9 | 5 | 13 | 9 | 260 | ["path.PlatformPath.dirname","path.PlatformPath.relative","path.PlatformPath.resolve"] |
| commands | dist | 2 | 2 | 5 | 13 | 9 | 260 | ["readPackageJSON","PackageJson.dependencies"] |
| commands | picocolors | 2 | 5 | 5 | 13 | 9 | 260 | ["picocolors"] |
| commands | promises | 2 | 2 | 5 | 13 | 9 | 260 | ["copyFile","writeFile"] |
| commands | @types/module | 1 | 1 | 5 | 13 | 9 | 260 | ["global.NodeJS.Require.resolve"] |
| commands | @types/process | 1 | 1 | 5 | 13 | 9 | 260 | ["global.NodeJS.Process.exit"] |
| commands | exit-hook | 1 | 1 | 5 | 13 | 9 | 260 | ["exit-hook"] |
| commands | node | 1 | 1 | 5 | 13 | 9 | 260 | ["createLogger"] |
| commands | node:fs | 1 | 1 | 5 | 13 | 9 | 260 | ["existsSync"] |
| prompts-multi-select | sisteransi | 4 | 12 | 2 | 5 | 2 | 250 | ["cursor.to","erase.line","cursor.hide","erase"] |
| prompts-multi-select | readline | 1 | 3 | 2 | 5 | 2 | 250 | ["Key"] |
| react-router-architect | @types/api-gateway-proxy | 5 | 5 | 4 | 10 | 4 | 250 | ["APIGatewayEventRequestContextV2","APIGatewayProxyEventV2","APIGatewayProxyResultV2"] |
| react-router-architect | @architect/tables | 3 | 5 | 4 | 10 | 4 | 250 | ["ArcTable.get","ArcTable.put","ArcTable.delete"] |
| react-router-architect | @architect/functions | 2 | 2 | 4 | 10 | 4 | 250 | ["functions","tables"] |
| react-router-architect | @types/handler | 2 | 2 | 4 | 10 | 4 | 250 | ["Context","Callback"] |
| config | @types/path | 8 | 19 | 14 | 33 | 16 | 235.71428571428572 | ["path.PlatformPath.normalize","path.PlatformPath.relative","path.PlatformPath.join","path.PlatformPath.resolve","path.PlatformPath.dirname"] |
| config | dist | 8 | 25 | 14 | 33 | 16 | 235.71428571428572 | ["dist","sortPackage","readPackageJSON","PackageJson.dependencies","updatePackage"] |
| config | chokidar | 5 | 6 | 14 | 33 | 16 | 235.71428571428572 | ["_default.watch","FSWatcher.on","chokidar","FSWatcher.add","FSWatcher.unwatch"] |
| config | node | 5 | 8 | 14 | 33 | 16 | 235.71428571428572 | ["EnvironmentModuleGraph.invalidateAll","createLogger","EnvironmentModuleGraph.getModuleById","RunnableDevEnvironment.moduleGraph","ViteDevServer.close"] |
| config | @types/process | 3 | 3 | 14 | 33 | 16 | 235.71428571428572 | ["global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.Process.env","global.NodeJS.Process.cwd"] |
| config | @types/module | 2 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["global.NodeJS.Require.resolve"] |
| config | fs | 2 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["Stats.isDirectory","Stats.isFile"] |
| config | node:fs | 2 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["node:fs",".statSync"] |
| config | @types/isEqual | 1 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["isEqual"] |
| config | @types/pick | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["pick"] |
| config | module-runner | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["ModuleRunner.clearCache"] |
| config | node:child_process | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["execSync"] |
| config | picocolors | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["picocolors"] |
| loading-indicator | @types/process | 2 | 2 | 1 | 2 | 1 | 200 | ["global.NodeJS.ReadStream","global.NodeJS.WriteStream"] |
| optimize-deps-entries | dist | 1 | 1 | 1 | 2 | 2 | 200 | ["escapePath"] |
| optimize-deps-entries | node | 1 | 1 | 1 | 2 | 2 | 200 | ["normalizePath"] |
| prompts-select | sisteransi | 4 | 12 | 3 | 6 | 3 | 200 | ["erase.line","cursor.to","erase","cursor.hide"] |
| prompts-select | @types/timers | 1 | 3 | 3 | 6 | 3 | 200 | ["global.NodeJS.Timeout"] |
| prompts-select | readline | 1 | 3 | 3 | 6 | 3 | 200 | ["Key"] |
| virtual-route-config | @types/path | 1 | 1 | 1 | 2 | 2 | 200 | ["path.PlatformPath.resolve"] |
| virtual-route-config | dist | 1 | 1 | 1 | 2 | 2 | 200 | ["dist"] |
| prompts-confirm | sisteransi | 4 | 12 | 3 | 5 | 2 | 166.66666666666669 | ["cursor.to","erase","erase.line","cursor.hide"] |
| prompts-confirm | readline | 1 | 3 | 3 | 5 | 2 | 166.66666666666669 | ["Key"] |
| react-router-express | @types/express | 5 | 5 | 3 | 5 | 3 | 166.66666666666669 | ["e.Request","e.Response","e.NextFunction"] |
| react-router-express | @types/express-serve-static-core | 2 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["ParamsDictionary"] |
| react-router-express | @types/qs | 2 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["QueryString.ParsedQs"] |
| create-react-router | @types/process | 2 | 6 | 2 | 3 | 2 | 150 | ["global.NodeJS.ReadStream","global.NodeJS.WriteStream"] |
| create-react-router | node:process | 1 | 12 | 2 | 3 | 2 | 150 | ["node:process"] |
| normalizeSlashes | @types/path | 4 | 4 | 2 | 3 | 2 | 150 | ["path.PlatformPath.win32","path.PlatformPath.sep"] |
| normalizeSlashes | node:path | 2 | 2 | 2 | 3 | 2 | 150 | ["node:path"] |
| routes | dist | 30 | 96 | 18 | 27 | 4 | 150 | ["resolve","flatten","safeParse","object","NotValueAction","OptionalSchema","pipe","string","boolean","BooleanSchema","CustomIssue","notValue","BaseIssue","BaseSchema","custom","SchemaWithPipe","CustomSchema","lazy","array","optional","ArraySchema","StringSchema","ObjectSchema","LazySchema","isAbsolute","relative"] |
| routes | @types/pick | 3 | 3 | 18 | 27 | 4 | 150 | ["pick"] |
| stream | @types/stream | 7 | 8 | 4 | 6 | 3 | 150 | ["Stream.Writable","Stream.Writable.end","Stream.Writable.write","Stream.Readable"] |
| stream | @types/buffer | 2 | 2 | 4 | 6 | 3 | 150 | ["global.Buffer.toString","global.BufferConstructor.concat"] |
| route-chunks | @babel/lib | 33 | 66 | 13 | 19 | 3 | 146.15384615384616 | ["File.program","isExportDefaultDeclaration","isFunctionDeclaration","ImportDeclaration.specifiers","isExportDeclaration","Program.body","isExportNamedDeclaration","isImportDeclaration","Identifier.name","isExportAllDeclaration","isVariableDeclaration","ExportNamedDeclaration.specifiers","isNodesEquivalent","VariableDeclaration.declarations","ExportNamedDeclaration.declaration","isClassDeclaration","File"] |
| route-chunks | @types/babel__generator | 6 | 6 | 13 | 19 | 3 | 146.15384615384616 | ["GeneratorOptions","GeneratorResult"] |
| babel | @types/babel__generator | 2 | 3 | 3 | 4 | 2 | 133.33333333333334 | ["generate","babel__generator"] |
| babel | @types/babel__traverse | 2 | 2 | 3 | 4 | 2 | 133.33333333333334 | ["traverse","babel__traverse"] |
| typegen | promises | 4 | 4 | 3 | 4 | 3 | 133.33333333333334 | [".rm","promises"] |
| typegen | dist | 2 | 2 | 3 | 4 | 3 | 133.33333333333334 | ["join"] |
| typegen | node | 1 | 1 | 3 | 4 | 3 | 133.33333333333334 | ["Logger"] |
| server | @types/express | 21 | 25 | 41 | 54 | 14 | 131.70731707317074 | ["e.Response.append","e.Response.status","e.Response.statusMessage","e.Response.end","e.Response","e.Response.flushHeaders","e.Request","e.Request.app","e.Request.headers","e.Request.originalUrl","e.Request.method","e.Response.on","e.Request.get","e.Request.protocol","e.Request.hostname","e.NextFunction"] |
| server | @types/api-gateway-proxy | 19 | 24 | 41 | 54 | 14 | 131.70731707317074 | ["APIGatewayProxyStructuredResultV2","APIGatewayProxyResultV2","APIGatewayProxyEventV2","APIGatewayEventRequestContextV2","APIGatewayProxyEventHeaders.host","APIGatewayProxyEventV2.isBase64Encoded","APIGatewayProxyEventV2.requestContext","APIGatewayProxyEventV2.rawQueryString","APIGatewayProxyEventV2.headers","APIGatewayEventRequestContextV2.http","APIGatewayProxyEventV2.cookies","APIGatewayEventRequestContextV2.domainName","APIGatewayProxyEventV2.rawPath","APIGatewayProxyEventV2.body","APIGatewayProxyEventHeaders"] |
| server | @types/react | 8 | 40 | 41 | 54 | 14 | 131.70731707317074 | ["React.FunctionComponent","React.ComponentClass","React.createElement","React.Fragment","React.ReactElement","React.ReactPortal","AwaitedReactNode","React.ReactNode"] |
| server | @types/express-serve-static-core | 4 | 4 | 41 | 54 | 14 | 131.70731707317074 | ["ParamsDictionary","Application.enabled"] |
| server | async_hooks | 4 | 4 | 41 | 54 | 14 | 131.70731707317074 | ["AsyncLocalStorage.getStore"] |
| server | @types/buffer | 3 | 3 | 41 | 54 | 14 | 131.70731707317074 | ["global.BufferConstructor.from","global.Buffer.toString"] |
| server | @types/qs | 3 | 3 | 41 | 54 | 14 | 131.70731707317074 | ["QueryString.ParsedQs"] |
| server | @types/client | 2 | 2 | 41 | 54 | 14 | 131.70731707317074 | ["ReactFormState"] |
| server | @types/handler | 2 | 2 | 41 | 54 | 14 | 131.70731707317074 | ["Context","Callback"] |
| server | @types/process | 2 | 2 | 41 | 54 | 14 | 131.70731707317074 | ["global.NodeJS.ProcessEnv.ARC_SANDBOX","global.NodeJS.Process.env"] |
| server | http | 2 | 2 | 41 | 54 | 14 | 131.70731707317074 | ["RequestListener","IncomingHttpHeaders"] |
| server | @remix-run/dist | 1 | 1 | 41 | 54 | 14 | 131.70731707317074 | ["createRequestListener"] |
| server | @remix-run/fetch-handler | 1 | 12 | 41 | 54 | 14 | 131.70731707317074 | ["ClientAddress"] |
| flatRoutes | @types/path | 8 | 18 | 13 | 15 | 5 | 115.38461538461539 | ["path.PlatformPath.join","path.PlatformPath.extname","path.PlatformPath.relative","path.PlatformPath.dirname","path.PlatformPath.posix","path.PlatformPath.sep","path.PlatformPath.win32"] |
| flatRoutes | fs | 3 | 3 | 13 | 15 | 5 | 115.38461538461539 | ["Dirent.isDirectory","Dirent.isFile","Dirent.name"] |
| flatRoutes | node:fs | 3 | 4 | 13 | 15 | 5 | 115.38461538461539 | [".readdirSync","node:fs",".existsSync"] |
| flatRoutes | node:path | 3 | 13 | 13 | 15 | 5 | 115.38461538461539 | ["node:path"] |
| flatRoutes | esm | 1 | 1 | 13 | 15 | 5 | 115.38461538461539 | ["makeRe"] |
| cookies | dist | 7 | 27 | 6 | 6 | 1 | 100 | ["CookieStringifyOptions","CookieParseOptions","CookieSerializeOptions","serialize","parse","Cookies.name"] |
| copy-template | node:url | 2 | 2 | 2 | 2 | 1 | 100 | [".fileURLToPath","node:url"] |
| detectPackageManager | @types/process | 1 | 1 | 1 | 1 | 1 | 100 | ["global.NodeJS.Process.env"] |
| has-dependency | @types/module | 1 | 1 | 1 | 1 | 1 | 100 | ["global.NodeJS.Require.resolve"] |
| route-discovery | @types/react | 7 | 10 | 8 | 6 | 1 | 75 | ["React.startTransition","React.useState","React.useLayoutEffect","React.useEffect","React.RefObject.current","React.useRef"] |
| virtual-route-modules | @types/babel__generator | 2 | 2 | 4 | 3 | 2 | 75 | ["GeneratorResult"] |
| virtual-route-modules | lexer | 2 | 2 | 4 | 3 | 2 | 75 | ["parse","init"] |
| matcher-route-pattern | @remix-run/match | 2 | 40 | 3 | 2 | 2 | 66.66666666666667 | ["createMultiMatcher","MultiMatcher.add"] |
| build | node | 5 | 6 | 8 | 5 | 2 | 62.5 | ["ViteBuilder.buildApp","ResolvedConfig.plugins","Plugin.name","createBuilder","ViteBuilder.config"] |
| generate | dist | 3 | 3 | 4 | 2 | 2 | 50 | ["join"] |
| generate | @types/babel__generator | 1 | 3 | 4 | 2 | 2 | 50 | ["GeneratorResult.code"] |
| sessions | dist | 6 | 52 | 11 | 5 | 1 | 45.45454545454546 | ["CookieSerializeOptions.expires","CookieSerializeOptions.maxAge","CookieParseOptions","CookieStringifyOptions","CookieSerializeOptions"] |
| context | @types/react | 39 | 164 | 28 | 11 | 1 | 39.285714285714285 | ["React.Context","React.createContext","AwaitedReactNode","React.ReactNode","React.ReactElement","React.ReactPortal","React.useContext","React.createElement","React.Context.Provider","React.ProviderProps","React.FunctionComponentElement"] |
| utils | @types/process | 7 | 9 | 158 | 30 | 12 | 18.9873417721519 | ["global.NodeJS.WriteStream","global.NodeJS.Process.stderr","global.NodeJS.Process.stdout","global.NodeJS.ProcessEnv.TERM","global.NodeJS.Process.env"] |
| utils | @types/react | 7 | 30 | 158 | 30 | 12 | 18.9873417721519 | ["React.FunctionComponent","React.ReactNode","React.ComponentClass","React.createElement"] |
| utils | node:fs | 6 | 6 | 158 | 30 | 12 | 18.9873417721519 | [".promises","node:fs"] |
| utils | sisteransi | 5 | 6 | 158 | 30 | 12 | 18.9873417721519 | ["cursor.to","erase.line","erase.lines","erase","cursor"] |
| utils | node:process | 4 | 8 | 158 | 30 | 12 | 18.9873417721519 | ["node:process"] |
| utils | promises | 4 | 4 | 158 | 30 | 12 | 18.9873417721519 | [".stat",".mkdir","readdir"] |
| utils | readline | 4 | 26 | 158 | 30 | 12 | 18.9873417721519 | ["Key.ctrl","Key.meta","Key","Key.name"] |
| utils | node:path | 3 | 7 | 158 | 30 | 12 | 18.9873417721519 | ["node:path"] |
| utils | @types/path | 2 | 5 | 158 | 30 | 12 | 18.9873417721519 | ["path.PlatformPath.sep"] |
| utils | fs | 2 | 2 | 158 | 30 | 12 | 18.9873417721519 | ["Stats.isDirectory","Stats.isFile"] |
| utils | picocolors | 1 | 39 | 158 | 30 | 12 | 18.9873417721519 | ["picocolors"] |
| utils | types | 1 | 2 | 158 | 30 | 12 | 18.9873417721519 | ["Formatter"] |
| react-router | @types/react | 45 | 116 | 189 | 27 | 4 | 14.285714285714285 | ["React.createElement","React.Context.Provider","React.ProviderProps","React.FunctionComponentElement","React.Fragment","React.FunctionComponent","React.ComponentClass","React.ReactElement","React.ReactPortal","AwaitedReactNode","React.ReactNode","React.startTransition","React.useState","React.useLayoutEffect","React.useEffect","React.createContext","React.Context","React.RefObject.current","React.useRef"] |
| react-router | dist | 7 | 27 | 189 | 27 | 4 | 14.285714285714285 | ["serialize","parse","Cookies.name","CookieSerializeOptions","CookieParseOptions","CookieStringifyOptions"] |
| react-router | async_hooks | 4 | 4 | 189 | 27 | 4 | 14.285714285714285 | ["AsyncLocalStorage.getStore"] |
| react-router | @types/client | 2 | 2 | 189 | 27 | 4 | 14.285714285714285 | ["ReactFormState"] |
| routeModules | @types/react | 12 | 134 | 21 | 3 | 1 | 14.285714285714285 | ["React.ComponentClass","React.ReactElement","React.FunctionComponent"] |
| dom-export | @types/client | 2 | 2 | 8 | 1 | 1 | 12.5 | ["ReactFormState"] |
| fog-of-war | @types/react | 1 | 1 | 11 | 1 | 1 | 9.090909090909092 | ["React.useEffect"] |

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
| react-router | 23 | 0 | ["@playground/rsc-vite","@playground/framework-spa","@playground/data","@playground/vite-plugin-cloudflare","@playground/middleware","@playground/framework-express","integration-rsc-vite","@playground/split-route-modules","@playground/split-route-modules-spa"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite"] |
| react | 22 | 0 | ["@playground/rsc-vite","@playground/framework-spa","@playground/data","@playground/vite-plugin-cloudflare","@playground/middleware","@playground/framework-express","integration-rsc-vite","@playground/split-route-modules","@playground/split-route-modules-spa"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/framework-spa"] |
| react-dom | 22 | 0 | ["@playground/rsc-vite","@playground/framework-spa","@playground/data","@playground/vite-plugin-cloudflare","@playground/middleware","@playground/framework-express","integration-rsc-vite","@playground/split-route-modules","@playground/split-route-modules-spa"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/framework-spa"] |
| @react-router/node | 17 | 0 | ["@react-router/serve","@react-router/express","@react-router/dev","@playground/framework-spa","@playground/middleware","@playground/framework-express","@playground/split-route-modules","@playground/split-route-modules-spa","@playground/perf-routes"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book"] |
| isbot | 17 | 0 | ["@react-router/dev","@playground/framework-spa","@playground/vite-plugin-cloudflare","@playground/middleware","@playground/framework-express","@playground/split-route-modules","@playground/split-route-modules-spa","@playground/perf-routes","@playground/framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/framework-spa"] |
| express | 13 | 0 | ["@react-router/serve","@playground/rsc-vite","@playground/vite-plugin-cloudflare","@playground/middleware","@playground/framework-express","integration-rsc-vite","@playground/rsc-vite-framework","@playground/rsc-vite-7-framework","integration-vite-plugin-cloudflare-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/vite-plugin-cloudflare","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/middleware"] |
| @react-router/serve | 9 | 0 | ["@playground/split-route-modules","@playground/perf-routes","@playground/framework","@playground/framework-vite-7","integration-vite-7-template","integration-rsc-vite-framework","integration-vite-8-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev/__tests__/fixtures/basic","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/performance"] |
| @remix-run/node-fetch-server | 8 | 0 | ["@react-router/node","@react-router/serve","@react-router/dev","@playground/rsc-vite","integration-rsc-vite","@playground/rsc-vite-framework","@playground/rsc-vite-7-framework","integration-rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-node","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite"] |
| compression | 8 | 0 | ["@react-router/serve","@playground/rsc-vite","@playground/middleware","@playground/framework-express","integration-rsc-vite","@playground/rsc-vite-framework","@playground/rsc-vite-7-framework","integration-rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/framework-express"] |
| @react-router/express | 6 | 0 | ["@react-router/serve","@playground/middleware","@playground/framework-express","integration-vite-7-template","integration-vite-8-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/framework-express","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-7-template"] |
| react-server-dom-webpack | 6 | 0 | ["@playground/rsc-vite","integration-rsc-vite","@playground/rsc-vite-framework","@playground/rsc-vite-7-framework","integration-rsc-vite-framework","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite-7-framework"] |
| serialize-javascript | 5 | 0 | ["@playground/vite-plugin-cloudflare","integration-vite-plugin-cloudflare-template","integration-vite-7-template","integration-vite-8-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/vite-plugin-cloudflare","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-plugin-cloudflare-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-8-template"] |
| semver | 4 | 0 | ["create-react-router","@react-router/dev","integration","react-router-scripts"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/scripts"] |
| morgan | 3 | 0 | ["@react-router/serve","@playground/middleware","@playground/framework-express"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/framework-express"] |
| picocolors | 3 | 0 | ["create-react-router","@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @vanilla-extract/vite-plugin | 3 | 0 | ["integration-vite-7-template","integration-vite-8-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @vanilla-extract/css | 3 | 0 | ["integration-vite-7-template","integration-vite-8-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @babel/core | 2 | 0 | ["@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| pathe | 2 | 0 | ["@react-router/dev","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| dedent | 2 | 0 | ["@react-router/dev","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| cross-env | 2 | 0 | ["@playground/middleware","integration-rsc-vite"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration/helpers/rsc-vite"] |
| remix-utils | 2 | 0 | ["@playground/rsc-vite-framework","@playground/rsc-vite-7-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/playground/rsc-vite-7-framework"] |
| prettier | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @playwright/test | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| vite | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @mdx-js/rollup | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| typescript | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @architect/functions | 1 | 0 | ["@react-router/architect"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-architect"] |
| @types/aws-lambda | 1 | 0 | ["@react-router/architect"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-architect"] |
| @remix-run/route-pattern | 1 | 0 | ["react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router"] |
| cookie-es | 1 | 0 | ["react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router"] |
| source-map-support | 1 | 0 | ["@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-serve"] |
| minimatch | 1 | 0 | ["@react-router/fs-routes"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-fs-routes"] |
| not-react-router | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router/__tests__/fixtures/basic"] |
| sort-by | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book"] |
| tiny-invariant | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book"] |
| match-sorter | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/tutorials/address-book"] |
| tar-fs | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router"] |
| sisteransi | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router"] |
| log-update | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router"] |
| gunzip-maybe | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router"] |
| sort-package-json | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/create-react-router"] |
| react-refresh | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| @babel/parser | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| lodash | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| @babel/traverse | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| es-module-lexer | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| p-map | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| chokidar | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| signal-exit | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| tinyglobby | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| exit-hook | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| valibot | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| babel-dead-code-elimination | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| @babel/generator | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| @babel/types | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| pkg-types | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| jsesc | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/packages/react-router-dev"] |
| strip-ansi | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| postcss-import | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| strip-indent | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/cross-spawn | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| postcss | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| vite-tsconfig-paths | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| wait-on | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| shelljs | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/wait-on | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| get-port | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/express | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| type-fest | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/dedent | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| execa | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/shelljs | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @react-router/dev | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| vite-env-only | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| cheerio | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/semver | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| cross-spawn | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @types/node | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/integration"] |
| @octokit/request | 1 | 0 | ["react-router-scripts"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3/scripts"] |
| eslint | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| jest-environment-jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @eslint/compat | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-config-react-app | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-jsx-a11y | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-import | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @typescript-eslint/parser | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| typedoc | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @babel/preset-env | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @types/react-dom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| globals | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| babel-jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @types/jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @babel/preset-react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @types/react-test-renderer | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @types/react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| fast-glob | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @types/jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| vitest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| prompts | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-flowtype | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-jsdoc | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| eslint-plugin-react-hooks | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| babel-plugin-dev-expression | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @babel/preset-typescript | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| @typescript-eslint/eslint-plugin | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |
| dox | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.3/./source/react-router-8.5.3"] |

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
