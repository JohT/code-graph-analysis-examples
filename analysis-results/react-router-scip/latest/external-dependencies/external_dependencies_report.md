---
title: "External Dependencies Report"
generated: "2026-12-05"
model_version: "v6.0.2"
dataset: "react-router-scip-8.5.3"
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
| @types/react | 70 | 128 | 484 | 950 | ["app","routes","src","lib","dom","ssr","router","rsc","_index"] | [] | ["name","content","charSet","meta","html","head","body","lang","h1"] |
| typescript | 68 | 842 | 9095 | 17765 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["ObjectConstructor#keys()","String","String#startsWith()","StringConstructor#raw()","JSON","Array#forEach()","JSON#parse()","Object","String#trim()"] |
| @types/node | 43 | 333 | 2238 | 5596 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["Buffer#toString()","status","stderr","\"node:path\"","path","PlatformPath","PlatformPath#join()","PlatformPath#relative()","\"node:url\""] |
| vite | 37 | 93 | 394 | 674 | ["integration","rsc-vite","vite-7-template","vite-8-template","vite-plugin-cloudflare-template","config","typegen","vite","plugins"] | [] | ["index.d.ts","normalizePath","preview","build","local","resolvedUrls","httpServer","defineConfig","plugins"] |
| @remix-run/react-router | 10 | 11 | 22 | 33 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["createBanner","build.utils.ts"] |
| tsdown | 10 | 11 | 110 | 123 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["outDir","format","fixedExtension","entry","dts","clean","banner","index.d.mts","defineConfig"] |
| @types/react-dom | 8 | 17 | 26 | 36 | ["src","lib","ssr","router","rsc","app"] | [] | ["hydrateRoot","client.d.ts","server.edge.d.ts","\"react\"","ReactFormState","createRoot","Root#render()","renderToReadableStream"] |
| esbuild | 8 | 26 | 30 | 68 | ["integration","rsc","config","vite","plugins","home","root"] | [] | ["URL","jsxDev","jsx"] |
| picocolors | 7 | 22 | 94 | 183 | ["create-react-router","cli","config","typegen","vite","plugins","rsc"] | [] | ["yellowBright","yellow","whiteBright","white","underline","reset","redBright","red","isColorSupported"] |
| @vitejs/plugin-rsc | 6 | 12 | 48 | 78 | ["src","rsc-vite","rsc-vite-7-framework","app"] | [] | ["setServerCallback","encodeReply","createTemporaryReferenceSet","createFromReadableStream","browser.d.ts","ssr.d.ts","renderToReadableStream","decodeReply","decodeFormState"] |
| @types/semver | 5 | 12 | 15 | 32 | ["integration","create-react-router","cli","scripts","changes"] | [] | ["index.d.ts","version","major","ReleaseType"] |
| pathe | 5 | 32 | 43 | 115 | ["integration","config","typegen","vite","rsc"] | [] | ["index.d.mts","_default","utils.d.mts","join"] |
| @octokit/openapi-types | 4 | 4 | 9 | 17 | ["scripts","changes","previews","utils"] | [] | ["schemas.typeLiteral32:\"diff-entry\".typeLiteral5:status","schemas.typeLiteral32:\"diff-entry\".typeLiteral5:filename","schemas.typeLiteral32:\"pull-request\".typeLiteral57:html_url","schemas.typeLiteral32:\"pull-request\".typeLiteral57:number","schemas.typeLiteral32:\"pull-request-simple\".typeLiteral38:html_url","schemas.typeLiteral32:\"pull-request-simple\".typeLiteral38:number","schemas.typeLiteral32:\"issue-comment\".typeLiteral18:id","schemas.typeLiteral32:\"issue-comment\".typeLiteral18:body","schemas.typeLiteral32:release.typeLiteral33:html_url"] |
| rollup | 4 | 15 | 41 | 68 | ["integration","vite","plugins","rsc"] | [] | ["AbortSignal","modules","imports","fileName","type","isEntry","PluginContext","name","output"] |
| vite-tsconfig-paths | 4 | 4 | 8 | 12 | ["vite-7-template","vite-plugin-cloudflare-template","framework-vite-7","vite-plugin-cloudflare"] | [] | ["tsconfigPaths","index.d.mts"] |
| @playwright/test | 3 | 112 | 112 | 123 | ["integration","reporters","rsc"] | [] | ["index.d.ts","reporter.d.ts"] |
| @remix-run/node-fetch-server | 3 | 8 | 13 | 16 | ["vite","react-router-node","react-router-serve"] | [] | ["sendResponse","index.d.ts","createRequest","createRequestListener","ClientAddress"] |
| @types/babel__generator | 3 | 11 | 19 | 26 | ["typegen","vite","rsc"] | [] | ["code","generate","index.d.ts","GeneratorResult","GeneratorOptions","map","sourceMaps","sourceFileName"] |
| @types/express | 3 | 7 | 28 | 84 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response","Request","NextFunction","e","index.d.ts","static","RequestHandler"] |
| @types/express-serve-static-core | 3 | 4 | 20 | 47 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response#status()","Response#append()","protocol","originalUrl","method","hostname","Request#get()","app","Application#enabled()"] |
| pkg-types | 3 | 7 | 21 | 23 | ["cli","config","vite"] | [] | ["readPackageJSON","index.d.mts","dependencies","PackageJson","updatePackage","sortPackage"] |
| playwright | 3 | 114 | 1094 | 9301 | ["integration","reporters","rsc"] | [] | ["GenericAssertions#toBe()","GenericAssertions#toBeFalsy()","GenericAssertions#toEqual()","describe","expect","test","TestType#beforeAll()","TestType#afterAll()","page"] |
| @babel/types | 2 | 16 | 1073 | 1826 | ["typegen","vite"] | [] | ["optional","index.d.ts","type","argument","value","key","properties","name","elements"] |
| @cloudflare/vite-plugin | 2 | 2 | 4 | 6 | ["vite-plugin-cloudflare-template","vite-plugin-cloudflare"] | [] | ["cloudflare","index.d.mts"] |
| @types/aws-lambda | 2 | 7 | 32 | 67 | ["__tests__","react-router-architect"] | [] | ["statusCode","isBase64Encoded","headers","cookies","body","APIGatewayProxyStructuredResultV2","requestContext","APIGatewayProxyEventV2","http.typeLiteral62:method"] |
| @types/babel__core | 2 | 5 | 10 | 13 | ["cli","vite"] | [] | ["index.d.ts","transformSync","code","transformAsync","map"] |
| @types/compression | 2 | 2 | 6 | 15 | ["react-router-serve","middleware"] | [] | ["compression","index.d.ts"] |
| @types/lodash | 2 | 9 | 21 | 24 | ["config","vite"] | [] | ["pick.d.ts","LoDashStatic#pick()","LoDashStatic#isEqual()","LoDashStatic#omit()","LoDashStatic#cloneDeep()","omit.d.ts","isEqual.d.ts","cloneDeep.d.ts","LoDashStatic#kebabCase()"] |
| @types/morgan | 2 | 2 | 6 | 15 | ["react-router-serve","middleware"] | [] | ["morgan","index.d.ts"] |
| @vitejs/plugin-react | 2 | 2 | 6 | 10 | ["rsc-vite"] | [] | ["viteReact","index.d.mts"] |
| cookie-es | 2 | 10 | 26 | 35 | ["react-router","server-runtime"] | [] | ["CookieSerializeOptions","CookieParseOptions","splitSetCookieString","index.d.mts","serialize","parse","maxAge","expires"] |
| dedent | 2 | 23 | 43 | 145 | ["integration","typegen"] | [] | ["dedent.d.mts","dedent"] |
| es-module-lexer | 2 | 5 | 12 | 20 | ["vite","rsc"] | [] | ["parse","init","n","lexer.d.ts"] |
| get-port | 2 | 28 | 56 | 111 | ["integration","rsc"] | [] | ["getPort","index.d.ts"] |
| playwright-core | 2 | 88 | 631 | 3378 | ["integration","rsc"] | [] | ["Response#json()","Page#reload()","Page#locator()","Page#goto()","Response#status()","Page#on()","Page#getByRole()","Page","Page#goBack()"] |
| prettier | 2 | 3 | 5 | 10 | ["cli","scripts"] | [] | ["index.d.ts","format"] |
| remix-utils | 2 | 4 | 6 | 6 | ["optimistic"] | [] | ["useHydrated","use-hydrated.d.ts"] |
| @architect/functions | 1 | 2 | 8 | 12 | ["sessions"] | [] | ["ArcTable","tables.d.ts","index.d.ts","ArcTable#put()","ArcTable#get()","ArcTable#delete()","tables"] |
| @babel/parser | 1 | 9 | 11 | 13 | ["vite"] | [] | ["ParseResult","parse","babel-parser.d.ts"] |
| @cloudflare/workers-types | 1 | 2 | 3 | 3 | ["react-router-cloudflare"] | [] | ["CacheStorage","index.ts"] |
| @mdx-js/rollup | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["rollup","index.d.ts"] |
| @octokit/request | 1 | 12 | 13 | 15 | ["utils"] | [] | ["request","index.d.ts"] |
| @octokit/types | 1 | 6 | 6 | 9 | ["utils"] | [] | ["data"] |
| @remix-run/route-pattern | 1 | 7 | 16 | 21 | ["router"] | [] | ["Match","descending","createMultiMatcher","MultiMatcher","specificity.d.ts","match.d.ts","MultiMatcher#typeLiteral16:add()","typeLiteral148:data","MultiMatcher#typeLiteral16:matchAll()"] |
| @types/babel__traverse | 1 | 12 | 65 | 172 | ["vite"] | [] | ["NodePath","node","parentPath","parentKey","NodePath#isVariableDeclarator()","NodePath#isPattern()","NodePath#isImportDeclaration()","NodePath#isExportNamedDeclaration()","NodePath#get()"] |
| @types/cross-spawn | 1 | 1 | 2 | 5 | ["rsc"] | [] | ["sync","index.d.ts"] |
| @types/gunzip-maybe | 1 | 1 | 2 | 4 | ["create-react-router"] | [] | ["gunzip","index.d.ts"] |
| @types/jest | 1 | 2 | 20 | 140 | ["__tests__"] | [] | ["restoreAllMocks","fn","MockedFunction","Matchers#toMatchInlineSnapshot()","Matchers#toMatch()","Matchers#toHaveProperty()","Matchers#toEqual()","Matchers#toBe()","each"] |
| @types/jsesc | 1 | 2 | 5 | 7 | ["vite"] | [] | ["jsesc","index.d.ts"] |
| @types/lambda-tester | 1 | 1 | 5 | 31 | ["__tests__"] | [] | ["LambdaTester#expectResolve()","LambdaTester#event()","lambdaTester","index.d.ts"] |
| @types/prompts | 1 | 1 | 3 | 9 | ["changes"] | [] | ["index.d.ts","prompts"] |
| @types/send | 1 | 1 | 1 | 1 | ["react-router-serve"] | [] | ["root"] |
| @types/source-map-support | 1 | 1 | 2 | 4 | ["react-router-serve"] | [] | ["install","index.d.ts"] |
| @types/tar-fs | 1 | 1 | 3 | 15 | ["create-react-router"] | [] | ["extract","name","index.d.ts"] |
| babel-dead-code-elimination | 1 | 2 | 5 | 5 | ["vite"] | [] | ["export_default","export_default$1","index.d.ts"] |
| chokidar | 1 | 2 | 10 | 12 | ["config"] | [] | ["_default.typeLiteral292:watch","_default","FSWatcher#unwatch()","FSWatcher#close()","FSWatcher#add()","FSWatcher","EmitArgs","index.d.ts"] |
| exit-hook | 1 | 2 | 3 | 3 | ["cli"] | [] | ["exitHook","index.d.ts"] |
| fast-glob | 1 | 1 | 4 | 9 | ["scripts"] | [] | ["sync","FastGlob","index.d.ts"] |
| log-update | 1 | 1 | 3 | 3 | ["create-react-router"] | [] | ["createLogUpdate","LogUpdateMethods#typeLiteral86:clear()","index.d.ts"] |
| p-map | 1 | 1 | 2 | 2 | ["plugins"] | [] | ["pMap","index.d.ts"] |
| remark-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkFrontmatter","index.d.ts"] |
| remark-mdx-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkMdxFrontmatter","remark-mdx-frontmatter.d.ts"] |
| sisteransi | 1 | 15 | 56 | 66 | ["create-react-router"] | [] | ["line","erase","to","hide","cursor","sisteransi.d.ts","beep","save","restore"] |
| sort-package-json | 1 | 2 | 3 | 3 | ["create-react-router"] | [] | ["sortPackageJsonDefault","index.d.ts"] |
| strip-ansi | 1 | 1 | 2 | 5 | ["integration"] | [] | ["stripAnsi","index.d.ts"] |
| tinyglobby | 1 | 2 | 3 | 3 | ["vite"] | [] | ["escapePath","index.d.mts"] |
| typedoc | 1 | 1 | 50 | 183 | ["scripts"] | [] | ["text","kind","flags","ReferenceReflection","ProjectReflection","tag","DeclarationReflection","summary","schema.d.ts"] |
| valibot | 1 | 2 | 4 | 27 | ["config"] | [] | ["index.d.mts","Prettify:typeLiteral49:root","Prettify:typeLiteral49:nested"] |

