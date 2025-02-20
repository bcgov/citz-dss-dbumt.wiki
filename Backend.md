# DBUMT Backend

## Language & Tools Used

| Name | Description/ Notes |
| ---- | ------------------ |
| [JavaScript] | Programming language. Object-oriented, lightweight, interpreted, dynamic.                 |
| [Node.js]    | JavaScript runtime environment. Create servers, web apps, command line tools and scripts. |
| [Express]    | Minimalist web framework for Node.js.                                                     |
| [TypeScript] | Strongly types programming language that builds on JavaScript                             |
| [ESLint]     | Statically analyze code to find and fix problems                                          |
| [Prettier]   | Opinionated code formatter. Sets formatting standards.                                    |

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
├── .prettier.cjs          // Prettier configuration file
├── .prettierignore.       // List of files to ignore when running Prettier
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
      'no-prototype-builtins': <str>,                       // Disallow calling some Object.prototype methods directly on objects
      // 'no-console': <str>,                               // Disallow output to console. NOTE - currently turned off. Will turn on when logging is set up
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

Name: `.prettier.cjs`

Use a common style guide to stop all the debates over styles. While using an unstructured framework like React it is important to keep standards while developing to avoid an unruly codebase. See more information on prettier configuration options on their documentation page [Configuration](https://prettier.io/docs/configuration)

<details>

<summary> DBUMT backend Prettier config </summary>

```
module.exports = {
  semi: <bool>,                    // Print semicolons at the end of statements
  trailingComma: <str>,            // Print a trailing comma in multi-line comma-separated syntactic structures
  singleQuote: <bool>,             // Use single quotes instead of double quotes
  printWidth: <int>,               // Set the line length the printer will wrap on
  tabWidth: <int>,                 // Number of spaces per indentation-level
  endOfLine: <str>,                // Set EOL standard between all systems
  arrowParens: <str>,              // Include parentheses around a sole arrow function parameter
  bracketSpacing:<bool>,           // Print spaces between brackets in object literals
};
```

</details>

### [TypeScript]

Name: tsconfig.json

Adds typing to JavaScript projects. TypeScript files get converted to JavaScript allowing it to be run on any browser. See more information on TypeScript configuration on [Compiler Options](https://www.typescriptlang.org/tsconfig/) page.

<details>

<summary> DBUMT backend TypeScript config </summary>

```
{
  "compilerOptions": {
    //                                           -- TYPE CHECKING --
    "strict": <bool>,                            // Parse mode. Affects all Strict options
    "noImplicitAny": <bool>,                     // Toggle errors when a variable's type can not be inferred
    "exactOptionalPropertyTypes": <bool>,        // Toggle optional properties to be defined as "undefined" without error
    //                                           -- MODULES --
    "baseUrl": <str>,                            // Set base directory to resolve bare specifier module names
    "module": <str>,                             // Set module system for the program
    "resolveJsonModule": <bool>,                 // Toggle allowing import modules with .json extension
    "moduleResolution": <str>,                   // Set module resolution strategy, support for ECMAScript imports and CommonJS require
    "paths": { ... },                            // Import lookup location relative to baseUrl (if included)
    //                                           -- EMIT --
    "outDir": <str>,                             // Set where files created by `tsc` command will be stored
    "sourceMap": <bool>,                         // Toggle source map files to be generated (debuggers can see original TypeScript file)
    "removeComments": <bool>,                    // Strips all comments when converting to JS
    //                                           -- INTEROP CONSTRAINTS --
    // "allowSyntheticDefaultImports": <bool>,   // Toggles allowing imports from modules without explicitly specified default export
    "esModuleInterop": <bool>,                   // Set how to convert commonJS modules into ES6 modules. (Need `require()` or not)
    "forceConsistentCasingInFileNames": <bool>,  // Standardizes case-sensitivity between systems
    //                                           -- LANGUAGE AND ENVIRONMENT --
    "emitDecoratorMetadata": <bool>,             // Toggle support for emitting type metadata
    "experimentalDecorators": <bool>,            // Toggle decorator support with TypeScript
    "target": <str>                              // Set what JS features to be downgraded
    //                                           -- COMPLETENESS --
    // "skipLibCheck": <bool>,                   // Skip type checking of declaration files (unsure if required)
  },
  "include": [ ... ],                            // Patterns to include in the program
  "exclude": [ ... ]                             // Patterns to skip when resolving `include`
}

```

</details>

<!-- Link References -->
[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[Node.js]: https://nodejs.org/en
[Express]: https://expressjs.com/
[TypeScript]: https://www.typescriptlang.org/
[ESLint]: https://eslint.org/
[Prettier]: https://prettier.io/
