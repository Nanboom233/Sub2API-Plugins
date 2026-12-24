# OMP file and failure inventory

## Scope and date

Date: 2026-12-24, Asia/Shanghai.
This inventory supports the [main audit](omp-mistral-custom-logs-and-sessions.md).
The source files remained live. Counts refer to the captured scan.

The audit read every retained `*.jsonl` under `[OMP_SESSIONS]/`: 1,005 files.
The table below lists every file with actual `mistral-custom` assistant messages: 192 files.
Append `.jsonl` to each file stem. Expand its prefix with this table.

| Prefix | Directory below `[OMP_SESSIONS]/` |
| --- | --- |
| `N` | `-Code-O-omp-plugins/session_005/` |
| `O` | `-Code-O-omp-plugins/` |
| `W` | `-Code-W-wechat-browser-bridge/` |
| `S` | `-Code-S-Sub2API-Plugins/` |
| `A` | `-Code-A-agent-speed/` |
| `C` | `-Code-A-agy-ccline-src/` |
| `M` | `-Code-M-Metrolist/` |
| `T` | `--private-tmp--/` |

`Turns`, `Errors`, `Aborts`, and `Tool turns` count custom-provider assistant messages only.
`Interrupts` counts the exact upstream-interruption error, which is a subset of `Errors`.
The single model is `deepseek-v4-1-flash-1017`.
The rows follow the first target assistant timestamp, which can differ from the session filename date.

## Target session files