#### 5.1.1 Most Used External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types/react | 70 | 128 | 484 | 950 | ["app","routes","src","lib","dom","ssr","router","rsc","_index"] | [] | ["name","content","charSet","meta","html","head","body","lang","h1"] |
| typescript | 67 | 841 | 9050 | 17660 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","react-router-architect","sessions","react-router-cloudflare"] | [] | ["ObjectConstructor#keys()","String","String#startsWith()","StringConstructor#raw()","JSON","Array#forEach()","JSON#parse()","Object","String#trim()"] |
| @types/node | 42 | 332 | 2205 | 5503 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","react-router-architect","sessions","cli"] | [] | ["Buffer#toString()","status","stderr","\"node:path\"","path","PlatformPath","PlatformPath#join()","PlatformPath#relative()","\"node:url\""] |
| vite | 37 | 93 | 394 | 674 | ["integration","rsc-vite","vite-7-template","vite-8-template","vite-plugin-cloudflare-template","config","typegen","vite","plugins"] | [] | ["index.d.ts","normalizePath","preview","build","local","resolvedUrls","httpServer","defineConfig","plugins"] |
| @remix-run/react-router | 10 | 11 | 22 | 33 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["createBanner","build.utils.ts"] |
| tsdown | 10 | 11 | 110 | 123 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["outDir","format","fixedExtension","entry","dts","clean","banner","index.d.mts","defineConfig"] |
| @types/react-dom | 8 | 17 | 26 | 36 | ["src","lib","ssr","router","rsc","app"] | [] | ["hydrateRoot","client.d.ts","server.edge.d.ts","\"react\"","ReactFormState","createRoot","Root#render()","renderToReadableStream"] |
| esbuild | 8 | 26 | 30 | 68 | ["integration","rsc","config","vite","plugins","home","root"] | [] | ["URL","jsxDev","jsx"] |
| picocolors | 7 | 22 | 94 | 183 | ["create-react-router","cli","config","typegen","vite","plugins","rsc"] | [] | ["yellowBright","yellow","whiteBright","white","underline","reset","redBright","red","isColorSupported"] |
| @vitejs/plugin-rsc | 6 | 12 | 48 | 78 | ["src","rsc-vite","rsc-vite-7-framework","app"] | [] | ["setServerCallback","encodeReply","createTemporaryReferenceSet","createFromReadableStream","browser.d.ts","ssr.d.ts","renderToReadableStream","decodeReply","decodeFormState"] |
| @types/semver | 5 | 12 | 15 | 32 | ["integration","create-react-router","cli","scripts","changes"] | [] | ["index.d.ts","version","major","ReleaseType"] |
| pathe | 5 | 32 | 43 | 115 | ["integration","config","typegen","vite","rsc"] | [] | ["index.d.mts","_default","utils.d.mts","join"] |
| @octokit/openapi-types | 4 | 4 | 9 | 17 | ["scripts","changes","previews","utils"] | [] | ["schemas.typeLiteral32:\"diff-entry\".typeLiteral5:status","schemas.typeLiteral32:\"diff-entry\".typeLiteral5:filename","schemas.typeLiteral32:\"pull-request\".typeLiteral57:html_url","schemas.typeLiteral32:\"pull-request\".typeLiteral57:number","schemas.typeLiteral32:\"pull-request-simple\".typeLiteral38:html_url","schemas.typeLiteral32:\"pull-request-simple\".typeLiteral38:number","schemas.typeLiteral32:\"issue-comment\".typeLiteral18:id","schemas.typeLiteral32:\"issue-comment\".typeLiteral18:body","schemas.typeLiteral32:release.typeLiteral33:html_url"] |
| rollup | 4 | 15 | 41 | 68 | ["integration","vite","plugins","rsc"] | [] | ["AbortSignal","modules","imports","fileName","type","isEntry","PluginContext","name","output"] |
| vite-tsconfig-paths | 4 | 4 | 8 | 12 | ["vite-7-template","vite-plugin-cloudflare-template","framework-vite-7","vite-plugin-cloudflare"] | [] | ["tsconfigPaths","index.d.mts"] |
| @playwright/test | 3 | 112 | 112 | 123 | ["integration","reporters","rsc"] | [] | ["index.d.ts","reporter.d.ts"] |
| @remix-run/node-fetch-server | 3 | 8 | 13 | 16 | ["vite","react-router-node","react-router-serve"] | [] | ["sendResponse","index.d.ts","createRequest","createRequestListener","ClientAddress"] |
| @types/babel__generator | 3 | 11 | 19 | 26 | ["typegen","vite","rsc"] | [] | ["code","generate","index.d.ts","GeneratorResult","GeneratorOptions","map","sourceMaps","sourceFileName"] |
| @types/express | 3 | 7 | 28 | 84 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response","Request","NextFunction","e","index.d.ts","static","RequestHandler"] |
| @types/express-serve-static-core | 3 | 4 | 20 | 47 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response#status()","Response#append()","protocol","originalUrl","method","hostname","Request#get()","app","Application#enabled()"] |
| pkg-types | 3 | 7 | 21 | 23 | ["cli","config","vite"] | [] | ["readPackageJSON","index.d.mts","dependencies","PackageJson","updatePackage","sortPackage"] |
| playwright | 3 | 114 | 1094 | 9301 | ["integration","reporters","rsc"] | [] | ["GenericAssertions#toBe()","GenericAssertions#toBeFalsy()","GenericAssertions#toEqual()","describe","expect","test","TestType#beforeAll()","TestType#afterAll()","page"] |
| @babel/types | 2 | 16 | 1073 | 1826 | ["typegen","vite"] | [] | ["optional","index.d.ts","type","argument","value","key","properties","name","elements"] |
| @cloudflare/vite-plugin | 2 | 2 | 4 | 6 | ["vite-plugin-cloudflare-template","vite-plugin-cloudflare"] | [] | ["cloudflare","index.d.mts"] |
| @types/babel__core | 2 | 5 | 10 | 13 | ["cli","vite"] | [] | ["index.d.ts","transformSync","code","transformAsync","map"] |
| @types/compression | 2 | 2 | 6 | 15 | ["react-router-serve","middleware"] | [] | ["compression","index.d.ts"] |
| @types/lodash | 2 | 9 | 21 | 24 | ["config","vite"] | [] | ["pick.d.ts","LoDashStatic#pick()","LoDashStatic#isEqual()","LoDashStatic#omit()","LoDashStatic#cloneDeep()","omit.d.ts","isEqual.d.ts","cloneDeep.d.ts","LoDashStatic#kebabCase()"] |
| @types/morgan | 2 | 2 | 6 | 15 | ["react-router-serve","middleware"] | [] | ["morgan","index.d.ts"] |
| @vitejs/plugin-react | 2 | 2 | 6 | 10 | ["rsc-vite"] | [] | ["viteReact","index.d.mts"] |
| cookie-es | 2 | 10 | 26 | 35 | ["react-router","server-runtime"] | [] | ["CookieSerializeOptions","CookieParseOptions","splitSetCookieString","index.d.mts","serialize","parse","maxAge","expires"] |
| dedent | 2 | 23 | 43 | 145 | ["integration","typegen"] | [] | ["dedent.d.mts","dedent"] |
| es-module-lexer | 2 | 5 | 12 | 20 | ["vite","rsc"] | [] | ["parse","init","n","lexer.d.ts"] |
| get-port | 2 | 28 | 56 | 111 | ["integration","rsc"] | [] | ["getPort","index.d.ts"] |
| playwright-core | 2 | 88 | 631 | 3378 | ["integration","rsc"] | [] | ["Response#json()","Page#reload()","Page#locator()","Page#goto()","Response#status()","Page#on()","Page#getByRole()","Page","Page#goBack()"] |
| prettier | 2 | 3 | 5 | 10 | ["cli","scripts"] | [] | ["index.d.ts","format"] |
| remix-utils | 2 | 4 | 6 | 6 | ["optimistic"] | [] | ["useHydrated","use-hydrated.d.ts"] |
| @architect/functions | 1 | 2 | 8 | 12 | ["sessions"] | [] | ["ArcTable","tables.d.ts","index.d.ts","ArcTable#put()","ArcTable#get()","ArcTable#delete()","tables"] |
| @babel/parser | 1 | 9 | 11 | 13 | ["vite"] | [] | ["ParseResult","parse","babel-parser.d.ts"] |
| @cloudflare/workers-types | 1 | 2 | 3 | 3 | ["react-router-cloudflare"] | [] | ["CacheStorage","index.ts"] |
| @mdx-js/rollup | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["rollup","index.d.ts"] |
| @octokit/request | 1 | 12 | 13 | 15 | ["utils"] | [] | ["request","index.d.ts"] |
| @octokit/types | 1 | 6 | 6 | 9 | ["utils"] | [] | ["data"] |
| @remix-run/route-pattern | 1 | 7 | 16 | 21 | ["router"] | [] | ["Match","descending","createMultiMatcher","MultiMatcher","specificity.d.ts","match.d.ts","MultiMatcher#typeLiteral16:add()","typeLiteral148:data","MultiMatcher#typeLiteral16:matchAll()"] |
| @types/aws-lambda | 1 | 6 | 20 | 25 | ["react-router-architect"] | [] | ["domainName","http","http.typeLiteral62:method","APIGatewayProxyEventV2","body","cookies","headers","isBase64Encoded","rawPath"] |
| @types/babel__traverse | 1 | 12 | 65 | 172 | ["vite"] | [] | ["NodePath","node","parentPath","parentKey","NodePath#isVariableDeclarator()","NodePath#isPattern()","NodePath#isImportDeclaration()","NodePath#isExportNamedDeclaration()","NodePath#get()"] |
| @types/cross-spawn | 1 | 1 | 2 | 5 | ["rsc"] | [] | ["sync","index.d.ts"] |
| @types/gunzip-maybe | 1 | 1 | 2 | 4 | ["create-react-router"] | [] | ["gunzip","index.d.ts"] |
| @types/jsesc | 1 | 2 | 5 | 7 | ["vite"] | [] | ["jsesc","index.d.ts"] |
| @types/prompts | 1 | 1 | 3 | 9 | ["changes"] | [] | ["index.d.ts","prompts"] |
| @types/send | 1 | 1 | 1 | 1 | ["react-router-serve"] | [] | ["root"] |
| @types/source-map-support | 1 | 1 | 2 | 4 | ["react-router-serve"] | [] | ["install","index.d.ts"] |
| @types/tar-fs | 1 | 1 | 3 | 15 | ["create-react-router"] | [] | ["extract","name","index.d.ts"] |
| babel-dead-code-elimination | 1 | 2 | 5 | 5 | ["vite"] | [] | ["export_default","export_default$1","index.d.ts"] |
| chokidar | 1 | 2 | 10 | 12 | ["config"] | [] | ["_default.typeLiteral292:watch","_default","FSWatcher#unwatch()","FSWatcher#close()","FSWatcher#add()","FSWatcher","EmitArgs","index.d.ts"] |
| exit-hook | 1 | 2 | 3 | 3 | ["cli"] | [] | ["exitHook","index.d.ts"] |
| fast-glob | 1 | 1 | 4 | 9 | ["scripts"] | [] | ["sync","FastGlob","index.d.ts"] |
| log-update | 1 | 1 | 3 | 3 | ["create-react-router"] | [] | ["createLogUpdate","LogUpdateMethods#typeLiteral86:clear()","index.d.ts"] |
| p-map | 1 | 1 | 2 | 2 | ["plugins"] | [] | ["pMap","index.d.ts"] |
| remark-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkFrontmatter","index.d.ts"] |
| remark-mdx-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkMdxFrontmatter","remark-mdx-frontmatter.d.ts"] |
| sisteransi | 1 | 15 | 56 | 66 | ["create-react-router"] | [] | ["line","erase","to","hide","cursor","sisteransi.d.ts","beep","save","restore"] |
| sort-package-json | 1 | 2 | 3 | 3 | ["create-react-router"] | [] | ["sortPackageJsonDefault","index.d.ts"] |
| strip-ansi | 1 | 1 | 2 | 5 | ["integration"] | [] | ["stripAnsi","index.d.ts"] |
| tinyglobby | 1 | 2 | 3 | 3 | ["vite"] | [] | ["escapePath","index.d.mts"] |
| typedoc | 1 | 1 | 50 | 183 | ["scripts"] | [] | ["text","kind","flags","ReferenceReflection","ProjectReflection","tag","DeclarationReflection","summary","schema.d.ts"] |
| valibot | 1 | 2 | 4 | 27 | ["config"] | [] | ["index.d.mts","Prettify:typeLiteral49:root","Prettify:typeLiteral49:nested"] |

