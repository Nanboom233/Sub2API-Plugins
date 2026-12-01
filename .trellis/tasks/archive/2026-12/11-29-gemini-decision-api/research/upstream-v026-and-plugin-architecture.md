# Upstream v0.2.26 and plugin architecture audit

Baseline: `Wei-Shaw/sub2api` tag `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
Audit date: 2026-11-29, Asia/Shanghai.
All upstream anchors below refer to this commit unless a section explicitly names PR #7922.

Source links use this immutable root:
https://github.com/Wei-Shaw/sub2api/tree/9494105c7e350937a61bd78b3f913a5a10867f58

The audit used an unauthenticated HTTPS clone with `git -c credential.helper= clone`.
Public GitHub reads used `curl -q` without authentication headers. The audit did not use `gh`.

## 1. Existing decision / systemone references in v0.2.26

### Findings

The pristine tag has no `gemini-decision` reference.
It has no implemented `POST /v1beta/decisions` or `POST /v1/decisions` route.
The literal `decisions` matches include unrelated audit verdicts, identity adoption, comments, and scheduling decisions.
They do not establish a Decisions API.

The bundled pricing JSON has no match for any requested search term.
The same search found no decision endpoint entry in frontend platform constants.
The fallback billing table does contain TypeSafe pricing under `jev-latest`, which does not contain a requested term.
See `backend/internal/service/billing_service.go:797` and `:1167`.

Key functional references:

| Area | Exact anchors | Meaning |
| --- | --- | --- |
| Route | `backend/internal/server/routes/gateway.go:37`, `:220` | Text body limit and System One route |
| Handler | `backend/internal/handler/gateway_systemone.go:39`, `:252` | Handler and usage snapshot |
| Service | `backend/internal/service/gateway_systemone.go:34`, `:133` | Native forwarding and error policy |
| Protocol | `backend/internal/pkg/typesafe/systemone.go:25`, `client.go:50`, `client.go:69` | Request validation, request builder, response reader |
| Endpoint metadata | `backend/internal/handler/endpoint.go:19`, `:100`, `:234` | Canonical System One endpoint |
| Protocol catalog | `backend/internal/service/model_protocol_catalog_test.go:28` | TypeSafe fixture advertises `/systemone` |
| Catalog parser | `backend/internal/service/model_protocol_catalog.go:131` | Parser recognizes chat, responses, and messages only |
| Model listing | `backend/internal/handler/gateway_models_test.go:1741` | TypeSafe models stay outside chat catalogs |
| Client example | `frontend/src/components/keys/UseKeyModal.vue:835` | System One curl generator |
| Default model | `frontend/src/composables/useModelWhitelist.ts:552` | TypeSafe uses `jev-latest` |
| Account defaults | `frontend/src/components/account/CreateAccountModal.vue:4570`, `:5218` | TypeSafe account model whitelist |
| Moderation | `backend/internal/service/content_moderation_input.go:68`, `content_moderation_systemone_test.go:9` | System One text extraction |
| Documentation | `README.md:869`, `README_CN.md:781` | Public System One description |

### Complete literal-match inventory

The search used the exact, case-sensitive alternatives:
`decision|decisions|gemini-decision|systemone|SystemOne`.
It scanned all UTF-8 files, including hidden files, except Git metadata.
It found 2,276 matching lines in 239 files.
Each comma-separated number below identifies a matching line in the named file.
Multiple occurrences on one line share that anchor.
This inventory includes unrelated uses so they cannot be mistaken for endpoint support.

```text
CLA.md:41
README.md:869,878
README_CN.md:781,790
backend/ent/authidentity/authidentity.go:39,40,57,58,60,61,62,176,183
backend/ent/authidentity/where.go:564,575
backend/ent/authidentity.go:52,53,85,203
backend/ent/authidentity_create.go:16,134,140,339
backend/ent/authidentity_query.go:18,114,127,360,570
backend/ent/authidentity_update.go:16,162,168,209,215,221,410,423,439,595,601,642,648,654,873,886,902
backend/ent/client.go:36,1518,1525,3426,3432,3494,3511,3529,3531,3545,3547,4119,4126
backend/ent/ent.go:33,132
backend/ent/identityadoptiondecision/identityadoptiondecision.go:3,13,14,35,36,38,45,53
backend/ent/identityadoptiondecision/where.go:3
backend/ent/identityadoptiondecision.go:13,80,82,84,101,107,113,119,125,132,138,144
backend/ent/identityadoptiondecision_create.go:15,163,167,171,175,179,231,235,239,243,247,251,258,259,275,276,342,348,354,360,366,372,378,384,390,396,402,418,421,708,711
backend/ent/identityadoptiondecision_delete.go:11,43,77
backend/ent/identityadoptiondecision_query.go:16,25,62,79,81,101,103,119,141,168,170,195,197,236,300,344,351,366,371,393,527,536,538,543,546,574,577
backend/ent/identityadoptiondecision_update.go:15,159,176,185,188,191,197,198,210,211,226,227,239,240,253,410,427,435,437,440,453,456,459,465,466,478,479,494,495,507,508,524
backend/ent/intercept/intercept.go:29,1202
backend/ent/migrate/auth_identity_fk_ondelete_test.go:25,36
backend/ent/migrate/schema.go:1060,1071,1073,1078,1084,1092,1097,2211
backend/ent/mutation.go:33,7312,7313,7314,7849,7851,7852,7855,7859,7861,7864,7866,7869,7871,7872,7875,7876,7880,7882,7888,7890,7896,7898,7899,7900,8197,8218,8219,8233,8250,8251,8268,8283,28969,28970,28973,28987,29009,29207,29212,29219,29333,29360,29420,29423,29426,29429,29432,29435,29438,29448,29450,29452,29454,29456,29458,29460,29471,29473,29475,29477,29479,29481,29483,29494,29501,29508,29515,29522,29529,29536,29576,29577,29593,29604,29607,29610,29613,29616,29619,29622,29633,29636,29645,29649,29673,29676,29685,29687,29697,29700,29711,29714,34387,34388,35353,35355,35358,35360,35363,35365,35368,35370,35371,35376,35380,35386,35388,35389,35911,35926,35951,35964
backend/ent/pendingauthsession/pendingauthsession.go:61,62,72,73,75,76,77,260
backend/ent/pendingauthsession/where.go:1226,1237
backend/ent/pendingauthsession.go:13,75,76,99,101,292
backend/ent/pendingauthsession_create.go:14,262,268,276,558
backend/ent/pendingauthsession_query.go:16,90,103,324,493
backend/ent/pendingauthsession_update.go:14,330,336,344,360,553,566,891,897,905,921,1144,1157
backend/ent/predicate/predicate.go:63
backend/ent/runtime/runtime.go:26,1287,1288,1289,1290,1291,1292,1293,1294,1295,1296,1297,1298,1299,1300,1301,1302,1303,1304,1305,1306,1307,1308,1309,1310,1311,1312,1313
backend/ent/schema/auth_identity.go:87
backend/ent/schema/identity_adoption_decision.go:24,54,59
backend/ent/schema/pending_auth_session.go:30,121
backend/internal/domain/platforms.go:14
backend/internal/handler/admin/admin_service_stub_test.go:369,373
backend/internal/handler/admin/grok_media_eligibility_handler.go:30
backend/internal/handler/admin/group_handler.go:509,517
backend/internal/handler/auth_dingtalk_oauth.go:779,800
backend/internal/handler/auth_email_oauth.go:404,411
backend/internal/handler/auth_handler.go:372,383
backend/internal/handler/auth_linuxdo_oauth.go:582,603
backend/internal/handler/auth_linuxdo_oauth_test.go:15,951,952,955,956,957,958,1127,1128,1131,1132,1133,1134
backend/internal/handler/auth_oauth_pending_flow.go:17,631,634,662,664,666,674,678,679,686,690,692,1112,1113,1120,1136,1144,1149,1159,1171,1179,1195,1199,1203,1211,1228,1243,1246,1247,1253,1321,1338,1353,1362,1654,1678,1815,1835,1983,1988,2005,2024,2025,2028,2034,2039
backend/internal/handler/auth_oauth_pending_flow_test.go:18,175,176,179,180,181,182,364,365,368,369,370,371,452,453,456,457,458,525,526,529,530,531,532,636,654,663,667,670,672,687,698,790,791,794,917,1065,1066,1069,1070,1071
backend/internal/handler/auth_oidc_oauth.go:685,706
backend/internal/handler/auth_oidc_oauth_test.go:19,679,680,683,684,685,686,857,858,861,862,863,864
backend/internal/handler/auth_wechat_oauth.go:569,577
backend/internal/handler/auth_wechat_oauth_test.go:20,940,941,944,1004,1005,1008,1009,1010,1011
backend/internal/handler/batch_image_handler.go:86,87,88
backend/internal/handler/content_moderation_helper.go:15,16,19,22,61,68,71,72,73,74,75,76,77,80
backend/internal/handler/endpoint.go:19,100,101,234
backend/internal/handler/endpoint_test.go:26,103
backend/internal/handler/gateway_handler.go:228,236,237,1337,1339,1347,1372,1553,2242
backend/internal/handler/gateway_handler_chat_completions.go:85,127,128
backend/internal/handler/gateway_handler_responses.go:85,134,135
backend/internal/handler/gateway_models_test.go:1741,1789,1790,1791,1810
backend/internal/handler/gateway_systemone.go:19,21,26,38,39,51,66,77,78,93,103,114,135,144,174,186,188,200,211,228,231,237,238,247,252,261,284,288
backend/internal/handler/gateway_systemone_test.go:16,18,22,27,28,29,34,35,40,47,56,62,67,69,72,76,86
backend/internal/handler/gateway_web_search.go:111,112,116,120
backend/internal/handler/gemini_cached_contents_handler.go:122,123
backend/internal/handler/gemini_v1beta_handler.go:401,402
backend/internal/handler/grok_audio.go:231,232
backend/internal/handler/grok_media.go:136,137,138,327
backend/internal/handler/image_task_handler.go:163,164,165
backend/internal/handler/openai_alpha_search.go:85,86
backend/internal/handler/openai_chat_completions.go:108,109
backend/internal/handler/openai_embeddings.go:82,83
backend/internal/handler/openai_gateway_count_tokens.go:70,71
backend/internal/handler/openai_gateway_handler.go:561,562,759,1261,1262,2634,2640,2642,2645,2646,2647,2675,2676,2677,3114,3115,3116,4194,4195,4201,4210
backend/internal/handler/openai_gateway_handler_test.go:1404,1413
backend/internal/handler/openai_images.go:102,103,228
backend/internal/handler/openai_live.go:66,74,75
backend/internal/handler/security_audit_errors.go:17,18,21,22,26,29,30,34,35,38,39,43,46,47,51,52,55,56,59,60,64,65,68,69,73,76,77,81,82,85,86,90,93,94,98,99,102,103,107,110,111,121,124,130,131,134,135,144,163,164,167,170,176,177,180,181,187
backend/internal/handler/security_audit_errors_test.go:17,20,21,22,24,25,26,28,29,30,32,68,71,72,75,87,88,90,96,97,101,114,116,117,120,121,130
backend/internal/handler/security_audit_helper.go:23,83,84,90,92,95,104,105,106,110,111,113,116,117,121,122,125,126,141,146,147,180,181,184,187,188,191,194,195,198,199,201,202
backend/internal/handler/security_audit_helper_test.go:87,113,159,168,178,179
backend/internal/handler/security_audit_media_submit_test.go:24,44,66,91,103,111,113,178,188,189,190,194,204
backend/internal/pkg/openai/codex_gpt61_sol.json:75,77,108,109,110,114,125,126
backend/internal/pkg/openai/codex_gpt61_terra.json:73,74,104,105,106,110,121,122
backend/internal/pkg/openai/codex_gpt62_astra.json:77,106,107,108,113,114,166
backend/internal/pkg/openai/codex_gpt62_sol.json:78,112,113,114,118,129,130,182
backend/internal/pkg/openai/instructions_gpt5_6.txt:67,110
backend/internal/pkg/openai/instructions_gpt6_astra.txt:75,124
backend/internal/pkg/openai/instructions_gpt6_luna.txt:59,108,121
backend/internal/pkg/openai/instructions_gpt6_sol.txt:59,108,124
backend/internal/pkg/typesafe/client.go:18,44,50,51,64,65,67,69,70,75,76,91,101,102,125,126,137
backend/internal/pkg/typesafe/client_test.go:32
backend/internal/pkg/typesafe/systemone.go:25,33,52,82,173,175
backend/internal/pkg/typesafe/systemone_test.go:11,30,37,81,91,107,117,119,122,123
backend/internal/repository/account_repo_integration_test.go:1574,1575
backend/internal/repository/auth_identity_compat_backfill_integration_test.go:34
backend/internal/repository/auth_identity_legacy_migration_integration_test.go:948
backend/internal/repository/migrations_schema_integration_test.go:209,210
backend/internal/repository/scheduler_threshold_cache_unit_test.go:129,130
backend/internal/repository/user_profile_identity_repo.go:20,385,661,663,685,686,693,712
backend/internal/repository/user_profile_identity_repo_contract_test.go:37
backend/internal/repository/user_profile_identity_repo_unit_test.go:12,162,175,176,182,183,194,195,196,199,205
backend/internal/repository/user_repo.go:17,507
backend/internal/securityaudit/coordinator_legacy.go:21,27,31,32,33
backend/internal/securityaudit/coordinator_test.go:15,22,27,40,65,66,67,68,69,81,82,89,91,92,93,97,101,102,103,104,105,111,112,113,115,116,120,121,122,123,126,127,128,144,145,146,149,150,151,152,153,154,160,164,167,168
backend/internal/securityaudit/prompt_config_store.go:218
backend/internal/securityaudit/prompt_config_test.go:197,202,306,308,343,348,349,362,367,396,401
backend/internal/securityaudit/prompt_event_repository.go:18,274,317
backend/internal/securityaudit/prompt_guard.go:140,142,148,159,167,173,178,185
backend/internal/securityaudit/prompt_guard_test.go:56,61,177,181,183,193,195,196,243,245,258,260,264
backend/internal/securityaudit/prompt_handler.go:277
backend/internal/securityaudit/prompt_logging.go:53
backend/internal/securityaudit/prompt_memory_optimization_test.go:32,35,153,155
backend/internal/securityaudit/prompt_qwen3guard.go:109
backend/internal/securityaudit/prompt_qwen3guard_test.go:15,39
backend/internal/securityaudit/prompt_repository.go:47,309,310,350
backend/internal/securityaudit/prompt_repository_integration_test.go:84,86,92,137
backend/internal/securityaudit/prompt_repository_test.go:9,12,13,14,15,20,21
backend/internal/securityaudit/prompt_scanner.go:99,100
backend/internal/securityaudit/prompt_service_test.go:84,86
backend/internal/securityaudit/prompt_snapshot.go:109,110,125,131
backend/internal/securityaudit/prompt_snapshot_test.go:416,422,436,442,449,450,456,459
backend/internal/securityaudit/prompt_types.go:124
backend/internal/securityaudit/prompt_worker.go:215,218,229,231,251
backend/internal/server/routes/gateway.go:37,220,601,610,612,615,616,617,638,644,645
backend/internal/server/routes/gateway_model_allowlist_test.go:155
backend/internal/server/routes/gateway_request_field_conflict_test.go:73,178
backend/internal/server/routes/prompt_audit_route_coverage_test.go:32
backend/internal/service/account_scheduling_threshold_eval.go:11,34,36,39,40,41,43,44,47,48,50,54,62,64,68,71,72,73,74,75,76,80,82,85,87,89,94,97,98,99,100,101,102
backend/internal/service/account_scheduling_threshold_eval_test.go:28,32,33,34,35,36,37,38,63,67,86,90,91,92,93,94,95,96,124,126,127,128,129,130,131,132,133,179,181,205,206,207,208,254,256,273,275,276,277,278,279,296,298,299,300,301,302,343,347,348,349,350,351,352,353,354,372,376,377,396,400,401,402,403,404,466,470,471,489,493,494,495,496,497,498,499,520,521,524,525,526,527,528,529
backend/internal/service/account_test_service.go:1209,1210,1220,1238
backend/internal/service/account_test_service_typesafe.go:65,89
backend/internal/service/account_test_service_typesafe_test.go:38,46,51,65,71,72
backend/internal/service/admin_group.go:225,229,332
backend/internal/service/admin_service_group_test.go:2134,2140,2141,2142,2143,2144,2145,2146
backend/internal/service/auth_pending_identity_service.go:18,472,474,496,497,504,515
backend/internal/service/auth_pending_identity_service_test.go:14,314,327,328,334,335,346,347,348,351,357,389,401,416,423,424
backend/internal/service/backup_recovery_test.go:52
backend/internal/service/cn_providers_test.go:644,645,646,647,648,649,650,666,667,668,669,670,671,672
backend/internal/service/composite_platform.go:37,38,41,42,45,48,242,244,246
backend/internal/service/composite_platform_test.go:177,179,180,181
backend/internal/service/composite_route_client_model_test.go:40,42,43,45
backend/internal/service/composite_route_resolver.go:31,52,69,70,83,86,100,106,107,113,139,142,146,148,152,153,178,179
backend/internal/service/composite_route_resolver_test.go:79,81,82,85,141,144,145,146,147,148,149,161,164,165,166,167,176,179,180,181,202,205,206,207,208,218,221,222,223,224,235,238,239,240,241,246,248,249,298,301,302,303,304,305,306,330,332,333,334,335,359,361,362,383,386,387,388,389,390,398,401,402,403,404,473,476,477,478,479
backend/internal/service/content_moderation.go:59,828,862,863,864,865
backend/internal/service/content_moderation_engines_test.go:71,118,119,120,138
backend/internal/service/content_moderation_input.go:49,52,68,72,76,81,92,103,106,109,117,123
backend/internal/service/content_moderation_reminder_test.go:90,93,101,102,187,190,193
backend/internal/service/content_moderation_runtime_cache_test.go:166,168,183,185,193,195,220,221,222,255,257,258,260,271,273,276,278,285,287,298,300,309,311,318,320,334,336,344,346,366,368,379,381,408,410,411,413,432,437,438
backend/internal/service/content_moderation_systemone_test.go:9,22,29,31
backend/internal/service/content_moderation_test.go:493,501,502,544,552,553,590,598,637,645,647,663,669,670,680,686,687,689,695,696,697,707,713,714,716,722,723,724,758,765,766,1058,1068,1124,1134,1135,1136,1137,1448,1454,1455,1456,1457,1458,1459,1516,1523,1658,1663,1664,1669,1674,1675,1676,1771,1776
backend/internal/service/gateway_request.go:1608
backend/internal/service/gateway_scheduling.go:52,59,60,61,983,990,1000,1007
backend/internal/service/gateway_service.go:1677,1681
backend/internal/service/gateway_systemone.go:17,24,30,34,56,76,79,99,115,117,126,133,151,153,162
backend/internal/service/gateway_systemone_test.go:59,66,69,73,77,90,92,104,106,107,115,120,122,124,129,130,131,138,143,146,153,155,172,176,187,189,197,203,205,211,228,246,249,258,261,263,269,284,293,295,297,298,311,323,325,327,338,344,347,353,356,359,360,366,382,388,389,394,395,396,403,408
backend/internal/service/gemini_error_policy_test.go:18
backend/internal/service/gemini_messages_compat_service.go:3298
backend/internal/service/grok_media.go:360,362,373,376,378,379,380,381
backend/internal/service/grok_media_selection_test.go:52,58
backend/internal/service/grok_quota_service.go:261
backend/internal/service/grok_upstream_error_fields_test.go:62
backend/internal/service/grok_upstream_errors.go:198,240,241,243
backend/internal/service/grok_upstream_failure.go:395,396,413,414,430,431,434,552,557,559,564,569,570,571,572,579,594,612
backend/internal/service/grok_upstream_url.go:25
backend/internal/service/group.go:228
backend/internal/service/model_protocol_catalog_test.go:28
backend/internal/service/ollama_cloud_usage_rate_limit_probe.go:187,284
backend/internal/service/ollama_cloud_usage_rate_limit_probe_test.go:43,321
backend/internal/service/ollama_cloud_usage_reset.go:15,48
backend/internal/service/openai_account_model_transient_test.go:18,20,21,30,32,33,44,46,47,73,74,75,83,85,86,122,124,125,145,147
backend/internal/service/openai_account_runtime_block_fastpath.go:205,206,210,211
backend/internal/service/openai_account_scheduler.go:164,169,170,171,174,177,180,386,394,395,411,429,430,431,432,436,446,449,450,451,452,453,460,463,464,465,466,467,475,476,477,478,480,483,484,487,490,494,1795,1796,1797,1800,1801,2146,2148,2154,2179,2181,2184,2188,2192,2225,2229,2275,2276,2279,2280,2282,2283,2368,2376,2378,2380,2381,2382,2383,2384,2388,2406,2409,2410,2411,2412,2413,2425,2428,2431,2432,2441,2451,2454,2458,2459,2468,2478
backend/internal/service/openai_account_scheduler_metrics_test.go:37,41,48,50,51
backend/internal/service/openai_account_scheduler_test.go:459,473,474,528,542,583,597,625,637,680,697,894,912,1014,1020,1182,1196,1197,1246,1260,1261,1262,1428,1446,1447,1452,1470,1471,1529,1543,1544,1595,1612,1613,1670,1687,1688,1689,1797,1802,2175,2180,2338,2352,2353,2386,2400,2401,2470,2487,2488,2535,2540,2541,2551,2556,2557,2587,2592,2593,2601,2606,2607,2644,2650,2651,2689,2696,2697,2740,2745,2746,2793,2798,2846,2851,2899,2904,3003,3017,3018,3075,3089,3090,3091,3137,3151,3152,3182,3194,3195,3259,3273,3274,3275,3276,3338,3352,3355,3582,3595,3847,3865,3913,3931
backend/internal/service/openai_account_scheduler_ws_snapshot_test.go:50,64
backend/internal/service/openai_client_transport.go:64,70
backend/internal/service/openai_codex_transform_test.go:485,497,500
backend/internal/service/openai_codex_turn_state_test.go:361,372
backend/internal/service/openai_content_session_seed_responses_test.go:107,114
backend/internal/service/openai_gateway_forward.go:232
backend/internal/service/openai_gateway_grok.go:1997,2001,2005,2021,2026,2027,2032,2040,2042,2043,2050,2067
backend/internal/service/openai_gateway_grok_compact.go:14
backend/internal/service/openai_gateway_grok_model_input_test.go:281,282,283
backend/internal/service/openai_gateway_grok_test.go:3857,3858,3859,3860
backend/internal/service/openai_gateway_scheduling.go:484,485,487,488
backend/internal/service/openai_guardian_affinity_test.go:146,153,371,379,438,446
backend/internal/service/openai_image_size_routing.go:259,260,261,266,270,273,280,282
backend/internal/service/openai_legacy_scheduler_decision_test.go:61,70,71,72,73,74,76,85,86,87,102,111,112,113,114,121,130,131,139,148,149,192,201,202,223,232,233,253,262,263
backend/internal/service/openai_plugin_account_directory.go:74
backend/internal/service/openai_plugin_account_directory_test.go:67
backend/internal/service/openai_quota_auto_reset_test.go:64,66,86,88
backend/internal/service/openai_routing_hint.go:99,106
backend/internal/service/openai_routing_hint_test.go:193,201,250,252,257,264,265
backend/internal/service/openai_ws_forwarder_payload.go:83,158,192
backend/internal/service/openai_ws_forwarder_support.go:26,45,50,227
backend/internal/service/openai_ws_forwarder_v2.go:28,159,174,236,274,334
backend/internal/service/openai_ws_protocol_forward_test.go:183,185,269,271,353,355,626,627,628
backend/internal/service/openai_ws_protocol_resolver_test.go:27,28,29,40,41,42,53,54,55,63,64,65,74,75,76,85,86,87,94,95,96,102,103,104,112,113,114,122,123,124,132,133,134,140,141,142,155,156,157,168,169,170,193,194,195,207,208,209,221,222,223,235,236,237,249,250,251,262,263,264
backend/internal/service/opencode_go.go:74
backend/internal/service/ops_upstream_context.go:202,530
backend/internal/service/payment_fulfillment.go:365
backend/internal/service/payment_fulfillment_test.go:258,412
backend/internal/service/ratelimit_service.go:175,176,182,183,184,185,186,187,191,198,200,202,205,206,207,208,209,210,213,222,223,224,225,226,227,232,233,241,242,243,244,245,246,249,250,253,254,255,263,264,265
backend/internal/service/risk_control_allowlist_test.go:88,93,94
backend/internal/service/scheduler_cache.go:105
backend/internal/setup/setup.go:432,433,434,479
backend/migrations/108_auth_identity_foundation_core.sql:112,123,124,126,127
backend/migrations/181_prompt_audit.sql:65,81,82,118,119
backend/pkg/pluginapi/v1/plugin.pb.go:1715,1772,1785
backend/pkg/pluginapi/v1/plugin.proto:219,230,242
frontend/src/api/__tests__/auth-oauth-adoption.spec.ts:19,33,47,62,97,112,127,142
frontend/src/api/auth.ts:261,265,266,268,269,588,591,601,604,609,612,618,627,635,638,643,646,651,654,659,662,666,670,676,678
frontend/src/components/account/__tests__/EditAccountModal.grokMediaEligibility.spec.ts:83
frontend/src/components/common/__tests__/DataTable.spec.ts:117
frontend/src/components/keys/UseKeyModal.vue:371,504,780,835,836
frontend/src/components/payment/__tests__/paymentFlow.spec.ts:78,87,88,89,90,91,95,103,104,108,116,117,118,122,136,137,138,139,140,141,145,156,157,158,159,160,164,173,174,175,179,188,189,193,208,209,210,214,231,232,233,237,247,248,252,261,262,263,267,276,280,291
frontend/src/features/prompt-audit/__tests__/components.spec.ts:89,99,193,200,206,243,250
frontend/src/features/prompt-audit/components/EventDetailDialog.vue:19,100,101,103,127
frontend/src/features/prompt-audit/components/EventWorkspace.vue:20,21,23,24,25,90,186,187,188,194,195,205,206
frontend/src/features/prompt-audit/components/FilterDeleteDialog.vue:36,37,39,40,41
frontend/src/features/prompt-audit/types.ts:179,199
frontend/src/features/prompt-audit/viewModel.ts:95,117
frontend/src/i18n/locales/en/admin/accounts.ts:1028
frontend/src/i18n/locales/en/admin/promptAudit.ts:11,65,80
frontend/src/i18n/locales/en/admin/settings.ts:604
frontend/src/i18n/locales/zh/admin/promptAudit.ts:11,65
frontend/src/views/auth/DingTalkCallbackView.vue:397,399,400,402,403,643,650
frontend/src/views/auth/EmailVerifyView.vue:346,348,349
frontend/src/views/auth/LinuxDoCallbackView.vue:398,400,401,403,404,638,645,649,650
frontend/src/views/auth/OidcCallbackView.vue:422,424,425,427,428,662,669,673,674
frontend/src/views/auth/WechatCallbackView.vue:599,601,602,604,605,872,879,883,884
frontend/src/views/auth/__tests__/LinuxDoCallbackView.spec.ts:165,484,638
frontend/src/views/auth/__tests__/OidcCallbackView.spec.ts:169,433,588
frontend/src/views/auth/__tests__/WechatCallbackView.spec.ts:359,654,835
frontend/src/views/user/PaymentView.vue:892,904,905,914,919,921,923,924,927,928,931,932,935,937,958,977,979,982,1089,1098,1104,1106
openspec/changes/add-openai-compatible-prompt-audit/design.md:135,354,375,543,651
openspec/changes/add-openai-compatible-prompt-audit/implementation-guide.md:225,247,287
openspec/changes/add-openai-compatible-prompt-audit/source-freeze/aicodex-prompt-audit-tracked.patch:2238,2280
openspec/changes/add-openai-compatible-prompt-audit/specs/prompt-input-audit/spec.md:196,225
openspec/changes/add-openai-compatible-prompt-audit/specs/prompt-input-guard/spec.md:187
openspec/changes/add-openai-compatible-prompt-audit/specs/security-audit-console/spec.md:103
openspec/changes/add-openai-compatible-prompt-audit/tasks.md:25,27
openspec/changes/add-openai-compatible-prompt-audit/verification.md:57
```

## 2. POST /v1/systemone end-to-end architecture (reusable patterns)

### Route, authentication, and admission

`RegisterGatewayRoutes(...)` registers `gateway.POST("/systemone", h.Gateway.SystemOne)` at `backend/internal/server/routes/gateway.go:220`.
The `/v1` group starts at `:199`.
Its middleware order is body limit, client request ID, ops error logger, endpoint normalization, API key authentication, model allowlist, field-conflict rejection, composite routing, and group requirement.
See `:200` through `:209`.
The earlier route map selects the text limit before middleware reads the body, at `:31` through `:48`.

`func (h *GatewayHandler) SystemOne(c *gin.Context)` starts at `backend/internal/handler/gateway_systemone.go:39`.
It requires the API key, its group, and the authenticated subject.
It reads lenient JSON at `:57`.
It calls `typesafe.ValidateSystemOneRequest(body)` at `:66`.
Only TypeSafe groups and compatible Composite targets proceed, at `:71`.
Security audit runs before scheduling, at `:77`.

`func ValidateSystemOneRequest(body []byte) (string, error)` lives at `backend/internal/pkg/typesafe/systemone.go:25`.
The model must equal `jev-latest`.
State accepts string, object, or array.
Questions form a nonempty keyed object.
The validator rejects ambiguous keys and validates noul, choice, and score questions.
Instructions can be absent or null.
`stream: true` fails locally at `:55`.
Unknown protocol fields retain the validator's explicit rules. Do not reuse this validator for Gemini Decisions.

The handler freezes the request pricing time with `WithGatewayTokenRequestPricing` at `gateway_systemone.go:85`.
It resolves channel mapping at `:87`.
It acquires a user concurrency slot at `:91`.
`wrapReleaseOnDone` releases the slot on cancellation.
`BillingCacheService.CheckBillingEligibility` runs after waiting, at `:102`.
That service owns billing limits, including RPM checks, rather than a separate System One rate-limit middleware.
The handler reserves inflight balance at `:112`.

### Selection, concurrency, and failover

`NewFailoverState(h.maxAccountSwitches, false)` starts the shared failover state at `gateway_systemone.go:124`.
Selection uses `GatewayService.SelectAccountWithLoadAwareness` at `:129`.
Both session and metadata keys are empty.
System One therefore does not create a sticky session from its state or questions.

The handler accepts an acquired slot or waits using the selection's wait plan at `:165`.
It checks the latest account against profit control at `:180`.
A veto releases the slot and records a bounded profit veto.
A successful admission wraps account-slot release for cancellation, at `:195`.
Forwarding starts at `:200`.
The handler releases the account slot immediately after forwarding.
`FailoverState.HandleFailoverError` owns account switches, pool retries, and cancellation at `:209`.
Selection exhaustion uses the same state at `:148`.

### Upstream construction and response

`func (s *GatewayService) ForwardSystemOne(ctx context.Context, c *gin.Context, account *Account, body []byte) (*SystemOneForwardResult, error)`
starts at `backend/internal/service/gateway_systemone.go:34`.

It requires a TypeSafe API-key account.
OAuth, Vertex, and Antigravity are not System One targets.
The service validates `account.GetTypeSafeBaseURL()` through the shared URL policy at `:43`.
A custom base URL permits a relay.
Account model mapping can replace only the body model, at `:47`.
Otherwise the request body remains intact.

`typesafe.NewSystemOneRequest(ctx, baseURL, key, body)` lives at `backend/internal/pkg/typesafe/client.go:50`.
It joins the base with `SystemOnePath`.
It sets `Authorization: Bearer <account key>` and `Content-Type: application/json`.
It does not forward client authentication or arbitrary client headers.
The service uses the account proxy and `s.httpUpstream.Do(req, proxyURL, account.ID, account.Concurrency)` at `gateway_systemone.go:66`.

The service accepts only 2xx responses.
`typesafe.DecodeSystemOneResponse(r io.Reader) (*SystemOneResponse, error)`, at `client.go:69`, reads at most 4 MiB plus one byte.
It requires a JSON object.
It preserves the response body and decodes model and token usage leniently.
Numeric usage strings and floats are supported by `systemOneTokenCount` at `:105`.

Successful responses retain their status and JSON content type.
The service normalizes non-JSON content types at `gateway_systemone.go:185`.
It captures upstream headers in the result but does not blindly copy all headers to the client.
The handler sends the body at `gateway_systemone.go:246`.
There is no streaming conversion.

### Errors and ops

`handleSystemOneErrorResponse(...)` starts at `backend/internal/service/gateway_systemone.go:133`.
It reads a bounded error body and records sanitized ops context.
400, 413, and 422 are caller request errors.
They do not change account state or trigger failover.
Other responses use `RateLimitService.HandleUpstreamError` at `:158`.
Retryable statuses or an account-state change produce `UpstreamFailoverError`.
Pool mode controls same-account eligibility.
401 marks an account-auth failure at `:173`.

Transport failures use the shared `handleUpstreamTransportError`, at `:68`.
Malformed or oversized successful responses produce `response_error` ops events at `:79`.
They do not produce a failover error.
This prevents replay after an accepted, potentially charged call.
The handler reports the failure without replay at `gateway_systemone.go:228`.

### Billing, cost, and tests

`recordSystemOneUsage(...)` starts at `backend/internal/handler/gateway_systemone.go:252`.
It snapshots endpoint names, quota platform, session ID, request hash, channel fields, and request pricing time.
It copies only `ForwardResult`, so the queued task does not retain the response body.
It calls `submitMandatoryUsageRecordTask` and `GatewayService.RecordUsage` at `:265`.

`func (s *GatewayService) RecordUsage(ctx context.Context, input *RecordUsageInput) error`
lives at `backend/internal/service/gateway_usage_billing.go:660`.
The common core selects the billing model and multipliers at `:802`.
It computes costs, builds usage logs, and applies balance or subscription billing.
Account statistics use the actual upstream model at `:850`.
`applyUsageBilling` receives the request fingerprint and quota platform at `:881`.
Billing failures still write an unsettled usage record at `:895`.

The built-in TypeSafe rate is USD 0.042 per million input tokens, with zero output charge.
This is an upstream code value, not a Gemini price.
See `backend/internal/service/billing_service.go:797`.
Dynamic and configured prices still use the shared billing path.

Relevant tests, inspected but not executed:

- `backend/internal/handler/gateway_systemone_test.go:27`: authentication.
- `:34`: wrong-platform rejection before scheduling.
- `:86`: TypeSafe rejection on other protocols.
- `backend/internal/pkg/typesafe/systemone_test.go:11`: valid question types.
- `:37`: invalid requests and streaming rejection.
- `:91`: lenient usage shapes.
- `:117`: non-object responses.
- `backend/internal/service/gateway_systemone_test.go:73`: native wire body and usage.
- `:104`: account model mapping.
- `:155`: schema passthrough.
- `:197`, `:228`, `:284`, `:311`, `:338`: shared policy and account-state effects.
- `:258`: transport and timeout failover.
- `:366`, `:388`, `:403`: content type, response limit, and usage billing.
- `backend/internal/service/billing_service_test.go:135`: TypeSafe price and channel override.

## 3. /v1beta and /antigravity/v1beta architecture & exact reusable hooks

### Actual owners and route chains

The tag has no `GeminiV1BetaHandler` type.
The methods belong to `GatewayHandler` in `backend/internal/handler/gemini_v1beta_handler.go`.
The requested `backend/internal/handler/antigravity_gateway_handler.go` does not exist.
Both native Gemini route groups call the same `GatewayHandler` methods.

The `/v1beta` group starts at `backend/internal/server/routes/gateway.go:358`.
Its chain includes the common body limit, request ID, ops logging, endpoint normalization, Google API-key authentication, allowlist, field-conflict rejection, Composite Gemini target resolution, and group requirement.
See `:359` through `:367`.
It registers model list, model details, model actions, and cached-content operations.
A root `POST /decisions` route must be added explicitly. The existing wildcard starts under `/models/`.

The `/antigravity/v1beta` group starts at `gateway.go:532`.
It adds `ForcePlatform(PlatformAntigravity)` before Google authentication.
See `:537`.
It shares model list, details, and actions at `:543` through `:545`.
It has no cached-content or Decisions route.

`func APIKeyAuthWithSubscriptionGoogle(apiKeyService *service.APIKeyService, subscriptionService *service.SubscriptionService, cfg *config.Config) gin.HandlerFunc`
starts at `backend/internal/server/middleware/api_key_auth_google.go:25`.
It uses the existing Google credential extraction, invalid-auth controls, IP restrictions, user checks, and subscription context.
It rejects the deprecated `api_key` query parameter at `:37`.
Reuse this middleware to preserve supported Google authentication forms.

### Native handler flow

`func (h *GatewayHandler) GeminiV1BetaModels(c *gin.Context)`
starts at `backend/internal/handler/gemini_v1beta_handler.go:322`.

It validates authentication and effective platform.
It parses model and action from `modelAction`, at `:351`.
It validates the model as a safe URL segment.
It reads Composite model resolution from context at `:363`.
Only `streamGenerateContent` selects client streaming, at `:371`.

It reads the body and freezes pricing time at `:374` and `:390`.
It resolves channel mapping at `:394`.
Security audit runs at `:401`.
It resolves explicit cache bindings at `:411`.
These bindings lock selection to the cache owner and disable account switches, at `:562`.

The handler builds a concurrency helper without Claude ping frames, at `:420`.
It acquires the user slot, checks billing eligibility, and reserves inflight balance at `:427`, `:440`, and `:451`.

For ordinary generation, sticky selection first uses a Gemini CLI identity.
It otherwise uses `GenerateGeminiContentSessionHash(apiKey.ID, reqModel, body)`, at `:471`.
The key gains a `gemini:` prefix.
The handler prefetches an existing binding at `:481`.
It can also match Gemini content digest chains, at `:500`.
These helpers assume a generation request with contents.
A Decisions request needs an explicit session policy. Empty generation fields must not create a shared false identity.

Selection uses `GatewayService.SelectAccountWithLoadAwareness`, at `:587`.
It tracks failed accounts through `NewFailoverState`, at `:576`.
It clears account-specific thought signatures when the selected account changes, at `:644`.
Account waiting includes bounded queue counters, at `:675`.
Profit admission runs at `:714`.
Sticky binding happens after admission, at `:739`.
All slot releases are cancellation-aware.

At `:753`, non-API-key Antigravity accounts use `AntigravityGatewayService.ForwardGemini`.
All other selected accounts use `GeminiMessagesCompatService.ForwardNative`, at `:766`.
Thus an Antigravity API-key relay can use the native Gemini transport.
A platform name alone does not identify the upstream protocol.

The handler snapshots usage fields at `:815`.
It calls `GatewayService.RecordUsage` through `submitUsageRecordTask`, at `:825`.
A new nonstreaming billable endpoint should follow the mandatory System One recording pattern where appropriate.

### Native service targets and transformations

Exact signature at `backend/internal/service/gemini_messages_compat_service.go:1096`:

```go
func (s *GeminiMessagesCompatService) ForwardNative(
    ctx context.Context, c *gin.Context, account *Account,
    originalModel string, action string, stream bool, body []byte,
) (*ForwardResult, error)
```

`ForwardNative` accepts only `generateContent`, `streamGenerateContent`, and `countTokens`, at `:1116`.
It filters empty generation parts at `:1111`.
It inserts thought signatures at `:1123`.
Account mapping applies to API-key and service-account types, at `:1127`.
These transformations must not run blindly on a new Decisions schema.

| Account target | Request construction | Authentication and behavior |
| --- | --- | --- |
| API key or compatible relay | `gemini_messages_compat_service.go:1154` | Account base URL, URL policy, `x-goog-api-key`, direct body |
| AI Studio OAuth without project | `:1229` | Account base URL, Bearer access token, direct body |
| Code Assist OAuth with project | `:1198` | Fixed Code Assist base, `/v1internal:<action>`, wrapped model/project/request |
| Vertex service account | `:1252` | Vertex project/location/model URL, direct body, shared Vertex auth helper |

API-key transport uses `buildGeminiAIStudioModelActionURL`, at `:1168`.
The OAuth AI Studio branch uses the same builder, at `:1236`.
The helper lives at `backend/internal/service/gemini_upstream_url.go:23`.
Its action allowlist and URL shape are generation-specific.
It always builds `/v1beta/models/<model>:<action>`.
Calling it with `decisions` cannot produce `/v1beta/decisions`.

OAuth access tokens come from the existing `GeminiTokenProvider.GetAccessToken`.
Code Assist adds the CLI user agent and wraps the body at `:1209`.
For nonstreaming generateContent, Code Assist uses streaming upstream and aggregates the result, at `:1142`.
For countTokens, it forces AI Studio instead, at `:1147`.

Vertex uses `buildVertexGeminiAccountURL(account, model, action, stream, cachedContentLocation)`
at `backend/internal/service/vertex_service_account.go:344`.
That helper supports project/region routing and the Express API-key form.
`setVertexGeminiAuth(ctx, req, account, tokenProvider) error`, at `:380`, selects API key or service-account Bearer token.
`validateVertexGeminiAction`, at `:369`, allows only the three existing generation actions.
The tag provides no Vertex Decisions URL or Code Assist Decisions contract.

The native request builders set gateway-owned authentication and JSON content type.
They do not copy arbitrary client headers.
Successful native responses use the existing filtered response-header writer, at `gemini_messages_compat_service.go:2860`.

### Retry, errors, streaming, and usage

Native account attempts start at `gemini_messages_compat_service.go:1279`.
They use `s.httpUpstream.Do` at `:1298`.
Transport errors use the shared Gemini transport handler.
The service checks explicit-cache failures and error policy before normal retries, at `:1321` and `:1329`.
It uses `geminiMaxAttemptsPerAccount`, `shouldRetryGeminiUpstreamError`, and `sleepGeminiBackoff`.
429 handling updates shared account limits at `:1348`.
The last error response remains available for final policy and Google error output.

Final policy runs at `:1447`.
Google project configuration failures can fail over, including selected 400 responses.
Ordinary request errors use native Google output.
`shouldFailoverGeminiUpstreamError` drives retryable status handling at `:1525`.
`appendOpsUpstreamError` records retry and failover events, including account and request identity.
Client cancellation remains attached to upstream requests and slot cleanup.

Success handling splits at `:1560`.
Streaming uses `handleNativeStreamingResponse`.
Nonstreaming uses direct response handling or Code Assist SSE aggregation.
`handleNativeNonStreamingResponse(...)`, at `:2826`, reads a bounded body, unwraps OAuth responses when needed, filters headers, and sends the response.
It also records generation-specific response signals.
A Decisions result must not inherit generation empty-content detection without review.

`func extractGeminiUsage(data []byte) *ClaudeUsage`, at `:3102`, expects `usageMetadata`.
It computes uncached input as `max(promptTokenCount - cachedContentTokenCount, 0)`.
It computes output as `candidatesTokenCount + thoughtsTokenCount`.
It stores cached input separately.
It also reads image output details.
Reuse this helper only if the confirmed Decisions response has these semantics.

### Antigravity transport

The native Gemini implementation is split into `backend/internal/service/antigravity_gateway_gemini.go`.
Its main signature at `:44` is:

```go
func (s *AntigravityGatewayService) ForwardGemini(
    ctx context.Context, c *gin.Context, account *Account,
    originalModel string, action string, stream bool, body []byte,
    isStickySession bool, options ...ForwardGeminiOption,
) (*ForwardResult, error)
```

It accepts generation actions only, at `:71`.
CountTokens returns a local zero response.
It maps the requested model, gets the Antigravity token, and resolves the project.
It injects an identity prompt, cleans generation schema, reconciles tools, and inserts signatures, at `:128`.
It wraps the body through `wrapV1InternalRequest`, at `:150`.
It always calls upstream `streamGenerateContent`, at `:155`.

`wrapV1InternalRequest(projectID, model string, originalBody []byte) ([]byte, error)`
lives at `backend/internal/service/antigravity_gateway_service.go:741`.
The wrapper includes project, request ID, user agent, request type, model, and request.
`unwrapV1InternalResponse(body []byte) ([]byte, error)` lives at `:765`.

`antigravityRetryLoop(p antigravityRetryLoopParams) (*antigravityRetryLoopResult, error)`
lives at `backend/internal/service/antigravity_gateway_retry.go:498`.
It owns shared retry, URL fallback, and model-limit behavior.
The Gemini forwarder converts account-switch signals to `UpstreamFailoverError`, at `antigravity_gateway_gemini.go:180`.
It supports configured model fallback and signature recovery.
It records upstream errors and returns sanitized client errors, at `:353`.
Streaming and stream aggregation split at `:428`.
The returned `ForwardResult` begins at `:460`.

This transport is not a native Decisions passthrough hook.
The current tag supplies no evidence that Antigravity OAuth supports a Decisions action.
A compatible API-key relay remains a separate case from OAuth.

### Model discovery

`func (h *GatewayHandler) GeminiV1BetaListModels(c *gin.Context)`
starts at `backend/internal/handler/gemini_v1beta_handler.go:36`.

It merges eligible Antigravity IDs and applies the group allowlist.
Forced Antigravity listing returns its fallback model metadata, at `:74`.
If all Gemini accounts declare model mappings, the handler returns those declared IDs, at `:80`.
Otherwise it selects a models-endpoint account at `:98` and calls `ForwardListModels`, at `:109`.
It preserves unknown upstream envelope fields when it merges or filters model lists.
Fallback lists apply when the existing fallback predicate permits them, at `:114`.

Reusable service methods:

- `DeclaredModelIDs(ctx context.Context, groupID *int64) ([]string, error)` at `backend/internal/service/gemini_models_endpoints.go:30`.
- `SelectAccountForModelsEndpoints(ctx context.Context, groupID *int64) (*Account, error)` at `:81`.
- `ForwardListModels(ctx context.Context, account *Account) (*UpstreamHTTPResult, error)` at `:165`.
- `ForwardGetModel(ctx context.Context, account *Account, model string) (*UpstreamHTTPResult, error)` at `:193`.
- `AntigravityGeminiModelIDs(ctx context.Context, groupID *int64, requireMixed bool) ([]string, error)` at `gemini_messages_compat_service.go:500`.

Models-endpoint selection prefers compatible AI Studio accounts over Vertex.
Vertex service accounts obtain publisher models.
Vertex API-key accounts use the builtin list.
Listing a mapped model does not prove that its account supports the Decisions endpoint.
A new fallback model must advertise only verified methods.

### Reuse map and required seams

| Owner | Exact reusable signature and anchor | Use |
| --- | --- | --- |
| GatewayService | `SelectAccountWithLoadAwareness(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, metadataUserID string, sub2apiUserID int64) (*AccountSelectionResult, error)`, `gateway_scheduling.go:100` | Native scheduler, exclusions, slots, wait plan |
| GatewayService | `ResolveChannelMappingAndRestrict(ctx context.Context, groupID *int64, model string) (ChannelMappingResult, bool)`, `gateway_forward.go:974` | Channel mapping and restriction |
| GatewayService | `BindStickySessionAfterProfitAdmission(ctx context.Context, groupID *int64, sessionHash string, accountID int64) error`, `gateway_service.go:1106` | Admission-aware binding |
| GatewayService | `GetCachedSessionAccountID(ctx context.Context, groupID *int64, sessionHash string) (int64, error)`, `gateway_service.go:1127` | Existing session lookup |
| GatewayService | `RecordUsage(ctx context.Context, input *RecordUsageInput) error`, `gateway_usage_billing.go:660` | Cost, persistence, quotas, and billing |
| BillingCacheService | `CheckBillingEligibility(ctx context.Context, user *User, apiKey *APIKey, group *Group, subscription *UserSubscription, platform string) error`, `billing_cache_service.go:744` | Shared quota and rate admission |
| BillingService | `CalculateCostUnified(input CostInput) (*CostBreakdown, error)`, `billing_service.go:1721` | Shared pricing resolver |
| BillingService | `GetModelPricing(model string) (*ModelPricing, error)`, `billing_service.go:1541` | Existing model pricing |
| BillingService | `GetModelPricingWithChannel(model string, channelPricing *ChannelModelPricing) (*ModelPricing, error)`, `billing_service.go:1623` | Channel token overrides |
| PricingService | `GetModelPricing(modelName string) *LiteLLMModelPricing`, `pricing_service.go:1288` | Normalized model lookup |
| PricingService | `GetIdentifiedModelPricing(modelName string) *LiteLLMModelPricing`, `pricing_service.go:1362` | Lookup without family guessing |
| GatewayHandler | `submitMandatoryUsageRecordTask(parent context.Context, task service.UsageRecordTask)`, `gateway_handler.go:2639` | Durable billing submission pattern |
| Handler failover | `NewFailoverState`, `HandleFailoverError`, `HandleSelectionExhausted` | Existing bounded switching and cancellation |
| Gemini service | `validateUpstreamBaseURL(raw string) (string, error)`, `gemini_messages_compat_service.go:479` | Existing outbound URL policy |
| Gemini service | `checkErrorPolicyInLoop`, `finalErrorPolicy`, `geminiMaxAttemptsPerAccount`, `shouldRetryGeminiUpstreamError`, `shouldFailoverGeminiUpstreamError`, `:1632`, `:1653`, `:1684`, `:1691`, `:1711` | Existing policy decisions |
| Antigravity service | `ForwardGemini`, `antigravityRetryLoop`, `WithForwardGeminiSession(groupID int64, sessionHash string) ForwardGeminiOption` | Existing generation transport only |

Reuse package-private helpers by adding code to the same upstream package.
There is no need for a new dependency-injection service merely to add methods to existing receivers.

Four integration gaps need explicit design:

1. Composite Gemini routing reads URL parameters only, at `backend/internal/server/routes/gateway.go:672`.
   A root Decisions route must extract the body model before Composite resolution.
   Reuse `requestmodel.FromBodyForRoute`, at `backend/internal/pkg/requestmodel/requestmodel.go:86`.
   Keep group allowlist and conflict rejection before the rewrite.
2. Endpoint metadata needs a distinct Decisions constant and derivation.
   Gemini upstream derivation currently defaults to `/v1beta/models`, at `backend/internal/handler/endpoint.go:236`.
   Without a change, usage records would mislabel a new Decisions call.
3. Security audit must cover the confirmed Decisions evidence and questions.
   Existing Gemini moderation reads `contents`, at `backend/internal/service/content_moderation_input.go:45`.
   Prompt audit also reads generation content, at `backend/internal/securityaudit/prompt_snapshot.go:348`.
4. Pricing requires a dedicated, verified model entry or explicit configured pricing.
   The tag has no Gemini Decisions card.
   `BillingService.getModelPricingAt` returns `ErrModelPricingUnavailable` when both dynamic and fallback pricing fail, at `billing_service.go:1618`.
   Do not reuse TypeSafe or OpenAI Decisions prices.

## 4. Upstream PR #7922 & Issue #7929 findings (unauthenticated public data)

### Source state

Public reads succeeded with HTTP 200 on 2026-11-29 local time.
The first two responses reported 56 and 55 requests remaining.
Rate limiting did not block this audit.

Sources:

- [PR #7922](https://github.com/Wei-Shaw/sub2api/pull/7922)
- [PR issue metadata and body](https://api.github.com/repos/Wei-Shaw/sub2api/issues/7922)
- [PR metadata](https://api.github.com/repos/Wei-Shaw/sub2api/pulls/7922)
- [PR file diff data](https://api.github.com/repos/Wei-Shaw/sub2api/pulls/7922/files?per_page=100)
- [Issue #7929](https://github.com/Wei-Shaw/sub2api/issues/7929)
- [Issue metadata and body](https://api.github.com/repos/Wei-Shaw/sub2api/issues/7929)

PR #7922 was open and unmerged.
Its head was `ee4a02f972dcd04852cc5bae0b747f50100b4699`.
It contained one commit and 38 changed files.
The public metadata reported `mergeable: false` against the then-current main branch.
That value does not describe compatibility with v0.2.26.

Issue comments for both objects and PR review comments returned empty arrays.
The findings below describe a contributor proposal and a feature request.
They do not establish maintainer approval or released Gemini behavior.

### PR #7922 design

The PR adds OpenAI `POST /v1/decisions` for `gpt-6-luna`.
It keeps TypeSafe `/v1/systemone` separate.
Its protocol uses `input` plus an ordered questions array.
It preserves duplicate or omitted names and distinguishes Boolean choices from strings.

The PR adds `credentials.openai_decisions_protocol`, with `openai` as default and `openrouter` as an explicit option.
OpenRouter uses `/api/alpha/decisions` and `openai/gpt-6-luna-decisions`.
Its first adapter supports text and one inline image.
The scheduler uses an independent Decisions capability.
It excludes unsupported OAuth and token account types.
Multiple-image requests skip OpenRouter accounts.

The PR's new `backend/internal/handler/openai_decisions.go` defines:
`func (h *OpenAIGatewayHandler) Decisions(c *gin.Context)`.
Its new `backend/internal/service/openai_decisions.go` defines:
`func (s *OpenAIGatewayService) ForwardDecisions(ctx context.Context, c *gin.Context, account *Account, body []byte) (*OpenAIDecisionsForwardResult, error)`.
These symbols exist in the PR diff, not in the audited tag.

The forwarder reconstructs each protocol from the original client body.
It excludes 400, 413, and 422 from account failover.
A successful response that fails conversion returns an ordinary error.
It does not replay the accepted call.
The handler freezes usage metadata before asynchronous billing.

The PR's `backend/internal/pkg/openai_decisions/protocol.go:16` defines the endpoint and model constants.
`openrouter.go:15` defines the OpenRouter model and endpoint.
The adapter maps predicate to noul and uses stable synthetic question and choice IDs.
It maps responses back to the original order and typed values.
It validates answer distributions, scores, and usage.

The pricing diff adds a dedicated OpenRouter card at USD 0.10 per million input tokens.
It keeps configured channel prices and user/group multipliers.
It does not substitute upstream `usage.cost` for the customer price.
The relevant changed owners are `billing_service.go` and `openai_gateway_usage.go`.
These values apply to the PR's OpenRouter adapter, not Gemini Decisions.

The PR also extends content moderation and prompt audit.
Its tests cover protocol conversion, capability selection, billing, errors, cancellation, and failover.
Its body reports targeted checks but says no real paid probe ran.
This audit inspected those public claims and diff data. It did not execute that branch.

### Issue #7929 boundaries

Issue #7929 requests bidirectional Decisions/System One protocol conversion.
It explicitly separates protocol conversion from automatic chat-model routing.

Its acceptance conditions preserve question IDs, question order, names, typed choices, probability distributions, score levels, refusals, and usage.
It requests local rejection of information that the destination cannot represent.
It requests eligible-account filtering before dispatch.
It also requires original-body reconstruction on failover and no replay after a successful call.

The issue preserves native endpoint behavior by default.
Conversion requires an explicit compatible account or route.
It asks for authenticated HTTP tests in both directions, including billing and eligibility.

Neither public object defines Gemini `/v1beta/decisions`, `models/gemini-decision-1`, its OAuth scopes, its Vertex form, or its response usage fields.
Their useful contribution is endpoint isolation, explicit capability selection, faithful conversion, and billing discipline.

## 5. Cross-plugin patch overlap & conflict check

### Existing overlap

The parent discovers plugin paths in lexical order.
The current active order is:

1. `plugins/codex-candy-eval`
2. `plugins/gemini-signature-rectifier`
3. `plugins/sub2api-quota-extension`

The template has no patch and does not participate.
A new `plugins/gemini-decision-api` path sorts after Candy and before the signature rectifier.

| Shared owner candidate | Existing plugin patch | Conflict consequence |
| --- | --- | --- |
| `backend/internal/server/routes/gateway.go` | None of the three plugins | New route hunks have no current plugin owner |
| `backend/internal/handler/gemini_v1beta_handler.go` | None | A small common-handler seam avoids current patch overlap |
| `backend/internal/service/gemini_messages_compat_service.go` | Signature rectifier, patch line 97 | Native forwarding changes must preserve exact rectifier contexts |
| `backend/internal/service/antigravity_gateway_gemini.go` | None | No current plugin hunk, but protocol support remains unproved |
| `backend/internal/handler/endpoint.go` | None | Add distinct endpoint metadata here |
| `backend/internal/service/billing_service.go` | None | Dedicated model price changes have no current plugin owner |
| `backend/internal/service/content_moderation_input.go` | None | New schema extraction has no current plugin owner |
| `backend/internal/securityaudit/prompt_snapshot.go` | None | Prompt-audit extraction has no current plugin owner |
| `backend/cmd/server/wire_gen.go` | Quota patch line 1 | Avoid unnecessary new DI constructor arguments |
| `backend/internal/service/wire.go` | Quota patch line 2013 | Add methods to existing services instead |
| `backend/internal/server/routes/admin.go` | Candy integration patch line 36 and quota patch line 740 | Existing hunks already compose. A Decisions endpoint needs neither |
| `backend/internal/service/admin_account.go` | Candy integration patch line 75 and quota patch line 1768 | Avoid broad account-form or credential changes without need |

The signature rectifier changes these pristine ForwardNative regions:

- Line 1123: replaces unconditional signature insertion with a setting-controlled cleaner.
- Line 1274: adds recovery state and ops helpers around the response declaration.
- Line 1281: records request-build failures during signature retry.
- Line 1297: records transport failures during signature retry.
- Line 1316: adds cancellation and signature-retry response tracking.
- Line 1333: adds one signature recovery resend before transient retry.

See `plugins/gemini-signature-rectifier/patches/gemini-signature-rectifier.patch:101`, `:120`, `:156`, `:164`, `:172`, and `:193`.
A large ForwardNative extraction would change those contexts and can break the later rectifier patch.
New business code should use separate files and narrowly scoped seams.
Do not regenerate the rectifier's business logic inside the Decisions plugin.

### Application evidence

The audit created a separate temporary checkout at the exact baseline.
It applied all nine existing patches with the build's command:
`git apply --binary <patch>`.
It used lexical plugin and patch order.
All nine patches applied successfully.

Candy's vendor-assets patch emitted three existing trailing-whitespace warnings.
No patch failed.
This check did not compile or execute business tests.

No new Decisions patch exists in this research assignment.
Therefore, a zero-conflict claim for that future patch has no executable evidence yet.
The implementation acceptance condition is concrete:
apply the new standalone patch to pristine v0.2.26, then apply the complete lexical composition with the new plugin in its actual position.
The later rectifier and quota patches must both apply without edits.
A proposed native-service refactor is acceptable only after that composition succeeds.

## 6. New plugin layout & design options / open decisions for the user

### Local layout and delivery contract

Use the template's standalone build kit.
The signature rectifier also carries that kit.
The rectifier currently has no root README, so use the template README as the local usage reference.

Expected structure:

```text
plugins/gemini-decision-api/
  .github/workflows/build.yml
  .gitignore
  LICENSE
  licenses/
  patches/
    gemini-decision-api.patch
  scripts/
    build.py
    installer/
  tests/
    support.py
    test_build.py
    test_installer_test.go
    test_*_test.go
  assets/                    # only when test or runtime data needs it
