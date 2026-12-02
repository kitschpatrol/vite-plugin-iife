<!-- title -->

# vite-plugin-iife

<!-- /title -->

<!-- badges -->

[![NPM Package vite-plugin-iife](https://img.shields.io/npm/v/vite-plugin-iife.svg)](https://www.npmjs.com/package/vite-plugin-iife)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![CI](https://github.com/kitschpatrol/vite-plugin-iife/actions/workflows/ci.yml/badge.svg)](https://github.com/kitschpatrol/vite-plugin-iife/actions/workflows/ci.yml)

<!-- /badges -->

<!-- short-description -->

**Vite plugin for simple IIFE-compiled script imports.**

<!-- /short-description -->

## Overview

Sometimes you need a small snippet of code to run in a specific place at a specific time during a page's loading process to achieve a specific effect or prevent the dreaded [FOUC](https://en.wikipedia.org/wiki/Flash_of_unstyled_content).

Running scripts as modules is great, but [by design they are unavoidably executed](https://jakearchibald.com/2017/es-modules-in-browsers/#defer-by-default) with an implicit `defer`, and build systems can make it tricky to get a single chunk of code to behave differently.

This plugin lets you write scripts to be inlined using either JavaScript or TypeScript, and get a minified JavaScript [IIFE](https://developer.mozilla.org/en-US/docs/Glossary/IIFE) snippet of code via an `import` statement, which makes it easy to integrate with static site generators:

```ts
import inlineIifeSnippet from './some-script.ts?iife'

// Logs the raw IIFE-compiled code from some-script.ts:
console.log(inlineIifeSnippet)
```

## Installation

Supports Vite 5, 6, 7, and 8.

### 1. Install the plugin package

Assuming you're starting with a Vite project of some flavor:

```sh
npm install --save-dev vite-plugin-iife
```

### 2. Add the plugin to your `vite.config` file

```ts
// Vite.config.ts
import { defineConfig } from 'vite'
import iife from 'vite-plugin-iife'

export default defineConfig({
  plugins: [iife()],
})
```

### 3. Configure TypeScript

_Skip this step if you're using plain JavaScript._

Add the extension declarations to your [types](https://www.typescriptlang.org/tsconfig#types) in tsconfig.json:

```json
{
  "compilerOptions": {
    "types": ["vite-plugin-iife/ext"]
  }
}
```

Alternately, you can add a triple-slash package dependency directive to your global types file (e.g. `env.d.ts` or similar):

```ts
/// <reference types="vite-plugin-iife/ext" />
```

This step should take care of errors like:

```sh
Cannot find module './test-script.ts?iife' or its corresponding type declarations.ts(2307)
```

## Usage

### IIFE string imports

Append `?iife` to any script import string to receive the IIFE-compiled code as a default export string:

```ts
// Import contents of some-script.ts as an IIFE-compiled JavaScript string
import iifeSnippet from './some-script.ts?iife'

// Inject the IIFE code in a `<script>` tag
const script = document.createElement('script')
script.textContent = iifeSnippet
document.head.append(script)
```

### IIFE file URL imports

Append `?iife&url` to get a URL to the IIFE-compiled file instead of the code string. This is useful when you want to load the script via `<script src="">` rather than inlining it:

```ts
// Import contents of some-script.ts to an IIFE-compiled JavaScript file and return its URL
import iifeUrl from './some-script.ts?iife&url'

// Create a script tag and set the source to the IIFE file URL
const script = document.createElement('script')
script.src = iifeUrl
document.head.append(script)
```

This follows Vite's convention for `?url` imports on other asset types.

### Summary

| Import      | Returns             | Use case                                |
| ----------- | ------------------- | --------------------------------------- |
| `?iife`     | IIFE code as string | Inline `<script>` tags, SSR templates   |
| `?iife&url` | URL to IIFE file    | `<script src="">` tags, dynamic loading |

Since there's no code splitting or externalization of dependencies, `vite-plugin-iife` is only recommended for small and relatively self-contained scripts. The `verbose` option can help you keep tabs on the output size during development.

### Plugin options

The plugin accepts a few options in its initialization function in your `vite.config` file. The options object type is exported as `IifePluginOptions`.

| Key       | Type                      | Description                                                         | Default |
| --------- | ------------------------- | ------------------------------------------------------------------- | ------- |
| `minify`  | `true \| false \| 'auto'` | Minify output. The 'auto' value only minifies on production builds. | 'auto'  |
| `verbose` | `boolean`                 | Log information to the console.                                     | `false` |

## Maintainers

[kitschpatrol](https://github.com/kitschpatrol)

<!-- contributing -->

## Contributing

[Issues](https://github.com/kitschpatrol/vite-plugin-iife/issues) are welcome and appreciated.

Please open an issue to discuss changes before submitting a pull request. Unsolicited PRs are unlikely to be merged.

This repository uses [ksc](https://github.com/kitschpatrol/shared-config) to handle linting and formatting with the usual tools, plus [mdat](https://github.com/kitschpatrol/mdat) for readme placeholder expansion, and [chagent](https://github.com/kitschpatrol/chagent) to maintain the [changelog](changelog.md).

<!-- /contributing -->

<!-- license -->

## License

[MIT](license.txt) © [Eric Mika](https://ericmika.com)

<!-- /license -->