#### 5.1.2 Most Used External Artifacts - Normalized Names

Groups by `packageId` (slashes replaced with dots) instead of `module`. Resolves ambiguous single-segment names such as `core` → `reactor.core`.

| externalArtifactName | numberOfInternalCallerModules | numberOfInternalCallerSymbols | numberOfSymbolCalls | totalReferenceCount | allInternalModules | allInternalSymbols | tenExternalTypeNames |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types.react | 70 | 128 | 484 | 950 | ["app","routes","src","lib","dom","ssr","router","rsc","_index"] | [] | ["name","content","charSet","meta","html","head","body","lang","h1"] |
| typescript | 68 | 842 | 9095 | 17765 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["ObjectConstructor#keys()","String","String#startsWith()","StringConstructor#raw()","JSON","Array#forEach()","JSON#parse()","Object","String#trim()"] |
| @types.node | 43 | 333 | 2238 | 5596 | ["integration","src","vite-plugin-cloudflare-template","reporters","rsc","create-react-router","__tests__","react-router-architect","sessions"] | [] | ["Buffer#toString()","status","stderr","\"node:path\"","path","PlatformPath","PlatformPath#join()","PlatformPath#relative()","\"node:url\""] |
| vite | 37 | 93 | 394 | 674 | ["integration","rsc-vite","vite-7-template","vite-8-template","vite-plugin-cloudflare-template","config","typegen","vite","plugins"] | [] | ["index.d.ts","normalizePath","preview","build","local","resolvedUrls","httpServer","defineConfig","plugins"] |
| @remix-run.react-router | 10 | 11 | 22 | 33 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["createBanner","build.utils.ts"] |
| tsdown | 10 | 11 | 110 | 123 | ["create-react-router","react-router-architect","react-router-cloudflare","react-router-dev","react-router-express","react-router-fs-routes","react-router-node","react-router-remix-routes-option-adapter","react-router-serve"] | [] | ["outDir","format","fixedExtension","entry","dts","clean","banner","index.d.mts","defineConfig"] |
| @types.react-dom | 8 | 17 | 26 | 36 | ["src","lib","ssr","router","rsc","app"] | [] | ["hydrateRoot","client.d.ts","server.edge.d.ts","\"react\"","ReactFormState","createRoot","Root#render()","renderToReadableStream"] |
| esbuild | 8 | 26 | 30 | 68 | ["integration","rsc","config","vite","plugins","home","root"] | [] | ["URL","jsxDev","jsx"] |
| picocolors | 7 | 22 | 94 | 183 | ["create-react-router","cli","config","typegen","vite","plugins","rsc"] | [] | ["yellowBright","yellow","whiteBright","white","underline","reset","redBright","red","isColorSupported"] |
| @vitejs.plugin-rsc | 6 | 12 | 48 | 78 | ["src","rsc-vite","rsc-vite-7-framework","app"] | [] | ["setServerCallback","encodeReply","createTemporaryReferenceSet","createFromReadableStream","browser.d.ts","ssr.d.ts","renderToReadableStream","decodeReply","decodeFormState"] |
| @types.semver | 5 | 12 | 15 | 32 | ["integration","create-react-router","cli","scripts","changes"] | [] | ["index.d.ts","version","major","ReleaseType"] |
| pathe | 5 | 32 | 43 | 115 | ["integration","config","typegen","vite","rsc"] | [] | ["index.d.mts","_default","utils.d.mts","join"] |
| @octokit.openapi-types | 4 | 4 | 9 | 17 | ["scripts","changes","previews","utils"] | [] | ["schemas.typeLiteral32:\"diff-entry\".typeLiteral5:status","schemas.typeLiteral32:\"diff-entry\".typeLiteral5:filename","schemas.typeLiteral32:\"pull-request\".typeLiteral57:html_url","schemas.typeLiteral32:\"pull-request\".typeLiteral57:number","schemas.typeLiteral32:\"pull-request-simple\".typeLiteral38:html_url","schemas.typeLiteral32:\"pull-request-simple\".typeLiteral38:number","schemas.typeLiteral32:\"issue-comment\".typeLiteral18:id","schemas.typeLiteral32:\"issue-comment\".typeLiteral18:body","schemas.typeLiteral32:release.typeLiteral33:html_url"] |
| rollup | 4 | 15 | 41 | 68 | ["integration","vite","plugins","rsc"] | [] | ["AbortSignal","modules","imports","fileName","type","isEntry","PluginContext","name","output"] |
| vite-tsconfig-paths | 4 | 4 | 8 | 12 | ["vite-7-template","vite-plugin-cloudflare-template","framework-vite-7","vite-plugin-cloudflare"] | [] | ["tsconfigPaths","index.d.mts"] |
| @playwright.test | 3 | 112 | 112 | 123 | ["integration","reporters","rsc"] | [] | ["index.d.ts","reporter.d.ts"] |
| @remix-run.node-fetch-server | 3 | 8 | 13 | 16 | ["vite","react-router-node","react-router-serve"] | [] | ["sendResponse","index.d.ts","createRequest","createRequestListener","ClientAddress"] |
| @types.babel__generator | 3 | 11 | 19 | 26 | ["typegen","vite","rsc"] | [] | ["code","generate","index.d.ts","GeneratorResult","GeneratorOptions","map","sourceMaps","sourceFileName"] |
| @types.express | 3 | 7 | 28 | 84 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response","Request","NextFunction","e","index.d.ts","static","RequestHandler"] |
| @types.express-serve-static-core | 3 | 4 | 20 | 47 | ["react-router-express","react-router-serve","middleware"] | [] | ["Response#status()","Response#append()","protocol","originalUrl","method","hostname","Request#get()","app","Application#enabled()"] |
| pkg-types | 3 | 7 | 21 | 23 | ["cli","config","vite"] | [] | ["readPackageJSON","index.d.mts","dependencies","PackageJson","updatePackage","sortPackage"] |
| playwright | 3 | 114 | 1094 | 9301 | ["integration","reporters","rsc"] | [] | ["GenericAssertions#toBe()","GenericAssertions#toBeFalsy()","GenericAssertions#toEqual()","describe","expect","test","TestType#beforeAll()","TestType#afterAll()","page"] |
| @babel.types | 2 | 16 | 1073 | 1826 | ["typegen","vite"] | [] | ["optional","index.d.ts","type","argument","value","key","properties","name","elements"] |
| @cloudflare.vite-plugin | 2 | 2 | 4 | 6 | ["vite-plugin-cloudflare-template","vite-plugin-cloudflare"] | [] | ["cloudflare","index.d.mts"] |
| @types.aws-lambda | 2 | 7 | 32 | 67 | ["__tests__","react-router-architect"] | [] | ["statusCode","isBase64Encoded","headers","cookies","body","APIGatewayProxyStructuredResultV2","requestContext","APIGatewayProxyEventV2","http.typeLiteral62:method"] |
| @types.babel__core | 2 | 5 | 10 | 13 | ["cli","vite"] | [] | ["index.d.ts","transformSync","code","transformAsync","map"] |
| @types.compression | 2 | 2 | 6 | 15 | ["react-router-serve","middleware"] | [] | ["compression","index.d.ts"] |
| @types.lodash | 2 | 9 | 21 | 24 | ["config","vite"] | [] | ["pick.d.ts","LoDashStatic#pick()","LoDashStatic#isEqual()","LoDashStatic#omit()","LoDashStatic#cloneDeep()","omit.d.ts","isEqual.d.ts","cloneDeep.d.ts","LoDashStatic#kebabCase()"] |
| @types.morgan | 2 | 2 | 6 | 15 | ["react-router-serve","middleware"] | [] | ["morgan","index.d.ts"] |
| @vitejs.plugin-react | 2 | 2 | 6 | 10 | ["rsc-vite"] | [] | ["viteReact","index.d.mts"] |
| cookie-es | 2 | 10 | 26 | 35 | ["react-router","server-runtime"] | [] | ["CookieSerializeOptions","CookieParseOptions","splitSetCookieString","index.d.mts","serialize","parse","maxAge","expires"] |
| dedent | 2 | 23 | 43 | 145 | ["integration","typegen"] | [] | ["dedent.d.mts","dedent"] |
| es-module-lexer | 2 | 5 | 12 | 20 | ["vite","rsc"] | [] | ["parse","init","n","lexer.d.ts"] |
| get-port | 2 | 28 | 56 | 111 | ["integration","rsc"] | [] | ["getPort","index.d.ts"] |
| playwright-core | 2 | 88 | 631 | 3378 | ["integration","rsc"] | [] | ["Response#json()","Page#reload()","Page#locator()","Page#goto()","Response#status()","Page#on()","Page#getByRole()","Page","Page#goBack()"] |
| prettier | 2 | 3 | 5 | 10 | ["cli","scripts"] | [] | ["index.d.ts","format"] |
| remix-utils | 2 | 4 | 6 | 6 | ["optimistic"] | [] | ["useHydrated","use-hydrated.d.ts"] |
| @architect.functions | 1 | 2 | 8 | 12 | ["sessions"] | [] | ["ArcTable","tables.d.ts","index.d.ts","ArcTable#put()","ArcTable#get()","ArcTable#delete()","tables"] |
| @babel.parser | 1 | 9 | 11 | 13 | ["vite"] | [] | ["ParseResult","parse","babel-parser.d.ts"] |
| @cloudflare.workers-types | 1 | 2 | 3 | 3 | ["react-router-cloudflare"] | [] | ["CacheStorage","index.ts"] |
| @mdx-js.rollup | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["rollup","index.d.ts"] |
| @octokit.request | 1 | 12 | 13 | 15 | ["utils"] | [] | ["request","index.d.ts"] |
| @octokit.types | 1 | 6 | 6 | 9 | ["utils"] | [] | ["data"] |
| @remix-run.route-pattern | 1 | 7 | 16 | 21 | ["router"] | [] | ["Match","descending","createMultiMatcher","MultiMatcher","specificity.d.ts","match.d.ts","MultiMatcher#typeLiteral16:add()","typeLiteral148:data","MultiMatcher#typeLiteral16:matchAll()"] |
| @types.babel__traverse | 1 | 12 | 65 | 172 | ["vite"] | [] | ["NodePath","node","parentPath","parentKey","NodePath#isVariableDeclarator()","NodePath#isPattern()","NodePath#isImportDeclaration()","NodePath#isExportNamedDeclaration()","NodePath#get()"] |
| @types.cross-spawn | 1 | 1 | 2 | 5 | ["rsc"] | [] | ["sync","index.d.ts"] |
| @types.gunzip-maybe | 1 | 1 | 2 | 4 | ["create-react-router"] | [] | ["gunzip","index.d.ts"] |
| @types.jest | 1 | 2 | 20 | 140 | ["__tests__"] | [] | ["restoreAllMocks","fn","MockedFunction","Matchers#toMatchInlineSnapshot()","Matchers#toMatch()","Matchers#toHaveProperty()","Matchers#toEqual()","Matchers#toBe()","each"] |
| @types.jsesc | 1 | 2 | 5 | 7 | ["vite"] | [] | ["jsesc","index.d.ts"] |
| @types.lambda-tester | 1 | 1 | 5 | 31 | ["__tests__"] | [] | ["LambdaTester#expectResolve()","LambdaTester#event()","lambdaTester","index.d.ts"] |
| @types.prompts | 1 | 1 | 3 | 9 | ["changes"] | [] | ["index.d.ts","prompts"] |
| @types.send | 1 | 1 | 1 | 1 | ["react-router-serve"] | [] | ["root"] |
| @types.source-map-support | 1 | 1 | 2 | 4 | ["react-router-serve"] | [] | ["install","index.d.ts"] |
| @types.tar-fs | 1 | 1 | 3 | 15 | ["create-react-router"] | [] | ["extract","name","index.d.ts"] |
| babel-dead-code-elimination | 1 | 2 | 5 | 5 | ["vite"] | [] | ["export_default","export_default$1","index.d.ts"] |
| chokidar | 1 | 2 | 10 | 12 | ["config"] | [] | ["_default.typeLiteral292:watch","_default","FSWatcher#unwatch()","FSWatcher#close()","FSWatcher#add()","FSWatcher","EmitArgs","index.d.ts"] |
| exit-hook | 1 | 2 | 3 | 3 | ["cli"] | [] | ["exitHook","index.d.ts"] |
| fast-glob | 1 | 1 | 4 | 9 | ["scripts"] | [] | ["sync","FastGlob","index.d.ts"] |
| log-update | 1 | 1 | 3 | 3 | ["create-react-router"] | [] | ["createLogUpdate","LogUpdateMethods#typeLiteral86:clear()","index.d.ts"] |
| p-map | 1 | 1 | 2 | 2 | ["plugins"] | [] | ["pMap","index.d.ts"] |
| remark-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkFrontmatter","index.d.ts"] |
| remark-mdx-frontmatter | 1 | 1 | 2 | 3 | ["rsc-vite-7-framework"] | [] | ["remarkMdxFrontmatter","remark-mdx-frontmatter.d.ts"] |
| sisteransi | 1 | 15 | 56 | 66 | ["create-react-router"] | [] | ["line","erase","to","hide","cursor","sisteransi.d.ts","beep","save","restore"] |
| sort-package-json | 1 | 2 | 3 | 3 | ["create-react-router"] | [] | ["sortPackageJsonDefault","index.d.ts"] |
| strip-ansi | 1 | 1 | 2 | 5 | ["integration"] | [] | ["stripAnsi","index.d.ts"] |
| tinyglobby | 1 | 2 | 3 | 3 | ["vite"] | [] | ["escapePath","index.d.mts"] |
| typedoc | 1 | 1 | 50 | 183 | ["scripts"] | [] | ["text","kind","flags","ReferenceReflection","ProjectReflection","tag","DeclarationReflection","summary","schema.d.ts"] |
| valibot | 1 | 2 | 4 | 27 | ["config"] | [] | ["index.d.mts","Prettify:typeLiteral49:root","Prettify:typeLiteral49:nested"] |