```

The root plugin license is the standard LGPLv3 text.
Keep inherited MIT and GPL/LGPL notices under `licenses/`.
The parent build and installer retain their existing license scope.
See `plugins/sub2api-plugin-template/README.md:61` and `.trellis/spec/guides/index.md:5`.

`discover_plugins(root)`, at `scripts/build.py:54`, reads `.gitmodules`.
It sorts paths at `:67`, requires initialized submodules, and excludes empty patch directories at `:71`.
A plain unregistered folder is not enough for the combined build.
Standalone mode returns the root directly when it has `patches/`, at `:55`.

`apply_patches(tree, plugins)`, at `scripts/build.py:74`, sorts each plugin's patch filenames and uses `git apply --binary`.
It has no dependency manifest or conflict resolver.
Patch failure stops the build.

`tests/test_build.py:41` creates zeta, alpha, and an empty template in unsorted order.
The fixture makes alpha patches depend on lexical filename order, at `:50`.
Zeta changes the same source file in another hunk, at `:53`.
The combined test asserts patch order at `:211`.
It verifies that common build and installer tests run once, at `:100` and `:202`.
It verifies empty-template exclusion at `:220`.
Standalone delivery has a separate test at `:228`.

Native Go tests stay flat in `tests/`.
They declare the destination package with `// sub2api-package: backend/internal/service` or the affected handler package.
See `plugins/sub2api-plugin-template/README.md:37`.
Data files belong in `assets/`.

