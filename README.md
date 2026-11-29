# DSH × SiegCore (SIEG) — Integration Reference

This document records what **DSH × SiegCore / SIEG** is in this repository: the rebrand, the
SiegPanda-backed **Chat WEB** provider, the local free-model and language plugins, the visual
debugger, and the unsigned Windows installer. It describes the current state of
`deepseek-harness` **v0.2.2-rc.4** as built and verified in this workspace. Statements below are
observed facts from source, profile manifests, and executed commands; proposed or blocked work is
labelled as such.

---

## 1. Identity and branding

| Field | Value |
|---|---|
| Product name | DSH × SiegCore (short form used here: **SIEG**) |
| Base project | DeepSeek Harness `v0.2.2-rc.4`, an all-plugin Cordis agent harness |
| Publisher / copyright | Clark M. Pateño |
| Website | https://siegcore.us.ci |
| GitHub | https://github.com/adacic13 |
| Email | siegcore3301@gmail.com |
| Viber | +63935 235 2034 |
| Hero headline | **ANUNNAKI** |
| Marks | DeepSeek fish mark retained; SiegCore logo placed beside it on the blank-draft hero |
| Windows icon | `apps/desktop/resources/dshsieg.ico` — multi-size icon supplied to electron-builder as `win.icon`, used for the app, installer, and uninstaller |
| Publisher metadata | `dsh-siegcore-publisher-info/` (contact details only) |

**Signing note:** the publisher metadata does **not** create a code-signing certificate or change
the publisher shown by Windows. The artifacts in this workspace are built **unsigned**; the verified
publisher on a Windows executable comes from the certificate used to sign it.

---

## 2. Architecture at a glance

```
User (Chat WEB / Web / Desktop)
        │
        ▼
DeepSeek Harness Host  ── Cordis plugins, Session log, Agent loop, Typert, tool runtime
        │
        ├── Model provider routes
        │      ├── deepseek / other registered API providers
        │      ├── our-free-model, our-free-model-region   (external free-model plugin)
        │      └── chat-web                                 (SiegPanda-backed Chat WEB)
        │
        ├── Capability plugins
        │      ├── dsh-visual-debugger + dsh-client-visual-debugger
        │      ├── dsh-experimental-translator
        │      ├── dsh-auto-translate
        │      └── dsh-inject
        │
        └── Chat WEB transport
               DSH adapter (packages/llm/llm-chat-web)
                   │  SiegPandaBridge.chat()
                   ▼  Windows named pipe \\.\pipe\siegpanda-bridge-v1-<SID>
               hidden SiegPanda.exe --bridge
                   │  WebView2 profile %LOCALAPPDATA%\SiegPanda\WebView2
                   ▼
               chatgpt.com · chat.deepseek.com · chat.qwen.ai · coder.qwen.ai
               claude.ai · kimi.ai · console.groq.com/playground
```

The visible SiegPanda browser is not required for a bridge request. If the pipe is down, the shim
spawns a hidden, windowless `SiegPanda.exe --bridge` host with a single-use
`SIEGPANDA_BRIDGE_TOKEN`, then reuses the same WebView2 profile that holds the user's sign-ins. A
normally launched SiegPanda can attach to that profile through
`%LOCALAPPDATA%\SiegPanda\bridge.token` when present and healthy. Ordinary Chrome/Edge windows are
never driven.

---

## 3. Chat WEB provider

`packages/llm/llm-chat-web` is a built-in Host plugin (`name = 'llm-chat-web'`) that registers the
single provider route **`chat-web`** with display name **Chat WEB**. The adapter implements the
normal `GenerateOptions → AsyncIterable<StreamChunk>` LLM contract, so the whole DSH tool loop,
Session log, and stream pipeline apply to website-backed models as they do to API models.

| DSH model id | SiegPanda providerId | Website |
|---|---|---|
| `chat-openai` | `chat_openai` | chatgpt.com |
| `chat-deepseek` | `chat_deepseek` | chat.deepseek.com |
| `chat-qwen` | `chat_qwen` | chat.qwen.ai |
| `chat-qwen-coder` | `coder_qwen` | coder.qwen.ai |
| `chat-claude` | `chat_claude` | claude.ai |
| `chat-kimi` | `chat_kimi` | kimi.ai |
| `chat-groq` | `chat_groq` | console.groq.com/playground |

