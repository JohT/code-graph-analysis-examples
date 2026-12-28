---
title: "External Dependencies Report"
generated: "2026-12-28"
model_version: "v6.0.7"
dataset: "react-router-scip-8.5.5"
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
| @types/react | 70 | 128 | 487 | 950 | ["app","routes","src","lib","dom","ssr","router","rsc","_index"] | [] | ["name","content","charSet","meta","html","head","body","lang","h1"] |
| typescript | 67 | 863 | 9412 | 18052 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["message","Array#push()","Array#forEach()","Body#text()","URL","pathname","String#endsWith()","JSON","Number"] |
| @types/node | 43 | 343 | 2348 | 5741 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["URL","setTimeout","console","Console#log()","Console#error()","URLSearchParams","promises\"","readFile","String"] |
| vite | 43 | 105 | 524 | 840 | ["integration","rsc-vite","vite-7-template","vite-8-template","vite-plugin-cloudflare-template","workers","cli","config","typegen"] | [] | ["preview","build","root","plugins","logLevel","local","resolvedUrls","httpServer","configFile"] |
| csstype | 14 | 15 | 30 | 30 | ["routes","about","child","parent-index","parent","root"] | [] | ["lineHeight","fontFamily","padding","border"] |
| @remix-run/react-router | 10 | 11 | 22 | 33 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["createBanner","build.utils.ts"] |
| tsdown | 10 | 11 | 113 | 126 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["outDir","format","fixedExtension","entry","dts","clean","banner","index.d.mts","defineConfig"] |
| @types/react-dom | 8 | 17 | 37 | 47 | ["src","lib","ssr","router","rsc","app"] | [] | ["server.edge.d.ts","signal","formState","bootstrapScriptContent","hydrateRoot","client.d.ts","\"react\"","ReactFormState","createRoot"] |
| esbuild | 8 | 28 | 35 | 79 | ["integration","rsc","config","vite","plugins","home","root"] | [] | ["URL","jsxDev","jsx","loader","target","format"] |
| picocolors | 7 | 22 | 94 | 183 | ["create-react-router","cli","config","typegen","vite","plugins","rsc"] | [] | ["yellowBright","yellow","whiteBright","white","underline","reset","redBright","red","isColorSupported"] |
| @vitejs/plugin-rsc | 6 | 14 | 62 | 92 | ["src","rsc-vite","rsc-vite-7-framework","app"] | [] | ["renderToReadableStream","decodeReply","decodeFormState","decodeAction","createTemporaryReferenceSet","loadServerAction","rsc.d.ts","createFromReadableStream","ssr.d.ts"] |
| @types/semver | 5 | 12 | 15 | 32 | ["integration","create-react-router","cli","scripts","changes"] | [] | ["index.d.ts","version","major","ReleaseType"] |
| pathe | 5 | 33 | 44 | 113 | ["integration","config","typegen","vite","rsc"] | [] | ["index.d.mts","_default","utils.d.mts","join"] |
| @octokit/openapi-types | 4 | 15 | 36 | 44 | ["scripts","changes","previews","utils"] | [] | ["schemas.typeLiteral39:\"diff-entry\".typeLiteral5:status","schemas.typeLiteral39:\"diff-entry\".typeLiteral5:filename","schemas.typeLiteral39:\"pull-request\".typeLiteral57:html_url","schemas.typeLiteral39:\"pull-request\".typeLiteral57:number","schemas.typeLiteral39:\"pull-request-simple\".typeLiteral38:html_url","schemas.typeLiteral39:\"pull-request-simple\".typeLiteral38:number","schemas.typeLiteral39:\"issue-comment\".typeLiteral18:id","schemas.typeLiteral39:\"issue-comment\".typeLiteral18:body","\"pulls/create\".typeLiteral57:requestBody.typeLiteral58:content.typeLiteral59:\"application/json\".typeLiteral60:title"] |
| rollup | 4 | 15 | 43 | 78 | ["integration","vite","plugins","rsc"] | [] | ["modules","imports","fileName","type","isEntry","AbortSignal","output","message","code"] |
| vite-tsconfig-paths | 4 | 4 | 8 | 12 | ["vite-7-template","vite-plugin-cloudflare-template","framework-vite-7","vite-plugin-cloudflare"] | [] | ["tsconfigPaths","index.d.mts"] |
| @playwright/test | 3 | 125 | 125 | 136 | ["integration","reporters","rsc"] | [] | ["index.d.ts","reporter.d.ts"] |
| @remix-run/node-fetch-server | 3 | 8 | 15 | 18 | ["vite","react-router-node","react-router-serve"] | [] | ["sendResponse","createRequest","index.d.ts","protocol","createRequestListener","ClientAddress"] |
| @types/babel__generator | 3 | 12 | 24 | 31 | ["typegen","vite","rsc"] | [] | ["code","GeneratorResult","GeneratorOptions","index.d.ts","sourceMaps","sourceFileName","filename","generate","map"] |
| @types/express | 3 | 7 | 28 | 70 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response","Request","NextFunction","e","index.d.ts","static","RequestHandler"] |
| @types/express-serve-static-core | 3 | 4 | 20 | 37 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response#status()","Response#append()","protocol","originalUrl","method","hostname","Request#get()","app","get"] |
| @vitejs/plugin-react | 3 | 3 | 9 | 15 | ["rsc-vite","rsc-vite-7-framework"] | [] | ["viteReact","index.d.mts"] |
| cookie-es | 3 | 11 | 28 | 39 | ["react-router","server-runtime","sessions"] | [] | ["CookieSerializeOptions","CookieParseOptions","index.d.mts","maxAge","expires","serialize","parse","splitSetCookieString"] |
| pkg-types | 3 | 7 | 21 | 23 | ["cli","config","vite"] | [] | ["dependencies","readPackageJSON","index.d.mts","updatePackage","sortPackage","PackageJson"] |
| playwright | 3 | 127 | 1208 | 9816 | ["integration","reporters","rsc"] | [] | ["test","expect","describe","TestType#beforeAll()","TestType#afterAll()","page","LocatorAssertions#toHaveText()","GenericAssertions#toEqual()","GenericAssertions#toContain()"] |
| @architect/functions | 2 | 3 | 10 | 15 | ["__tests__","sessions"] | [] | ["ArcTable","tables.d.ts","ArcTable#put()","ArcTable#get()","ArcTable#delete()","tables","index.d.ts"] |
| @babel/parser | 2 | 12 | 17 | 20 | ["vite","rsc"] | [] | ["parse","ParseResult","sourceType","allowAwaitOutsideFunction","babel-parser.d.ts"] |
| @babel/types | 2 | 16 | 1075 | 1830 | ["typegen","vite"] | [] | ["optional","value","properties","name","elements","index.d.ts","id","declarations","exported"] |
| @cloudflare/vite-plugin | 2 | 2 | 10 | 12 | ["vite-plugin-cloudflare-template","vite-plugin-cloudflare"] | [] | ["cloudflare","inspectorPort","viteEnvironment.typeLiteral12:name","viteEnvironment","index.d.mts"] |
| @types/aws-lambda | 2 | 7 | 37 | 98 | ["__tests__","react-router-architect"] | [] | ["statusCode","isBase64Encoded","headers","cookies","body","APIGatewayProxyStructuredResultV2","requestContext","rawPath","APIGatewayProxyEventV2"] |
| @types/babel__core | 2 | 5 | 23 | 26 | ["cli","vite"] | [] | ["index.d.ts","transformSync","retainLines","presets","plugins","filename","cwd","compact","code"] |
| @types/compression | 2 | 2 | 6 | 10 | ["react-router-serve","middleware"] | [] | ["compression","index.d.ts"] |
| @types/lodash | 2 | 9 | 21 | 24 | ["config","vite"] | [] | ["LoDashStatic#pick()","LoDashStatic#omit()","LoDashStatic#cloneDeep()","pick.d.ts","LoDashStatic#isEqual()","omit.d.ts","isEqual.d.ts","cloneDeep.d.ts","LoDashStatic#kebabCase()"] |
| @types/morgan | 2 | 2 | 6 | 10 | ["react-router-serve","middleware"] | [] | ["morgan","index.d.ts"] |
| @types/serve-static | 2 | 2 | 4 | 6 | ["react-router-serve","middleware"] | [] | ["maxAge","immutable"] |
| dedent | 2 | 25 | 47 | 155 | ["integration","typegen"] | [] | ["dedent.d.mts","dedent"] |
| es-module-lexer | 2 | 5 | 12 | 20 | ["vite","rsc"] | [] | ["init","parse","n","lexer.d.ts"] |
| get-port | 2 | 33 | 66 | 128 | ["integration","rsc"] | [] | ["getPort","index.d.ts"] |
| playwright-core | 2 | 94 | 792 | 3980 | ["integration","rsc"] | [] | ["Page#on()","Page#locator()","Page#content()","ConsoleMessage#type()","ConsoleMessage#text()","APIRequestContext#get()","APIRequestContext#head()","APIResponse#body()","APIResponse#headers()"] |
| prettier | 2 | 3 | 7 | 13 | ["cli","scripts"] | [] | ["index.d.ts","format","parser"] |
| remix-utils | 2 | 4 | 6 | 6 | ["optimistic"] | [] | ["useHydrated","use-hydrated.d.ts"] |
| @cloudflare/workers-types | 1 | 2 | 2 | 2 | ["react-router-cloudflare"] | [] | ["CacheStorage"] |
| @mdx-js/mdx | 1 | 1 | 1 | 1 | ["rsc-vite-7-framework"] | [] | ["typeLiteral1:remarkPlugins"] |
| @mdx-js/rollup | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["rollup","index.d.ts"] |
| @octokit/request | 1 | 12 | 13 | 15 | ["utils"] | [] | ["request","index.d.ts"] |
| @octokit/types | 1 | 6 | 6 | 9 | ["utils"] | [] | ["data"] |
| @remix-run/route-pattern | 1 | 7 | 17 | 23 | ["router"] | [] | ["Match","descending","createMultiMatcher","MultiMatcher","specificity.d.ts","match.d.ts","typeLiteral158:data","MultiMatcher#typeLiteral17:add()","typeLiteral7:ignoreCase"] |
| @types/babel__traverse | 1 | 12 | 67 | 187 | ["vite"] | [] | ["Scope#getBinding()","NodePath#traverse()","scope","parentPath","node","NodePath#isVariableDeclarator()","NodePath#isRestElement()","NodePath#isObjectPattern()","NodePath#isImportDeclaration()"] |
| @types/cross-spawn | 1 | 1 | 2 | 5 | ["rsc"] | [] | ["sync","index.d.ts"] |
| @types/gunzip-maybe | 1 | 1 | 2 | 4 | ["create-react-router"] | [] | ["gunzip","index.d.ts"] |
| @types/jest | 1 | 3 | 34 | 178 | ["__tests__"] | [] | ["restoreAllMocks","fn","MockedFunction","Matchers#toMatchInlineSnapshot()","Matchers#toMatch()","Matchers#toHaveProperty()","Matchers#toEqual()","Matchers#toBe()","each"] |
| @types/jsesc | 1 | 2 | 6 | 9 | ["vite"] | [] | ["es6","jsesc","index.d.ts"] |
| @types/lambda-tester | 1 | 1 | 5 | 31 | ["__tests__"] | [] | ["LambdaTester#expectResolve()","LambdaTester#event()","lambdaTester","index.d.ts"] |
| @types/prompts | 1 | 1 | 4 | 12 | ["changes"] | [] | ["index.d.ts","prompts","onCancel"] |
| @types/send | 1 | 1 | 1 | 1 | ["react-router-serve"] | [] | ["root"] |
| @types/source-map-support | 1 | 1 | 5 | 7 | ["react-router-serve"] | [] | ["install","url","map","Options#retrieveSourceMap()","index.d.ts"] |
| @types/tar-fs | 1 | 1 | 6 | 18 | ["create-react-router"] | [] | ["extract","map","name","strip","ignore","index.d.ts"] |
| babel-dead-code-elimination | 1 | 2 | 5 | 5 | ["vite"] | [] | ["export_default","export_default$1","index.d.ts"] |
| cheerio | 1 | 2 | 3 | 43 | ["integration"] | [] | ["text","attr"] |
| chokidar | 1 | 2 | 11 | 13 | ["config"] | [] | ["_default","FSWatcher","EmitArgs","index.d.ts","_default.typeLiteral293:watch","FSWatcher#unwatch()","FSWatcher#close()","FSWatcher#add()","typeLiteral294:ignoreInitial"] |
| execa | 1 | 2 | 2 | 2 | ["integration"] | [] | ["typeLiteral36:env"] |
| exit-hook | 1 | 2 | 3 | 3 | ["cli"] | [] | ["exitHook","index.d.ts"] |
| fast-glob | 1 | 1 | 6 | 12 | ["scripts"] | [] | ["typeLiteral29:onlyFiles","typeLiteral29:ignore","sync","FastGlob","index.d.ts"] |
| log-update | 1 | 1 | 3 | 3 | ["create-react-router"] | [] | ["createLogUpdate","LogUpdateMethods#typeLiteral86:clear()","index.d.ts"] |
| minimatch | 1 | 2 | 3 | 3 | ["react-router-fs-routes"] | [] | ["makeRe","index.d.ts"] |
| p-map | 1 | 1 | 3 | 3 | ["plugins"] | [] | ["pMap","typeLiteral177:concurrency","index.d.ts"] |
| remark-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkFrontmatter","index.d.ts"] |
| remark-mdx-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkMdxFrontmatter","remark-mdx-frontmatter.d.ts"] |
| rolldown | 1 | 1 | 1 | 1 | ["middleware"] | [] | ["input"] |
| signal-exit | 1 | 2 | 5 | 5 | ["typegen"] | [] | ["signals","onExit","index.d.ts"] |
| sisteransi | 1 | 15 | 56 | 66 | ["create-react-router"] | [] | ["line","erase","to","hide","cursor","sisteransi.d.ts","save","restore","move"] |
| sort-package-json | 1 | 2 | 3 | 3 | ["create-react-router"] | [] | ["sortPackageJsonDefault","index.d.ts"] |
| strip-ansi | 1 | 1 | 2 | 5 | ["integration"] | [] | ["stripAnsi","index.d.ts"] |
| tinyglobby | 1 | 2 | 3 | 3 | ["vite"] | [] | ["escapePath","index.d.mts"] |
| typedoc | 1 | 1 | 50 | 183 | ["scripts"] | [] | ["text","kind","flags","ReferenceReflection","ProjectReflection","tag","DeclarationReflection","summary","schema.d.ts"] |
| valibot | 1 | 2 | 4 | 27 | ["config"] | [] | ["index.d.mts","Prettify:typeLiteral49:root","Prettify:typeLiteral49:nested"] |

