# Mocha Report 

### Dependencias 

```
    "mocha": "^8.1.1",
    "mochawesome": "^6.1.1",
    "mochawesome-merge": "^4.1.0",
    "mochawesome-report-generator": "^5.1.0"
```

### Arquivo `cypress-spec.json`
```
{
    "baseUrl": "https://fakerestapi.azurewebsites.net/api/",
    "video": false,
    "experimentalSourceRewriting": true,
    "watchForFileChanges": true,
    "testFiles": "**/*.*spec.*",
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
  "scripts": {
    "mocha:merge": "mochawesome-merge > full_report.json",
    "mocha:generate": "marge full_report.json",
  }
```

### Arquivo `reporter-config.json`


```
{
    "reporterEnabled": "mochawesome",
    "mochawesomeReporterOptions": {
        "reportDir": "mochawesome-report",
        "quiet": true,
        "html": false,
        "overwrite": true,
        "json": true
    }
}
```