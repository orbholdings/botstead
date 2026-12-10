# Botstead cloud computer setup

## Use a computer in the hosted pilot

No E2B account or API key is needed to use the hosted pilot. Sign in to [Botstead](https://botstead.farmlyfe.co.uk/), open a bot chat, and select the bot name to open its side panel. Under **Computer**, select **Wake**. Once the desktop appears, use **Take control** if you want to interact with it yourself.

Bots in the same space can share a Team Computer. The pilot allows one active cloud computer per user. If a different computer is already active for your account, let its work finish before trying to wake another one. The computer can sleep when idle; wake it again to resume. Don’t assume the desktop is a backup of important files.

## If the desktop won’t open

- **Could not verify computer setup:** Refresh the workspace and check you’re still signed in. If the banner persists, include the exact error when you contact the Botstead operator. An account or provider setting may need checking.
- **Asleep:** Use **Wake**, and wait for the desktop to start.
- **noVNC says “Failed to connect to MetaMask”:** Try an extension-free browser profile. The desktop viewer does not need a wallet connection. Do not connect your wallet.
- **Still stuck:** Share the error, browser name and approximate time. Don’t attach credentials, private chats, or logs containing tokens.

## For self-hosted operators

The Botstead app source and installation package are not published in this repository yet. The hosted pilot uses a managed remote provider, separate from the application server. For an existing self-hosted deployment based on Rakazo, the [upstream provider reference](https://github.com/elie222/rakazo/blob/main/docs/self-host-sandbox-providers.md) documents provider options and environment variables.

For E2B, the deployment uses `SANDBOX_PROVIDER=e2b` and an `E2B_API_KEY` made available to the API and worker. Set credentials in your hosting platform’s secret settings, never in the repository. Use a separate provider key or project for production where practical, set spending controls at the provider, and test that a desktop can start and stop safely before inviting users. Workspace idle timers and computer limits are not spending limits.
