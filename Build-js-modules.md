JavaScript (or TypeScript) files typically require a lot of tasks, tools and configurations. RNA aims to provide a configuration-free task for JS distribution build.

### Transpiling
RNA uses Babel to transpile unstandard ESNext syntax to the supported one of the project target. It supports private class fields, decorators, JSX, async/await with Promises and all ES2017 features. You can configure the target of build using the `build --targets '<browser list query>'` command, as well as JSX pragmas via the `--jsx.pragma`, `--jsx.pragmaFrag` and `--jsx.module` (in order to automatically import pragma from the specified module).

Babel also converts `require` and `exports` statements to a ES modules compatible syntax, in order to be correctly consumed by Rollup bundler.

All scripts will be transpiled when building JS files.