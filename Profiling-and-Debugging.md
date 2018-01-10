# Using Chrome DevTools

Edit the first line of the `index.js` file in the root of the project as follow:
```diff
-      #! /usr/bin/env node
+      #! /usr/bin/env node --inspect-brk
```

Now, every time the program is launched, the following lines will be printed:
```
Debugger listening on ws://127.0.0.1:9229/66049029-cbf5-4614-8497-e2e476adcf07
For help see https://nodejs.org/en/docs/inspector
```

Open Chrome and navigate to `chrome://inspect`. The Node target should be now inspectable.

# Using VS Code

Open 