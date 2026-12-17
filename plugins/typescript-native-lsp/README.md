# typescript-native-lsp

Claude Code LSP plugin for TypeScript and JavaScript. It runs the official
TypeScript 7 (typescript-go) language server through `tsc --lsp --stdio`,
instead of the community `typescript-language-server` wrapper around
`tsserver`.

## Install

```bash
claude plugin marketplace add dylantf/claude-plugins
claude plugin install typescript-native-lsp@dylantf-plugins
```

## Requirements

A TypeScript 7+ compiler, either installed in the project or on `PATH`:

```bash
npm install -D typescript@^7
```

`@typescript/native-preview` (which provides `tsgo`) also works.

## How the server is found

`bin/tsgo-lsp` uses the first TypeScript 7+ `tsgo` or `tsc` it finds:

1. `$TSGO_LSP_BIN`, if set
2. `node_modules/.bin` in the project root
3. `node_modules/.bin` one directory down (e.g. `client/`)
4. `node_modules/.bin` in each parent directory
5. `PATH`

TypeScript 6 and earlier have no LSP mode and are skipped.

## Conflicts

Disable any other TypeScript LSP plugin (such as `typescript-lsp`) so that
only one server handles `.ts` files.