#### 5.1.1 Most Used External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types/react | 70 | 128 | 487 | 950 | ["app","routes","src","lib","dom","ssr","router","rsc","_index"] | [] | ["name","content","charSet","meta","html","head","body","lang","h1"] |
| typescript | 66 | 861 | 9350 | 17917 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","react-router-architect","sessions","react-router-cloudflare"] | [] | ["message","Array#push()","Array#forEach()","Body#text()","URL","pathname","String#endsWith()","JSON","Number"] |
| vite | 43 | 105 | 524 | 840 | ["integration","rsc-vite","vite-7-template","vite-8-template","vite-plugin-cloudflare-template","workers","cli","config","typegen"] | [] | ["preview","build","root","plugins","logLevel","local","resolvedUrls","httpServer","configFile"] |
| @types/node | 42 | 342 | 2315 | 5648 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","react-router-architect","sessions","cli"] | [] | ["URL","setTimeout","console","Console#log()","Console#error()","URLSearchParams","promises\"","readFile","String"] |
| csstype | 14 | 15 | 30 | 30 | ["routes","about","child","parent-index","parent","root"] | [] | ["lineHeight","fontFamily","padding","border"] |
| @remix-run/react-router | 10 | 11 | 22 | 33 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["createBanner","build.utils.ts"] |
| tsdown | 10 | 11 | 113 | 126 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["outDir","format","fixedExtension","entry","dts","clean","banner","index.d.mts","defineConfig"] |
| @types/react-dom | 8 | 17 | 37 | 47 | ["src","lib","ssr","router","rsc","app"] | [] | ["server.edge.d.ts","signal","formState","bootstrapScriptContent","hydrateRoot","client.d.ts","\"react\"","ReactFormState","createRoot"] |
| esbuild | 8 | 28 | 35 | 79 | ["integration","rsc","config","vite","plugins","home","root"] | [] | ["URL","jsxDev","jsx","loader","target","format"] |
| picocolors | 7 | 22 | 94 | 183 | ["create-react-router","cli","config","typegen","vite","plugins","rsc"] | [] | ["yellowBright","yellow","whiteBright","white","underline","reset","redBright","red","isColorSupported"] |
| @vitejs/plugin-rsc | 6 | 14 | 62 | 92 | ["src","rsc-vite","rsc-vite-7-framework","app"] | [] | ["renderToReadableStream","decodeReply","decodeFormState","decodeAction","createTemporaryReferenceSet","loadServerAction","rsc.d.ts","createFromReadableStream","ssr.d.ts"] |
| @types/semver | 5 | 12 | 15 | 32 | ["integration","create-react-router","cli","scripts","changes"] | [] | ["index.d.ts","version","major","ReleaseType"] |
| pathe | 5 | 33 | 44 | 113 | ["integration","config","typegen","vite","rsc"] | [] | ["index.d.mts","_default","utils.d.mts","join"] |
| @octokit/openapi-types | 4 | 15 | 36 | 44 | ["scripts","changes","previews","utils"] | [] | ["schemas.typeLiteral39:\"diff-entry\".typeLiteral5:status","schemas.typeLiteral39:\"diff-entry\".typeLiteral5:filename","schemas.typeLiteral39:\"pull-request\".typeLiteral57:html_url","schemas.typeLiteral39:\"pull-request\".typeLiteral57:number","schemas.typeLiteral39:\"pull-request-simple\".typeLiteral38:html_url","schemas.typeLiteral39:\"pull-request-simple\".typeLiteral38:number","schemas.typeLiteral39:\"issue-comment\".typeLiteral18:id","schemas.typeLiteral39:\"issue-comment\".typeLiteral18:body","\"pulls/create\".typeLiteral57:requestBody.typeLiteral58:content.typeLiteral59:\"application/json\".typeLiteral60:title"] |
| rollup | 4 | 15 | 43 | 78 | ["integration","vite","plugins","rsc"] | [] | ["modules","imports","fileName","type","isEntry","AbortSignal","output","message","code"] |
| vite-tsconfig-paths | 4 | 4 | 8 | 12 | ["vite-7-template","vite-plugin-cloudflare-template","framework-vite-7","vite-plugin-cloudflare"] | [] | ["tsconfigPaths","index.d.mts"] |
| @playwright/test | 3 | 125 | 125 | 136 | ["integration","reporters","rsc"] | [] | ["index.d.ts","reporter.d.ts"] |
| @remix-run/node-fetch-server | 3 | 8 | 15 | 18 | ["vite","react-router-node","react-router-serve"] | [] | ["sendResponse","createRequest","index.d.ts","protocol","createRequestListener","ClientAddress"] |
| @types/babel__generator | 3 | 12 | 24 | 31 | ["typegen","vite","rsc"] | [] | ["code","GeneratorResult","GeneratorOptions","index.d.ts","sourceMaps","sourceFileName","filename","generate","map"] |
| @types/express | 3 | 7 | 28 | 70 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response","Request","NextFunction","e","index.d.ts","static","RequestHandler"] |
| @types/express-serve-static-core | 3 | 4 | 20 | 37 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response#status()","Response#append()","protocol","originalUrl","method","hostname","Request#get()","app","get"] |
| @vitejs/plugin-react | 3 | 3 | 9 | 15 | ["rsc-vite","rsc-vite-7-framework"] | [] | ["viteReact","index.d.mts"] |
| cookie-es | 3 | 11 | 28 | 39 | ["react-router","server-runtime","sessions"] | [] | ["CookieSerializeOptions","CookieParseOptions","index.d.mts","maxAge","expires","serialize","parse","splitSetCookieString"] |
| pkg-types | 3 | 7 | 21 | 23 | ["cli","config","vite"] | [] | ["dependencies","readPackageJSON","index.d.mts","updatePackage","sortPackage","PackageJson"] |
| playwright | 3 | 127 | 1208 | 9816 | ["integration","reporters","rsc"] | [] | ["test","expect","describe","TestType#beforeAll()","TestType#afterAll()","page","LocatorAssertions#toHaveText()","GenericAssertions#toEqual()","GenericAssertions#toContain()"] |
| @babel/parser | 2 | 12 | 17 | 20 | ["vite","rsc"] | [] | ["parse","ParseResult","sourceType","allowAwaitOutsideFunction","babel-parser.d.ts"] |
| @babel/types | 2 | 16 | 1075 | 1830 | ["typegen","vite"] | [] | ["optional","value","properties","name","elements","index.d.ts","id","declarations","exported"] |
| @cloudflare/vite-plugin | 2 | 2 | 10 | 12 | ["vite-plugin-cloudflare-template","vite-plugin-cloudflare"] | [] | ["cloudflare","inspectorPort","viteEnvironment.typeLiteral12:name","viteEnvironment","index.d.mts"] |
| @types/babel__core | 2 | 5 | 23 | 26 | ["cli","vite"] | [] | ["index.d.ts","transformSync","retainLines","presets","plugins","filename","cwd","compact","code"] |
| @types/compression | 2 | 2 | 6 | 10 | ["react-router-serve","middleware"] | [] | ["compression","index.d.ts"] |
| @types/lodash | 2 | 9 | 21 | 24 | ["config","vite"] | [] | ["LoDashStatic#pick()","LoDashStatic#omit()","LoDashStatic#cloneDeep()","pick.d.ts","LoDashStatic#isEqual()","omit.d.ts","isEqual.d.ts","cloneDeep.d.ts","LoDashStatic#kebabCase()"] |
| @types/morgan | 2 | 2 | 6 | 10 | ["react-router-serve","middleware"] | [] | ["morgan","index.d.ts"] |
| @types/serve-static | 2 | 2 | 4 | 6 | ["react-router-serve","middleware"] | [] | ["maxAge","immutable"] |
| dedent | 2 | 25 | 47 | 155 | ["integration","typegen"] | [] | ["dedent.d.mts","dedent"] |
| es-module-lexer | 2 | 5 | 12 | 20 | ["vite","rsc"] | [] | ["init","parse","n","lexer.d.ts"] |
| get-port | 2 | 33 | 66 | 128 | ["integration","rsc"] | [] | ["getPort","index.d.ts"] |
| playwright-core | 2 | 94 | 792 | 3980 | ["integration","rsc"] | [] | ["Page#on()","Page#locator()","Page#content()","ConsoleMessage#type()","ConsoleMessage#text()","APIRequestContext#get()","APIRequestContext#head()","APIResponse#body()","APIResponse#headers()"] |
| prettier | 2 | 3 | 7 | 13 | ["cli","scripts"] | [] | ["index.d.ts","format","parser"] |
| remix-utils | 2 | 4 | 6 | 6 | ["optimistic"] | [] | ["useHydrated","use-hydrated.d.ts"] |
| @architect/functions | 1 | 2 | 8 | 12 | ["sessions"] | [] | ["ArcTable#put()","ArcTable#get()","ArcTable#delete()","tables","index.d.ts","ArcTable","tables.d.ts"] |
| @cloudflare/workers-types | 1 | 2 | 2 | 2 | ["react-router-cloudflare"] | [] | ["CacheStorage"] |
| @mdx-js/mdx | 1 | 1 | 1 | 1 | ["rsc-vite-7-framework"] | [] | ["typeLiteral1:remarkPlugins"] |
| @mdx-js/rollup | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["rollup","index.d.ts"] |
| @octokit/request | 1 | 12 | 13 | 15 | ["utils"] | [] | ["request","index.d.ts"] |
| @octokit/types | 1 | 6 | 6 | 9 | ["utils"] | [] | ["data"] |
| @remix-run/route-pattern | 1 | 7 | 17 | 23 | ["router"] | [] | ["Match","descending","createMultiMatcher","MultiMatcher","specificity.d.ts","match.d.ts","typeLiteral158:data","MultiMatcher#typeLiteral17:add()","typeLiteral7:ignoreCase"] |
| @types/aws-lambda | 1 | 6 | 20 | 25 | ["react-router-architect"] | [] | ["APIGatewayProxyEventHeaders","APIGatewayProxyHandlerV2","APIGatewayProxyStructuredResultV2","APIGatewayProxyEventV2","index.d.ts","requestContext","rawQueryString","rawPath","isBase64Encoded"] |
| @types/babel__traverse | 1 | 12 | 67 | 187 | ["vite"] | [] | ["Scope#getBinding()","NodePath#traverse()","scope","parentPath","node","NodePath#isVariableDeclarator()","NodePath#isRestElement()","NodePath#isObjectPattern()","NodePath#isImportDeclaration()"] |
| @types/cross-spawn | 1 | 1 | 2 | 5 | ["rsc"] | [] | ["sync","index.d.ts"] |
| @types/gunzip-maybe | 1 | 1 | 2 | 4 | ["create-react-router"] | [] | ["gunzip","index.d.ts"] |
| @types/jsesc | 1 | 2 | 6 | 9 | ["vite"] | [] | ["es6","jsesc","index.d.ts"] |
| @types/prompts | 1 | 1 | 4 | 12 | ["changes"] | [] | ["index.d.ts","prompts","onCancel"] |
| @types/send | 1 | 1 | 1 | 1 | ["react-router-serve"] | [] | ["root"] |
| @types/source-map-support | 1 | 1 | 5 | 7 | ["react-router-serve"] | [] | ["install","url","map","Options#retrieveSourceMap()","index.d.ts"] |
| @types/tar-fs | 1 | 1 | 6 | 18 | ["create-react-router"] | [] | ["extract","map","name","strip","ignore","index.d.ts"] |
| babel-dead-code-elimination | 1 | 2 | 5 | 5 | ["vite"] | [] | ["export_default","export_default$1","index.d.ts"] |
| cheerio | 1 | 2 | 3 | 43 | ["integration"] | [] | ["text","attr"] |
| chokidar | 1 | 2 | 11 | 13 | ["config"] | [] | ["_default","FSWatcher","EmitArgs","index.d.ts","_default.typeLiteral293:watch","FSWatcher#unwatch()","FSWatcher#close()","FSWatcher#add()","typeLiteral294:ignoreInitial"] |
| execa | 1 | 2 | 2 | 2 | ["integration"] | [] | ["typeLiteral36:env"] |
| exit-hook | 1 | 2 | 3 | 3 | ["cli"] | [] | ["exitHook","index.d.ts"] |
| fast-glob | 1 | 1 | 6 | 12 | ["scripts"] | [] | ["typeLiteral29:onlyFiles","typeLiteral29:ignore","sync","FastGlob","index.d.ts"] |
| log-update | 1 | 1 | 3 | 3 | ["create-react-router"] | [] | ["createLogUpdate","LogUpdateMethods#typeLiteral86:clear()","index.d.ts"] |
| minimatch | 1 | 2 | 3 | 3 | ["react-router-fs-routes"] | [] | ["makeRe","index.d.ts"] |
| p-map | 1 | 1 | 3 | 3 | ["plugins"] | [] | ["pMap","typeLiteral177:concurrency","index.d.ts"] |
| remark-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkFrontmatter","index.d.ts"] |
| remark-mdx-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkMdxFrontmatter","remark-mdx-frontmatter.d.ts"] |
| rolldown | 1 | 1 | 1 | 1 | ["middleware"] | [] | ["input"] |
| signal-exit | 1 | 2 | 5 | 5 | ["typegen"] | [] | ["signals","onExit","index.d.ts"] |
| sisteransi | 1 | 15 | 56 | 66 | ["create-react-router"] | [] | ["line","erase","to","hide","cursor","sisteransi.d.ts","save","restore","move"] |
| sort-package-json | 1 | 2 | 3 | 3 | ["create-react-router"] | [] | ["sortPackageJsonDefault","index.d.ts"] |
| strip-ansi | 1 | 1 | 2 | 5 | ["integration"] | [] | ["stripAnsi","index.d.ts"] |
| tinyglobby | 1 | 2 | 3 | 3 | ["vite"] | [] | ["escapePath","index.d.mts"] |
| typedoc | 1 | 1 | 50 | 183 | ["scripts"] | [] | ["text","kind","flags","ReferenceReflection","ProjectReflection","tag","DeclarationReflection","summary","schema.d.ts"] |
| valibot | 1 | 2 | 4 | 27 | ["config"] | [] | ["index.d.mts","Prettify:typeLiteral49:root","Prettify:typeLiteral49:nested"] |

