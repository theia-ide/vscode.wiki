The following are the steps to publish `@theia/monaco-editor-core`:

* checkout the appropriate branch
* perform `yarn`
* perform `yarn compile`
* perform `yarn run gulp editor-distro`
* publish using `npm publish ./out-monaco-editor-core {options}`