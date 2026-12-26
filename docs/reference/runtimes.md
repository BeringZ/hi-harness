# Runtime support

hi harness 1.2.0 supports seven Harnesses. Development builds from `main` also add Gemini CLI, Qwen Code (`qwen`), and Kimi Code CLI (`kimi`). Once configured, any of them can power Main Chat.

![Codex, Claude Code, OpenCode, OpenClaw, Pi, Antigravity, and DeepSeek Harness.](../assets/readme/hero-en.webp)

## Desktop choices

Open **Settings → Runtime**, choose an available runtime and click **Set as runtime**. For first-time setup, [check the installation, sign-in and model](../guides/runtime-model.md#pick-a-starting-point).

## Available actions

Driver selection makes a runtime available for configuration. Its live capabilities determine whether a particular session supports an action. Inspect them before relying on that action in an integration.

## Bundled drivers

| Driver           | What you provide                                                               | Reference module                      |
| ---------------- | ------------------------------------------------------------------------------ | ------------------------------------- |
| Codex            | An existing Codex installation signed in to the intended account.              | `packages/harness-driver-codex`       |
| Claude Code      | The `claude` CLI with an active sign-in or API credentials.                    | `packages/harness-driver-claude-code` |
| OpenCode         | A compatible OpenCode 1.x CLI or a configured HTTP endpoint.                   | `packages/harness-driver-opencode`    |
| OpenClaw         | A reachable Gateway and the agent/profile binding required by the integration. | `packages/harness-driver-openclaw`    |
| Pi               | A compatible Pi CLI on the service host and a reachable model.                 | `packages/harness-driver-pi`          |
| Antigravity      | The Antigravity CLI (`agy`) and an authenticated CLI session.                  | `packages/harness-driver-antigravity` |
| DeepSeek Harness | The `dsh` CLI with a model provider and credentials configured.                | `packages/harness-driver-dsh`         |
| Qwen Code        | The `qwen` CLI with an existing provider configuration or sign-in.             | `packages/harness-driver-qwen-code`   |
| Kimi Code CLI    | An existing or Runtime-managed `kimi` CLI with an authenticated Kimi account.  | `packages/harness-driver-kimi`        |

See the [v1.2.0 driver list](https://github.com/hi-harness/hi-harness/blob/v1.2.0/distributions/public/harness.build.json). For a custom build, check `distributions/public/harness.build.json` in your checkout.

## Antigravity and Gemini CLI credentials

**Development builds** from `main` add the Gemini CLI driver (`packages/harness-driver-gemini`) and support separate saved keys for Antigravity and Gemini CLI. They also add Qwen Code (`packages/harness-driver-qwen-code`) over ACP. In v1.2.0, Antigravity uses the existing CLI sign-in.

Qwen Code reuses the provider configuration in `~/.qwen/settings.json`, environment variables, or its interactive `/auth` setup.

In **Settings → Runtime**, an administrator can save a separate Gemini API key for each CLI. The Runtime checks the new key against the Gemini model catalog before replacing the previous key. If the check fails, the previous key stays in use. To verify a model response, send a message using that runtime.

Antigravity verifies keys in a temporary directory. Chats use the host’s permission rules and session history. Verifying or using a key leaves the host’s saved CLI sign-in method unchanged. Gemini CLI uses a separate settings and session directory while its key is active. For a custom catalog endpoint, set `GOOGLE_GEMINI_BASE_URL` for Antigravity or `GEMINI_API_BASE_URL` for Gemini CLI.

Saving, replacing, or clearing a key refreshes new connections for that CLI, including profiles with a custom executable path. Clearing the key restores the original CLI environment and leaves the other CLI unchanged. An existing CLI sign-in can work without a saved key. Settings shows an unverified sign-in when it cannot confirm that login.

## Kimi Code CLI

**Development builds** from `main` add the Kimi Code CLI driver (`packages/harness-driver-kimi`) over ACP v1 stdio JSON-RPC (`kimi acp`). It is not part of v1.2.0.

- **Managed installation and `PATH` reuse**: By default, the Runtime Service checks for an existing `kimi` installation on the service host’s `PATH` first, then managed installations and standard user directories (including `~/.kimi-code/bin`). If no usable CLI is found, an administrator can select **Install** in onboarding or **Settings → Runtime** to download the official standalone `kimi` binary from `code.kimi.com` with SHA-256 checksum verification, progress reporting, and cancellation without modifying the host `PATH`. If no CLI is installed yet, model list requests return HTTP 503 with `harness_cli_missing`. An explicit profile `command` bypasses discovery (`unavailable` if missing). Discovery verifies the ACP `initialize` handshake (`agentInfo.name === "Kimi Code CLI"`, protocol version `1`) without sending a prompt.
- **In-app browser sign-in and terminal fallback**: On a local, single-owner Runtime host, **Sign in to Kimi** launches `kimi login --region mainland-cn|global` to open the browser, displays the parsed verification link and device code as a fallback without double-opening the browser, terminates the login process on cancel or dialog close, and invalidates cached Kimi status and models without restarting the Runtime Service. On remote or headless hosts, run the copyable `kimi login` command on the service host and select **Check again** (changes to local Kimi credentials and configuration refresh cached connections automatically). Model discovery alone does not confirm prompt entitlement; `AUTH_REQUIRED` (`-32000`) during `session/prompt` maps to `model_authorization_failed`. Never share credential files or paste API keys into hi harness for Kimi.
- **Models and thinking**: Models and per-model `thought_level` options (for example `low`/`high`/`max` or `on`/`off`) are discovered dynamically. Model selection is applied before thinking level and confirmed from the returned `configOptions`.
- **Attachments, approvals, and cancellation**: Image blocks are gated on `agentCapabilities.promptCapabilities.image`; text attachments use `resource_link`. Tool approvals default to `ask` with one-time decisions (`allow_once` / `reject_once`). Cancellation stops active turns without leaving the session unusable. `session/fork` is not currently enabled.
- **Session recovery**: After a Runtime restart, Main Chat and Goal conversations open fresh native sessions and rebuild context from persisted hi harness history. Side Chats can reuse the previous `nativeSessionId` through the shared ACP adapter. A disconnect does not automatically replay a prompt with an uncertain outcome.