#### 5.1.2 Most Used External Artifacts - Normalized Names

Groups by `packageId` (slashes replaced with dots) instead of `module`. Resolves ambiguous single-segment names such as `core` → `reactor.core`.

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types.react | 70 | 128 | 487 | 950 | ["app","routes","src","lib","dom","ssr","router","rsc","_index"] | [] | ["name","content","charSet","meta","html","head","body","lang","h1"] |
| typescript | 67 | 863 | 9412 | 18052 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["message","Array#push()","Array#forEach()","Body#text()","URL","pathname","String#endsWith()","JSON","Number"] |
| @types.node | 43 | 343 | 2348 | 5741 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["URL","setTimeout","console","Console#log()","Console#error()","URLSearchParams","promises\"","readFile","String"] |
| vite | 43 | 105 | 524 | 840 | ["integration","rsc-vite","vite-7-template","vite-8-template","vite-plugin-cloudflare-template","workers","cli","config","typegen"] | [] | ["preview","build","root","plugins","logLevel","local","resolvedUrls","httpServer","configFile"] |
| csstype | 14 | 15 | 30 | 30 | ["routes","about","child","parent-index","parent","root"] | [] | ["lineHeight","fontFamily","padding","border"] |
| @remix-run.react-router | 10 | 11 | 22 | 33 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["createBanner","build.utils.ts"] |
| tsdown | 10 | 11 | 113 | 126 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["outDir","format","fixedExtension","entry","dts","clean","banner","index.d.mts","defineConfig"] |
| @types.react-dom | 8 | 17 | 37 | 47 | ["src","lib","ssr","router","rsc","app"] | [] | ["server.edge.d.ts","signal","formState","bootstrapScriptContent","hydrateRoot","client.d.ts","\"react\"","ReactFormState","createRoot"] |
| esbuild | 8 | 28 | 35 | 79 | ["integration","rsc","config","vite","plugins","home","root"] | [] | ["URL","jsxDev","jsx","loader","target","format"] |
| picocolors | 7 | 22 | 94 | 183 | ["create-react-router","cli","config","typegen","vite","plugins","rsc"] | [] | ["yellowBright","yellow","whiteBright","white","underline","reset","redBright","red","isColorSupported"] |
| @vitejs.plugin-rsc | 6 | 14 | 62 | 92 | ["src","rsc-vite","rsc-vite-7-framework","app"] | [] | ["renderToReadableStream","decodeReply","decodeFormState","decodeAction","createTemporaryReferenceSet","loadServerAction","rsc.d.ts","createFromReadableStream","ssr.d.ts"] |
| @types.semver | 5 | 12 | 15 | 32 | ["integration","create-react-router","cli","scripts","changes"] | [] | ["index.d.ts","version","major","ReleaseType"] |
| pathe | 5 | 33 | 44 | 113 | ["integration","config","typegen","vite","rsc"] | [] | ["index.d.mts","_default","utils.d.mts","join"] |
| @octokit.openapi-types | 4 | 15 | 36 | 44 | ["scripts","changes","previews","utils"] | [] | ["schemas.typeLiteral39:\"diff-entry\".typeLiteral5:status","schemas.typeLiteral39:\"diff-entry\".typeLiteral5:filename","schemas.typeLiteral39:\"pull-request\".typeLiteral57:html_url","schemas.typeLiteral39:\"pull-request\".typeLiteral57:number","schemas.typeLiteral39:\"pull-request-simple\".typeLiteral38:html_url","schemas.typeLiteral39:\"pull-request-simple\".typeLiteral38:number","schemas.typeLiteral39:\"issue-comment\".typeLiteral18:id","schemas.typeLiteral39:\"issue-comment\".typeLiteral18:body","\"pulls/create\".typeLiteral57:requestBody.typeLiteral58:content.typeLiteral59:\"application/json\".typeLiteral60:title"] |
| rollup | 4 | 15 | 43 | 78 | ["integration","vite","plugins","rsc"] | [] | ["modules","imports","fileName","type","isEntry","AbortSignal","output","message","code"] |
| vite-tsconfig-paths | 4 | 4 | 8 | 12 | ["vite-7-template","vite-plugin-cloudflare-template","framework-vite-7","vite-plugin-cloudflare"] | [] | ["tsconfigPaths","index.d.mts"] |
| @playwright.test | 3 | 125 | 125 | 136 | ["integration","reporters","rsc"] | [] | ["index.d.ts","reporter.d.ts"] |
| @remix-run.node-fetch-server | 3 | 8 | 15 | 18 | ["vite","react-router-node","react-router-serve"] | [] | ["sendResponse","createRequest","index.d.ts","protocol","createRequestListener","ClientAddress"] |
| @types.babel__generator | 3 | 12 | 24 | 31 | ["typegen","vite","rsc"] | [] | ["code","GeneratorResult","GeneratorOptions","index.d.ts","sourceMaps","sourceFileName","filename","generate","map"] |
| @types.express | 3 | 7 | 28 | 70 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response","Request","NextFunction","e","index.d.ts","static","RequestHandler"] |
| @types.express-serve-static-core | 3 | 4 | 20 | 37 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response#status()","Response#append()","protocol","originalUrl","method","hostname","Request#get()","app","get"] |
| @vitejs.plugin-react | 3 | 3 | 9 | 15 | ["rsc-vite","rsc-vite-7-framework"] | [] | ["viteReact","index.d.mts"] |
| cookie-es | 3 | 11 | 28 | 39 | ["react-router","server-runtime","sessions"] | [] | ["CookieSerializeOptions","CookieParseOptions","index.d.mts","maxAge","expires","serialize","parse","splitSetCookieString"] |
| pkg-types | 3 | 7 | 21 | 23 | ["cli","config","vite"] | [] | ["dependencies","readPackageJSON","index.d.mts","updatePackage","sortPackage","PackageJson"] |
| playwright | 3 | 127 | 1208 | 9816 | ["integration","reporters","rsc"] | [] | ["test","expect","describe","TestType#beforeAll()","TestType#afterAll()","page","LocatorAssertions#toHaveText()","GenericAssertions#toEqual()","GenericAssertions#toContain()"] |
| @architect.functions | 2 | 3 | 10 | 15 | ["__tests__","sessions"] | [] | ["ArcTable","tables.d.ts","ArcTable#put()","ArcTable#get()","ArcTable#delete()","tables","index.d.ts"] |
| @babel.parser | 2 | 12 | 17 | 20 | ["vite","rsc"] | [] | ["parse","ParseResult","sourceType","allowAwaitOutsideFunction","babel-parser.d.ts"] |
| @babel.types | 2 | 16 | 1075 | 1830 | ["typegen","vite"] | [] | ["optional","value","properties","name","elements","index.d.ts","id","declarations","exported"] |
| @cloudflare.vite-plugin | 2 | 2 | 10 | 12 | ["vite-plugin-cloudflare-template","vite-plugin-cloudflare"] | [] | ["cloudflare","inspectorPort","viteEnvironment.typeLiteral12:name","viteEnvironment","index.d.mts"] |
| @types.aws-lambda | 2 | 7 | 37 | 98 | ["__tests__","react-router-architect"] | [] | ["statusCode","isBase64Encoded","headers","cookies","body","APIGatewayProxyStructuredResultV2","requestContext","rawPath","APIGatewayProxyEventV2"] |
| @types.babel__core | 2 | 5 | 23 | 26 | ["cli","vite"] | [] | ["index.d.ts","transformSync","retainLines","presets","plugins","filename","cwd","compact","code"] |
| @types.compression | 2 | 2 | 6 | 10 | ["react-router-serve","middleware"] | [] | ["compression","index.d.ts"] |
| @types.lodash | 2 | 9 | 21 | 24 | ["config","vite"] | [] | ["LoDashStatic#pick()","LoDashStatic#omit()","LoDashStatic#cloneDeep()","pick.d.ts","LoDashStatic#isEqual()","omit.d.ts","isEqual.d.ts","cloneDeep.d.ts","LoDashStatic#kebabCase()"] |
| @types.morgan | 2 | 2 | 6 | 10 | ["react-router-serve","middleware"] | [] | ["morgan","index.d.ts"] |
| @types.serve-static | 2 | 2 | 4 | 6 | ["react-router-serve","middleware"] | [] | ["maxAge","immutable"] |
| dedent | 2 | 25 | 47 | 155 | ["integration","typegen"] | [] | ["dedent.d.mts","dedent"] |
| es-module-lexer | 2 | 5 | 12 | 20 | ["vite","rsc"] | [] | ["init","parse","n","lexer.d.ts"] |
| get-port | 2 | 33 | 66 | 128 | ["integration","rsc"] | [] | ["getPort","index.d.ts"] |
| playwright-core | 2 | 94 | 792 | 3980 | ["integration","rsc"] | [] | ["Page#on()","Page#locator()","Page#content()","ConsoleMessage#type()","ConsoleMessage#text()","APIRequestContext#get()","APIRequestContext#head()","APIResponse#body()","APIResponse#headers()"] |
| prettier | 2 | 3 | 7 | 13 | ["cli","scripts"] | [] | ["index.d.ts","format","parser"] |
| remix-utils | 2 | 4 | 6 | 6 | ["optimistic"] | [] | ["useHydrated","use-hydrated.d.ts"] |
| @cloudflare.workers-types | 1 | 2 | 2 | 2 | ["react-router-cloudflare"] | [] | ["CacheStorage"] |
| @mdx-js.mdx | 1 | 1 | 1 | 1 | ["rsc-vite-7-framework"] | [] | ["typeLiteral1:remarkPlugins"] |
| @mdx-js.rollup | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["rollup","index.d.ts"] |
| @octokit.request | 1 | 12 | 13 | 15 | ["utils"] | [] | ["request","index.d.ts"] |
| @octokit.types | 1 | 6 | 6 | 9 | ["utils"] | [] | ["data"] |
| @remix-run.route-pattern | 1 | 7 | 17 | 23 | ["router"] | [] | ["Match","descending","createMultiMatcher","MultiMatcher","specificity.d.ts","match.d.ts","typeLiteral158:data","MultiMatcher#typeLiteral17:add()","typeLiteral7:ignoreCase"] |
| @types.babel__traverse | 1 | 12 | 67 | 187 | ["vite"] | [] | ["Scope#getBinding()","NodePath#traverse()","scope","parentPath","node","NodePath#isVariableDeclarator()","NodePath#isRestElement()","NodePath#isObjectPattern()","NodePath#isImportDeclaration()"] |
| @types.cross-spawn | 1 | 1 | 2 | 5 | ["rsc"] | [] | ["sync","index.d.ts"] |
| @types.gunzip-maybe | 1 | 1 | 2 | 4 | ["create-react-router"] | [] | ["gunzip","index.d.ts"] |
| @types.jest | 1 | 3 | 34 | 178 | ["__tests__"] | [] | ["restoreAllMocks","fn","MockedFunction","Matchers#toMatchInlineSnapshot()","Matchers#toMatch()","Matchers#toHaveProperty()","Matchers#toEqual()","Matchers#toBe()","each"] |
| @types.jsesc | 1 | 2 | 6 | 9 | ["vite"] | [] | ["es6","jsesc","index.d.ts"] |
| @types.lambda-tester | 1 | 1 | 5 | 31 | ["__tests__"] | [] | ["LambdaTester#expectResolve()","LambdaTester#event()","lambdaTester","index.d.ts"] |
| @types.prompts | 1 | 1 | 4 | 12 | ["changes"] | [] | ["index.d.ts","prompts","onCancel"] |
| @types.send | 1 | 1 | 1 | 1 | ["react-router-serve"] | [] | ["root"] |
| @types.source-map-support | 1 | 1 | 5 | 7 | ["react-router-serve"] | [] | ["install","url","map","Options#retrieveSourceMap()","index.d.ts"] |
| @types.tar-fs | 1 | 1 | 6 | 18 | ["create-react-router"] | [] | ["extract","map","name","strip","ignore","index.d.ts"] |
| babel-dead-code-elimination | 1 | 2 | 5 | 5 | ["vite"] | [] | ["export_default","export_default$1","index.d.ts"] |
| cheerio | 1 | 2 | 3 | 43 | ["integration"] | [] | ["text","attr"] |
| chokidar | 1 | 2 | 11 | 13 | ["config"] | [] | ["_default","FSWatcher","EmitArgs","index.d.ts","_default.typeLiteral293:watch","FSWatcher#unwatch()","FSWatcher#close()","FSWatcher#add()","typeLiteral294:ignoreInitial"] |
| execa | 1 | 2 | 2 | 2 | ["integration"] | [] | ["typeLiteral36:env"] |
| exit-hook | 1 | 2 | 3 | 3 | ["cli"] | [] | ["exitHook","index.d.ts"] |
| fast-glob | 1 | 1 | 6 | 12 | ["scripts"] | [] | ["typeLiteral29:onlyFiles","typeLiteral29:ignore","sync","FastGlob","index.d.ts"] |
| log-update | 1 | 1 | 3 | 3 | ["create-react-router"] | [] | ["createLogUpdate","LogUpdateMethods#typeLiteral86:clear()","index.d.ts"] |
| minimatch | 1 | 2 | 3 | 3 | ["react-router-fs-routes"] | [] | ["makeRe","index.d.ts"] |
| p-map | 1 | 1 | 3 | 3 | ["plugins"] | [] | ["pMap","typeLiteral177:concurrency","index.d.ts"] |
| remark-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkFrontmatter","index.d.ts"] |
| remark-mdx-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkMdxFrontmatter","remark-mdx-frontmatter.d.ts"] |
| rolldown | 1 | 1 | 1 | 1 | ["middleware"] | [] | ["input"] |
| signal-exit | 1 | 2 | 5 | 5 | ["typegen"] | [] | ["signals","onExit","index.d.ts"] |
| sisteransi | 1 | 15 | 56 | 66 | ["create-react-router"] | [] | ["line","erase","to","hide","cursor","sisteransi.d.ts","save","restore","move"] |
| sort-package-json | 1 | 2 | 3 | 3 | ["create-react-router"] | [] | ["sortPackageJsonDefault","index.d.ts"] |
| strip-ansi | 1 | 1 | 2 | 5 | ["integration"] | [] | ["stripAnsi","index.d.ts"] |
| tinyglobby | 1 | 2 | 3 | 3 | ["vite"] | [] | ["escapePath","index.d.mts"] |
| typedoc | 1 | 1 | 50 | 183 | ["scripts"] | [] | ["text","kind","flags","ReferenceReflection","ProjectReflection","tag","DeclarationReflection","summary","schema.d.ts"] |
| valibot | 1 | 2 | 4 | 27 | ["config"] | [] | ["index.d.mts","Prettify:typeLiteral49:root","Prettify:typeLiteral49:nested"] |