| ID | File stem | Turns | Errors | Aborts | Interrupts | Tool turns |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| S001 | `W/session_006` | 77 | 0 | 1 | 0 | 76 |
| S002 | `S/session_001` | 2 | 1 | 0 | 0 | 1 |
| S003 | `W/session_007` | 5 | 3 | 0 | 0 | 2 |
| S004 | `S/session_008` | 5 | 3 | 0 | 0 | 2 |
| S005 | `S/session_009` | 2 | 0 | 0 | 0 | 0 |
| S006 | `A/session_010` | 78 | 0 | 1 | 0 | 76 |
| S007 | `A/session_011` | 38 | 0 | 0 | 0 | 37 |
| S008 | `A/session_012` | 24 | 0 | 0 | 0 | 23 |
| S009 | `T/session_013` | 94 | 0 | 0 | 0 | 92 |
| S010 | `W/session_014` | 14 | 0 | 0 | 0 | 13 |
| S011 | `S/session_003` | 649 | 54 | 1 | 2 | 586 |
| S012 | `W/session_015` | 52 | 0 | 0 | 0 | 51 |
| S013 | `N/DeepSeekOmpDialogs` | 78 | 0 | 0 | 0 | 77 |
| S014 | `N/DeepSeekBetterTuiFit` | 57 | 0 | 0 | 0 | 56 |
| S015 | `A/session_016` | 85 | 0 | 0 | 0 | 84 |
| S016 | `N/DeepSeekDockPainters` | 104 | 0 | 0 | 0 | 103 |
| S017 | `M/session_017` | 44 | 0 | 0 | 0 | 43 |
| S018 | `N/DeepSeekStage1Probe` | 85 | 0 | 0 | 0 | 84 |
| S019 | `N/ResearchOmpNativeSettings` | 101 | 0 | 0 | 0 | 100 |
| S020 | `M/session_018` | 32 | 0 | 0 | 0 | 30 |
| S021 | `N/DeepSeekVerify5NativeFolds` | 35 | 0 | 0 | 0 | 34 |
| S022 | `N/DeepSeekAuditScreenshotBugs` | 98 | 0 | 0 | 0 | 97 |
| S023 | `N/DeepSeekAuditDockDrift` | 104 | 0 | 0 | 0 | 103 |
| S024 | `N/DeepSeekVerifyScrollZeroShrink` | 20 | 0 | 0 | 0 | 19 |
| S025 | `N/DeepSeekStage1MergeProbe` | 155 | 0 | 0 | 0 | 154 |
| S026 | `N/DeepSeekCheckJobLineFields` | 2 | 0 | 0 | 0 | 1 |
| S027 | `N/DeepSeekStage1GapFix` | 44 | 0 | 0 | 0 | 43 |
| S028 | `N/DeepSeekBoundaryAndHostBaseline` | 128 | 0 | 0 | 0 | 127 |
| S029 | `W/session_019` | 22 | 0 | 0 | 0 | 21 |
| S030 | `N/ResearchRevisionDoubleClickAndScrollDock` | 68 | 0 | 0 | 0 | 67 |
| S031 | `W/session_020` | 55 | 2 | 0 | 2 | 52 |
| S032 | `C/session_021` | 70 | 0 | 0 | 0 | 69 |
| S033 | `C/session_022` | 259 | 0 | 0 | 0 | 257 |
| S034 | `N/ResearchPluginSeams1970` | 68 | 0 | 0 | 0 | 67 |
| S035 | `N/ResearchOmp1970Delta` | 102 | 0 | 0 | 0 | 101 |
| S036 | `N/ResearchStatusLineSubagentCost` | 102 | 0 | 0 | 0 | 101 |
| S037 | `N/ResearchVerify1970SeamsAndVirtualTable` | 58 | 0 | 0 | 0 | 57 |
| S038 | `M/session_023` | 6 | 0 | 0 | 0 | 5 |
| S039 | `N/ResearchMicroChecks1970` | 31 | 0 | 0 | 0 | 30 |
| S040 | `C/session_024` | 79 | 0 | 1 | 0 | 78 |
| S041 | `M/session_025` | 5 | 0 | 0 | 0 | 4 |
| S042 | `N/ResearchToolExpandPerf` | 100 | 0 | 0 | 0 | 99 |
| S043 | `N/ResearchToolExpandInputAndClicks` | 121 | 0 | 0 | 0 | 120 |
| S044 | `W/session_026` | 17 | 0 | 0 | 0 | 16 |
| S045 | `W/session_027` | 47 | 0 | 2 | 0 | 44 |
| S046 | `W/session_028` | 26 | 0 | 0 | 0 | 25 |
| S047 | `W/session_029` | 35 | 0 | 1 | 0 | 34 |
| S048 | `N/ResearchToolExpandLag` | 127 | 0 | 0 | 0 | 126 |
| S049 | `N/ResearchToolExpandUnresponsive` | 175 | 0 | 0 | 0 | 174 |
| S050 | `N/DeepSeekDesignSeams` | 77 | 0 | 0 | 0 | 76 |
| S051 | `N/VerifyThinkingSpliceLines` | 38 | 0 | 0 | 0 | 37 |
| S052 | `N/VerifyTwoTinyDetails` | 23 | 0 | 0 | 0 | 22 |
| S053 | `N/ProbeReplayWhileScrolled` | 49 | 1 | 0 | 0 | 47 |
| S054 | `N/ResearchSubagentViewToolFold` | 116 | 0 | 0 | 0 | 115 |
| S055 | `S/session_030` | 45 | 0 | 0 | 0 | 44 |
| S056 | `N/ProbeSubagentCompactAndReplayFlush` | 83 | 0 | 0 | 0 | 82 |
| S057 | `N/ProbeFinalTwoDetails` | 77 | 0 | 0 | 0 | 76 |
| S058 | `N/ProbeEsc3jAndHostBaseline` | 58 | 0 | 0 | 0 | 57 |
| S059 | `N/CheckResetDisplayFlow` | 6 | 0 | 0 | 0 | 5 |
| S060 | `S/session_031` | 14 | 0 | 0 | 0 | 13 |
| S061 | `M/session_032` | 69 | 0 | 2 | 0 | 65 |
| S062 | `N/DeepSeekBloatAudit` | 92 | 0 | 0 | 0 | 91 |
| S063 | `N/DeepSeekGate2Slim` | 123 | 0 | 0 | 0 | 122 |
| S064 | `N/Gate3ScanToolExpand` | 33 | 0 | 0 | 0 | 32 |
| S065 | `N/LiveWinToolExpandVerify` | 167 | 0 | 0 | 0 | 166 |
| S066 | `N/LiveMacToolExpandVerify` | 92 | 0 | 0 | 0 | 91 |
| S067 | `N/VerifySpecDelete172` | 35 | 0 | 0 | 0 | 34 |
| S068 | `N/ResearchFoldedToolStatus` | 72 | 0 | 0 | 0 | 71 |
| S069 | `N/ProbeHostTypesAndTick` | 17 | 0 | 0 | 0 | 16 |
| S070 | `N/Gate1FoldedToolStatus` | 53 | 0 | 0 | 0 | 52 |
| S071 | `N/Gate1FoldedToolStatusV2` | 60 | 0 | 0 | 0 | 59 |
| S072 | `N/CheckSpinnerIntervalSource` | 21 | 0 | 0 | 0 | 20 |
| S073 | `N/ListOmpNativeRunningSymbols` | 37 | 0 | 0 | 0 | 36 |
| S074 | `N/ProbeShimmerRuntime1970` | 66 | 0 | 0 | 0 | 65 |
| S075 | `N/CheckThinkingHostCallers` | 19 | 0 | 0 | 0 | 18 |
| S076 | `N/Gate1FoldedToolStatusShimmer` | 99 | 0 | 0 | 0 | 98 |
| S077 | `N/Gate1FoldedToolStatusShimmerV2` | 36 | 0 | 0 | 0 | 35 |
| S078 | `N/Gate1FoldedToolStatusShimmerV3` | 34 | 0 | 0 | 0 | 33 |
| S079 | `W/session_033` | 21 | 0 | 1 | 0 | 20 |
| S080 | `N/CheckStarburstSymbolPath` | 45 | 0 | 0 | 0 | 44 |
| S081 | `N/Gate1FoldedToolStatusStar` | 66 | 0 | 0 | 0 | 65 |
| S082 | `W/session_034` | 105 | 1 | 1 | 1 | 103 |
| S083 | `N/Gate1FoldedToolStatusStarV2` | 25 | 0 | 0 | 0 | 24 |
| S084 | `N/ImplFoldedToolStatusDeepSeek` | 103 | 0 | 0 | 0 | 101 |
| S085 | `W/session_035` | 115 | 0 | 1 | 0 | 113 |
| S086 | `N/Gate2FoldedToolStatusDeepSeek` | 134 | 0 | 0 | 0 | 133 |
| S087 | `W/session_036` | 42 | 0 | 0 | 0 | 41 |
| S088 | `N/Gate2FoldedToolStatusDeepSeekV2` | 40 | 0 | 0 | 0 | 39 |
| S089 | `N/LiveWinFoldedToolStatus` | 125 | 0 | 0 | 0 | 124 |
| S090 | `N/LiveMacFoldedToolStatus` | 45 | 0 | 0 | 0 | 44 |
| S091 | `N/Gate3FoldedToolStatusScan` | 41 | 0 | 0 | 0 | 40 |
| S092 | `W/session_037` | 65 | 0 | 0 | 0 | 64 |
| S093 | `N/DeepSeekFinalReCheck` | 76 | 0 | 0 | 0 | 75 |
| S094 | `W/session_038` | 121 | 0 | 0 | 0 | 120 |
| S095 | `W/session_039` | 60 | 0 | 0 | 0 | 59 |
| S096 | `N/ProbeMergedFreezeAndTaskProgress` | 58 | 0 | 0 | 0 | 57 |
| S097 | `N/ProbeSubagentAdaptationGaps` | 201 | 0 | 0 | 0 | 200 |
| S098 | `N/ProbeSubagentTaskTermAndModes` | 16 | 0 | 0 | 0 | 15 |
| S099 | `N/VerifyTwoSmallQuestions` | 24 | 0 | 0 | 0 | 23 |
| S100 | `N/VerifyFocusSwitchOrder` | 24 | 0 | 0 | 0 | 23 |
| S101 | `W/session_040` | 62 | 0 | 0 | 0 | 61 |
| S102 | `N/Gate1MergedPlanDeepSeek` | 122 | 0 | 0 | 0 | 121 |
| S103 | `N/Gate1MergedPlanDeepSeekV2` | 66 | 0 | 0 | 0 | 65 |
| S104 | `W/session_041` | 86 | 0 | 1 | 0 | 85 |
| S105 | `N/CheckInFlightAndInput1187` | 2 | 0 | 0 | 0 | 1 |
| S106 | `N/Gate1MergedPlanDeepSeekV3` | 75 | 0 | 0 | 0 | 74 |
| S107 | `W/session_042` | 55 | 0 | 0 | 0 | 54 |
| S108 | `N/Gate1MergedPlanDeepSeekV4` | 55 | 0 | 0 | 0 | 54 |
| S109 | `W/session_043` | 97 | 2 | 0 | 2 | 94 |
| S110 | `N/CheckTaskProgressIds` | 20 | 0 | 0 | 0 | 19 |
| S111 | `N/ProbeTaskTermAndHostPreview` | 42 | 0 | 0 | 0 | 41 |
| S112 | `N/Gate1FinalSolSlimCheck` | 56 | 0 | 0 | 0 | 55 |
| S113 | `N/Gate1FinalSolSlimCheckV2` | 53 | 0 | 0 | 0 | 52 |
| S114 | `N/InspectThinkingStateGroups` | 48 | 0 | 0 | 0 | 47 |
| S115 | `N/CheckResetViewLinesAndStructs` | 34 | 0 | 0 | 0 | 33 |
| S116 | `N/AuditBoldStateCollapse` | 56 | 0 | 0 | 0 | 55 |
| S117 | `N/CheckOmpShimmerSettingOnCx` | 32 | 0 | 0 | 0 | 31 |
| S118 | `N/CheckOmpStarburstFrames` | 18 | 0 | 0 | 0 | 17 |
| S119 | `N/Gate1ConvergedStarburstDeepSeek` | 1 | 1 | 0 | 0 | 0 |
| S120 | `N/Gate1ConvergedStarburstDeepSeekRetry` | 1 | 1 | 0 | 0 | 0 |
| S121 | `S/session_044` | 58 | 0 | 0 | 0 | 57 |
| S122 | `W/session_045` | 129 | 0 | 0 | 0 | 128 |
| S123 | `W/session_046` | 64 | 0 | 0 | 0 | 63 |
| S124 | `W/session_047` | 180 | 0 | 0 | 0 | 179 |
| S125 | `W/session_048` | 234 | 0 | 0 | 0 | 233 |
| S126 | `W/session_049` | 230 | 0 | 0 | 0 | 226 |
| S127 | `W/session_050` | 143 | 2 | 1 | 2 | 140 |
| S128 | `W/session_051` | 103 | 0 | 1 | 0 | 102 |
| S129 | `W/session_052` | 55 | 0 | 1 | 0 | 54 |
| S130 | `W/session_053` | 46 | 0 | 0 | 0 | 45 |
| S131 | `W/session_054` | 31 | 0 | 1 | 0 | 30 |
| S132 | `W/session_055` | 66 | 0 | 1 | 0 | 65 |
| S133 | `W/session_056` | 42 | 0 | 1 | 0 | 41 |
| S134 | `W/session_057` | 21 | 0 | 1 | 0 | 20 |
| S135 | `W/session_058` | 25 | 0 | 1 | 0 | 24 |
| S136 | `W/session_059` | 55 | 0 | 1 | 0 | 54 |
| S137 | `W/session_060` | 33 | 0 | 1 | 0 | 32 |
| S138 | `W/session_061` | 40 | 0 | 1 | 0 | 39 |
| S139 | `W/session_062` | 63 | 1 | 1 | 1 | 61 |
| S140 | `A/session_063` | 68 | 0 | 0 | 0 | 67 |
| S141 | `W/session_064` | 37 | 0 | 1 | 0 | 36 |
| S142 | `A/session_065` | 98 | 0 | 0 | 0 | 97 |
| S143 | `A/session_066` | 48 | 0 | 0 | 0 | 47 |
| S144 | `S/session_067` | 87 | 0 | 0 | 0 | 86 |
| S145 | `S/session_068` | 99 | 0 | 0 | 0 | 98 |
| S146 | `A/session_069` | 129 | 0 | 0 | 0 | 127 |
| S147 | `W/session_070` | 694 | 7 | 1 | 6 | 682 |
| S148 | `S/session_071` | 49 | 0 | 0 | 0 | 48 |
| S149 | `S/session_072` | 25 | 0 | 0 | 0 | 24 |
| S150 | `S/session_073` | 140 | 0 | 1 | 0 | 139 |
| S151 | `A/session_074` | 76 | 0 | 0 | 0 | 74 |
| S152 | `S/session_075` | 14 | 0 | 0 | 0 | 13 |
| S153 | `S/session_076` | 22 | 0 | 0 | 0 | 21 |
| S154 | `S/session_077` | 51 | 0 | 0 | 0 | 50 |
| S155 | `S/session_078` | 58 | 0 | 0 | 0 | 57 |
| S156 | `S/session_079` | 50 | 0 | 0 | 0 | 49 |
| S157 | `S/session_080` | 26 | 0 | 0 | 0 | 25 |
| S158 | `S/session_081` | 91 | 0 | 1 | 0 | 90 |
| S159 | `S/session_082` | 82 | 0 | 0 | 0 | 81 |
| S160 | `S/session_083` | 61 | 1 | 0 | 1 | 59 |
| S161 | `S/session_084` | 56 | 0 | 0 | 0 | 55 |
| S162 | `S/session_085` | 10 | 0 | 0 | 0 | 9 |
| S163 | `S/session_086` | 53 | 0 | 0 | 0 | 52 |
| S164 | `S/session_087` | 32 | 0 | 0 | 0 | 31 |
| S165 | `S/session_088` | 114 | 0 | 0 | 0 | 113 |
| S166 | `S/session_089` | 36 | 0 | 1 | 0 | 35 |
| S167 | `S/session_090` | 20 | 0 | 0 | 0 | 19 |
| S168 | `S/session_091` | 103 | 0 | 0 | 0 | 102 |
| S169 | `W/session_092` | 121 | 0 | 0 | 0 | 120 |
| S170 | `O/session_093` | 80 | 0 | 1 | 0 | 79 |
| S171 | `S/session_094` | 146 | 0 | 0 | 0 | 145 |
| S172 | `W/session_095` | 156 | 0 | 0 | 0 | 155 |
| S173 | `S/session_096` | 7 | 0 | 0 | 0 | 6 |
| S174 | `S/session_097` | 57 | 0 | 0 | 0 | 56 |
| S175 | `S/session_098` | 47 | 0 | 0 | 0 | 46 |
| S176 | `S/session_099` | 100 | 1 | 0 | 1 | 98 |
| S177 | `W/session_100` | 48 | 0 | 0 | 0 | 47 |
| S178 | `A/session_101` | 13 | 0 | 0 | 0 | 12 |
| S179 | `A/session_102` | 64 | 0 | 0 | 0 | 63 |
| S180 | `W/session_103` | 90 | 0 | 0 | 0 | 89 |
| S181 | `W/session_104` | 42 | 0 | 0 | 0 | 41 |
| S182 | `W/session_105` | 36 | 0 | 0 | 0 | 35 |
| S183 | `W/session_106` | 144 | 0 | 0 | 0 | 143 |
| S184 | `O/session_107` | 306 | 0 | 0 | 0 | 303 |
| S185 | `O/session_004` | 186 | 1 | 0 | 1 | 182 |
| S186 | `W/session_108` | 89 | 3 | 1 | 3 | 85 |
| S187 | `O/session_109` | 147 | 0 | 0 | 0 | 145 |
| S188 | `C/session_110` | 130 | 0 | 0 | 0 | 128 |
| S189 | `C/session_111` | 61 | 0 | 0 | 0 | 60 |
| S190 | `T/session_112` | 83 | 0 | 0 | 0 | 81 |
| S191 | `C/session_113` | 58 | 0 | 0 | 0 | 57 |
| S192 | `O/session_114` | 45 | 0 | 0 | 0 | 44 |
| Total | 192 files | 14,332 | 85 | 32 | 22 | 14,024 |

