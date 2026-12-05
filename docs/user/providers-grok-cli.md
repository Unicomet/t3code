# Grok CLI

Connect T3 Code to the installed Grok CLI and use the models it advertises through ACP.

## Set up Grok CLI

1. Install the official Grok CLI (`@xai-official/grok`) on the machine running your T3 Code server.
2. Sign in on that machine with `grok login` (use `grok login --device-auth` on a headless host), or add an `XAI_API_KEY` to the Grok CLI provider's environment in T3 Code.
3. In T3 Code, open **Settings → Providers**, add **Grok CLI**, and enable it. Set **Binary path** if `grok` is not on the server's `PATH`.

The provider checks the Grok CLI on the environment selected in Settings. Separate instances can use different `GROK_HOME` environment values to use separate Grok CLI accounts.

## Models and permissions

- The model picker uses Grok's current ACP model list. Selecting a model sends its native Grok model ID to the CLI harness; the default keeps the model selected by the Grok session.
- Reasoning options come from Grok's advertised model capabilities.
- T3 Code uses the Grok CLI's ACP agent mode and the permission mode selected for the thread.

If the provider reports that Grok is not logged in, run `grok login` on the server machine or configure `XAI_API_KEY` in the Grok CLI provider's **Environment** settings.