### 5.2 Most Spread External Artifacts

External artifacts referenced from the highest number of distinct internal artifacts. High spread is a candidate for an Anti-Corruption Layer.

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| typescript | 23 | 67 | 863 | 18052 |
| @types/react | 18 | 70 | 128 | 950 |
| vite | 18 | 43 | 105 | 840 |
| @types/node | 15 | 43 | 343 | 5741 |
| csstype | 10 | 14 | 15 | 30 |
| tsdown | 10 | 10 | 11 | 126 |
| @remix-run/react-router | 10 | 10 | 11 | 33 |
| @types/react-dom | 5 | 8 | 17 | 47 |
| @vitejs/plugin-rsc | 4 | 6 | 14 | 92 |
| @types/semver | 4 | 5 | 12 | 32 |
| vite-tsconfig-paths | 4 | 4 | 4 | 12 |
| esbuild | 3 | 8 | 28 | 79 |
| @vitejs/plugin-react | 3 | 3 | 3 | 15 |
| @remix-run/node-fetch-server | 3 | 3 | 8 | 18 |
| @types/express | 3 | 3 | 7 | 70 |
| @types/express-serve-static-core | 3 | 3 | 4 | 37 |
| picocolors | 2 | 7 | 22 | 183 |
| pathe | 2 | 5 | 33 | 113 |
| rollup | 2 | 4 | 15 | 78 |
| dedent | 2 | 2 | 25 | 155 |
| @cloudflare/vite-plugin | 2 | 2 | 2 | 12 |
| prettier | 2 | 2 | 3 | 13 |
| @types/serve-static | 2 | 2 | 2 | 6 |
| @types/morgan | 2 | 2 | 2 | 10 |
| @types/compression | 2 | 2 | 2 | 10 |
| remix-utils | 2 | 2 | 4 | 6 |
| @octokit/openapi-types | 1 | 4 | 15 | 44 |
| playwright | 1 | 3 | 127 | 9816 |
| @playwright/test | 1 | 3 | 125 | 136 |
| @types/babel__generator | 1 | 3 | 12 | 31 |
| pkg-types | 1 | 3 | 7 | 23 |
| cookie-es | 1 | 3 | 11 | 39 |
| playwright-core | 1 | 2 | 94 | 3980 |
| get-port | 1 | 2 | 33 | 128 |
| @types/aws-lambda | 1 | 2 | 7 | 98 |
| @architect/functions | 1 | 2 | 3 | 15 |
| es-module-lexer | 1 | 2 | 5 | 20 |
| @babel/parser | 1 | 2 | 12 | 20 |
| @types/lodash | 1 | 2 | 9 | 24 |
| @babel/types | 1 | 2 | 16 | 1830 |
| @types/babel__core | 1 | 2 | 5 | 26 |
| @types/cross-spawn | 1 | 1 | 1 | 5 |
| execa | 1 | 1 | 2 | 2 |
| strip-ansi | 1 | 1 | 1 | 5 |
| cheerio | 1 | 1 | 2 | 43 |
| sisteransi | 1 | 1 | 15 | 66 |
| @types/tar-fs | 1 | 1 | 1 | 18 |
| @types/gunzip-maybe | 1 | 1 | 1 | 4 |
| sort-package-json | 1 | 1 | 2 | 3 |
| log-update | 1 | 1 | 1 | 3 |
| @types/lambda-tester | 1 | 1 | 1 | 31 |
| @types/jest | 1 | 1 | 3 | 178 |
| @cloudflare/workers-types | 1 | 1 | 2 | 2 |
| @types/babel__traverse | 1 | 1 | 12 | 187 |
| tinyglobby | 1 | 1 | 2 | 3 |
| @types/jsesc | 1 | 1 | 2 | 9 |
| babel-dead-code-elimination | 1 | 1 | 2 | 5 |
| signal-exit | 1 | 1 | 2 | 5 |
| exit-hook | 1 | 1 | 2 | 3 |
| valibot | 1 | 1 | 2 | 27 |
| chokidar | 1 | 1 | 2 | 13 |
| p-map | 1 | 1 | 1 | 3 |
| minimatch | 1 | 1 | 2 | 3 |
| @types/source-map-support | 1 | 1 | 1 | 7 |
| @types/send | 1 | 1 | 1 | 1 |
| @remix-run/route-pattern | 1 | 1 | 7 | 23 |
| rolldown | 1 | 1 | 1 | 1 |
| remark-mdx-frontmatter | 1 | 1 | 1 | 3 |
| remark-frontmatter | 1 | 1 | 1 | 3 |
| @mdx-js/rollup | 1 | 1 | 1 | 3 |
| @mdx-js/mdx | 1 | 1 | 1 | 1 |
| @types/prompts | 1 | 1 | 1 | 12 |
| @octokit/types | 1 | 1 | 6 | 9 |
| @octokit/request | 1 | 1 | 12 | 15 |
| typedoc | 1 | 1 | 1 | 183 |
| fast-glob | 1 | 1 | 1 | 12 |

