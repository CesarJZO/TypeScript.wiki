# Setup

To set up your development environment for TypeScript, you need to install the following tools:

- [Node.js](https://nodejs.org/en/)
- A text editor or an IDE, such as [Visual Studio Code](https://code.visualstudio.com/) or [WebStorm](https://www.jetbrains.com/webstorm/)
- The TypeScript compiler, which can be installed using the following command:

```bash
npm install -g typescript
```

## Create a project

To create a TypeScript project, you need to create a `tsconfig.json` file. This file contains the configuration for the TypeScript compiler. To create this file, you can use the following command:

```bash
tsc --init
```

### Configure the compiler

After creating the `tsconfig.json` file, you need to configure the compiler. Some things to take into account are:

- The `"compilerOptions"` property contains the configuration options for the compiler. For example, you can specify the output directory using the `"outDir"` property.

```json
"compilerOptions": {
    "outDir": "./dist"
}
```

This will create a `dist` directory in the root of your project. This directory will contain the compiled JavaScript files.

- The `"include"` property contains the files that will be compiled. For example, you can specify that all the files in the `src` directory will be compiled.

```json
"include": [
    "src/**/*"
]
```

## File structure

A typical TypeScript project has the following file structure:

```
project/
├── dist/ (root directory)
├── node_modules/
├── src/
│   ├── index.ts
│   └── ...
├── .gitignore
├── package-lock.json
├── package.json
└── tsconfig.json
```

- The `dist` directory contains the compiled JavaScript files.
- The `node_modules` directory contains the dependencies of the project.
- The `src` directory contains the source code of the project.
- The `.gitignore` file contains the files and directories that will be ignored by Git.
- The `package-lock.json` file contains the dependencies of the project and their versions.
- The `package.json` file contains the metadata of the project.
- The `tsconfig.json` file contains the configuration for the TypeScript compiler.