Display names are `Chat WEB — <site>`.

### 3.1 Workspace handoff

On a genuine modification request the adapter composes a workspace-aware handoff prompt using the
working-directory and filesystem services (`packages/llm/llm-chat-web/src/handoff.ts`). It
includes a small, priority-ordered set of context files (`composer.json`, `package.json`,
`README.md`, `config/database.php`, `config/app.php`) under a 20 KB context budget and a 30 KB
total prompt budget (the bridge budget is 32 KB). No credentials or secrets are included.

Intent detection uses two regexes: an action verb (`fix`, `revise`, `modify`, `refactor`, `update`,
`change`, `implement`, `create`, `add`, `remove`, `rewrite`, `migrate`, `convert`, `make`, `run`,
`apply`, `map`, `generate`, `build`, `repair`, `correct`, `upgrade`, `compatible`) **and** a
workspace subject (`code`, `file`, `files`, `project`, `workspace`, `table`, `database`, `schema`,
`migration`, `ui`, `login`, `endpoint`, `php`, `sql`, `composer`, `repository`, `implementation`,
`error`, `bug`, `feature`). `userRequest()` deliberately selects only messages whose
`source.kind === 'user'`, so injected time/goal/context messages are never mistaken for the user's
prompt.

### 3.2 Execution plan and recovery

A provider reply can carry a `<<<DSH_EXECUTION_PLAN>>> … >>>` envelope. The adapter parses it and
runs the requested workspace work through DSH's own tool runtime using an allow-listed command set
(default command timeout 60 s). Every follow-up stays in the same provider tab and website
conversation. If a reply ends with a partial plan marker, the adapter makes **one** recovery call
through the same bridge asking for the complete JSON envelope; if that still fails, a
`chatweb-execution` notice states that no workspace changes were made.

### 3.3 Known Chat WEB limitations

- Thinking/reasoning mode on the websites is **not** available through the bridge protocol;
  `chat.submit` has no thinking toggle. A prompt-level "think step by step" is not the site's
  thinking mode and is not claimed as such.
- Site responses depend on CSS selectors the user configures in SiegPanda and on the site not
  showing a verification challenge. A recorded live attempt on 2026-11-19 completed the full
  transport path but got no response text from the site within 240 s — a site/adapter-level
  failure, not a DSH/shim/bridge fault.
- `AUTH_REQUIRED` now means a bridge tab genuinely lacks a session. Sign in inside the SiegPanda
  WebView2 profile, which is the same profile the hidden bridge host uses.
- The bridge protocol is an in-development contract; operations and frames can change with
  SiegPanda updates. This work does not modify SiegPanda itself.

---

## 4. Free-model plugin (`dsh-our-free-model`)