#### 5.2.1 Most Spread External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| typescript | 23 | 66 | 861 | 17917 |
| @types/react | 18 | 70 | 128 | 950 |
| vite | 18 | 43 | 105 | 840 |
| @types/node | 15 | 42 | 342 | 5648 |
| csstype | 10 | 14 | 15 | 30 |
| tsdown | 10 | 10 | 11 | 126 |
| @remix-run/react-router | 10 | 10 | 11 | 33 |
| @types/react-dom | 5 | 8 | 17 | 47 |
| @vitejs/plugin-rsc | 4 | 6 | 14 | 92 |
| @types/semver | 4 | 5 | 12 | 32 |
| vite-tsconfig-paths | 4 | 4 | 4 | 12 |
| esbuild | 3 | 8 | 28 | 79 |
| @vitejs/plugin-react | 3 | 3 | 3 | 15 |
| @remix-run/node-fetch-server | 3 | 3 | 8 | 18 |
| @types/express | 3 | 3 | 7 | 70 |
| @types/express-serve-static-core | 3 | 3 | 4 | 37 |
| picocolors | 2 | 7 | 22 | 183 |
| pathe | 2 | 5 | 33 | 113 |
| rollup | 2 | 4 | 15 | 78 |
| dedent | 2 | 2 | 25 | 155 |
| @cloudflare/vite-plugin | 2 | 2 | 2 | 12 |
| prettier | 2 | 2 | 3 | 13 |
| @types/serve-static | 2 | 2 | 2 | 6 |
| @types/morgan | 2 | 2 | 2 | 10 |
| @types/compression | 2 | 2 | 2 | 10 |
| remix-utils | 2 | 2 | 4 | 6 |
| @octokit/openapi-types | 1 | 4 | 15 | 44 |
| playwright | 1 | 3 | 127 | 9816 |
| @playwright/test | 1 | 3 | 125 | 136 |
| pkg-types | 1 | 3 | 7 | 23 |
| @types/babel__generator | 1 | 3 | 12 | 31 |
| cookie-es | 1 | 3 | 11 | 39 |
| playwright-core | 1 | 2 | 94 | 3980 |
| get-port | 1 | 2 | 33 | 128 |
| @types/babel__core | 1 | 2 | 5 | 26 |
| @types/lodash | 1 | 2 | 9 | 24 |
| @babel/types | 1 | 2 | 16 | 1830 |
| @babel/parser | 1 | 2 | 12 | 20 |
| es-module-lexer | 1 | 2 | 5 | 20 |
| execa | 1 | 1 | 2 | 2 |
| strip-ansi | 1 | 1 | 1 | 5 |
| cheerio | 1 | 1 | 2 | 43 |
| @types/cross-spawn | 1 | 1 | 1 | 5 |
| sisteransi | 1 | 1 | 15 | 66 |
| @types/tar-fs | 1 | 1 | 1 | 18 |
| @types/gunzip-maybe | 1 | 1 | 1 | 4 |
| sort-package-json | 1 | 1 | 2 | 3 |
| log-update | 1 | 1 | 1 | 3 |
| @types/aws-lambda | 1 | 1 | 6 | 25 |
| @architect/functions | 1 | 1 | 2 | 12 |
| @cloudflare/workers-types | 1 | 1 | 2 | 2 |
| exit-hook | 1 | 1 | 2 | 3 |
| valibot | 1 | 1 | 2 | 27 |
| chokidar | 1 | 1 | 2 | 13 |
| signal-exit | 1 | 1 | 2 | 5 |
| @types/babel__traverse | 1 | 1 | 12 | 187 |
| tinyglobby | 1 | 1 | 2 | 3 |
| @types/jsesc | 1 | 1 | 2 | 9 |
| babel-dead-code-elimination | 1 | 1 | 2 | 5 |
| p-map | 1 | 1 | 1 | 3 |
| minimatch | 1 | 1 | 2 | 3 |
| @types/source-map-support | 1 | 1 | 1 | 7 |
| @types/send | 1 | 1 | 1 | 1 |
| @remix-run/route-pattern | 1 | 1 | 7 | 23 |
| rolldown | 1 | 1 | 1 | 1 |
| remark-mdx-frontmatter | 1 | 1 | 1 | 3 |
| remark-frontmatter | 1 | 1 | 1 | 3 |
| @mdx-js/rollup | 1 | 1 | 1 | 3 |
| @mdx-js/mdx | 1 | 1 | 1 | 1 |
| typedoc | 1 | 1 | 1 | 183 |
| fast-glob | 1 | 1 | 1 | 12 |
| @types/prompts | 1 | 1 | 1 | 12 |
| @octokit/types | 1 | 1 | 6 | 9 |
| @octokit/request | 1 | 1 | 12 | 15 |

