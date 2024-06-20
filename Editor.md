## Visual Studio Code

### Prerequisites

- [Visual Studio Code](https://code.visualstudio.com/)
- [Cucumber (Gherkin) Full Support](https://marketplace.visualstudio.com/items?itemName=alexkrechik.cucumberautocomplete)

### Settings

Open [VS Code Command Palette](https://docs.github.com/en/codespaces/codespaces-reference/using-the-vs-code-command-palette-in-codespaces#accessing-the-vs-code-command-palette) with <kbd>F1</kbd> or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>.

Type:

```
Open User Settings (JSON)
```

Or type:

```
Open Workspace Settings (JSON)
```

Hit <kbd>Enter</kbd>.

Add the following to `settings.json`:

```json
{
  "cucumberautocomplete.steps": [
    "cypress/e2e/**/*.ts",
    "cypress/support/step_definitions/**/*.ts",
    "node_modules/cypress-cucumber-steps/**/*.ts"
  ],
  "cucumberautocomplete.syncfeatures": "cypress/e2e/**/*.feature"
}
```

Autocomplete and go to definitions should now be enabled for feature files.