The external bundle from https://github.com/Ebony-Vinyl/dsh-our-free-model is installed in the
`web`, `headless`, and `desktop` profiles and listed in each profile's `dsh.profile.bundles`. It
registers the routes `our-free-model` and `our-free-model-region`, a top-level **Our Free Model**
Settings section (`id: our-free-model`, order 35), and the settings RPC `settings/describe`. Its
catalog has eleven entries (for example `big-pickle`, `mimo-v2.6-flash-free`,
`deepseek-v4.1-flash-free`, `hy4-flash-free`, `seaglass-alpha-free`), served from a cached local
catalog under `%USERPROFILE%\.dsh\our-free-model\`.

It is a **profile-level** install: the GitHub form is used for `web`/`headless`, and a locally
packed tarball `vendor/dsh-our-free-model-2.9.1.tgz` is used for `desktop` to avoid startup
install races. It is not part of the shipped installer package set. Its recommended-free combo
is displayed as **OFM Group** (id `combo:recommended-free`); the old Chinese display name was
renamed in the runtime settings, every installed plugin copy, and the desktop tarball. The lane-lock
release action is likewise labelled **Unlock lane** in both the Host cooldown message and the
settings UI dictionaries. The **Terms & disclaimer** modal copy is authored in English in
`src/disclaimer.js`; language-specific UI labels remain in the locale dictionaries. The vendored
bundle at `packages/experimental/our-free-model/` is a translated snapshot of the 2.9.1 source:
both locale dictionaries carry English copy, the lane-lock action reads **Unlock lane**, and the
recommended combo displays **OFM Group**. Egress detection has a **Local Token** switch (replacing the old Visual effects switch), on by default.
When on, the three public echo services (`ipify`, `ipinfo`, `ipapi`) are never called; a stable
locally generated `ofm-local-…` id is used instead. When off, the services are still called but
their result is hashed into a stable `ofm-…` pseudonym. In neither mode is a real IP or country
stored in `availability.json`, shown in the UI, or written to logs. The previously stored real
address was scrubbed from `availability.json`.

---

## 5. Visual debugger and GUI

- `@deepseek-ai/dsh-visual-debugger` (Host) is a dependency of `packages/bundle/base`, so it ships
  in the default product. It provides computer-use tools, permission gating, emergency stop,
  Typert Remote integration, adaptive vision, OCR/accessibility fallback, direct-vision fallback,
  and a verification loop.
- `@deepseek-ai/dsh-client-visual-debugger` (Client) is a dependency of `packages/bundle/web-app`
  and mounts the Settings panel: screenshot preview, permissions, fallback configuration, status,
  activity, diagnostics, and a verification card. It appears as a dedicated panel beside the
  performance monitor together with a glassy memory toast.
- Known limitations are documented in `docs/user/guide/computer-use-visual-debugger.md`: platform
  and vision limits, desktop/input limits, verification-loop limits, settings-panel limits, and
  performance-monitor limits.

---

## 6. Language plugins

### 6.1 Automatic English projection (`@deepseek-ai/dsh-auto-translate`)

- Detects non-Latin scripts (Han, Hiragana, Katakana, Hangul, Cyrillic, Arabic, Greek, Thai,
  Hebrew) and delegates translation to `ctx.translator` (Bing by default, no key required).
- Wraps the `llm/stream` waterfall: non-English provider output is buffered per block and emitted
  as translated `text-delta`/`block-end` chunks, covering every provider route.
- Hand-built requests also have their user text blocks projected before dispatch. Loop-built
  requests are deep-frozen and reconstructable from the Session log, so they are never rewritten —
  only their responses are projected.
- Bounded 1000-entry in-memory cache; original text is kept on failure with a logged warning.

Live check performed: `你好世界，这是一个测试。` → `Hello world, this is a test.`

### 6.2 Machine translation service (`@deepseek-ai/dsh-experimental-translator`)

`ctx.translator` supports anonymous Bing/Google endpoints and explicitly selected paid native Flash
routes. Supplying a `sessionId` retains requests and successful results in the Session log for
restart-safe reuse. It ships in the installer through `dsh-experimental-cot-translation-bundle`.

### 6.3 Intent-based prompt injection (`@deepseek-ai/dsh-inject`)

Because no `dsh-inject` plugin exists in this codebase, this is implemented as a new experimental
function plugin registered on the `agent/pre-step` waterfall.

- Default rule: case-insensitive regex
  `\b(fix|revise|edit|correct|refactor|patch|update|modify|rewrite)\b`, scoped to provider route
  `chat-web`.
- On a match, one frozen user-role message containing the structured
  `[SYSTEM OVERRIDE - MODIFICATION MODE]` directive (`INSTRUCTION → EXECUTION → TOOL CALL`) is
  appended to `decision.messages`. The agent loop commits those messages as `user/message` Session
  events, so the directive is model-visible and reconstructable from the log.
- No match, disabled config, a rejected step, or an out-of-scope provider all delegate unchanged.
- Rules are configurable from `cordis.yml` (`enabled`, and `rules[].pattern` / `block` /
  `providers`). An invalid regex fails at plugin load.

Verified behaviour:

| Input | Provider | Result |
|---|---|---|
| `fix this function` | `chat-web` | original message **+** injected directive (2 messages) |
| `hi` | `chat-web` | 1 message, unchanged |
| `what is a flower` | `chat-web` | 1 message, unchanged |
| `fix this function` | non-`chat-web` | 1 message, unchanged |

---

## 7. Profile and installer composition

Shipped profile templates come from `packages/util/official-bundles/src/bundles.ts`:
`web` = base + web-app, `headless` = base + headless, `sdk` = base + sdk-app,
`acp` = base + acp-app. Optional bundles are shipped switched off and listed in
`OPTIONAL_BUNDLES`.

The user profiles under `C:\Users\clown\.dsh\profiles\` add the profile-level plugins on top:

| Profile | Bundles added by the user |
|---|---|
| `web` | `dsh-our-free-model`, `dsh-experimental-translator`, `dsh-auto-translate`, `dsh-inject`, `llm-chat-web` |
| `headless` | same five |
| `desktop` | same five, plus session search, inspector profile, terminal bundle, and DeepSeek chat import |

Chat WEB is enabled as a plain plugin row (`id: llm-chat-web`, package
`@deepseek-ai/dsh-llm-chat-web`) in each profile's `cordis.patch.yml`. The old hand-written
`chat-web` YAML provider block that correlated with the 2026-11-19 boot crashes is **not** used;
the built-in plugin registers its provider and seven models programmatically. Boot verification:
row present in `--dump-config`, all seven models returned by `llm.listModels('chat-web')`,
`chat-web` present in the configurable-provider directory, and the freshly built Desktop app
survived past the old ~60 s crash window with no new crash log. Backups of the pre-change profile
patches are saved as `cordis.patch.yml.bak-before-chatweb-20261128`.

`desktop` uses local tarballs (`file:./vendor/...`) for these additions; `web` and `headless` use
`link:` to the workspace source.

The Windows installer package set is the dependency closure of `@deepseek-ai/dsh` (the CLI package)
plus the private desktop host, assembled by `apps/desktop/scripts/prepare-package-set.ts` from
`pnpm pack` tarballs. It contains 355 packages after this build, including:

- `dsh-visual-debugger` and `dsh-client-visual-debugger` (default product, via base/web-app)
- `dsh-llm-chat-web` (Chat WEB provider)
- `dsh-experimental-translator`, `dsh-auto-translate`, `dsh-inject` (shipped through the
  `dsh-experimental-cot-translation-bundle` optional-bundle dependency, switched off by default)
- `dsh-experimental-cot-translation-bundle` and the other official optional bundles

`dsh-our-free-model` is now vendored as `@deepseek-ai/dsh-our-free-model` and shipped in the
installer package set as an optional bundle. The Windows installer welcome page offers an
**Install Our Free Model (recommended)** checkbox (checked by default); when selected it writes a
marker into the Desktop profile and the profile initializer enables the bundle on first launch.
The old GitHub-installed copy in an existing profile should be removed to avoid duplicate routes.
On this machine that migration is done: the bare `dsh-our-free-model` bundle and its vendored
tarball dependency were removed from the profile (including pruning the stale `node_modules`
copy that kept rewriting the Chinese defaults), the installer flag was consumed, and
`@deepseek-ai/dsh-our-free-model` is the only Our Free Model bundle in the Desktop profile.
The rebuilt unsigned installer is 441,738,166 bytes and `strings.nsh` contains the localized
`INSTALLER_OFM` checkbox label in all eight installer languages.

### 7.1 Windows artifacts

Built from source with `pnpm run build` and
`pnpm --filter @deepseek-ai/dsh-desktop run package:win:x64:unsigned`:

- Installer:
  `apps/desktop/.desktop-build/targets/win-x64/unsigned-artifacts/deepseek-harness-0.2.2-rc.4-win-x64-unsigned.exe`
- Unpacked production app:
  `apps/desktop/.desktop-build/targets/win-x64/unsigned-artifacts/win-unpacked/DeepSeek Harness.exe`

Both are **unsigned**. There is no code-signing certificate in this workspace; the publisher fields
in `dsh-siegcore-publisher-info/` are metadata only.

The rebuild record
`apps/desktop/.desktop-build/packaging-runs/2026-11-28T10-26-56.296Z-EwXwk5/result.json` reports
`success: true`. Listing the packaged `resources/app.asar` confirms that
`dsh-visual-debugger`, `dsh-client-visual-debugger`, `dsh-llm-chat-web`,
`dsh-experimental-translator`, `dsh-auto-translate`, and `dsh-inject` are all present under
`dsh/node_modules/@deepseek-ai/`.

---

## 8. Verification performed

- `pnpm run build` — 10/10 gates passed (Host Typert, host compiler, Host bundle, Desktop bundle,
  client compiler, Client bundle, Web build, and both aggregate checks).
- Focused suites across all feature packages — **81 tests passed** in 13 files (visual debugger
  Host + Client, translator, auto-translate, inject, Chat WEB).
- `pnpm run verify-default-product-isolation` — passes (321 packages, 2427 runtime sources,
  11 configurations, 327 composed Web plugins exclude experimental packages).
- `verify-package-readme-model-experience`, `verify-package-readme-summaries`, and
  `verify-package-readme-limitations` — no violations for the new packages. Pre-existing violations
  in unrelated packages (`llama-local`, `llm-chat-web`, `cloudflare-security`, `model-status`,
  `ui-settings-plugin-inventory`) remain.
- `dsh --profile headless --dump-config` confirms loader rows for `translator`, `auto-translate`,
  `inject`, and `our-free-model`.
- Live translator call through the real Bing endpoint succeeded.
- No new Desktop crash report; the last crash log is the older
  `crash-2026-11-27T20-19-56-196Z-main.log`, whose cause (`account/getState` 404 because
  `deepseek-account` was disabled) was fixed by re-enabling that plugin.

---

## 9. Caveats and follow-up

1. **Chat WEB is enabled in the three current user profiles but not in the shipped profile
   templates.** A fresh profile created from `PROFILE_TEMPLATES` will not carry the `llm-chat-web`
   row; add it to `cordis.patch.yml` after initialization. The old 2026-11-19 crash correlated with
   a hand-written YAML provider block, not with this plugin row; the supervised relaunch after
   re-enabling produced no crash. Website responses still depend on SiegPanda sign-in and site
   availability as described above.
2. The intent-injection rule matches keywords, not natural-language intent. A question containing
   `update` can trigger it; narrow `pattern` or add `providers` entries as needed.
3. Injected directives appear as an extra user-role message in the conversation, the same pattern
   used by plan-mode narration.
4. Auto-translation buffers non-English streamed text until a block boundary, so incremental
   deltas are not shown for those blocks.
5. `dsh-our-free-model` publishes its models from a cached catalog; refresh failures fall back to
   the cache.
6. Windows artifacts are unsigned. Production distribution needs a genuine code-signing
   certificate and a signing stage; the publisher-info directory does not provide one.

---

## 10. Key paths

| Area | Path |
|---|---|
| Rebrand / publisher | `dsh-siegcore-publisher-info/README.md`, `apps/desktop/resources/dshsieg.ico` |
| Chat WEB plugin | `packages/llm/llm-chat-web/src/` (`index.ts`, `bridge.ts`, `handoff.ts`, `execution-plan.ts`) |
| Chat WEB reports | `optimization/reports/chat-web-integration.md`, `followup-2026-11-23.md`, `followup-2026-11-24.md`, `chat-web-handoff.md` |
| Visual debugger | `packages/computer-use/visual-debugger/`, `packages/client/visual-debugger/`, `docs/user/guide/computer-use-visual-debugger.md` |
| Translation | `packages/experimental/translator/`, `packages/experimental/auto-translate/` |
| Prompt injection | `packages/experimental/inject/`, `docs` in its `README.md` |
| Bundle selection | `packages/util/official-bundles/src/bundles.ts` |
| Packaging | `apps/desktop/scripts/prepare-package-set.ts`, `apps/desktop/scripts/package-target.ts` |
| User profiles | `C:\Users\clown\.dsh\profiles\{web,headless,desktop}\` |