### 5.2 Most Spread External Artifacts

External artifacts referenced from the highest number of distinct internal artifacts. High spread is a candidate for an Anti-Corruption Layer.

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| typescript | 23 | 68 | 842 | 17765 |
| @types/react | 18 | 70 | 128 | 950 |
| vite | 18 | 37 | 93 | 674 |
| @types/node | 15 | 43 | 333 | 5596 |
| tsdown | 10 | 10 | 11 | 123 |
| @remix-run/react-router | 10 | 10 | 11 | 33 |
| @types/react-dom | 5 | 8 | 17 | 36 |
| @vitejs/plugin-rsc | 4 | 6 | 12 | 78 |
| @types/semver | 4 | 5 | 12 | 32 |
| vite-tsconfig-paths | 4 | 4 | 4 | 12 |
| esbuild | 3 | 8 | 26 | 68 |
| @remix-run/node-fetch-server | 3 | 3 | 8 | 16 |
| @types/express | 3 | 3 | 7 | 84 |
| @types/express-serve-static-core | 3 | 3 | 4 | 47 |
| picocolors | 2 | 7 | 22 | 183 |
| pathe | 2 | 5 | 32 | 115 |
| rollup | 2 | 4 | 15 | 68 |
| dedent | 2 | 2 | 23 | 145 |
| @vitejs/plugin-react | 2 | 2 | 2 | 10 |
| @cloudflare/vite-plugin | 2 | 2 | 2 | 6 |
| prettier | 2 | 2 | 3 | 10 |
| @types/morgan | 2 | 2 | 2 | 15 |
| @types/compression | 2 | 2 | 2 | 15 |
| remix-utils | 2 | 2 | 4 | 6 |
| @octokit/openapi-types | 1 | 4 | 4 | 17 |
| playwright | 1 | 3 | 114 | 9301 |
| @playwright/test | 1 | 3 | 112 | 123 |
| @types/babel__generator | 1 | 3 | 11 | 26 |
| pkg-types | 1 | 3 | 7 | 23 |
| playwright-core | 1 | 2 | 88 | 3378 |
| get-port | 1 | 2 | 28 | 111 |
| @types/aws-lambda | 1 | 2 | 7 | 67 |
| @babel/types | 1 | 2 | 16 | 1826 |
| @types/babel__core | 1 | 2 | 5 | 13 |
| es-module-lexer | 1 | 2 | 5 | 20 |
| @types/lodash | 1 | 2 | 9 | 24 |
| cookie-es | 1 | 2 | 10 | 35 |
| @types/cross-spawn | 1 | 1 | 1 | 5 |
| strip-ansi | 1 | 1 | 1 | 5 |
| sisteransi | 1 | 1 | 15 | 66 |
| sort-package-json | 1 | 1 | 2 | 3 |
| log-update | 1 | 1 | 1 | 3 |
| @types/tar-fs | 1 | 1 | 1 | 15 |
| @types/gunzip-maybe | 1 | 1 | 1 | 4 |
| @types/lambda-tester | 1 | 1 | 1 | 31 |
| @types/jest | 1 | 1 | 2 | 140 |
| @architect/functions | 1 | 1 | 2 | 12 |
| @cloudflare/workers-types | 1 | 1 | 2 | 3 |
| @types/babel__traverse | 1 | 1 | 12 | 172 |
| babel-dead-code-elimination | 1 | 1 | 2 | 5 |
| @babel/parser | 1 | 1 | 9 | 13 |
| tinyglobby | 1 | 1 | 2 | 3 |
| @types/jsesc | 1 | 1 | 2 | 7 |
| exit-hook | 1 | 1 | 2 | 3 |
| valibot | 1 | 1 | 2 | 27 |
| chokidar | 1 | 1 | 2 | 12 |
| p-map | 1 | 1 | 1 | 2 |
| @types/source-map-support | 1 | 1 | 1 | 4 |
| @types/send | 1 | 1 | 1 | 1 |
| @remix-run/route-pattern | 1 | 1 | 7 | 21 |
| remark-mdx-frontmatter | 1 | 1 | 1 | 3 |
| remark-frontmatter | 1 | 1 | 1 | 3 |
| @mdx-js/rollup | 1 | 1 | 1 | 3 |
| typedoc | 1 | 1 | 1 | 183 |
| fast-glob | 1 | 1 | 1 | 9 |
| @octokit/types | 1 | 1 | 6 | 9 |
| @octokit/request | 1 | 1 | 12 | 15 |
| @types/prompts | 1 | 1 | 1 | 9 |

