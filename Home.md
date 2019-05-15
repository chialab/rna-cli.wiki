Welcome to the **RNA** cli wiki!

RNA is a CLI for Web and NPM projects management. It collects and configures a lot of awesome tools like [Git](https://git-scm.com/), [NPM](https://www.npmjs.com/), [Editorconfig](https://editorconfig.org/), [Babel](https://babeljs.io/), [PostCSS](https://postcss.org/), [Rollup](https://rollupjs.org/), [Karma](https://karma-runner.github.io), [ESLint](https://eslint.org/), [StyleLint](https://stylelint.io/), [Lerna](https://github.com/lerna/lerna) and many others.

## Commands

### `init`

Setup or update a new project, providing configurations for editorconfig, linters, git and npm. Project can be a NPM module, a WebApp or a monorepo of NPM modules.

* [How to setup a module project](./Setup-a-module)
* [How to setup a WebApp project](./Setup-a-WebApp)
* [How to setup a monorepo project](./Setup-a-monorepo)

### `lint`

Run lint tasks across the projects. It uses ESLint for JavaScript and TypeScript projects and StyleLint for CSS and SCSS files, looking for `.eslintrc.yml` and `.stylelintrc.yml` in the project root and fallbacking to RNA core config files missing. Configuration files and lint runners needs to be saved in the project, in order to provide integration with your IDE (eg VS Code).