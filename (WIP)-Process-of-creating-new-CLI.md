# 1. Init NPM package

1. Configure project name (`package.name`).
2. Configure CLI command name (`package.bin[cliName]`).
3. Configure engine requirements (`package.engines.node`).

    Also add `engine-strict=true` to `.npmrc`.
4. Do NOT set `package.type="module"`.

# 2. Set up TypeScript

1. Source code is written in TypeScript and transpiled into node-executable JavaScript.
2. Install toolchain.

    ```
    npm install --save-dev @types/node typescript
    ```
3. Source code will reside in `src`, while build output will go into `dist`.

    There will be two `tsconfig.json` files, `./tsconfig.json` and `./src/tsconfig.json`.

    Content of `./tsconfig.json`:

    ```
    {
        "compilerOptions": {
            "rootDir": ".",
            "outDir": ".",      // if out path for a file is same as its src path, nothing will be emitted
            "composite": true,  // required on the dependency project for references to work
            "resolveJsonModule": true,
        },
        "files": [              // by whitelisting the files to include, you avoid the default TS behavior, which
            "package.json"      // will include everything, resulting in `src` being included in both projects (bad)
        ]
    }
    ```

    Content of `./src/tsconfig.json`:

    ```
    {
        "compilerOptions": {
            "rootDir": ".",
            "outDir": "../dist",
            "module": "NodeNext",
            "strict": true,
            "resolveJsonModule": true,
        },
        "references": [
            { "path": ".." }
        ]
    }
    ```

# 3. Set up coding style tools

1. Install and configure ESLint for TypeScript and node.

    ```
    npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-plugin-node eslint
    ```

    See also: https://typescript-eslint.io/getting-started
2. Install prettier and its configs.

    ```
    npm install --save-dev --save-exact prettier
    npm install --save-dev @xch/prettier-config eslint-config-prettier
    ```

    Make these changes to `package.json`:

    ```
    package.prettier="@xch/prettier-config"
    ```

    Create file `./.eslintrc.cjs`:

    ```
    module.exports = {
        extends: ['eslint:recommended', 'prettier'],
        env: {
            node: true,
            es2022: true,
        },
        root: true,
    };
    ```

    Create file `./src/.eslintrc.cjs`:

    ```
    module.exports = {
        extends: ['eslint:recommended', 'plugin:@typescript-eslint/recommended', 'prettier'],
        parser: '@typescript-eslint/parser',
        plugins: ['@typescript-eslint'],
        root: false,
    };
    ```

# 4. Set up testing

1. Install `jest`

    ```
    npm install --save-dev @types/jest ts-jest jest
    npx ts-jest config:init
    ```

    Set `package.scripts.test="jest"`.
