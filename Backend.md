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

To see more information on configuration files please see the linked service documentation and [[Configuration Specifications|Configuration Specifications]] for :
* [ESLint] - file: `eslint.config.js`
* [Prettier] - file: `prettierrc.cjs`
* [TypeScript] - file: `tsconfig.json`

<!-- Link References -->
[JavaScript]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[Node.js]: https://nodejs.org/en
[Express]: https://expressjs.com/
[TypeScript]: https://www.typescriptlang.org/
[ESLint]: https://eslint.org/
[Prettier]: https://prettier.io/
