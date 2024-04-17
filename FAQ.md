## How do I enable auto-completion in VS Code?

Please add this to settings.json.

```js
    "go.toolsEnvVars": {
        "GOOS": "js",
        "GOARCH": "wasm",
    },
```