## Every error and abort entry

All completion times use UTC. `T` gives thinking characters. `X` gives text characters.
Commas preserve block order. No entry below contains a structured tool call.
`Usage` is the recorded `totalTokens` value.

| Class | Exact error message | Stop reason |
| --- | --- | --- |
| UP | `Upstream response stream was interrupted` | `error` |
| EOF | `OpenAI completions stream closed before a finish_reason was received` | `error` |
| H400 | `400 Expected at most one leading ThinkChunk, got 2 (type=invalid_request_error)` plus request path | `error` |
| H404 | `404 no Route matched with those values (type=server_error)` | `error` |
| H502 | `502 Upstream request failed (type=upstream_error)` | `error` |
| RETRY | `Retry budget exhausted after 10 retries: 502 Upstream request failed (type=upstream_error)` | `error` |
| H502T | `502 Upstream service temporarily unavailable (type=upstream_error)` | `error` |
| USER | `Interrupted by user` | `aborted` |
| EXIT | `Previous OMP process exited before completing the turn.` | `aborted` |
| TTSR | `TTSR matched rule: confirm-before-auth-execution` | `aborted` |

| Session | Line | Entry ID | UTC completion | Class | Blocks | Usage |
| --- | ---: | --- | --- | --- | --- | ---: |
| S001 | 358 | `2f93dbef` | 2026-12-06 00:02:16.181 | USER | T23046 | 0 |
| S002 | 15 | `3b738f05` | 2026-12-06 01:16:25.151 | H400 | empty | 0 |
| S003 | 22 | `df399be4` | 2026-12-06 01:16:49.796 | H400 | empty | 0 |
| S003 | 25 | `1c2bb8bb` | 2026-12-06 01:17:13.103 | H400 | empty | 0 |
| S003 | 28 | `4a2708aa` | 2026-12-06 01:17:57.888 | H400 | empty | 0 |
| S004 | 20 | `a39bd99f` | 2026-12-07 01:11:14.898 | H400 | empty | 0 |
| S004 | 22 | `082ee2b9` | 2026-12-07 01:12:00.784 | H400 | empty | 0 |
| S004 | 24 | `5a2485f9` | 2026-12-07 01:12:36.950 | H400 | empty | 0 |
| S006 | 351 | `04b23dab` | 2026-12-13 07:46:11.015 | EXIT | X1623 | 0 |
| S011 | 1691 | `e8750a5b` | 2026-12-14 08:57:12.679 | H502 | empty | 0 |
| S011 | 1692 | `4f698990` | 2026-12-14 08:57:34.930 | H502 | empty | 0 |
| S011 | 1693 | `15a8fc64` | 2026-12-14 08:57:57.407 | H502 | empty | 0 |
| S011 | 1694 | `7cdf0b97` | 2026-12-14 08:58:20.597 | H502 | empty | 0 |
| S011 | 1695 | `557e2470` | 2026-12-14 08:58:46.775 | H502 | empty | 0 |
| S011 | 1696 | `2e0e3c30` | 2026-12-14 08:59:14.480 | H502 | empty | 0 |
| S011 | 1697 | `4f562569` | 2026-12-14 08:59:42.513 | H502 | empty | 0 |
| S011 | 1698 | `5fcb74ce` | 2026-12-14 09:00:10.982 | H502 | empty | 0 |
| S011 | 1699 | `92357af8` | 2026-12-14 09:00:40.399 | H502 | empty | 0 |
| S011 | 1700 | `28657ede` | 2026-12-14 09:01:08.995 | H502 | empty | 0 |
| S011 | 1701 | `92af5dbc` | 2026-12-14 09:01:37.718 | RETRY | empty | 0 |
| S011 | 2024 | `4e05a364` | 2026-12-14 09:41:59.787 | H502 | empty | 0 |
| S011 | 2025 | `48a3730e` | 2026-12-14 09:42:22.278 | H502 | empty | 0 |
| S011 | 2026 | `c929c39a` | 2026-12-14 09:42:44.326 | H502 | empty | 0 |
| S011 | 2027 | `53ef71bf` | 2026-12-14 09:43:07.648 | H502 | empty | 0 |
| S011 | 2028 | `1c6f129a` | 2026-12-14 09:43:33.248 | H502 | empty | 0 |
| S011 | 2029 | `647a384f` | 2026-12-14 09:44:02.033 | H502 | empty | 0 |
| S011 | 2030 | `b8539a4b` | 2026-12-14 09:44:30.393 | H502 | empty | 0 |
| S011 | 2031 | `e43b90f1` | 2026-12-14 09:45:00.233 | H502 | empty | 0 |
| S011 | 2032 | `e5784da6` | 2026-12-14 09:45:29.258 | H502 | empty | 0 |
| S011 | 2033 | `f86f5344` | 2026-12-14 09:45:58.799 | H502 | empty | 0 |
| S011 | 2034 | `9268a2f8` | 2026-12-14 09:46:28.122 | RETRY | empty | 0 |
| S011 | 2270 | `aeb558ac` | 2026-12-14 10:22:44.521 | H502 | empty | 0 |
| S011 | 2271 | `b59adbfe` | 2026-12-14 10:23:07.535 | H502 | empty | 0 |
| S011 | 2272 | `9669344e` | 2026-12-14 10:23:35.856 | H502 | empty | 0 |
| S011 | 2273 | `ca3909d9` | 2026-12-14 10:24:58.487 | H502 | empty | 0 |
| S011 | 2274 | `1b967326` | 2026-12-14 10:25:24.427 | H502 | empty | 0 |
| S011 | 2275 | `a42a56a0` | 2026-12-14 10:25:54.084 | H502 | empty | 0 |
| S011 | 2276 | `e3856a67` | 2026-12-14 10:26:23.302 | H502 | empty | 0 |
| S011 | 2277 | `613de4c2` | 2026-12-14 10:26:52.390 | H502 | empty | 0 |
| S011 | 2278 | `d0dbbdca` | 2026-12-14 10:27:21.609 | H502 | empty | 0 |
| S011 | 2279 | `37e4b9a2` | 2026-12-14 10:27:50.029 | H502 | empty | 0 |
| S011 | 2280 | `96766a6e` | 2026-12-14 10:28:18.326 | RETRY | empty | 0 |
| S011 | 2585 | `3286e949` | 2026-12-14 11:08:22.959 | H502 | empty | 0 |
| S011 | 2586 | `2f274cee` | 2026-12-14 11:08:45.264 | H502 | empty | 0 |
| S011 | 2587 | `9c44ee2e` | 2026-12-14 11:09:07.820 | H502 | empty | 0 |
| S011 | 2588 | `28a3ddfb` | 2026-12-14 11:09:31.174 | H502 | empty | 0 |
| S011 | 2589 | `046d4135` | 2026-12-14 11:09:55.851 | H502 | empty | 0 |
| S011 | 2590 | `0e8c9603` | 2026-12-14 11:10:24.418 | H502 | empty | 0 |
| S011 | 2591 | `e973ad5c` | 2026-12-14 11:10:54.235 | H502 | empty | 0 |
| S011 | 2592 | `cc6a8f05` | 2026-12-14 11:11:21.935 | H502 | empty | 0 |
| S011 | 2593 | `5ce45554` | 2026-12-14 11:11:49.608 | H502 | empty | 0 |
| S011 | 2594 | `e9061ce1` | 2026-12-14 11:12:18.609 | H502 | empty | 0 |
| S011 | 2595 | `c5712bb3` | 2026-12-14 11:12:47.587 | RETRY | empty | 0 |
| S011 | 2909 | `3fc97e30` | 2026-12-14 11:57:49.162 | UP | T6517 | 0 |
| S011 | 3674 | `d6d85d95` | 2026-12-14 14:07:38.544 | UP | T7083,X107,T2021,X74,T2664,X38,T501 | 0 |
| S011 | 3790 | `b0f8b9ca` | 2026-12-14 14:27:04.050 | H502 | empty | 0 |
| S011 | 3791 | `3c3ecfb1` | 2026-12-14 14:30:29.814 | H502 | empty | 0 |
| S011 | 3792 | `ed654e97` | 2026-12-14 14:30:57.862 | H502 | empty | 0 |
| S011 | 3793 | `16ab9189` | 2026-12-14 14:31:23.134 | H502 | empty | 0 |
| S011 | 3794 | `38cd3a99` | 2026-12-14 14:31:50.071 | H502 | empty | 0 |
| S011 | 3795 | `c267d196` | 2026-12-14 14:32:19.979 | H502 | empty | 0 |
| S011 | 3796 | `26b39e4c` | 2026-12-14 14:32:50.007 | H502 | empty | 0 |
| S011 | 3797 | `dfb32002` | 2026-12-14 14:33:19.653 | H502 | empty | 0 |
| S011 | 3798 | `74369795` | 2026-12-14 14:33:35.625 | USER | empty | 0 |
| S031 | 12 | `167fbf1d` | 2026-12-16 05:44:29.869 | UP | X55,T618 | 0 |
| S031 | 109 | `f9e14214` | 2026-12-16 05:48:08.427 | UP | T12362 | 0 |
| S040 | 256 | `9566fb30` | 2026-12-16 06:36:42.760 | EXIT | T1892,X1581 | 0 |
| S045 | 26 | `6ddfcba3` | 2026-12-16 07:58:08.607 | TTSR | empty | 0 |
| S045 | 44 | `13306c1a` | 2026-12-16 08:00:35.990 | TTSR | T1094,X147 | 38252 |
| S047 | 192 | `3f4d2aa2` | 2026-12-16 09:03:17.198 | EXIT | T1416,X1636 | 0 |
| S053 | 192 | `cb1d5d60` | 2026-12-16 10:30:40.629 | EOF | T1326,X12826 | 0 |
| S061 | 155 | `a6e937d6` | 2026-12-16 14:00:09.897 | USER | empty | 0 |
| S061 | 170 | `c32edf06` | 2026-12-16 14:01:26.429 | USER | T862 | 0 |
| S079 | 76 | `96ede7bf` | 2026-12-16 16:45:52.901 | EXIT | empty | 0 |
| S082 | 294 | `80eb5b26` | 2026-12-16 17:01:01.402 | UP | T2884 | 0 |
| S082 | 332 | `559389a5` | 2026-12-16 17:04:50.590 | EXIT | empty | 0 |
| S085 | 313 | `6ebb0abf` | 2026-12-16 17:15:06.459 | USER | T455 | 0 |
| S104 | 269 | `564be161` | 2026-12-16 19:13:55.292 | EXIT | T410 | 0 |
| S109 | 12 | `50cd4cd5` | 2026-12-16 19:30:33.852 | UP | X32,T411 | 0 |
| S109 | 309 | `03b3387b` | 2026-12-16 19:37:22.885 | UP | T1390 | 0 |
| S119 | 11 | `d5982763` | 2026-12-17 14:26:13.177 | H404 | empty | 0 |
| S120 | 11 | `4bf1c845` | 2026-12-17 14:26:44.560 | H404 | empty | 0 |
| S127 | 434 | `f9434c01` | 2026-12-19 18:13:49.176 | UP | T4343,X68,T2156 | 0 |
| S127 | 437 | `19a4966d` | 2026-12-19 18:15:04.355 | UP | T4151,X63,T3063 | 0 |
| S127 | 487 | `30d6fd69` | 2026-12-19 18:19:30.579 | EXIT | empty | 0 |
| S128 | 321 | `a29ac3db` | 2026-12-19 20:09:32.520 | EXIT | T1241,X1851 | 0 |
| S129 | 193 | `f9701f00` | 2026-12-19 20:20:43.457 | EXIT | empty | 0 |
| S131 | 109 | `b078cd8f` | 2026-12-20 22:37:53.823 | EXIT | empty | 0 |
| S132 | 214 | `a1230620` | 2026-12-20 23:43:26.618 | EXIT | empty | 0 |
| S133 | 160 | `c70a2690` | 2026-12-21 00:07:41.955 | EXIT | T1654 | 0 |
| S134 | 79 | `c4752ee2` | 2026-12-21 00:31:11.225 | EXIT | empty | 0 |
| S135 | 87 | `06f80720` | 2026-12-21 01:06:12.407 | EXIT | empty | 0 |
| S136 | 179 | `aad97536` | 2026-12-21 01:35:14.995 | EXIT | empty | 0 |
| S137 | 123 | `bd95bda7` | 2026-12-21 02:02:56.942 | EXIT | T1009 | 0 |
| S138 | 147 | `eec402fb` | 2026-12-21 02:43:50.339 | EXIT | T639,X1323 | 0 |
| S139 | 96 | `58993dcd` | 2026-12-21 04:45:54.166 | UP | T8379,X124,T2555 | 0 |
| S139 | 230 | `3ddb914f` | 2026-12-21 04:55:06.191 | EXIT | empty | 0 |
| S141 | 130 | `fd3b4ec5` | 2026-12-21 07:24:05.513 | EXIT | T1814,X1519 | 0 |
| S147 | 233 | `1a357eab` | 2026-12-21 10:24:04.204 | UP | T14691 | 0 |
| S147 | 234 | `230cb782` | 2026-12-21 10:26:43.257 | H502T | empty | 0 |
| S147 | 702 | `8609d241` | 2026-12-21 10:52:48.416 | UP | T311 | 0 |
| S147 | 718 | `5e3f818f` | 2026-12-21 10:54:35.979 | UP | T804 | 0 |
| S147 | 831 | `7585604a` | 2026-12-21 11:05:07.958 | UP | T16210,X175,T3654 | 0 |
| S147 | 1627 | `7559e4f2` | 2026-12-21 11:52:34.608 | TTSR | T4821 | 238914 |
| S147 | 1832 | `0ee0a87f` | 2026-12-21 12:05:04.624 | UP | T1753 | 0 |
| S147 | 1945 | `c8f1bf5d` | 2026-12-21 12:12:39.305 | UP | T7965,X74,T2730 | 0 |
| S150 | 479 | `2f849d5b` | 2026-12-21 15:15:23.677 | EXIT | empty | 0 |
| S158 | 360 | `e5e2eb48` | 2026-12-21 17:32:25.032 | EXIT | empty | 0 |
| S160 | 184 | `02a38795` | 2026-12-21 17:36:35.304 | UP | T15200 | 0 |
| S166 | 165 | `f5ffe687` | 2026-12-21 19:21:32.550 | EXIT | T2095,X1396 | 0 |
| S170 | 273 | `d45e9ec5` | 2026-12-21 22:09:02.372 | EXIT | T1204,X55 | 0 |
| S176 | 273 | `c977df6d` | 2026-12-22 06:49:13.931 | UP | T6865 | 0 |
| S186 | 80 | `9dfd8e08` | 2026-12-23 16:53:25.953 | UP | T35339 | 0 |
| S185 | 505 | `07b76307` | 2026-12-23 17:00:48.032 | UP | T565 | 0 |
| S186 | 225 | `17d93a22` | 2026-12-23 17:01:01.354 | UP | T23540,X94 | 0 |
| S186 | 232 | `3dd17a69` | 2026-12-23 17:03:18.316 | UP | T12334,X101,T1594 | 0 |
| S186 | 355 | `7530e30b` | 2026-12-23 17:09:31.719 | EXIT | X1744 | 0 |

