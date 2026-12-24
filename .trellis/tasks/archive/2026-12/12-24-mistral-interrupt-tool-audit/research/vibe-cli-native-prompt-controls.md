# Research: Vibe CLI native prompt and tool controls

- Query: Which native Vibe 3.2.0 inputs can change the Core prompt, filesystem, sleep, discovery, or catalog placement?
- Scope: Official Vibe source, its pinned target-runtime dependency, and the current plugin integration.
- Date: 2026-12-24.

## Findings

The default local ACP path exposes no native input for the four requested Core controls.
Its builder fixes stock guidance, enables the filesystem, and leaves programmatic calling and sleep enabled.
The public prompt selector changes the use-case instructions inside the generated system message.
It does not replace the complete system message.

An exhaustive answer needs one exception.
The native `experimental_target_runtime` setting selects another runtime for new sessions.
That runtime defaults to no stock intro or autonomy section.
Its pinned dependency also reads an internal environment variable for prompt-template overrides.
This exception prevents a distribution-wide claim that no environment input can change prompt text.
However, the target runtime supplies no MCP bridge for the plugin.
It also retains filesystem tools, sleep, and discovery registration under Vibe's target configuration.

For the current local MCP bridge, keep Vibe's generated `messages[0]` unchanged.
The inspected local path has no native control that matches removal of the requested Core sections.

### Source identity and citation keys