#### 5.2.2 Most Spread External Artifacts - Normalized Names

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| typescript | 23 | 67 | 863 | 18052 |
| @types.react | 18 | 70 | 128 | 950 |
| vite | 18 | 43 | 105 | 840 |
| @types.node | 15 | 43 | 343 | 5741 |
| csstype | 10 | 14 | 15 | 30 |
| tsdown | 10 | 10 | 11 | 126 |
| @remix-run.react-router | 10 | 10 | 11 | 33 |
| @types.react-dom | 5 | 8 | 17 | 47 |
| @vitejs.plugin-rsc | 4 | 6 | 14 | 92 |
| @types.semver | 4 | 5 | 12 | 32 |
| vite-tsconfig-paths | 4 | 4 | 4 | 12 |
| esbuild | 3 | 8 | 28 | 79 |
| @vitejs.plugin-react | 3 | 3 | 3 | 15 |
| @remix-run.node-fetch-server | 3 | 3 | 8 | 18 |
| @types.express | 3 | 3 | 7 | 70 |
| @types.express-serve-static-core | 3 | 3 | 4 | 37 |
| picocolors | 2 | 7 | 22 | 183 |
| pathe | 2 | 5 | 33 | 113 |
| rollup | 2 | 4 | 15 | 78 |
| dedent | 2 | 2 | 25 | 155 |
| @cloudflare.vite-plugin | 2 | 2 | 2 | 12 |
| prettier | 2 | 2 | 3 | 13 |
| @types.serve-static | 2 | 2 | 2 | 6 |
| @types.morgan | 2 | 2 | 2 | 10 |
| @types.compression | 2 | 2 | 2 | 10 |
| remix-utils | 2 | 2 | 4 | 6 |
| @octokit.openapi-types | 1 | 4 | 15 | 44 |
| playwright | 1 | 3 | 127 | 9816 |
| @playwright.test | 1 | 3 | 125 | 136 |
| @types.babel__generator | 1 | 3 | 12 | 31 |
| pkg-types | 1 | 3 | 7 | 23 |
| cookie-es | 1 | 3 | 11 | 39 |
| playwright-core | 1 | 2 | 94 | 3980 |
| get-port | 1 | 2 | 33 | 128 |
| @types.aws-lambda | 1 | 2 | 7 | 98 |
| @architect.functions | 1 | 2 | 3 | 15 |
| es-module-lexer | 1 | 2 | 5 | 20 |
| @babel.parser | 1 | 2 | 12 | 20 |
| @types.lodash | 1 | 2 | 9 | 24 |
| @babel.types | 1 | 2 | 16 | 1830 |
| @types.babel__core | 1 | 2 | 5 | 26 |
| @types.cross-spawn | 1 | 1 | 1 | 5 |
| execa | 1 | 1 | 2 | 2 |
| strip-ansi | 1 | 1 | 1 | 5 |
| cheerio | 1 | 1 | 2 | 43 |
| sisteransi | 1 | 1 | 15 | 66 |
| @types.tar-fs | 1 | 1 | 1 | 18 |
| @types.gunzip-maybe | 1 | 1 | 1 | 4 |
| sort-package-json | 1 | 1 | 2 | 3 |
| log-update | 1 | 1 | 1 | 3 |
| @types.lambda-tester | 1 | 1 | 1 | 31 |
| @types.jest | 1 | 1 | 3 | 178 |
| @cloudflare.workers-types | 1 | 1 | 2 | 2 |
| @types.babel__traverse | 1 | 1 | 12 | 187 |
| tinyglobby | 1 | 1 | 2 | 3 |
| @types.jsesc | 1 | 1 | 2 | 9 |
| babel-dead-code-elimination | 1 | 1 | 2 | 5 |
| signal-exit | 1 | 1 | 2 | 5 |
| exit-hook | 1 | 1 | 2 | 3 |
| valibot | 1 | 1 | 2 | 27 |
| chokidar | 1 | 1 | 2 | 13 |
| p-map | 1 | 1 | 1 | 3 |
| minimatch | 1 | 1 | 2 | 3 |
| @types.source-map-support | 1 | 1 | 1 | 7 |
| @types.send | 1 | 1 | 1 | 1 |
| @remix-run.route-pattern | 1 | 1 | 7 | 23 |
| rolldown | 1 | 1 | 1 | 1 |
| remark-mdx-frontmatter | 1 | 1 | 1 | 3 |
| remark-frontmatter | 1 | 1 | 1 | 3 |
| @mdx-js.rollup | 1 | 1 | 1 | 3 |
| @mdx-js.mdx | 1 | 1 | 1 | 1 |
| @types.prompts | 1 | 1 | 1 | 12 |
| @octokit.types | 1 | 1 | 6 | 9 |
| @octokit.request | 1 | 1 | 12 | 15 |
| typedoc | 1 | 1 | 1 | 183 |
| fast-glob | 1 | 1 | 1 | 12 |