## Exact application-log inventory

All files start at `[OMP_LOGS]/`. Each filename has the form `omp.<date>.<pid>.log`.
The PID lists below identify all 334 inspected files without wildcard ambiguity.

```text
2026-12-20 (11): 19030, 19050, 22729, 22758, 33365, 33367, 33369, 46673, 46745, 67637, 67658
2026-12-21 (113): 1579, 1598, 2738, 2739, 4570, 4571, 5152, 5175, 7185, 9074, 9093, 9186, 9275, 10229, 10355, 10603, 11845, 12283, 12288, 12439, 12998, 13289, 13452, 13470, 13531, 15225, 17884, 17885, 17889, 17890, 20324, 20325, 21884, 22163, 22541, 23253, 23619, 23879, 24282, 28497, 28515, 28795, 28855, 30207, 30226, 30762, 30763, 32479, 32532, 32540, 32771, 32999, 33329, 33396, 33513, 33620, 33724, 33836, 34907, 35825, 35966, 35993, 36243, 36325, 37810, 37963, 41572, 42852, 42858, 43877, 45116, 49794, 49946, 50056, 50061, 50155, 51064, 51082, 51702, 51915, 51937, 54278, 56516, 56559, 66235, 66518, 66539, 71024, 71039, 72868, 73288, 73319, 74503, 74522, 76947, 76970, 80629, 80650, 82219, 82237, 84840, 85842, 86451, 89593, 89612, 92883, 92902, 96573, 96596, 96885, 98103, 98452, 98479
2026-12-22 (174): 251, 1067, 4068, 4439, 4728, 5443, 6531, 7853, 8849, 9871, 10762, 11442, 11534, 12969, 14533, 14682, 15033, 15120, 15247, 15963, 16184, 16666, 18049, 18076, 18347, 18369, 18944, 23335, 24993, 27859, 28495, 32097, 33890, 35966, 35993, 37138, 37170, 37191, 38271, 40292, 40293, 40305, 41477, 41494, 42334, 42359, 42361, 42520, 42555, 42624, 42626, 42852, 46051, 46071, 46792, 47796, 47810, 48464, 48486, 49342, 49369, 49884, 50061, 50159, 50802, 51440, 51527, 51839, 51841, 51933, 51990, 52064, 52773, 53428, 54043, 55471, 56034, 56564, 56674, 63079, 63344, 63513, 63528, 63547, 64439, 65774, 65866, 66645, 67924, 67925, 69466, 69467, 69750, 69775, 70050, 70051, 70056, 70067, 70086, 70087, 70145, 70172, 70219, 70231, 70232, 70237, 71262, 71425, 71426, 72675, 72918, 73037, 73059, 73177, 73232, 73397, 73446, 73487, 73488, 73490, 73491, 73492, 73493, 73495, 73496, 73499, 73541, 73546, 73573, 73578, 73640, 74733, 74788, 74824, 76317, 76489, 76952, 77477, 80898, 81139, 82113, 82555, 83061, 83088, 84175, 84896, 85086, 85360, 85362, 88823, 88825, 88827, 89048, 89050, 90025, 90548, 90572, 92405, 92421, 92427, 92486, 92574, 92735, 92831, 92978, 92992, 93630, 93632, 93634, 94261, 94387, 94389, 96139, 96889
2026-12-24 (36): 8638, 29099, 29326, 29878, 34424, 34471, 35244, 35707, 35709, 36022, 37383, 37412, 37426, 37437, 37441, 37549, 38779, 38783, 39552, 39553, 39688, 39690, 39725, 39878, 42322, 46207, 50187, 50190, 50216, 88407, 88438, 90833, 90856, 91230, 91255, 91627
```

