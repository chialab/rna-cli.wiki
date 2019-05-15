A module project is indicated for JS libraries and/or NPM modules. RNA can handle tasks for linting, building and testing.

### Setup

To setup a module project with RNA you can run the `rna init` command with the following answers:

```sh
~/ $ rna init module
? package > name: @chialab/module                          # The name of the NPM package
? package > version: 1.0.0                                 # The initial version of the NPM package
? package > description: A NPM module.                     # The description of the NPM package
? package > workspaces:                                    # Leave empty
? package > base src path: src                             # The base path for the source files
? package > source file entry: src/index.js                # The entry point for the module
? package > base test path: test                           # The base path for test specs
? package > es module point: dist/esm/module.js            # The distribution file with ES-style exports
? package > cjs module entry point: dist/cjs/module.js     # The distribution file with CommonJS-style exports
? package > browser module entry point: dist/umd/module.js # The distribution file for browser
? package > author: Chialab <dev@chialab.io>               # The author name of the module
? package > license: (MIT)                                 # The license of the module
package.json updated (~/module)
Initialized empty Git repository in ~/module/.git/
? git > remote repository: git@github.com:chialab/module   # The git url for the project
```