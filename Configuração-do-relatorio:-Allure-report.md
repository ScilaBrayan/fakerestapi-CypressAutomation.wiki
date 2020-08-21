# Allure Report 

### Dependencias 

```
 npm install --save-dev @shelex/cypress-allure-plugin
```

### Arquivo `cypress.json`
```
{
    "baseUrl": "https://fakerestapi.azurewebsites.net/api/",
    "video": false,
    "testFiles": "**/*.*spec.*",
    "env": {
        "allure": true,
        "allureResultsPath": "allure-results"
    }
}
```

### Arquivo `cypress/support/index.js`

```
import './commands'
import '@shelex/cypress-allure-plugin';
// you can use require:
require('@shelex/cypress-allure-plugin');
```

### Arquivo `cypress/plugin/index.js`

```
const allureWriter = require('@shelex/cypress-allure-plugin/writer');

/**
 * @type {Cypress.PluginConfig}
 */
module.exports = (on, config) => {
  // `on` is used to hook into various events Cypress emits
  // `config` is the resolved Cypress config
}

module.exports = (on, config) => {
  allureWriter(on, config);
  return config;
};
```

### Arquivo `package.json`

**- Rodando testes da spec** 

```
  "scripts": {
    "clean:project": "rm -rf full_report.json mochawesome-report/** cypress/videos/** report-json/results/** allure-report/** allure-results/** || true",
    "cypress:open": "./node_modules/.bin/cypress open",
    "cypress:run": "./node_modules/.bin/cypress run --config-file cypress.json",
    "allure:generate": "allure generate",
    "allure:open": "allure open"
  }
```