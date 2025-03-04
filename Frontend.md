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

To see more information on configuration files please see the linked service documentation and [[Configuration Specifications|Configuration Specifications]] for :
* [ESLint] - file: `eslint.config.js`
* [Prettier] - file: `prettierrc.cjs`
* [TypeScript] - file: `tsconfig.json`
* [Vite] - file: 'vite.config.ts'
* [Kong Gateway] (APS team implementation of [Kong]) - file: `gw-config.yaml`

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