The workflow runs on pull requests and manual dispatch, not push.
See `plugins/sub2api-plugin-template/.github/workflows/build.yml:4`.
The default manual tag is v0.2.26, at `:11`.
Checkout disables persisted credentials, at `:66`.
The source stage calls the same build script, at `:83`.
The existing kit covers Linux amd64/arm64, Darwin amd64/arm64, and Windows amd64.

### Preferred direction

Prefer a native Gemini Decisions endpoint on existing GatewayHandler and GeminiMessagesCompatService receivers.
Keep its protocol parser and endpoint-specific request construction in new upstream files.
Reuse the current middleware, scheduler, concurrency helper, failover state, token provider, error policy, pricing resolver, and usage recorder.

Use a small common execution seam where the current native handler needs parameterized model, endpoint, and forwarder selection.
Do not fake a `/models/<model>:generateContent` request.
Do not call the generation URL builder for a root Decisions endpoint.
Keep the actual client path, body, and endpoint metadata consistent.

The native service has no generic root-endpoint retry executor today.
A shared transport seam may be needed to reuse its existing retry loop.
Keep the rectifier's matched text intact and prove lexical composition before adopting that seam.
A separate full copy of the handler, scheduler, retry loop, or billing engine would increase drift.

Initially select only target classes whose Decisions contract has been confirmed.
The API-key AI Studio path and compatible relay path are the smallest implementation boundary.
Existing direct AI Studio OAuth infrastructure can provide tokens, but that alone does not prove authorization for Decisions.
Code Assist, Vertex, and Antigravity OAuth require their own verified endpoint contract.
Exclude unsupported targets before account acquisition and upstream dispatch.