#### 5.2.1 Most Spread External Artifacts - Excluding Tests

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| typescript | 23 | 67 | 841 | 17660 |
| @types/react | 18 | 70 | 128 | 950 |
| vite | 18 | 37 | 93 | 674 |
| @types/node | 15 | 42 | 332 | 5503 |
| tsdown | 10 | 10 | 11 | 123 |
| @remix-run/react-router | 10 | 10 | 11 | 33 |
| @types/react-dom | 5 | 8 | 17 | 36 |
| @vitejs/plugin-rsc | 4 | 6 | 12 | 78 |
| @types/semver | 4 | 5 | 12 | 32 |
| vite-tsconfig-paths | 4 | 4 | 4 | 12 |
| esbuild | 3 | 8 | 26 | 68 |
| @remix-run/node-fetch-server | 3 | 3 | 8 | 16 |
| @types/express | 3 | 3 | 7 | 84 |
| @types/express-serve-static-core | 3 | 3 | 4 | 47 |
| picocolors | 2 | 7 | 22 | 183 |
| pathe | 2 | 5 | 32 | 115 |
| rollup | 2 | 4 | 15 | 68 |
| dedent | 2 | 2 | 23 | 145 |
| @vitejs/plugin-react | 2 | 2 | 2 | 10 |
| @cloudflare/vite-plugin | 2 | 2 | 2 | 6 |
| prettier | 2 | 2 | 3 | 10 |
| @types/morgan | 2 | 2 | 2 | 15 |
| @types/compression | 2 | 2 | 2 | 15 |
| remix-utils | 2 | 2 | 4 | 6 |
| @octokit/openapi-types | 1 | 4 | 4 | 17 |
| @playwright/test | 1 | 3 | 112 | 123 |
| playwright | 1 | 3 | 114 | 9301 |
| pkg-types | 1 | 3 | 7 | 23 |
| @types/babel__generator | 1 | 3 | 11 | 26 |
| playwright-core | 1 | 2 | 88 | 3378 |
| get-port | 1 | 2 | 28 | 111 |
| @types/babel__core | 1 | 2 | 5 | 13 |
| @types/lodash | 1 | 2 | 9 | 24 |
| @babel/types | 1 | 2 | 16 | 1826 |
| es-module-lexer | 1 | 2 | 5 | 20 |
| cookie-es | 1 | 2 | 10 | 35 |
| strip-ansi | 1 | 1 | 1 | 5 |
| @types/cross-spawn | 1 | 1 | 1 | 5 |
| sisteransi | 1 | 1 | 15 | 66 |
| sort-package-json | 1 | 1 | 2 | 3 |
| log-update | 1 | 1 | 1 | 3 |
| @types/tar-fs | 1 | 1 | 1 | 15 |
| @types/gunzip-maybe | 1 | 1 | 1 | 4 |
| @types/aws-lambda | 1 | 1 | 6 | 25 |
| @architect/functions | 1 | 1 | 2 | 12 |
| @cloudflare/workers-types | 1 | 1 | 2 | 3 |
| exit-hook | 1 | 1 | 2 | 3 |
| valibot | 1 | 1 | 2 | 27 |
| chokidar | 1 | 1 | 2 | 12 |
| @types/babel__traverse | 1 | 1 | 12 | 172 |
| babel-dead-code-elimination | 1 | 1 | 2 | 5 |
| @babel/parser | 1 | 1 | 9 | 13 |
| tinyglobby | 1 | 1 | 2 | 3 |
| @types/jsesc | 1 | 1 | 2 | 7 |
| p-map | 1 | 1 | 1 | 2 |
| @types/source-map-support | 1 | 1 | 1 | 4 |
| @types/send | 1 | 1 | 1 | 1 |
| @remix-run/route-pattern | 1 | 1 | 7 | 21 |
| remark-mdx-frontmatter | 1 | 1 | 1 | 3 |
| remark-frontmatter | 1 | 1 | 1 | 3 |
| @mdx-js/rollup | 1 | 1 | 1 | 3 |
| typedoc | 1 | 1 | 1 | 183 |
| fast-glob | 1 | 1 | 1 | 9 |
| @types/prompts | 1 | 1 | 1 | 9 |
| @octokit/types | 1 | 1 | 6 | 9 |
| @octokit/request | 1 | 1 | 12 | 15 |

