# Source control and lifecycle

## The Git repository is the source of truth

Every Copilot Managed Runtime app has a Git repository. Builds and deployments come from real commits in it ([architecture](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/architecture)). You can use:

| Option | Good for |
|---|---|
| **Platform-managed repository** (default) | Makers and small teams; nothing to set up |
| **Your GitHub Enterprise Cloud repository** | Teams that need pull-request reviews, branch policies and their own CI |

## Lifecycle

```mermaid
flowchart LR
  Dev["ms app dev<br/>(local, live connectors)"] --> Commit[git commit + push]
  Commit --> Build[ms app build]
  Build --> Status[ms app build-status]
  Status --> Deploy[ms app deploy]
  Deploy --> Share[ms app share]
```

Commands are in the [CLI reference](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/apps/ms-cli-command-reference).

## Practices

- **Commit `ms.config.json` and `generated/` to your app's own repository**, never to a public sample repo like this one. They describe your app ID, environment and connectors.
- **Don't edit `ms.config.json` by hand.** Use `ms app add data-source`, `ms app set-setting` and similar commands.
- **Refresh generated code** after a connector changes: `ms app refresh data-source`.
- **Add a second owner** so the app isn't orphaned: `ms admin add owner`.
- **Keep the prompt with the code.** Save the prompt that produced the app (for example as `PROMPT.md`) so others can understand and regenerate it.
- **Small, reviewed changes.** With GitHub Enterprise Cloud, require a pull request review before deployment.
- **Test in a non-production environment first** when an app writes data.