Keep response bytes intact where the protocol permits.
Decode only the metadata needed for usage, model identity, and error handling.
Never switch accounts merely because a successful response cannot be decoded.
Record the accepted-call error for reconciliation.

### Design options

| Option | Benefit | Required evidence or cost |
| --- | --- | --- |
| Native Gemini Decisions, API-key and compatible relay first | Smallest route and transport change, preserves native schema | Confirm Gemini schema, model rules, usage, endpoint, and price |
| Native Gemini Decisions plus direct AI Studio OAuth | Reuses token refresh and account pool | Confirm Decisions OAuth scope and account entitlement |
| Code Assist, Vertex, and Antigravity OAuth targets | Broader account coverage | Each needs a real endpoint and response contract. Existing generation wrappers are insufficient |
| OpenAI/System One protocol bridges | Client interoperability | Separate conversion scope, representability rules, typed-value tests, and billing-model rules |

Choose the first option unless the product requirement explicitly includes other target classes.
Keep conversion bridges as a separate decision.
PR #7922 and Issue #7929 show why native support and conversion have distinct acceptance conditions.

### Open decisions and evidence needed for planning

1. Confirm the exact Gemini Decisions request and response schema.
   Include questions, images, refusal, model spelling, streaming, response limits, and usage fields.
   Neither the audited tag nor the two public objects answers this.
