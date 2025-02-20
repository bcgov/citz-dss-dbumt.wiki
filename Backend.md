# DBUMT Backend

## Language & Tools Used

| Name | Description/ Notes |
| ---- | ------------------ |
| [JavaScript] | Programming language. Object-oriented, lightweight, interpreted, dynamic. |
| [Node] |  |
| [Express] |  |
| [TypeScript] | Strongly types programming language that builds on JavaScript |
| [ESLint] | Statically analyze code to find and fix problems |
| [Prettier] | Opinionated code formatter. Sets formatting standards. |

## Directory

```
backend
├── README.md              // General overview of backend services
├── eslint.config.mjs      // ESLint configuration file
├── package.json           // Node package management, scripts, backend application information
├── src                    // API source folder. Holds all service files
│   ├── express.ts         // Set up Express server
│   ├── index.ts           // Main component for backend
│   └── ...                // Other service files and folders to come...
└── tsconfig.json          // TypeScript configuration file
```

## Configuration File Documentation

### [ESLint]

Name: `eslint.config.mjs`

Set configuration options for ESLint. Can add "built-in rules, how you want them enforced, plugins with custom rules, shareable configurations, which files you want rules to apply to, and more." See more information on the ESLint [Configuration Files](https://eslint.org/docs/latest/use/configure/configuration-files) page.

<details>

<summary> DBUMT ESLint backend config </summary>

```
export default tseslint.config(                             // export config
  eslint.configs.recommended,                               // Build off of ESLint general recommended settings
  ...tseslint.configs.recommended,                          // Build off of ESLint TypeScript recommended settings
  {
    languageOptions: { ... },                               // Specify the parser for TypeScript
    rules: {                                                // Define your ESLint rules
      'no-extra-boolean-cast': <str>,                       // Disallow unnecessary boolean casts
      'no-unsafe-optional-chaining': <str>,                 // Disallow the use of optional chaining (where undefined is not allowed)
      'no-prototype-builtins': <str>,                       // Disallow calling some Object.protptype methods directly on objects
      // 'no-console': <str>,                               // Disallow output to console
      '@typescript-eslint/ban-ts-comment': <str>,           // Disallow directive comments (supported by TypeScript)
      '@typescript-eslint/no-inferrable-types': <str>,      // Disallow inferring types
      '@typescript-eslint/no-empty-function': <str>,        // Disallow functions to be empty
      '@typescript-eslint/no-non-null-assertion': <str>,    // Allow null checking in `!` operations 
      '@typescript-eslint/no-duplicate-enum-values': <str>, // Disallow defining an enum with multiple members initialized to the same value
    },
    files: [ ... ],                                         // List of files to include when linting
  },
  { ignores: [ ... ], }                                     // List of files to ignore when linting
);
```

</details>

### [Prettier]

Name: `prettierrc.cjs`

Use a common style guide to stop all the debates over styles. While using an unstructured framework like React it is important to keep standards while developing to avoid an unruly codebase. See more information on prettier configuration options on their documentation page [Configuration](https://prettier.io/docs/configuration)

<details>

<summary> DBUMT Prettier config </summary>

```
module.exports = {
  semi: <bool>,                    // Print semicolons at the end of statements
  trailingComma: <str>,            // Print a trailing comma in multi-line comma-separated syntactic structures
  singleQuote: <bool>,             // Use single quotes instead of double quotes
  printWidth: <int>,               // Set the line length the printer will wrap on
  tabWidth: <int>,                 // Number of spaces per indentation-level
  endOfLine: <str>,                // Set EOL standard between all systems
  arrowParens: <str>,              // Include parentheses around a sole arrow function parameter
};
```

</details>

### TypeScript

Name: tsconfig.json

Adds typing to JavaScript projects. TypeScript files get converted to JavaScript allowing it to be run on any browser. See more information on TypeScript configuration on [Compiler Options](https://www.typescriptlang.org/tsconfig/) page.

<details>

<summary> DBUMT TypeScript config </summary>

```
{
  "compilerOptions": {                      // Set how TypeScript should work in the project
    //                                      -- TYPE CHECKING --
    "strict":<bool>,                        // Set parsing mode and Strict options mode
    "noFallthroughCasesInSwitch": <bool>,   // Toggle errors on any switch cases (non-empty cases need to include break, return, or throw)
    "noUnusedLocals": <bool>,               // Toggle errors on unused local variables
    "noUnusedParameters": <bool>,           // Toggle errors on unused parameters
    //                                      -- MODULES --
    "allowImportingTsExtensions": <bool>,   // Toggle if files can import each other with TypeScript extensions (.ts, .mts, or .tsx)
    "module": <str>,                        // Set the module system for the program. 
    "moduleResolution": <str>,              // Set the module resolution strategy, should match the Node level
    "resolveJsonModule": <bool>,            // Allow importing modules with .json extension
    "paths": { ... },                       // Entries to re-map imports to lookup locations (relative to baseUrl if set or this config file)
    //                                      -- EMIT --
    "noEmit": <bool>,                       // Do not emit compiler output files like JavaScript source code
    //                                      -- INTEROP CONSTRAINTS --
    "esModuleInterop": <bool>,              // Set to true to fix import namespace object vs. module errors
    "isolatedModules": <bool>,              // Toggle warnings for single-file transpilation incorrect interpreting 
    "allowSyntheticDefaultImports": <bool>, // Allows imports on modules without default export specified
    //                                      -- LANGUAGE & ENVIRONMENT --
    "jsx": <str>,                           // Control how JSX constructs are emitted
    "lib": [ ... ],                         // List of library files to override TypeScript included defaults (defaults set by target)
    "moduleDetection": <str>,               // How Typescript determines if a file is a script or module
    "target": <str>,                        // Change what level of JavaScript features are downleveled or left intact (ES level)
    "useDefineForClassFields": <bool>,      // Toggle upcoming ECMA runtime behaviour
    //                                      -- PROJECTS --
    "tsBuildInfoFile": "<str>,              // Specify a file for incremental compilation information
    // "composite": <bool>,                 // Toggle enforcements on certain constraints to check if a project has been built yet
    //                                      -- COMPLETENESS --
    "skipLibCheck": <bool>,                 // Skip type checking of declaration files. Saves time during compilation
  },
  "include": [ ... ]                        // File names and patterns to include in the program
}

```

</details>

### [Vite]

Name: vite.config.ts

Consists of 2 major parts a dev server and a build command. The dev server has enhanced features such as hot module replacement. The build command bundles code with rollup and is pre-configures for optimized static assets for production. The Vite config file is resolved when attempting to run `vite` commands from the command line. See [Configuring Vite](https://vite.dev/config/) for more information.

<details>

<summary> DBUMT Vite config </summary>

```
export default defineConfig({
  plugins: [ ... ],            // List of (Rollup compatible) plugins to use. 
})
```

</details>

<!-- Link References -->
[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[Node.js]: https://nodejs.org/en
[React]: https://react.dev/
[Vite]: https://vite.dev/
[TypeScript]: https://www.typescriptlang.org/
[ESLint]: https://eslint.org/
[Prettier]: https://prettier.io/