## Every recent custom-provider warning

The final column gives the line in the exact application log. Times use UTC+08:00.
All rows use `Upstream response stream was interrupted`, except the marked HTTP 502 row.

| Local time | Date and PID | Line |
| --- | --- | ---: |
| 2026-12-20 02:13:49.187 | `2026-12-20.67637` | 928 |
| 2026-12-20 02:15:04.362 | `2026-12-20.67637` | 952 |
| 2026-12-21 12:45:54.171 | `2026-12-21.30207` | 204 |
| 2026-12-21 16:02:24.386 | `2026-12-21.2739` | 520 |
| 2026-12-21 16:09:55.340 | `2026-12-21.2739` | 699 |
| 2026-12-21 16:11:27.218 | `2026-12-21.2739` | 737 |
| 2026-12-21 16:17:19.062 | `2026-12-21.2739` | 838 |
| 2026-12-21 16:49:52.955 | `2026-12-21.28855` | 906 |
| 2026-12-21 18:24:04.223 | `2026-12-21.50056` | 450 |
| 2026-12-21 18:26:43.253, HTTP 502 | `2026-12-21.50056` | 504 |
| 2026-12-21 18:52:48.422 | `2026-12-21.50056` | 1607 |
| 2026-12-21 18:54:35.985 | `2026-12-21.50056` | 1661 |
| 2026-12-21 19:05:07.965 | `2026-12-21.50056` | 1946 |
| 2026-12-21 20:05:04.629 | `2026-12-21.50056` | 4345 |
| 2026-12-21 20:12:39.310 | `2026-12-21.50056` | 4608 |
| 2026-12-21 23:16:54.632 | `2026-12-21.30762` | 33 |
| 2026-12-22 00:49:39.018 | `2026-12-22.72675` | 152 |
| 2026-12-22 01:36:35.307 | `2026-12-22.96139` | 368 |
| 2026-12-22 14:49:13.952 | `2026-12-22.8849` | 447 |
| 2026-12-24 00:53:25.971 | `2026-12-24.8638` | 149 |
| 2026-12-24 01:00:48.040 | `2026-12-24.91627` | 794 |
| 2026-12-24 01:01:01.366 | `2026-12-24.8638` | 368 |
| 2026-12-24 01:03:18.323 | `2026-12-24.8638` | 392 |

