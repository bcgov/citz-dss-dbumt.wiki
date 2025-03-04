# Overview

Configuration files allow developers to store data for applications that enable users to interact with those applications in a specific and purposeful way. Once a configuration file is implemented all environments are standardized.

DBUMT uses configuration files for the following services:
* [ESLint] - file: `eslint.config.js`
* [Prettier] - file: `prettierrc.cjs`
* [TypeScript] - file: `tsconfig.json`
* [Vite] - file: 'vite.config.ts'
* [Kong Gateway] (APS team implementation of [Kong]) - file: `gw-config.yaml`

See links above for documentation provided by the individual services. More specific information can be found below. 

## [ESLint]

Used with the frontend and backend builds. Set configuration options for ESLint. Can add "built-in rules, how you want them enforced, plugins with custom rules, shareable configurations, which files you want rules to apply to, and more." See more information on the ESLint [Configuration Files](https://eslint.org/docs/latest/use/configure/configuration-files) page.

<details>

<summary> DBUMT ESLint config </summary>

```
export default tseslint.config(
  { ignores: [ ... ] },                 // ignore specific directories from linting
  {
    extends: [ ... ],                   // extend from the default configs to use recommended rules
    files: [ ... ],                     // Override settings for these specific file types
    languageOptions: {                  // How to configure JavaScript for linting
      globals: { ...globals.browser},   // Enables all global variables
      parser: tseslint.parser,          // Use a parser for TypeScript
    },
    plugins: { } ,                      // Plugin name-value mapping
    rules: {                            // Contains configured rules. Will ignore files in `ignore` and include files in `files`.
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
  },
)
```

</details>

## [Prettier]

Used with the frontend and backend builds. Use a common style guide to stop all the debates over styles. While using an unstructured framework like React it is important to keep standards while developing to avoid an unruly codebase. See more information on prettier configuration options on their documentation page [Configuration](https://prettier.io/docs/configuration)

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
  bracketSpacing:<bool>,           // Print spaces between brackets in object literals
};
```

</details>

## [TypeScript]

Used with the frontend and backend builds. Adds typing to JavaScript projects. TypeScript files get converted to JavaScript allowing it to be run on any browser. See more information on TypeScript configuration on [Compiler Options](https://www.typescriptlang.org/tsconfig/) page.

<details>

<summary> DBUMT TypeScript config </summary>

```
{
  "compilerOptions": {                      // Set how TypeScript should work in the project
    //                                      -- TYPE CHECKING --
    "strict":<bool>,                        // Set parsing mode and Strict options mode
    "exactOptionalPropertyTypes": <bool>,   // Toggle optional properties to be defined as "undefined" without error
    "noImplicitAny": <bool>,                // Toggle errors when a variable's type can not be inferred
    "noFallthroughCasesInSwitch": <bool>,   // Toggle errors on any switch cases (non-empty cases need to include break, return, or throw)
    "noUnusedLocals": <bool>,               // Toggle errors on unused local variables
    "noUnusedParameters": <bool>,           // Toggle errors on unused parameters
    //                                      -- MODULES --
    "allowImportingTsExtensions": <bool>,   // Toggle if files can import each other with TypeScript extensions (.ts, .mts, or .tsx)
    "baseUrl": <str>,                       // Set base directory to resolve bare specifier module names
    "module": <str>,                        // Set the module system for the program. 
    "moduleResolution": <str>,              // Set the module resolution strategy, should match the Node level
    "resolveJsonModule": <bool>,            // Allow importing modules with .json extension
    "paths": { ... },                       // Entries to re-map imports to lookup locations (relative to baseUrl if set or this config file)
    //                                      -- EMIT --
    "outDir": <str>,                        // Set where files created by `tsc` command will be stored
    "sourceMap": <bool>,                    // Toggle source map files to be generated (debuggers can see original TypeScript file)
    "removeComments": <bool>,               // Strips all comments when converting to JS
    "noEmit": <bool>,                       // Do not emit compiler output files like JavaScript source code
    //                                      -- INTEROP CONSTRAINTS --
    "esModuleInterop": <bool>,              // Set to true to fix import namespace object vs. module errors
    "forceConsistentCasingInFileNames": <bool>,  // Standardizes case-sensitivity between systems
    "isolatedModules": <bool>,              // Toggle warnings for single-file transpilation incorrect interpreting 
    "allowSyntheticDefaultImports": <bool>, // Allows imports on modules without default export specified
    //                                      -- LANGUAGE & ENVIRONMENT --
    "emitDecoratorMetadata": <bool>,        // Toggle support for emitting type metadata
    "experimentalDecorators": <bool>,       // Toggle decorator support with TypeScript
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
  "exclude": [ ... ]                        // Patterns to skip when resolving `include`
}

```

</details>

## [Vite]

Used with the frontend build. Consists of 2 major parts a dev server and a build command. The dev server has enhanced features such as hot module replacement. The build command bundles code with rollup and is pre-configures for optimized static assets for production. The Vite config file is resolved when attempting to run `vite` commands from the command line. See [Configuring Vite](https://vite.dev/config/) for more information.

<details>

<summary> DBUMT Vite config </summary>

```
export default defineConfig({
  plugins: [ ... ],            // List of (Rollup compatible) plugins to use. 
})
```

</details>

## [Kong Gateway]

*** Not yet implemented. Will be used for frontend and backend. ***

Service provided by DSS APS team. This implementation of [Kong] is broken into two services the API Services Portal (administer and manage your APIs) and the API Directory (a place to share your APIs to other government developers). This service can be used to simplify reverse proxy, SSL certificate management, SSO, monitoring, analytics, and more. 

<details>

<summary> DBUMT Kong Gateway config </summary>

```
kind: GatewayService    # service configuration
name: <service name>
tags: [ns.<service ID>]
url: <forward client request to this URL>
protocol: <network protocol>
routes:
  - name: <name of route>
    tags: [ns.<service ID>]
    hosts:
      - <route that exposes the GatewayService at the new endpoint>
---
kind: DraftDataset     # provide metadata about the service for the API Directory
name: <name of dataset>
title: <gateway name>
organization: <ministry name>
organizationUnit: <branch>
notes: <Created by template configuration>
tags: [<tag names>]
license_title: <unsure>
security_class: <who can access>
record_publish_date: <gateway creation date>
---
kind: Product  # manage consumer access
name: <gateway name> API
dataset: <connect to dataset created above>
environments:
  - name: <environment name>
    active: <bool>
    approval: <bool>
    flow: <access control>
    services: [<name of gateway service>]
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
[Kong]: https://konghq.com/
[Kong Gateway]: https://mvp.developer.gov.bc.ca/docs/default/component/aps-infra-platform-docs/