### 5.3 External Artifact Usage per Internal Artifact (Top)

Internal artifacts ranked by the rate of modules with external dependencies.

| internalArtifactName | artifactModules | numberOfModulesUsingExternal | numberOfExternalArtifacts | modulesUsingExternalRate |
| --- | --- | --- | --- | --- |
| architect | 3 | 3 | 8 | 1.0 |
| cloudflare | 2 | 2 | 4 | 1.0 |
| create-react-router | 1 | 1 | 11 | 1.0 |
| data | 1 | 1 | 3 | 1.0 |
| dev | 7 | 7 | 29 | 1.0 |
| express | 1 | 1 | 6 | 1.0 |
| framework | 3 | 3 | 3 | 1.0 |
| framework-express | 3 | 3 | 3 | 1.0 |
| framework-spa | 3 | 3 | 3 | 1.0 |
| framework-vite-7 | 3 | 3 | 4 | 1.0 |
| fs-routes | 1 | 1 | 4 | 1.0 |
| integration | 3 | 3 | 16 | 1.0 |
| integration-rsc-vite-framework | 2 | 2 | 2 | 1.0 |
| integration-vite-7-template | 3 | 3 | 4 | 1.0 |
| integration-vite-8-template | 3 | 3 | 3 | 1.0 |
| integration-vite-plugin-cloudflare-template | 4 | 4 | 7 | 1.0 |
| middleware | 3 | 3 | 9 | 1.0 |
| node | 2 | 2 | 4 | 1.0 |
| perf-routes | 3 | 3 | 2 | 1.0 |
| react-router | 11 | 11 | 7 | 1.0 |
| react-router-scripts | 4 | 4 | 10 | 1.0 |
| remix-routes-option-adapter | 1 | 1 | 3 | 1.0 |
| rsc-vite | 9 | 9 | 9 | 1.0 |
| rsc-vite-7-framework | 17 | 17 | 11 | 1.0 |
| rsc-vite-framework | 16 | 16 | 7 | 1.0 |
| serve | 1 | 1 | 12 | 1.0 |
| split-route-modules | 3 | 3 | 3 | 1.0 |
| split-route-modules-spa | 3 | 3 | 5 | 1.0 |
| vite-plugin-cloudflare | 4 | 4 | 7 | 1.0 |
| integration-rsc-vite | 4 | 3 | 7 | 0.75 |

### 5.4 External Artifact Usage per Internal Module

Internal modules ranked by the number of distinct external artifacts they depend on.

