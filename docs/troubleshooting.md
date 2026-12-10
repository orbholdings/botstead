# Botstead troubleshooting

- For an unavailable or asleep desktop, see [computer setup and troubleshooting](self-host-sandbox-providers.md#if-the-desktop-wont-open).
- For sign-in or password reset issues, see [account setup](self-host-accounts.md).

## MCP OAuth redirect mismatch

When you connect a service, it checks that the return address from Botstead exactly matches the address registered for the integration. If you maintain the integration, compare the callback shown in the error with the approved callback in the provider’s settings. Check the scheme, hostname, port and path. Use the address for the same environment you’re signing into. If the provider controls the registration, ask its operator to update it.

Don’t paste authorization codes, tokens, or client secrets into a GitHub issue. For details specific to a Rakazo installation, see the [upstream troubleshooting reference](https://github.com/elie222/rakazo/blob/main/docs/troubleshooting.md#mcp-oauth-redirect-mismatch).