#### 5.2.2 Most Spread External Artifacts - Normalized Names

| externalArtifactName | numberOfInternalArtifacts | sumNumberOfModules | sumNumberOfSymbols | sumReferenceCount |
| --- | --- | --- | --- | --- |
| typescript | 23 | 68 | 842 | 17765 |
| @types.react | 18 | 70 | 128 | 950 |
| vite | 18 | 37 | 93 | 674 |
| @types.node | 15 | 43 | 333 | 5596 |
| tsdown | 10 | 10 | 11 | 123 |
| @remix-run.react-router | 10 | 10 | 11 | 33 |
| @types.react-dom | 5 | 8 | 17 | 36 |
| @vitejs.plugin-rsc | 4 | 6 | 12 | 78 |
| @types.semver | 4 | 5 | 12 | 32 |
| vite-tsconfig-paths | 4 | 4 | 4 | 12 |
| esbuild | 3 | 8 | 26 | 68 |
| @remix-run.node-fetch-server | 3 | 3 | 8 | 16 |
| @types.express | 3 | 3 | 7 | 84 |
| @types.express-serve-static-core | 3 | 3 | 4 | 47 |
| picocolors | 2 | 7 | 22 | 183 |
| pathe | 2 | 5 | 32 | 115 |
| rollup | 2 | 4 | 15 | 68 |
| dedent | 2 | 2 | 23 | 145 |
| @vitejs.plugin-react | 2 | 2 | 2 | 10 |
| @cloudflare.vite-plugin | 2 | 2 | 2 | 6 |
| prettier | 2 | 2 | 3 | 10 |
| @types.morgan | 2 | 2 | 2 | 15 |
| @types.compression | 2 | 2 | 2 | 15 |
| remix-utils | 2 | 2 | 4 | 6 |
| @octokit.openapi-types | 1 | 4 | 4 | 17 |
| playwright | 1 | 3 | 114 | 9301 |
| @playwright.test | 1 | 3 | 112 | 123 |
| @types.babel__generator | 1 | 3 | 11 | 26 |
| pkg-types | 1 | 3 | 7 | 23 |
| playwright-core | 1 | 2 | 88 | 3378 |
| get-port | 1 | 2 | 28 | 111 |
| @types.aws-lambda | 1 | 2 | 7 | 67 |
| @babel.types | 1 | 2 | 16 | 1826 |
| @types.babel__core | 1 | 2 | 5 | 13 |
| es-module-lexer | 1 | 2 | 5 | 20 |
| @types.lodash | 1 | 2 | 9 | 24 |
| cookie-es | 1 | 2 | 10 | 35 |
| @types.cross-spawn | 1 | 1 | 1 | 5 |
| strip-ansi | 1 | 1 | 1 | 5 |
| sisteransi | 1 | 1 | 15 | 66 |
| sort-package-json | 1 | 1 | 2 | 3 |
| log-update | 1 | 1 | 1 | 3 |
| @types.tar-fs | 1 | 1 | 1 | 15 |
| @types.gunzip-maybe | 1 | 1 | 1 | 4 |
| @types.lambda-tester | 1 | 1 | 1 | 31 |
| @types.jest | 1 | 1 | 2 | 140 |
| @architect.functions | 1 | 1 | 2 | 12 |
| @cloudflare.workers-types | 1 | 1 | 2 | 3 |
| @types.babel__traverse | 1 | 1 | 12 | 172 |
| babel-dead-code-elimination | 1 | 1 | 2 | 5 |
| @babel.parser | 1 | 1 | 9 | 13 |
| tinyglobby | 1 | 1 | 2 | 3 |
| @types.jsesc | 1 | 1 | 2 | 7 |
| exit-hook | 1 | 1 | 2 | 3 |
| valibot | 1 | 1 | 2 | 27 |
| chokidar | 1 | 1 | 2 | 12 |
| p-map | 1 | 1 | 1 | 2 |
| @types.source-map-support | 1 | 1 | 1 | 4 |
| @types.send | 1 | 1 | 1 | 1 |
| @remix-run.route-pattern | 1 | 1 | 7 | 21 |
| remark-mdx-frontmatter | 1 | 1 | 1 | 3 |
| remark-frontmatter | 1 | 1 | 1 | 3 |
| @mdx-js.rollup | 1 | 1 | 1 | 3 |
| typedoc | 1 | 1 | 1 | 183 |
| fast-glob | 1 | 1 | 1 | 9 |
| @octokit.types | 1 | 1 | 6 | 9 |
| @octokit.request | 1 | 1 | 12 | 15 |
| @types.prompts | 1 | 1 | 1 | 9 |

