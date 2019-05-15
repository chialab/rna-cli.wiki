RNA can build (and bundle) style files with CSS or SCSS syntax:

```sh
$ rna build src/index.scss --output public/index.css
```

A source map will be generated (it can be disabled via the --no-map flag) and all included files will be linted (unless --no-lint is specified).

RNA will also minify the final CSS code if the flag `--production` is passed.

## Transpiling

RNA uses [PostCSS](https://postcss.org/) to transpile non-standard or non supported CSS syntax for the specified target. It also convert SCSS syntax via [dart-sass](https://sass-lang.com/dart-sass). The target of the build can be specified with the `--targets '<browser list query>'` options.

## Bundling

Dart Sass bundles all `@import path/to/file.scss` statements, while PostCSS collects all `@import url('path/to/file.css')`. The generated CSS files will include all imported files.

### Module resolution

## Assets