`V:` means the official `mistralai/mistral-vibe` source at commit `4f1f29beb9586757b1015728913f842bfb1f9def`.
The package declares version `3.2.0` at `V:pyproject.toml:3` and `V:vibe/__init__.py:12`.
The script bindings occur at `V:pyproject.toml:174` through `:177`.
The source came from the [pinned official archive](https://codeload.github.com/mistralai/mistral-vibe/tar.gz/4f1f29beb9586757b1015728913f842bfb1f9def).
The [official package metadata](https://raw.githubusercontent.com/mistralai/mistral-vibe/4f1f29beb9586757b1015728913f842bfb1f9def/pyproject.toml) also identifies this version.

`L:` expands to `V:harness/runtimes/python/python/mistralai_vibe_local_harness/`.
`C:` expands to `V:harness/core/src/core/`.
Each citation gives an exact source path and its original line number after expansion.

`H:` means `mistralai/vibe/harness/` inside the pinned `mistralai-vibe-harness==0.1.28` wheel.
Vibe pins this dependency at `V:pyproject.toml:77` and `V:uv.lock:1298`.
This audit read the [official macOS ARM64 wheel](https://files.pythonhosted.org/packages/28/1d/c6286ae90d9d9b46d37ea705b8c2bfe006550f075ad539fbe12693853526/mistralai_vibe_harness-0.1.28-cp312-abi3-macosx_11_0_arm64.whl) in memory.
`V:uv.lock:1313` identifies that artifact.
Its Python files use compact source formatting. Their line citations refer to that formatting.

### Verdict by input channel

Here, “disable” means removal from Core schemas, callable routes, or the generated inventory.
A runtime permission denial does not meet that condition.

| Channel | Checked Files | Can disable/change stock guidance? | Can disable `file_system`? | Can disable `self`/sleep? | Can disable `search_tool_functions`? | Exact `file:line` |
| --- | --- | --- | --- | --- | --- | --- |
| CLI arguments | ACP entrypoint, Python launcher, Rust CLI parser, app-server parser | **No** on the local ACP path. Ordinary `vibe` has a use-case prompt file option. | **No** | **No** | **No** | `V:vibe/acp/entrypoint.py:44`, `:83`. `V:vibe/cli/launcher.py:44`. `V:vibe/cli-rust/src/cli.rs:112`. `V:vibe/app_server/stdio.py:107`. |
| Environment | Environment layer, full config schema, all environment reads in the requested trees, target dependency | **No** on the local path. **Yes, target only:** runtime selection omits stock intro/autonomy. A shipped internal variable changes target prompt templates. | **No**. Target template changes do not remove routes. | **No** | **No**. Description changes do not remove registration. | `V:vibe/core/config/layers/environment.py:23`, `:163`. `V:vibe/core/config/vibe_schema.py:1306`. `H:runtime/session/internal_overrides.py:4`, `:7`. `H:runtime/session/runtime.py:140`. |
| Config TOML and agent TOML | Complete Vibe schema, agent key filter, config layers, session builders | **No** local Core override. **Partial yes:** config selects the target runtime. Agent TOML cannot select that runtime. | **No**. Tool filters can deny execution. | **No** | **No** | `V:vibe/core/config/vibe_schema.py:1013`, `:1306`, `:1450`. `V:vibe/core/agents/models.py:97`. `V:vibe/app_server/_runtime.py:2327`, `:2356`, `:2372`. |
| ACP JSON-RPC and `_meta` | Every implemented ACP method, extension dispatcher, extension notification, command controller | **No** direct Core control. Agent switching can change use-case instructions. | **No** | **No** | **No** | `V:vibe/acp/agent.py:593`, `:671`, `:800`, `:1230`, `:1336`, `:1550`. `V:vibe/acp/commands/controller.py:120`. |
| `system_prompt_id` and prompt composition | Prompt loader, runtime product instructions, Core prompt and catalog builders | **No** for Core guidance. **Yes** for the use-case text. | **No** | **No** | **No** | `V:vibe/app_server/_runtime.py:323`, `:386`, `:2301`. `C:prompt/system.rs:60`, `:73`, `:89`. `C:features/catalogs.rs:27`, `:43`. |

### Exact local runtime construction

The following extract is verbatim from `V:vibe/app_server/_runtime.py:2327` through `:2387`.
The [pinned source](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/_runtime.py#L2327) provides the complete surrounding function.

```python
                    settings=RustHarnessSettings(
                        prompts=RustPromptSettings(guidance="stock"),
                        turn=RustTurnSettings(
                            max_iterations=max_iterations,
                            # A cut-off answer is discarded and asked for again
                            # with feedback, at most this many times a turn.
                            output_limit_recovery=(
                                RustRetryOutputLimitRecovery(
                                    max_retries=config.output_limit_retries
                                )
                                if config.output_limit_retries > 0
                                else RustDisabledOutputLimitRecovery()
                            ),
                        ),
                        context=RustContextSettings(
                            compaction=RustAutomaticCompactionPolicy(),
                            model_facts=rust_model_facts(model_facts.agent),
                            compaction_model_input_modalities=(
                                _compaction_model_input_modalities(
                                    model_facts.agent, model_facts.compaction
                                )
                            ),
                        ),
                        tools=RustToolSettings(
                            # The local Runtime answers `self.wait` from committed
                            # Session input (steering, child results, process
                            # completions). Core offers the direct `wait` tool only
                            # when subagents or background processes are enabled.
                            model_wait=RustEnabledModelWait(),
                            programmatic=RustProgrammaticToolSettings(
                                max_effects=128,
                                max_operations=1024,
                                max_elapsed_ms=60_000,
                                max_sleep_ms=30_000,
                            ),
                            subagents=(
                                RustEnabledAgentTools(conversation_forking=False)
                                if config.enable_subagents
                                else RustDisabledRuntimeToolFeature()
                            ),
                            background_processes=(
                                RustEnabledRuntimeToolFeature()
                                if config.enable_background_processes
                                else RustDisabledRuntimeToolFeature()
                            ),
                            file_system=FILE_SYSTEM,
                            command_environment=command_environment,
                            large_output=RustFilesystemLargeOutputPolicy(
                                max_output_tokens=_LARGE_OUTPUT_MAX_TOKENS,
                                model_visible_output_tokens=_LARGE_OUTPUT_VISIBLE_TOKENS,
                            ),
                            bash_timeout=bash_timeout,
                            bash=RustBashSettings(
                                descriptions=(
                                    RustEnabledRuntimeToolFeature()
                                    if config.experimental_enable_bash_descriptions
                                    else RustDisabledRuntimeToolFeature()
                                )
                            ),
                        ),
                    ),
```

`L:vibe/_file_tools.py:34` supplies the imported constant:

```python
FILE_SYSTEM = RustEnabledFileSystem(read_file=RustReadFileSupport(images="native"))
```

`RustProgrammaticToolSettings.mode` and `.sleep` both default to `"enabled"` at `L:protocol.py:573` through `:579`.
The builder supplies neither field.
`RustContextSettings.catalogs` defaults to omission at `L:protocol.py:554`.
Core then selects `system_prompt` placement at `C:features/catalogs.rs:27`.

The builder reads config for subagents, background processes, and bash descriptions.
It reads no config, flag, or environment value for stock guidance, filesystem enablement, programmatic mode, or sleep.

### CLI entrypoints and every ACP argument

The normal ACP parser accepts these options:

| Option | Effect | Evidence |
| --- | --- | --- |
| `-h`, `--help` | Show argparse help. The parser keeps argparse's default help option. | `V:vibe/acp/entrypoint.py:45` |
| `-v`, `--version` | Print the package version. | `V:vibe/acp/entrypoint.py:46` |
| `--setup` | Run credential setup through the Rust CLI, then exit. | `V:vibe/acp/entrypoint.py:49`, `:54`, `:108` |

There are no positional arguments or additional normal ACP flags.
The parser calls `parse_args()`, rather than accepting unknown flags, at `V:vibe/acp/entrypoint.py:50`.

Before that parser, `main()` recognizes three internal process modes:

| Internal first argument | Destination | Evidence |
| --- | --- | --- |
| `--internal-posix-pty-helper` | POSIX process trampoline. It reads process descriptors and a launch request. | `V:vibe/acp/entrypoint.py:36`, `:88`. `L:vibe/_processes/_posix_helper.py:20`, `:28`. |
| `--internal-background-worker` | Named background jobs. Remaining arguments identify job-set modules. | `V:vibe/acp/entrypoint.py:96`. `V:vibe/app_server/_background_worker_process.py:28`, `:44`. |
| `--setup-app-server` | App-server mode for the frozen setup bundle. | `V:vibe/acp/entrypoint.py:34`, `:103`. `V:vibe/app_server/stdio.py:107`. |

These modes do not run the ACP prompt session.
The app-server parser accepts help, `--multiplex`, `--agent-socket`, `--additional-builtin-plugin-root`, and `--cli-plugins`.
It exposes no requested Core control at `V:vibe/app_server/stdio.py:107` through `:135`.

The `vibe/cli/` tree contains one launcher entrypoint and audio support modules.
Its launcher forwards arguments to `vibe-rs` at `V:vibe/cli/launcher.py:44` through `:81`.
The ordinary Rust CLI defines `--system-prompt-file` at `V:vibe/cli-rust/src/cli.rs:112`.
It reads that file at `:514` and stores the text in `HeadlessOptions.system_prompt` at `:529`.
It also accepts `--enabled-tools` and `--disabled-tools` at `:168` through `:174`.
Those flags are not ACP flags.
Their downstream behavior remains the use-case prompt and tool-permission behavior described below.

### Environment coverage and actual bindings

The audit searched all four requested trees for `os.environ`, `os.getenv`, `env::var`, `VIBE_`, and `MISTRAL_`.
It also checked `var_os`, imported environment functions, and the dynamic config environment layer.
The complete search included tests. The table below identifies the production readers and the one Rust test reader.
No process environment values or credentials were read.

The environment layer dynamically creates fields from `VibeConfigSchema.model_fields`.
It uses prefix `VIBE_`, case-insensitive names, and nested delimiter `__`.
See `V:vibe/core/config/layers/environment.py:23`, `:79`, and `:163`.
Thus, absence of a literal environment-variable name alone does not prove absence of a control.
The complete schema and its consumers establish the local-path conclusion.

| Checked source | Environment purpose | Exact `file:line` |
| --- | --- | --- |
| ACP entrypoint and authentication | Save the initial environment, load dotenv, and select credential sources. | `V:vibe/acp/entrypoint.py:130`. `V:vibe/acp/auth.py:161`, `:189`. |
| ACP logger | Read `VIBE_ACP_LOGGING_ENABLED`. | `V:vibe/acp/acp_logger.py:24`, `:31`. |
| Config environment layer | Parse schema fields from `VIBE_*`. | `V:vibe/core/config/layers/environment.py:23`, `:79`, `:163`. |
| Config schema | Read dotenv and record injected credential origins. | `V:vibe/core/config/vibe_schema.py:184`, `:191`. |
| Config key checks | Validate `VIBE_STRICT_CONFIG`. | `V:vibe/core/config/_setting_keys.py:186`, `:206`. |
| Config models | Read a configured API-key environment name. | `V:vibe/core/config/models.py:423`. |
| Session config cache | Include the environment in cache invalidation. | `V:vibe/app_server/_session_config_cache.py:230`. |
| Provider credentials and auth views | Read AWS credentials and describe the selected provider credential source. | `V:vibe/app_server/_provider_credentials.py:729`. `V:vibe/app_server/_provider_auth.py:448`, `:473`. |
| Credential command | Select `COMSPEC` on Windows. | `V:vibe/app_server/_credential_command.py:195`. |
| Session titles | Read `VIBE_TEST_DISABLE_AUTO_TITLE`. | `V:vibe/app_server/_session_titler.py:48`, `:51`. |
| Main runtime | Copy environment values into command execution. | `V:vibe/app_server/_runtime.py:2535`. |
| Background worker | Pass the selected `VIBE_HOME` to its child. | `V:vibe/app_server/_background_worker.py:267`. |
| Local Harness host | Read `MISTRAL_VIBE_SESSION_ROOT` for storage. | `L:vibe/_host.py:7100`. |
| Harness SSL | Read `SSL_CERT_FILE` and `SSL_CERT_DIR`. | `L:vibe/_ssl.py:152`. |
| Sandbox helper | Pass command environments, consume a process-server token, and select process-state storage. | `L:vibe/_sandbox_helper.py:1766`, `:2530`, `:2740`, `:2843`, `:3282`, `:3683`, `:3856`. |
| Shell tools | Merge inherited and configured command environments. | `L:vibe/_shell_tools.py:356`, `:395`. |
| Foreign hooks | Pass environment values and select the command shell. | `L:vibe/_foreign_hooks.py:504`, `:508`. |
| Rust checkpoint test | Read `UPDATE_CHECKPOINT_FIXTURES`. This is test code. | `C:checkpoint/fixture_tests.rs:35`. |
| Vibe home dependency | Select the config, prompt, and agent root through `VIBE_HOME`. | `V:vibe/utils/vibe_home.py:11`. `V:vibe/core/paths/_vibe_home.py:16`. |
| Ordinary CLI launcher | Select the app-server command, invocation name, and source-build flags. | `V:vibe/cli/launcher.py:36`, `:55`, `:137`, `:165`. |
| Build backend | Read `VIBE_EXTERNAL_HARNESS` for editable packaging. This is not a runtime prompt switch. | `V:build_backend/maturin_backend.py:1`, `:68`. |
| Target dependency | Read the internal prompt-override file path. This reader belongs to the target runtime. | `H:runtime/session/internal_overrides.py:4` through `:10`. |

For example, `VIBE_SYSTEM_PROMPT_ID` reaches the use-case selector.
`VIBE_ENABLED_TOOLS` and `VIBE_DISABLED_TOOLS` reach ordinary tool filters.
`VIBE_EXPERIMENTAL_TARGET_RUNTIME` selects the target runtime.
The dynamic layer has no schema field for local Core guidance, filesystem mode, programmatic mode, sleep, or catalog placement.
`VIBE_KEEP_AWAKE` controls machine sleep, not `tools.self.sleep`.
See `V:vibe/core/config/vibe_schema.py:1450`, `:1030`, `:1306`, and `:1518`.

### Config, agent profiles, and every relevant builder

The config stack uses one effective `VibeConfigSchema`.
Its layers include defaults, model catalog, GrowthBook, user TOML, project TOML, environment, overrides, agent profile, and admin config.
See `V:vibe/core/config/default_orchestrator.py:62` through `:82`.

| Checked file | Role and result | Exact `file:line` |
| --- | --- | --- |
| `vibe/core/config/vibe_schema.py` | Complete effective schema. Tool configuration is a dictionary. It does not bind arbitrary entries to Core settings. | `V:vibe/core/config/vibe_schema.py:671`, `:927`, `:1013`, `:1651`. |
| `vibe/core/config/schema.py` | Frozen base schema, with declared Pydantic fields. | `V:vibe/core/config/schema.py:22`. |
| `vibe/core/config/layers/user.py` | Read user `config.toml`, or an embedding host's supplied user document. | `V:vibe/core/config/layers/user.py:24`, `:36`. |
| `vibe/core/config/layers/project.py` | Read the trusted project config. | `V:vibe/core/config/layers/project.py:78`, `:90`. |
| `vibe/core/config/layers/agent_profile.py` | Apply profile overrides and protect credential-routing fields. | `V:vibe/core/config/layers/agent_profile.py:20`, `:68`. |
| `vibe/core/config/layers/admin.py` | Apply managed TOML at highest priority through the same schema. | `V:vibe/core/config/layers/admin.py:16`, `:47`. |
| `vibe/core/config/layers/growthbook.py` | Map experiments to product prompt variants, product behavior, and other declared config fields. | `V:vibe/core/config/layers/growthbook.py:47`, `:60`, `:76`. |
| `vibe/core/agents/models.py` | Restrict agent overrides. Allowed prompt keys select product instructions. | `V:vibe/core/agents/models.py:97`, `:119`. |
| `vibe/app_server/protocol.py` | `SessionOptions` supports ordinary filters and product prompt text. It has no requested Core feature fields. | `V:vibe/app_server/protocol.py:447`, `:461`, `:471`, `:494`. |
| `vibe/app_server/_runtime.py` | Derive the local Core configuration. This is the only full Core settings constructor in `vibe/`. | `V:vibe/app_server/_runtime.py:2113`, `:2299`, `:2327`, `:3671`. |
| `vibe/app_server/_unified_harness_backend_adapter.py` | Session overrides cover limits, plugins, transport choice, smart approval, and skill pins. | `V:vibe/app_server/_unified_harness_backend_adapter.py:1115`. |
| `vibe/app_server/_session_spawn.py` | Its `SessionSettings` contains model, thinking level, policy, and agent. It is not Core settings. | `V:vibe/app_server/_session_spawn.py:175`, `:185`, `:282`. |
| `L:vibe/_host.py` | Fallback library Core builder also fixes stock guidance and enabled filesystem/programmatic defaults. | `L:vibe/_host.py:7066` through `:7091`. |
| `L:vibe/_storage.py` | Restore saved settings. Omitted stock prompt settings return as stock. This is checkpoint compatibility. | `L:vibe/_storage.py:380`, `:467`, `:478`, `:542`. |
| `L:vibe/_runtime.py` | Accept resolved settings from its host. This library method is not an ACP extension. | `L:vibe/_runtime.py:2862`, `:7061`. |
| `L:vibe/_runtime_config.py` | Wrap Core and adapter config. Idle-start adjustment changes child/process wake behavior. | `L:vibe/_runtime_config.py:754`, `:762`. |
| `L:vibe/_subagents/_configuration.py` | Child builders retain parent Core settings, then adjust model facts, child tools, and instructions. | `L:vibe/_subagents/_configuration.py:477`, `:491`. |
| `L:vibe/_session_api_config.py` | The local Session API refuses changes outside its applied fields, including builtin feature changes. | `L:vibe/_session_api_config.py:284`, `:291`. |
| `vibe/app_server/_target_session_store.py` | Build the alternate target AgentConfig. It fixes sandbox access to `full` and leaves programmatic settings at enabled defaults. | `V:vibe/app_server/_target_session_store.py:553`, `:573`, `:588`. |

The agent override set includes `system_prompt_id`, `system_prompt_behavior`, `enabled_tools`, `disabled_tools`, and `tools`.
It excludes the target-runtime selector and the requested Core feature controls.
Unknown profile keys continue to normal schema checks.
See `V:vibe/core/agents/models.py:97` through `:158`.
Unknown TOML settings produce notices, or errors with `strict_config`.
See `V:vibe/core/config/_setting_keys.py:219` and `V:vibe/core/config/vibe_schema.py:849`.

The `system_prompt_behavior` field does not provide an arbitrary user override on the local path.
The runtime accepts that field as behavior text only when GrowthBook supplied its effective value.
See `V:vibe/app_server/_runtime.py:366` through `:383`.

Ordinary tool filters can stop native file execution through permission modes.
`ToolManager` filters its available tools at `V:vibe/core/tools/manager.py:173`.
The runtime maps absent permission sources to `deny` at `V:vibe/app_server/_runtime.py:3448` through `:3480`.
It passes those modes to the adapter at `:2561`.
It still passes enabled filesystem settings to Core at `:2372`.
Thus, tool filters do not remove native schemas, discovery entries, or the `file_system` inventory item.

`enable_mcp` and `enable_connectors` govern integrations, not native Core groups.
`enable_subagents` and `enable_background_processes` govern their own feature sections.
`include_model_info` and `include_prompt_detail` are retired fields.
None provides the requested controls.
See `V:vibe/core/config/vibe_schema.py:1052`, `:1456`, `:1464`, `:1496`, and `:1502`.

### ACP method and extension coverage

The ACP server registers `VibeAcpAgent` through `run_agent()` with the unstable protocol enabled.
See `V:vibe/acp/agent.py:1978`.
The table covers every implemented incoming ACP method.

| Method | Accepted control surface | Exact `file:line` |
| --- | --- | --- |
| `initialize` | Client identity, file/terminal capabilities, authentication options, and elicitation support. Extra kwargs are discarded. | `V:vibe/acp/agent.py:593`, `:600`, `:814`. |
| `authenticate` | Browser authentication or delegated browser authentication. | `V:vibe/acp/agent.py:664`. `V:vibe/acp/auth.py:177`. |
| `session/new` | Working directory, additional directories, and MCP servers. Extra kwargs are discarded. | `V:vibe/acp/agent.py:671`, `:679`, `:725`. |
| `session/load` | Stored session ID, directories, and MCP servers. Extra kwargs are discarded. | `V:vibe/acp/agent.py:697`, `:706`. |
| `session/prompt` | User content, slash commands, and display metadata. | `V:vibe/acp/agent.py:950`. `V:vibe/acp/user_display_content.py:5`. |
| `session/cancel` | Cancel the active prompt. Extra kwargs are discarded. | `V:vibe/acp/agent.py:1142`. |
| `session/close` | Close a session. Extra kwargs are discarded. | `V:vibe/acp/agent.py:1152`. |
| `session/list` | List saved sessions by directory. Cursor and extra kwargs are discarded. | `V:vibe/acp/agent.py:1195`. |
| `session/set_mode` | Switch an offered approval policy. Extra kwargs are discarded. | `V:vibe/acp/agent.py:1218`. |
| `session/set_config_option` | Only `mode`, `agent`, `model`, `thinking`, `max_turns`, and `max_tokens`. Unknown options fail. | `V:vibe/acp/agent.py:1230` through `:1265`. |
| `session/fork` | Fork from an optional message ID, then open through the same session builder. Unknown fork fields are ignored. | `V:vibe/acp/agent.py:465`, `:1271`. |
| `session/resume` | Resume a session through the same session builder. Extra kwargs are discarded. | `V:vibe/acp/agent.py:1305`. |
| Extension methods | Explicit dispatch only. Unknown names raise `NotImplementedMethodError`. | `V:vibe/acp/agent.py:1329`, `:1336`, `:1418`. |
| Extension notifications | Only `telemetry/send` has an implementation. Other names return without action. | `V:vibe/acp/agent.py:1550`. |

The following table lists every supported extension name.
The dispatcher receives the extension suffix, such as `config/schema` for `_config/schema`.

| Extension suffixes | Purpose | Exact `file:line` |
| --- | --- | --- |
| `auth/status`, `auth/signOut`, `config/schema` | Read auth state, sign out, or read the Vibe config schema. No arbitrary config write. | `V:vibe/acp/agent.py:1338`, `:1457`. |
| `session/set_title`, `session/delete` | Session title and deletion. | `V:vibe/acp/agent.py:1353`, `:1388`, `:1537`. |
| `trust/status`, `trust/decision` | Workspace trust status and decisions. | `V:vibe/acp/agent.py:1397`, `:1609`. |
| `loops/list`, `loops/create`, `loops/delete`, `loops/clear` | Scheduled user prompts. | `V:vibe/acp/agent.py:1649`. |
| `rewind/preview`, `rewind/to` | History and file restoration. | `V:vibe/acp/agent.py:1692`. |
| `review/state`, `review/baseline`, `review/turnDiff`, `review/hunks`, `review/approve`, `review/revert` | File review state and operations. | `V:vibe/acp/agent.py:1720`. |
| `connectors/list`, `connectors/authUrl`, `connectors/connect`, `connectors/refresh`, `connectors/toggle` | Connector catalog and auth operations. Toggle always uses source `connector`. | `V:vibe/acp/agent.py:1778`, `:1814`. `V:vibe/app_server/_integration_resources.py:335`. |
| `identity/read`, `account/read` | Identity and account state. | `V:vibe/acp/agent.py:1465`. |
| `logLevel/read`, `logLevel/write` | Logging level only. | `V:vibe/acp/agent.py:1489`. |
| `voice/transcribeStart`, `voice/transcribeStop`, `voice/transcribeCancel`, `voice/narrate`, `voice/narrateCancel` | Voice operations. | `V:vibe/acp/agent.py:1422`. |
| `telemetry/send` notification | Supported usage and feedback events. | `V:vibe/acp/agent.py:1550`. |

The only client `_meta` flags read through `_client_meta_flag()` are `browser-auth-delegated`, `terminal-auth`, and `connectors-connect`.
See `V:vibe/acp/agent.py:608`, `:612`, `:800`, and `:1834`.
Prompt metadata reads `user_display_content` at `:955`.
File and terminal capabilities select client execution adapters at `:814`.
They do not change the fixed Core filesystem setting.
New/load session kwargs do not pass arbitrary `_meta` settings into Core.

The complete slash-command registry contains `help`, `compact`, `reload`, `log`, `mcp`, `proxy-setup`, `retry`, `leanstall`, `unleanstall`, `data-retention`, and `usage`.
See `V:vibe/acp/commands/registry.py:51` through `:115`.
The controller dispatches that closed set at `V:vibe/acp/commands/controller.py:120`.
`reload` reloads the same config schema at `:233`.
`proxy-setup` accepts only proxy and certificate keys from `V:vibe/core/proxy_setup.py:7`.
Neither command accepts Core prompt or feature settings.

### Exact boundary of `system_prompt_id`

An agent profile's explicit `system_prompt_id` loads a prompt file through `_agent_profile_prompt()`.
See `V:vibe/app_server/_runtime.py:323` through `:345`.
The loader checks project prompt directories before user directories, then bundled prompts.
See `V:vibe/core/prompts/__init__.py:76` through `:104`.
Directory discovery occurs at `V:vibe/core/config/harness_files/_harness_manager.py:260` and `:268`.

The runtime supplies `options.system_prompt or profile_prompt` as the base product instructions.
See `V:vibe/app_server/_runtime.py:2301` through `:2308`.
Without that base, the effective `system_prompt_id` selects an SDK product variant.
Unknown SDK variants fall back to the CLI template.
See `L:vibe/_system_instructions.py:406` and `:448`.
Thus, a global custom filename alone is not equivalent to an agent profile's explicit file binding.

The product builder replaces product behavior and surface text when a base exists.
It can then append agent instructions, commit signature guidance, worktree/orchestration rules, project context, and AGENTS.md text.
See `V:vibe/app_server/_runtime.py:439` through `:478`.
These operations construct `RustHarnessConfig.system_instructions`.
They do not construct `settings.prompts`.

Core composes the final local system message in this order:

1. Stock intro and autonomy guidance, including enabled capability pointers.
2. Programmatic tool-use guidance.
3. Enabled process, subagent, and skill guidance.
4. Current-time guidance for programmatic calling.
5. `## Use-case instructions`, followed by the product/custom instructions.
6. Connector-group inventory, then skill, knowledge, and plugin catalogs when present.

See `C:prompt/system.rs:73` through `:153` and `C:features/catalogs.rs:43`.
Core appends catalogs after the base sections at `C:prompt/system.rs:60`.

For the plugin's local session, the relevant shape remains:

```text
<Core stock intro and autonomy>
## Using tool functions via run_typescript
<Core discovery sequence and tools.client guidance>
<current-time guidance>
## Use-case instructions
<custom caller instructions and plugin tool catalog>
### Searchable connector groups
- file_system
- self
- mcp_sub2api_<session suffix>
```

This is a source-derived layout, not a new captured provider request.
Optional feature sections depend on the effective session features.
No config or agent field changes this ordering or suppresses the native trailing catalogs on the local path.

### Lower-level controls do exist

These controls belong to Core or library configuration.
Their existence does not create an ACP CLI binding.

| Lower-level control | Effect | Exact `file:line` |
| --- | --- | --- |
| `settings.prompts.guidance = "none"` or custom intro/autonomy | Change generic prose. Enabled capability pointers remain. | `C:prompt/guidance.rs:16`, `:30`. `L:protocol.py:629`. |
| Internal `settings.prompts.programs` overrides | Change programmatic descriptions, tool-use text, inventory template, and time guidance. | `C:prompt/settings.rs:1`, `:36`, `:100`. `C:features/programmatic_tool_calling/prompt.rs:9`. |
| `settings.tools.file_system.mode = "disabled"` | Remove native filesystem schemas, direct routes, programmatic routes, and inventory group. | `C:features/file_system/settings.rs:9`. `C:tools/resolved/assembly.rs:28`, `:84`, `:117`. `C:tools/resolved/program.rs:156`. |
| `settings.tools.programmatic.sleep = "disabled"` | Remove `tools.self.sleep` and its native `self` inventory group. | `C:features/programmatic_tool_calling/settings.rs:28`, `:44`. `C:tools/resolved/program.rs:171`. `C:tools/resolved/self_tools.rs:26`. |
| `settings.tools.programmatic.mode = "disabled"` | Remove `search_tool_functions`, `run_typescript`, and the programmatic catalog together. | `C:features/programmatic_tool_calling/settings.rs:23`. `C:tools/resolved/mod.rs:466`. |
| `settings.context.catalogs.mode = "instructions"` | Move catalogs into Core-owned history instructions. It does not disable their tools. | `C:features/catalogs.rs:27`, `:65`. `C:prompt/system.rs:45`. `L:protocol.py:527`. |

Core builds programmatic routes and discovery entries from the same accepted tool groups.
See `C:tools/resolved/program.rs:40` through `:75`.
It renders listed groups through `:448`.
It registers discovery whenever programmatic calling is enabled at `C:tools/resolved/mod.rs:466`.
The complete programmatic settings type has no independent discovery switch.

Guidance `none` does not remove all discovery instructions.
It retains the capability pointer at `C:prompt/guidance.rs:30` through `:47`.
Core separately appends `programs.tool_use` at `C:prompt/system.rs:89` through `:91`.
The default text names `search_tool_functions` and `tools.client.<function>` at `C:prompt/default_prompts.json:30`.

### The target-runtime exception

The native config field `experimental_target_runtime` defaults to false at `V:vibe/core/config/vibe_schema.py:1306`.
The new-session host selector reads it at `V:vibe/app_server/_unified_harness_backend_adapter.py:3512`.
The normal environment layer also exposes `VIBE_EXPERIMENTAL_TARGET_RUNTIME`.
This changes the runtime for new sessions. It is not a local Core prompt setting.

Vibe's target AgentConfig builder supplies product instructions, `sandbox_access="full"`, and three builtin choices.
It disables skills and subagents, and maps background processes from config.
It does not pass a programmatic mode or sleep override.
See `V:vibe/app_server/_target_session_store.py:573` through `:594`.

The pinned dependency then constructs Core settings as follows:

| Target dependency source | Observed construction | Exact location |
| --- | --- | --- |
| `H:app_server/session/models/configuration.py` | `programmatic_tool_calling` defaults to true. The options object's `sleep` defaults to true. | `:26` through `:32` |
| `H:runtime/configuration.py` | Derive filesystem access from sandbox policy. Pass programmatic and sleep defaults into the settings builder. | `:39` through `:50` |
| `H:runtime/session/configuration.py` | Construct enabled filesystem, programmatic mode, and sleep. Construct context without a catalog override. Supply no prompt override. | `:21` |
| `H:core/protocol.py` | Default `HarnessSettings.prompts` to `None` and omit it during serialization. | `:149` |
| `H:runtime/session/internal_overrides.py` | Read an optional prompt JSON document from `VIBE_HARNESS_INTERNAL_OVERRIDES_FILE`. | `:4` through `:10` |
| `H:runtime/session/runtime.py` | Apply the internal prompt override to a fresh session. Restore saved prompt settings for an existing session. | `:140`, `:143`, `:1182` |

The wheel's embedded Core default prompt document sets `guidance` to `none`.
The audit read that document from `H:core/_native.abi3.so` at byte offset `41316971`.
It parsed the embedded JSON without loading or executing the native library.
The document also retains the standard programmatic tool-use and connector-group templates.
The local source has the same guidance default at `C:prompt/default_prompts.json:2`.

The internal override reader is short enough to show in full:

```python
import os
from pathlib import Path
from pydantic import BaseModel,ConfigDict,JsonValue
_OVERRIDES_FILE_ENV='VIBE_HARNESS_INTERNAL_OVERRIDES_FILE'
class _InternalOverrides(BaseModel):model_config=ConfigDict(extra='forbid',frozen=True);prompts:dict[str,JsonValue]|None=None
def _read_internal_overrides()->_InternalOverrides:
	path=os.environ.get(_OVERRIDES_FILE_ENV)
	if not path:return _InternalOverrides()
	return _InternalOverrides.model_validate_json(Path(path).read_bytes())
INTERNAL_OVERRIDES=_read_internal_overrides()
```

This is a shipped internal text control, not a documented stable ACP argument.
It can change target prompt templates before Core generates a request.
It accepts only `prompts`, so it cannot disable tool features or change context catalog placement.
The local Vibe runtime imports `mistralai_vibe_local_harness`, not this target runtime.
See `V:vibe/_experimental_harness.py:7` and `:64`.
The local source contains no matching override reader.

The target runtime cannot supply the plugin's MCP caller tools.
Its `read_mcp()` and `reconfigure_mcp()` return `_NO_MCP` at `V:vibe/app_server/_target_runtime_session.py:450` through `:471`.
Its connector methods return `_NO_CONNECTORS` at `:489` through `:512`.
Its stored session keeps its initial AgentConfig at `:543` through `:579`.
Therefore, this exception does not provide a native replacement for prompt removal on the current MCP bridge.

## Related specs

- `.trellis/spec/plugins/mistral-provider.md`: ACP runtime and provider boundaries.
- `.trellis/spec/guides/tool-use.md`: Read-only inspection, file-tool edits, and Trash cleanup.
- `.trellis/spec/guides/writing.md`: Technical English for project documents.

## Caveats / Not Found

These results apply to the pinned Vibe 3.2.0 source and the identified target dependency artifact.
They do not establish behavior for later releases or modified installations.
The audit used source inspection and read-only archive inspection.
It did not execute Vibe, run builds, call a provider, or change runtime configuration.
The temporary source archive moved to system Trash after citation checks.
Its original `/tmp` path no longer exists.

No native local binding was found for guidance selection, filesystem mode, programmatic mode, sleep, or catalog placement.
No independent discovery-off field exists in the inspected Core programmatic settings type.
The target dependency's internal environment input is a real exception for prompt text.
It does not support the plugin's MCP bridge or remove the requested native tool registrations.

The user request authorizes this research file only.
No code, patch, test, spec, Git state, or generated provider message was changed.
