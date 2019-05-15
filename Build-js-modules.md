JavaScript (or TypeScript) files typically require a lot of tasks, tools and configurations. RNA aims to provide a configuration-free task for JS distribution build, with a great support for source maps (it can be disabled via the `--no-map` flag) and linting all supported files (unless `--no-lint` is specified).

RNA will also minify the code if the flag `--production` is passed, using [Terser](https://github.com/terser-js/terser), a JS minificator with ES6+ support.

## Transpiling
RNA uses [Babel](https://babeljs.io/) to transpile non-standard ES syntax to the supported one of the project target. It supports private class fields, decorators, JSX, async/await with Promises and all ES2017 features. You can configure the target of build using the `build --targets '<browser list query>'` command.

Babel also converts `require` and `exports` statements to a ES modules compatible syntax, in order to be correctly consumed by Rollup bundler.

All scripts will be transpiled when building JS files.

### JSX
JSX syntax is supported as well, defining pragma via the `--jsx.pragma`, `--jsx.pragmaFrag` and `--jsx.module` (in order to automatically import pragma from the specified module) options. By default, it will automatically use the `@dnajs/idom` module and pragma.

### TypeScript
RNA adds support for TypeScript transpiling for `.ts` and `.tsx` files. It uses the official typescript module, in order to properly run type checking before building.

## Bundling

[Rollup](https://rollupjs.org) is the tool used for bundling ES modules, in order to provide the less possible number of files to load in an application. It resolves dependencies, deletes unreachable code and links external assets.

Rollup can target different module systems, configurable via the `--format <esm|cjs|umd|system>` option. Unless the `--bundle` flag has been passed, when using `esm` and `cjs` format, RNA will bundle only source files, keeping the NPM dependencies in order to prevent duplicates when using common packages. Otherwise, it will collect all dependencies in the bundle file.

### Static imports/exports

Rollup collects files via ES modules syntax.

```js
// default import
import Math from './math.js';
// named imports
import { listen, unlisten } from './events.js';
// namespace import
import * as events from './events.js';

// default export
const Math = {};
export default Math;

// named export
export function listen() {}
export function unlisten() {}
```

### Dynamic imports

Dynamic imports, using the `import()` statement, are collected too.

```js
async function listen() {
    const { listen } = await import('./events.js');
    listen();
}
```

This a useful feature for importing code only when necessary, in an `async` way.

### Chunking

### Module resolution

## Assets
