# Security

Microsoft takes the security of our software products and services seriously.

If you believe you have found a security vulnerability in this repository, **please do not report it through public GitHub issues.**

Report it to the Microsoft Security Response Center (MSRC) at [https://msrc.microsoft.com/create-report](https://msrc.microsoft.com/create-report). For more information, see [Microsoft's security policy](https://aka.ms/SECURITY.md).

## Security expectations for contributions

- Never commit secrets, tokens, tenant IDs, environment IDs, app IDs or `ms.config.json`.
- Sample data must be fictional. Use `contoso.example`-style names and addresses only.
- Prompts and samples must not instruct Copilot to weaken tenant governance (data policies, sharing limits, content security policy).
- Admin tools must default to read-only, and every write must be reversible, confirmed by the user and read back.
