# Cucumber 

### Dependencias 

```
    "cypress-cucumber-preprocessor": "^1.12.0",
```

### Arquivo `cypress-cucumber.json`
```
{
    "baseUrl": "https://fakerestapi.azurewebsites.net/api/",
    "video": false,
    "experimentalSourceRewriting": true,
    "watchForFileChanges": true,
    "testFiles": "**/*.{feature,features}", 
    "reporter": "cypress-multi-reporters",
    "reporterOptions": {
        "configFile":"reporter-config.json"
    }
}
```

### Arquivo `cypress/plugin/index.js`

```
const cucumber = require('cypress-cucumber-preprocessor').default

/**
 * @type {Cypress.PluginConfig}
 */
module.exports = (on, config) => {
  on('file:preprocessor', cucumber())

}
```

### Arquivo `package.json`

**- Rodando testes da spec** 

```
    "cy:open:cucumber": "npx cypress open --config-file cypress-cucumber.json",
    "cy:run:cucumber": "npx cypress run --config-file cypress-cucumber.json --spec cypress/integration/Books.feature",
```

### Extenções do VS Code 

- Cucumber (Gherkin) Full Support

- Cuke Step Definition Generator

- Chai snippets

- ES6 Mocha Snippets