### 5.3 External Artifact Usage per Internal Artifact (Top)

Internal artifacts ranked by the rate of modules with external dependencies.

| internalArtifactName | artifactModules | numberOfModulesUsingExternal | numberOfExternalArtifacts | modulesUsingExternalRate |
| --- | --- | --- | --- | --- |
| architect | 3 | 3 | 8 | 1 |
| cloudflare | 2 | 2 | 4 | 1 |
| create-react-router | 1 | 1 | 11 | 1 |
| data | 1 | 1 | 3 | 1 |
| dev | 7 | 7 | 28 | 1 |
| express | 1 | 1 | 6 | 1 |
| framework | 3 | 3 | 3 | 1 |
| framework-express | 3 | 3 | 2 | 1 |
| framework-spa | 3 | 3 | 2 | 1 |
| framework-vite-7 | 3 | 3 | 4 | 1 |
| fs-routes | 1 | 1 | 3 | 1 |
| integration | 3 | 3 | 14 | 1 |
| integration-rsc-vite-framework | 2 | 2 | 1 | 1 |
| integration-vite-7-template | 3 | 3 | 3 | 1 |
| integration-vite-8-template | 3 | 3 | 2 | 1 |
| middleware | 3 | 3 | 7 | 1 |
| node | 2 | 2 | 4 | 1 |
| perf-routes | 3 | 3 | 2 | 1 |
| react-router | 11 | 11 | 7 | 1 |
| react-router-scripts | 4 | 4 | 10 | 1 |
| remix-routes-option-adapter | 1 | 1 | 3 | 1 |
| rsc-vite | 9 | 9 | 8 | 1 |
| rsc-vite-7-framework | 17 | 17 | 9 | 1 |
| rsc-vite-framework | 16 | 16 | 7 | 1 |
| serve | 1 | 1 | 11 | 1 |
| split-route-modules | 3 | 3 | 2 | 1 |
| split-route-modules-spa | 3 | 3 | 4 | 1 |
| integration-rsc-vite | 4 | 3 | 7 | 0.75 |
| integration-vite-plugin-cloudflare-template | 4 | 3 | 6 | 0.75 |
| vite-plugin-cloudflare | 4 | 3 | 6 | 0.75 |