## Full session directory scope

The audit read every recursive `*.jsonl` file in each listed directory, including comparison providers.
All directories start at `[OMP_SESSIONS]/`.

| Directory | JSONL files |
| --- | ---: |
| `--Volumes-Intel-N150-Shared-课程笔记及复习资料-大二上-大学物理实验--` | 1 |
| `--private-tmp--` | 119 |
| `--private-tmp-audit-probe--` | 1 |
| `--private-tmp-omp-git-test--` | 1 |
| `--private-tmp-omp-hook-test--` | 1 |
| `-.agents-statusline-agy-ccline-src` | 39 |
| `-.gemini-antigravity-cli-brain-uuid_014-scratch` | 2 |
| `-.gemini-antigravity-cli-brain-uuid_015-scratch` | 2 |
| `-Code-A-Astrbot_Plugins` | 10 |
| `-Code-A-Astrbot_Plugins-astrbot_plugin_private_companion` | 2 |
| `-Code-A-agent-speed` | 46 |
| `-Code-A-agy-ccline-src` | 27 |
| `-Code-M-Metrolist` | 7 |
| `-Code-O-omp-agy-acp-provider` | 18 |
| `-Code-O-omp-better-tui` | 42 |
| `-Code-O-omp-custom-agent` | 3 |
| `-Code-O-omp-plugins` | 257 |
| `-Code-O-omp-zcode-provider` | 18 |
| `-Code-S-Sub2API-Plugins` | 109 |
| `-Code-U-Untitled` | 3 |
| `-Code-W-wechat-browser-bridge` | 175 |
| `-Desktop-!!!TEMP!!!-TeacherMateHelper` | 4 |
| `-Desktop-APMCM` | 3 |
| `-Desktop-example_challenges` | 4 |
| `-Desktop-shuweibei` | 58 |
| `-Documents-Documents-2026-12-近代史` | 10 |
| `-Downloads-mac` | 1 |
| `-tmp` | 40 |
| `-tmp-sf-probe18` | 2 |
| Total | 1,005 |
