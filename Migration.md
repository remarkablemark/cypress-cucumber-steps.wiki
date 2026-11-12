## Table of Contents

- [4.0.0](#400)
- [3.0.0](#300)
- [2.0.0](#200)

## [4.0.0](https://github.com/remarkablemark/cypress-cucumber-steps/releases/tag/v4.0.0)

Update step "When I set environment variable" to use `Cypress.expose()` instead of `Cypress.env()`, which was removed in Cypress 16.

## [3.0.0](https://github.com/remarkablemark/cypress-cucumber-steps/releases/tag/v3.0.0)

| Removed Step | Replaced Step |
| --- | --- |
| I see element has attribute {string} equal to {string} | I see element attribute {string} equals {string} |
| I see element has attribute {string} containing {string} | I see element attribute {string} contains {string} |
| I see input has value | I see input value |
| I see input has value containing | I see input value contains |
| I see textarea has value | I see textarea value |
| I see textarea has value containing | I see textarea value contains |

## [2.0.0](https://github.com/remarkablemark/cypress-cucumber-steps/releases/tag/v2.0.0)

| Removed Step | Replaced Step |
| --- | --- |
| I get element by label text | I find element by label text |
| I get element by title | I find element by title |