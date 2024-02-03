<details>
<summary>Table of Contents</summary>

- [Prerequisites](#prerequisites)
- [Install](#install)
- [Setup TypeScript](#setup-typescript-optional)
- [Setup Cypress](#setup-cypress)
- [Setup cypress-cucumber-preprocessor](#setup-cypress-cucumber-preprocessor)
- [Setup cypress-cucumber-steps](#setup-cypress-cucumber-steps)
- [Setup IDE](#setup-ide)

</details>

## Prerequisites

- [Node.js](https://nodejs.org/)
- [NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) or [Yarn](https://classic.yarnpkg.com/en/docs/install)

## Install

Dependencies:

- [cypress](https://www.npmjs.com/package/cypress)
- [@badeball/cypress-cucumber-preprocessor](https://www.npmjs.com/package/@badeball/cypress-cucumber-preprocessor)
- [@bahmutov/cypress-esbuild-preprocessor](https://www.npmjs.com/package/@bahmutov/cypress-esbuild-preprocessor)
- [cypress-cucumber-steps](https://www.npmjs.com/package/cypress-cucumber-steps)

Install with NPM:

```sh
npm install --save-dev cypress @badeball/cypress-cucumber-preprocessor @bahmutov/cypress-esbuild-preprocessor cypress-cucumber-steps
```

Or install with Yarn:

```sh
yarn add --dev cypress @badeball/cypress-cucumber-preprocessor @bahmutov/cypress-esbuild-preprocessor cypress-cucumber-steps
```

## Setup TypeScript (Optional)

Install with NPM:

```sh
npm install --save-dev typescript
```

Or install with Yarn:

```sh
yarn add --dev typescript
```

Create `cypress/tsconfig.json`:

```sh
mkdir -p cypress && touch cypress/tsconfig.json
```

Add to `cypress/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "esnext",
    "lib": ["dom", "esnext"],
    "moduleResolution": "nodenext",
    "strict": true,
    "skipLibCheck": true
  }
}
```

## Setup Cypress

[Open Cypress](https://docs.cypress.io/guides/getting-started/opening-the-app):

```sh
npx cypress open
```

Click **E2E Testing**:

![Cypress Testing Types](https://user-images.githubusercontent.com/10594555/227799620-b5ab45a1-b2f3-45d0-876e-ee0a48bd8837.png)

## Setup cypress-cucumber-preprocessor

Follow cypress-cucumber-preprocessor's [quick start](https://github.com/badeball/cypress-cucumber-preprocessor/blob/master/docs/quick-start.md).

If you're using TypeScript, update `cypress.config.ts`:

```ts
import { addCucumberPreprocessorPlugin } from '@badeball/cypress-cucumber-preprocessor';
// @ts-expect-error Cannot find module or its corresponding type declarations.
import { createEsbuildPlugin } from '@badeball/cypress-cucumber-preprocessor/esbuild';
// @ts-expect-error Module can only be default-imported using the 'esModuleInterop' flag
import createBundler from '@bahmutov/cypress-esbuild-preprocessor';
import { defineConfig } from 'cypress';

export default defineConfig({
  e2e: {
    // baseUrl: 'http://localhost:3000',
    specPattern: '**/*.feature',
    async setupNodeEvents(
      on: Cypress.PluginEvents,
      config: Cypress.PluginConfigOptions
    ): Promise<Cypress.PluginConfigOptions> {
      await addCucumberPreprocessorPlugin(on, config);
      on(
        'file:preprocessor',
        createBundler({ plugins: [createEsbuildPlugin(config)] })
      );
      return config;
    },
  },
  // defaultCommandTimeout: 5000,
  // retries: {
  //   runMode: 3,
  // },
});
```

If you're using JavaScript, update `cypress.config.js`:

```js
const { addCucumberPreprocessorPlugin } = require('@badeball/cypress-cucumber-preprocessor');
const { createEsbuildPlugin } = require('@badeball/cypress-cucumber-preprocessor/esbuild');
const createBundler = require('@bahmutov/cypress-esbuild-preprocessor');
const { defineConfig } = require('cypress');

export default defineConfig({
  e2e: {
    // baseUrl: 'http://localhost:3000',
    specPattern: '**/*.feature',
    async setupNodeEvents(on, config) {
      await addCucumberPreprocessorPlugin(on, config);
      on(
        'file:preprocessor',
        createBundler({ plugins: [createEsbuildPlugin(config)] })
      );
      return config;
    },
  },
  // defaultCommandTimeout: 5000,
  // retries: {
  //   runMode: 3,
  // },
});
```

## Setup cypress-cucumber-steps

Create a directory for the common step definitions:

```sh
mkdir -p cypress/support/step_definitions
```

If you're using TypeScript, create `cypress/support/step_definitions/index.ts`:

```sh
echo "import 'cypress-cucumber-steps';" > cypress/support/step_definitions/index.ts
```

If you're using JavaScript, create `cypress/support/step_definitions/index.js`:

```sh
echo "require('cypress-cucumber-steps');" > cypress/support/step_definitions/index.js
```

Now you can use `cypress-cucumber-steps` in your feature files:

```sh
mkdir -p cypress/e2e && touch cypress/e2e/example.feature
```

Update `cypress/e2e/example.feature`:

```gherkin
Feature: Example
  Scenario: Visit example site
    Given I visit "https://example.com/"
    Then I see text "Example Domain"
```

See the [docs](https://b.remarkabl.org/cypress-cucumber-steps) and [examples](https://github.com/remarkablemark/cypress-cucumber-steps/tree/master/cypress/e2e).

## Scripts

Create a `package.json` script:

```json
"cypress:open": "cypress open"
```

Which allows you to open Cypress with NPM:

```sh
npm run cypress:open
```

Or Yarn:

```sh
yarn cypress:open
```

## Setup IDE

[Set up your code editor.](Editor)
