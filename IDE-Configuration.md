# Visual Studio Code

## Prerequisites (Basic setup)

1. Complete [Buliding Primefaces Snapshots](https://github.com/primefaces/primefaces/wiki#building-primefaces-snapshots)
2. Complete [primefaces-test Visual Studio Code Quickstart](https://github.com/primefaces/primefaces-test/blob/master/vscode-quickstart.md)

## Checkstyle

1. Download latest [Checkstyle jar](https://github.com/checkstyle/checkstyle/releases/)
   - Path to the JAR will be used later; it's recommended that you move it into your Visual Studio Code directory
   - Note: this is not the same checkstyle JAR that will be in your .m2 repository after building PrimeFaces
2. Install [Checkstyle](https://marketplace.visualstudio.com/items?itemName=rianadon.vscode-java-checkstyle) extension in Visual Studio Code
3. Enable Checkstyle extension by configuring the following `.vscode\settings.json`:
```json
    "checkstyle.checkstylePath": "C:\\path\\to\\checkstyle-10.16.0-all.jar",
    "checkstyle.configurationPath": "C:\\path\\to\\primefaces-checkout\\primefaces\\conf\\checkstyle.xml",
```