| internalModuleName | internalArtifactName | numberOfExternalArtifacts | numberOfExternalTypes | totalReferenceCount |
| --- | --- | --- | --- | --- |
| vite | dev | 19 | 840 | 4818 |
| integration | integration | 15 | 665 | 19733 |
| react-router-serve | serve | 12 | 139 | 308 |
| create-react-router | create-react-router | 11 | 338 | 1393 |
| config | dev | 10 | 173 | 559 |
| rsc | dev | 10 | 227 | 716 |
| cli | dev | 9 | 113 | 309 |
| middleware | middleware | 9 | 51 | 104 |
| typegen | dev | 9 | 132 | 462 |
| rsc | integration | 8 | 175 | 1483 |
| plugins | dev | 7 | 167 | 507 |
| rsc-vite-7-framework | rsc-vite-7-framework | 7 | 15 | 22 |
| scripts | react-router-scripts | 7 | 223 | 1080 |
| __tests__ | architect | 6 | 137 | 513 |
| app | rsc-vite-framework | 6 | 77 | 169 |
| react-router-express | express | 6 | 114 | 184 |
| root | rsc-vite | 6 | 77 | 121 |
| src | rsc-vite | 6 | 46 | 84 |
| changes | react-router-scripts | 5 | 159 | 1322 |
| home | rsc-vite | 5 | 54 | 121 |
| react-router-architect | architect | 5 | 98 | 145 |
| src | integration-rsc-vite | 5 | 37 | 68 |
| utils | react-router-scripts | 5 | 118 | 268 |
| vite-plugin-cloudflare | vite-plugin-cloudflare | 5 | 25 | 29 |
| vite-plugin-cloudflare-template | integration-vite-plugin-cloudflare-template | 5 | 25 | 29 |
| _index | rsc-vite-7-framework | 4 | 15 | 22 |
| _index | rsc-vite-framework | 4 | 15 | 22 |
| about | rsc-vite | 4 | 45 | 77 |
| app | rsc-vite-7-framework | 4 | 26 | 55 |
| child | rsc-vite | 4 | 19 | 22 |
| optimistic | rsc-vite-7-framework | 4 | 19 | 30 |
| optimistic | rsc-vite-framework | 4 | 19 | 30 |
| parent-index | rsc-vite | 4 | 21 | 24 |
| posts | rsc-vite-7-framework | 4 | 35 | 80 |
| posts | rsc-vite-framework | 4 | 35 | 80 |
| react-router | react-router | 4 | 25 | 62 |
| react-router-cloudflare | cloudflare | 4 | 23 | 32 |
| react-router-dev | dev | 4 | 70 | 146 |
| react-router-fs-routes | fs-routes | 4 | 87 | 199 |
| react-router-node | node | 4 | 85 | 262 |
| reporters | integration | 4 | 82 | 236 |
| router | react-router | 4 | 275 | 2671 |
| routes | split-route-modules-spa | 4 | 16 | 79 |
| lib | react-router | 3 | 87 | 204 |
| parent | rsc-vite | 3 | 13 | 16 |
| previews | react-router-scripts | 3 | 57 | 147 |
| react-router-remix-routes-option-adapter | remix-routes-option-adapter | 3 | 32 | 45 |
| rsc | react-router | 3 | 149 | 716 |
| rsc-vite | integration-rsc-vite | 3 | 9 | 13 |
| rsc-vite | rsc-vite | 3 | 9 | 13 |
| sessions | architect | 3 | 35 | 46 |
| src | data | 3 | 9 | 15 |
| ssr | react-router | 3 | 210 | 929 |
| client-loader | rsc-vite-7-framework | 2 | 6 | 10 |
| client-loader | rsc-vite-framework | 2 | 6 | 10 |
| client-loader-hydrate | rsc-vite-7-framework | 2 | 6 | 10 |
| client-loader-hydrate | rsc-vite-framework | 2 | 6 | 10 |
| dom | react-router | 2 | 91 | 189 |
| fixture.server-component | rsc-vite-7-framework | 2 | 10 | 13 |
| fixture.server-component | rsc-vite-framework | 2 | 10 | 13 |
| framework-vite-7 | framework-vite-7 | 2 | 5 | 7 |
| hello | rsc-vite-7-framework | 2 | 4 | 6 |
| hello | rsc-vite-framework | 2 | 4 | 6 |
| mdx-glob.$post | rsc-vite-7-framework | 2 | 6 | 6 |
| mdx-glob.$post | rsc-vite-framework | 2 | 6 | 6 |
| mdx-glob._index | rsc-vite-7-framework | 2 | 8 | 11 |
| mdx-glob._index | rsc-vite-framework | 2 | 8 | 11 |
| routes | integration-rsc-vite-framework | 2 | 5 | 7 |
| routes | integration-vite-7-template | 2 | 5 | 7 |
| routes | integration-vite-8-template | 2 | 5 | 7 |
| routes | integration-vite-plugin-cloudflare-template | 2 | 5 | 7 |
| routes | framework-express | 2 | 5 | 7 |
| routes | framework-spa | 2 | 5 | 7 |
| routes | framework-vite-7 | 2 | 5 | 8 |
| routes | framework | 2 | 5 | 8 |
| routes | middleware | 2 | 15 | 62 |
| routes | split-route-modules | 2 | 8 | 37 |
| routes | vite-plugin-cloudflare | 2 | 6 | 18 |
| server-loader | rsc-vite-7-framework | 2 | 6 | 10 |
| server-loader | rsc-vite-framework | 2 | 6 | 10 |
| server-runtime | react-router | 2 | 201 | 872 |
| sessions | react-router | 2 | 30 | 41 |
| vite-7-template | integration-vite-7-template | 2 | 5 | 7 |
| world | rsc-vite-7-framework | 2 | 4 | 6 |
| world | rsc-vite-framework | 2 | 4 | 6 |
| app | integration-rsc-vite-framework | 1 | 8 | 12 |
| app | integration-vite-7-template | 1 | 8 | 12 |
| app | integration-vite-8-template | 1 | 8 | 12 |
| app | integration-vite-plugin-cloudflare-template | 1 | 8 | 12 |
| app | framework-express | 1 | 9 | 13 |
| app | framework-spa | 1 | 10 | 15 |
| app | framework-vite-7 | 1 | 11 | 19 |
| app | framework | 1 | 11 | 19 |
| app | middleware | 1 | 4 | 16 |
| app | perf-routes | 1 | 7 | 10 |
| app | split-route-modules-spa | 1 | 10 | 15 |
| app | split-route-modules | 1 | 9 | 13 |
| app | vite-plugin-cloudflare | 1 | 8 | 12 |
| client-loader-without-server-loader | rsc-vite-7-framework | 1 | 3 | 6 |
| client-loader-without-server-loader | rsc-vite-framework | 1 | 3 | 6 |
| fixture.client-component | rsc-vite-7-framework | 1 | 3 | 6 |
| fixture.client-component | rsc-vite-framework | 1 | 3 | 6 |
| framework | framework | 1 | 4 | 5 |
| framework-express | framework-express | 1 | 4 | 5 |
| framework-spa | framework-spa | 1 | 4 | 5 |
| html-stream | react-router | 1 | 81 | 216 |
| mdx | rsc-vite-7-framework | 1 | 1 | 2 |
| mdx | rsc-vite-framework | 1 | 1 | 2 |
| performance | perf-routes | 1 | 4 | 5 |
| routes | integration-rsc-vite | 1 | 11 | 17 |
| routes | perf-routes | 1 | 1 | 2 |
| routes | rsc-vite-7-framework | 1 | 3 | 10 |
| routes | rsc-vite-framework | 1 | 3 | 10 |
| routes | rsc-vite | 1 | 1 | 2 |
| sessions | cloudflare | 1 | 21 | 33 |
| sessions | node | 1 | 24 | 36 |
| split-route-modules | split-route-modules | 1 | 4 | 5 |
| split-route-modules-spa | split-route-modules-spa | 1 | 4 | 5 |
| turbo-stream-v2 | react-router | 1 | 161 | 695 |
| types | react-router | 1 | 42 | 358 |
| vite-8-template | integration-vite-8-template | 1 | 4 | 5 |
| workers | integration-vite-plugin-cloudflare-template | 1 | 2 | 2 |
| workers | vite-plugin-cloudflare | 1 | 2 | 2 |

### 5.5 SCIP Charts


![Scip_Top_external_artifacts_by_symbols_above_threshold](./Scip_Top_external_artifacts_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_by_symbols_others_drilldown](./Scip_Top_external_artifacts_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_by_modules_above_threshold](./Scip_Top_external_artifacts_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_by_modules_others_drilldown](./Scip_Top_external_artifacts_by_modules_others_drilldown.svg)

![Scip_Most_spread_artifacts_by_symbols_above_threshold](./Scip_Most_spread_artifacts_by_symbols_above_threshold.svg)

![Scip_Most_spread_artifacts_by_modules_above_threshold](./Scip_Most_spread_artifacts_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_symbols_above_threshold](./Scip_Top_external_artifacts_excluding_tests_by_symbols_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_symbols_others_drilldown](./Scip_Top_external_artifacts_excluding_tests_by_symbols_others_drilldown.svg)

![Scip_Top_external_artifacts_excluding_tests_by_modules_above_threshold](./Scip_Top_external_artifacts_excluding_tests_by_modules_above_threshold.svg)

![Scip_Top_external_artifacts_excluding_tests_by_modules_others_drilldown](./Scip_Top_external_artifacts_excluding_tests_by_modules_others_drilldown.svg)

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
