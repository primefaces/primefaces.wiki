# Visual Studio Code

## Prerequisites (Basic setup)

1. Complete [Building PrimeFaces Snapshots](https://github.com/primefaces/primefaces/wiki#building-primefaces-snapshots)
2. Complete [Visual Studio Code Quickstart](https://github.com/primefaces/primefaces-test/blob/master/vscode-quickstart.md)

## Checkstyle

1. Install [Checkstyle](https://marketplace.visualstudio.com/items?itemName=rianadon.vscode-java-checkstyle) extension in Visual Studio Code
2. In the Extensions settings change Checkstyle to the version you want like `"10.16.0"`. This will download the checkstyle JAR automatically.
3. Enable Checkstyle extension by configuring the following `.vscode\settings.json`:
```json
    "java.checkstyle.version": "10.16.0",
    "java.checkstyle.configuration": "C:\\dev\\primetek\\primefaces\\conf\\checkstyle.xml"
```

![image](https://github.com/primefaces/primefaces/assets/4399574/34a8de47-b93f-4dca-92e0-8d994a7f893b)

## Settings

Here is an example `settings.json` which configures PrimeFaces for CheckStyle, Java Formatting, and the ability to run the showcase locally without VSCode interfering with hot compilation on changes.

```js
{
    "java.compile.nullAnalysis.mode": "automatic",
    "java.completion.importOrder": ["java", "jakarta", "javax", "org", "com"],
    "java.checkstyle.version": "10.16.0",
    "java.checkstyle.configuration": "C:\\dev\\primetek\\primefaces\\conf\\checkstyle.xml",
    "java.format.settings.url": "C:\\dev\\primetek\\primefaces\\conf\\eclipse-checkstyle-formatter.xml",
    "java.sources.organizeImports.starThreshold": 5,
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.completion.favoriteStaticMembers": [
        "org.junit.jupiter.api.Assertions.*",
        "org.mockito.Mockito.*"
    ],
    "faces-intellisense.facesVersion": "jakarta-faces-4.0",
    "faces-intellisense.primeExtVersion": "primefaces-extensions-14.0.0",
    "faces-intellisense.primeVersion": "primefaces-14.0.0",
    "files.watcherExclude": {
        "**/primefaces-showcase/**": true
    }

}
```