### 5.4 External Artifact Usage per Internal Module

Internal modules ranked by the number of distinct external artifacts they depend on.

| internalModuleName | internalArtifactName | numberOfExternalArtifacts | numberOfExternalTypes | totalReferenceCount |
| --- | --- | --- | --- | --- |
| vite | dev | 19 | 778 | 4609 |
| integration | integration | 13 | 587 | 18322 |
| create-react-router | create-react-router | 11 | 330 | 1392 |
| react-router-serve | serve | 11 | 134 | 305 |
| config | dev | 10 | 169 | 556 |
| rsc | dev | 9 | 217 | 691 |
| cli | dev | 8 | 102 | 299 |
| rsc | integration | 8 | 150 | 1250 |
| typegen | dev | 8 | 126 | 451 |
| middleware | middleware | 7 | 44 | 200 |
| plugins | dev | 7 | 161 | 499 |
| scripts | react-router-scripts | 7 | 218 | 1003 |
| app | rsc-vite-framework | 6 | 69 | 156 |
| react-router-express | express | 6 | 105 | 189 |
| __tests__ | architect | 5 | 111 | 411 |
| changes | react-router-scripts | 5 | 158 | 1324 |
| home | rsc-vite | 5 | 54 | 125 |
| react-router-architect | architect | 5 | 93 | 143 |
| root | rsc-vite | 5 | 76 | 122 |
| rsc-vite-7-framework | rsc-vite-7-framework | 5 | 11 | 16 |
| src | integration-rsc-vite | 5 | 31 | 58 |
| src | rsc-vite | 5 | 38 | 71 |
| utils | react-router-scripts | 5 | 94 | 243 |
| vite-plugin-cloudflare | vite-plugin-cloudflare | 5 | 22 | 26 |
| vite-plugin-cloudflare-template | integration-vite-plugin-cloudflare-template | 5 | 22 | 26 |
| _index | rsc-vite-7-framework | 4 | 15 | 22 |
| _index | rsc-vite-framework | 4 | 15 | 22 |
| app | rsc-vite-7-framework | 4 | 26 | 55 |
| optimistic | rsc-vite-7-framework | 4 | 19 | 30 |
| optimistic | rsc-vite-framework | 4 | 19 | 30 |
| react-router | react-router | 4 | 24 | 60 |
| react-router-cloudflare | cloudflare | 4 | 24 | 33 |
| react-router-dev | dev | 4 | 69 | 145 |
| react-router-node | node | 4 | 85 | 259 |
| reporters | integration | 4 | 82 | 239 |
| router | react-router | 4 | 276 | 2679 |
| about | rsc-vite | 3 | 44 | 81 |
| child | rsc-vite | 3 | 17 | 21 |
| lib | react-router | 3 | 87 | 201 |
| parent-index | rsc-vite | 3 | 19 | 23 |
| posts | rsc-vite-7-framework | 3 | 34 | 79 |
| posts | rsc-vite-framework | 3 | 34 | 79 |
| previews | react-router-scripts | 3 | 57 | 147 |
| react-router-fs-routes | fs-routes | 3 | 84 | 196 |
| react-router-remix-routes-option-adapter | remix-routes-option-adapter | 3 | 32 | 45 |
| routes | split-route-modules-spa | 3 | 14 | 77 |
| rsc | react-router | 3 | 142 | 643 |
| rsc-vite | integration-rsc-vite | 3 | 8 | 12 |
| rsc-vite | rsc-vite | 3 | 8 | 12 |
| sessions | architect | 3 | 28 | 39 |
| src | data | 3 | 10 | 16 |
| ssr | react-router | 3 | 208 | 897 |
| app | middleware | 2 | 6 | 40 |
| client-loader | rsc-vite-7-framework | 2 | 6 | 10 |
| client-loader | rsc-vite-framework | 2 | 6 | 10 |
| client-loader-hydrate | rsc-vite-7-framework | 2 | 6 | 10 |
| client-loader-hydrate | rsc-vite-framework | 2 | 6 | 10 |
| dom | react-router | 2 | 94 | 203 |
| fixture.server-component | rsc-vite-7-framework | 2 | 10 | 13 |
| fixture.server-component | rsc-vite-framework | 2 | 10 | 13 |
| framework-vite-7 | framework-vite-7 | 2 | 5 | 7 |
| hello | rsc-vite-7-framework | 2 | 4 | 6 |
| hello | rsc-vite-framework | 2 | 4 | 6 |
| mdx-glob.$post | rsc-vite-7-framework | 2 | 4 | 4 |
| mdx-glob.$post | rsc-vite-framework | 2 | 4 | 4 |
| mdx-glob._index | rsc-vite-7-framework | 2 | 8 | 11 |
| mdx-glob._index | rsc-vite-framework | 2 | 8 | 11 |
| parent | rsc-vite | 2 | 11 | 15 |
| routes | framework-vite-7 | 2 | 5 | 9 |
| routes | framework | 2 | 5 | 9 |
| routes | middleware | 2 | 18 | 142 |
| server-loader | rsc-vite-7-framework | 2 | 6 | 10 |
| server-loader | rsc-vite-framework | 2 | 6 | 10 |
| server-runtime | react-router | 2 | 201 | 865 |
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
| app | perf-routes | 1 | 7 | 10 |
| app | split-route-modules-spa | 1 | 10 | 15 |
| app | split-route-modules | 1 | 9 | 13 |
| app | vite-plugin-cloudflare | 1 | 8 | 12 |
| client-loader-without-server-loader | rsc-vite-7-framework | 1 | 3 | 6 |
| client-loader-without-server-loader | rsc-vite-framework | 1 | 3 | 6 |
| fixture.client-component | rsc-vite-7-framework | 1 | 3 | 6 |
| fixture.client-component | rsc-vite-framework | 1 | 3 | 6 |
| framework | framework | 1 | 3 | 4 |
| framework-express | framework-express | 1 | 3 | 4 |
| framework-spa | framework-spa | 1 | 3 | 4 |
| html-stream | react-router | 1 | 79 | 214 |
| mdx | rsc-vite-7-framework | 1 | 1 | 2 |
| mdx | rsc-vite-framework | 1 | 1 | 2 |
| performance | perf-routes | 1 | 3 | 4 |
| routes | integration-rsc-vite-framework | 1 | 3 | 5 |
| routes | integration-rsc-vite | 1 | 11 | 17 |
| routes | integration-vite-7-template | 1 | 3 | 5 |
| routes | integration-vite-8-template | 1 | 3 | 5 |
| routes | integration-vite-plugin-cloudflare-template | 1 | 3 | 5 |
| routes | framework-express | 1 | 3 | 5 |
| routes | framework-spa | 1 | 3 | 5 |
| routes | perf-routes | 1 | 1 | 2 |
| routes | rsc-vite-7-framework | 1 | 3 | 10 |
| routes | rsc-vite-framework | 1 | 3 | 10 |
| routes | rsc-vite | 1 | 1 | 2 |
| routes | split-route-modules | 1 | 6 | 35 |
| routes | vite-plugin-cloudflare | 1 | 4 | 14 |
| sessions | cloudflare | 1 | 21 | 33 |
| sessions | node | 1 | 23 | 37 |
| sessions | react-router | 1 | 27 | 41 |
| split-route-modules | split-route-modules | 1 | 3 | 4 |
| split-route-modules-spa | split-route-modules-spa | 1 | 3 | 4 |
| turbo-stream-v2 | react-router | 1 | 158 | 709 |
| types | react-router | 1 | 43 | 402 |
| vite-8-template | integration-vite-8-template | 1 | 3 | 4 |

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
