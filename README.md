# claude-plugins

Personal [Claude Code](https://code.claude.com) plugin marketplace.

## Plugins

| Plugin | Description |
| --- | --- |
| [typescript-native-lsp](plugins/typescript-native-lsp) | TypeScript/JavaScript code intelligence using the official TypeScript 7 (typescript-go) language server |

## Install

Add the marketplace from GitHub, then install a plugin from it:

```bash
claude plugin marketplace add dylantf/claude-plugins
claude plugin install typescript-native-lsp@dylantf-plugins
```

Get new versions:

```bash
claude plugin marketplace update dylantf-plugins
```

Then run `/reload-plugins` in an open session, or start a new one.

## Local development

Add a local checkout as the marketplace instead of the GitHub repo. Claude
Code reads plugins straight from the checkout, so changes apply without
pushing or reinstalling:

```bash
claude plugin marketplace add ~/projects/claude-plugins
claude plugin install typescript-native-lsp@dylantf-plugins
```

Edits take effect after `/reload-plugins` or in a new session.

Add only one of the two sources on a machine. Both use the marketplace name
`dylantf-plugins`.

Check manifests after changing them:

```bash
claude plugin validate .
```

## Layout

```
.claude-plugin/marketplace.json   # marketplace "dylantf-plugins"
plugins/<name>/
  .claude-plugin/plugin.json      # plugin manifest
  ...                             # plugin components (.lsp.json, skills/, hooks/, ...)
```

To add a plugin, create `plugins/<name>/` with a `.claude-plugin/plugin.json`
and add an entry for it to `.claude-plugin/marketplace.json`.
