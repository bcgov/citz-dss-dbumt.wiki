# DBUMT Frontend

## Language & Tools Used

| Name | Description/ Notes |
| ---- | ------------------ |
| [JavaScript] | Programming language. Object-oriented, lightweight, interpreted, dynamic. |
| [React] | Build user interfaces from reusable components. |
| [Vite] | A build tool that provides faster and leaner development experience for web projects. |
| [TypeScript] | Strongly types programming language that builds on JavaScript |
| [ESLint] | Statically analyze code to find and fix problems |
| [Prettier] | Opinionated code formatter. Sets formatting standards. |
| [Kong Gateway] | Gateway tool for monitoring and controlling access |

## Directory

```
frontend
├── README.md          # Overview of frontend use and content
├── eslint.config.js   # Configuration file for eslint
├── gw-config.yaml     # Configuration file for Kong Gateway
├── index.html         # Main component for the frontend application
├── package.json       # Node package management, scripts, frontend application information
├── prettierrc.cjs     # Configuration file for prettier
├── src                # Application source folder. Holds all rendering files
│   ├── App.tsx        # Temp home page
│   ├── assets         # Folder to hold common files for interfaces
│   ├── index.tsx      # Entry point for application
│   ├── vite-env.d.ts  # Holds type definition for import.meta.env
│   └── ...            # More files and folders to be added
├── tsconfig.json      # Configuration file for Typescript
└── vite.config.ts     # Configuration file for Vite
```

## Configuration File Documentation

### [ESLint]

Name: `eslint.config.js`

Set configuration options for ESLint. Can add "built-in rules, how you want them enforced, plugins with custom rules, shareable configurations, which files you want rules to apply to, and more." See more information on the ESLint [Configuration Files](https://eslint.org/docs/latest/use/configure/configuration-files) page.

<details>

<summary> DBUMT frontend ESLint config </summary>

```
export default tseslint.config(
  { ignores: [] },                      // ignore specific directories from linting
  {
    extends: [],                        // extend from the default configs to use recommended rules
    files: [],                          // Override settings for these specific file types
    languageOptions: {                  // How to configure JavaScript for linting
      globals: { ...globals.browser},   // Enables all global variables
      parser: tseslint.parser,          // Use a parser for TypeScript
    },
    plugins: { } ,                      // Plugin name-value mapping
    rules: {                            // Contains configured rules. Will ignore files in `ignore` and include files in `files`.
      '<rulename>: [                    // Enable <rulename>
        'warn',                         // Set <rulename> severity
        { },                            // Set applicable extra configuration for <rulename>
      ],
    },
  },
)
```

</details>

### [Prettier]

Name: `prettierrc.cjs`

Use a common style guide to stop all the debates over styles. While using an unstructured framework like React it is important to keep standards while developing to avoid an unruly codebase. See more information on prettier configuration options on their documentation page [Configuration](https://prettier.io/docs/configuration)

<details>

<summary> DBUMT frontend Prettier config </summary>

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

<summary> DBUMT frontend TypeScript config </summary>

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

### [Kong Gateway]

Name: gw-config.yaml

Service provided by DSS APS team. This implementation of [Kong] is broken into two services the API Services Portal (administer and manage your APIs) and the API Directory (a place to share your APIs to other government developers). This service can be used to simplify reverse proxy, SSL certificate management, SSO, monitoring, analytics, and more. 

<details>

<summary> DBUMT Kong Gateway frontend config </summary>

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
