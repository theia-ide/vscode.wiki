The following are the steps to publish `@theia/monaco-editor-core`:

### Build

* checkout the appropriate branch
* perform `yarn`
* perform `yarn compile`
* perform `yarn run gulp editor-distro`

### Pre-Release

* update `package.json` of `out-monaco-editor-core`:
  - update the `version` if needed.
  - update the license from `MIT` to `MIT and (Apache-2.0 or MPL-2.0)`
* update `ThirdPartNotices.txt` of `out-monaco-editor-core`:
  - we need to add an entry for `dompurify` in the notices: https://github.com/microsoft/vscode/blob/070de6c570b34b332f00d6b426ab000f2b71da55/ThirdPartyNotices.txt#L557-L939

### Publishing

* publish using `npm publish ./out-monaco-editor-core {options}`

### CQ

* we need to file a cq with the foundation (ex: https://gitlab.eclipse.org/eclipsefdn/emo-team/iplab/-/issues/4560)