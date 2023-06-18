# 1. Init NPM package

1. Configure project name (`package.name`).
2. Configure CLI command name (`package.bin[cliName]`).
3. Configure engine requirements (`package.engines.node`).

    Also add `engine-strict=true` to `.npmrc`.
4. With modern node, set `package.type="module"`.

# 2. Set up TypeScript

1. Source code is written in TypeScript and transpiled into node-executable JavaScript.
2. Install toolchain.

    ```
    npm install --save-dev @types/node typescript
    ```
1. Source code will reside in `src`, while build output will go into `dist`.

    ```
    compilerOptions.rootDir="src"
    compilerOptions.outDir="dist"
    ```
2. Enforce strict mode.

    ```
    compilerOptions.strict=true
    ```
3. Configure for node modules.

    ```
    compilerOptions.module="NodeNext"
    ```