2. Confirm supported upstream target classes.
   Decide whether the first release includes direct AI Studio OAuth.
   Code Assist, Vertex, and Antigravity OAuth remain unsupported until their contracts are established.
3. Confirm pricing and billing semantics.
   Choose the verified Gemini model card or an explicit configured price.
   Preserve channel prices, multipliers, requested model, upstream model, quota platform, and actual endpoint.
4. Decide Composite routing and model discovery behavior.
   Body-model routing must run before Composite selection.
   Discovery must not advertise generation methods for a Decisions-only model.
5. Decide session behavior.
   Stateless selection is a reasonable first default, following System One.
   Use explicit client session identity only if the Decisions contract needs it.
6. Decide whether `/antigravity/v1beta/decisions` is an accepted public alias.
   Its existence must not imply that Antigravity OAuth can execute Decisions.
7. Accept the standalone and combined patch-application checks as implementation gates.
   Add controlled HTTP tests for auth, eligible-account selection, native bytes, cancellation, failover, and billing.
   Test malformed accepted responses without replay.

### Audit completion and limits

The audit inspected source and tests.
It verified the exact upstream commit and successful application of the nine existing patches.
It did not run a production build, business tests, or provider-backed calls.
The report identifies the protocol and price facts that planning still needs.

Only this report changed in the repository.
The audit moved both temporary trees to macOS Trash.

