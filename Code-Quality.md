# Code Quality

All effort has been made to ensure the code and architecture of the DBUMT solution is of the highest quality.
Stories with testable features require unit tests to be created, and they are automatically run during all Pull Requests.
Best practices and standards are followed and enforced through continual peer-review and code-review.

## Tools

There are a number of tools used to aid code quality.

| Name                | Description |
| ------------------- | ----------- |
| Coding Standards    | Common standards for syntax and tooling is enforced for all languages used (JavaScript, TypeScript). |
| Linters             | All source code is parsed automatically using ESLint to ensure standardization through linting. ESLint is used for all TypeScript and JavaScript code. Linting issues block the merging of Pull Requests. |
| Unit Testing        | Automated tests to ensure functionality is valid and help with regression testing. These run when Pull Requests are opened or synchronized. |
| Functional Testing  | Test instructions are included with for each ticket to ensure new enhancements, features and bugs are manually tested by developers and product owners. |
| Integration Testing | Tests to verify connections between components and external resources |


<!---
Will have to add later if we decide to implement these features
| Code Climate) | Third-party tool to provide insight into the quality or maintainability of the code. |
| OWASP ZAP | Third-party tool to review code security quality. |
--->
