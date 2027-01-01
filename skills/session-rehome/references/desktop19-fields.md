# Desktop 19/20 record fields (19.9903.1, 19.39161.4, 20.12914.0)

The session-record fields Claude Desktop 19.x added that earlier ccd-rehome did not know, and how each is
handled. The first set (88) is from build 19.9903.1 (handled in 0.11.3); a later section covers 70 more from the
newer build 19.39161.4 (handled in 0.11.4). Claude Desktop's version numbering jumped from 5.x to 19.x; its record serializer
(`index.chunk-DoPsNvEQ.js`) now writes 297 keys, 88 of them new. Each was classified on 2026-12-21 from Desktop's
own code — who writes the field, who reads it, and what a load under another account, without the field, or on
another machine does — then the account-, host- and low-confidence ones were re-derived by a second reader trying
to refute the class (2 changed: `pinCopyId` to account-bound, `scheduledTaskDeleted` kept). `recordKind` is the new
record-type discriminator (always `"ccd"` for a Code session record) and is kept. mechanics.md §5b summarises the
classes and cites the code; the lists are `ACCOUNT_BOUND`, `TRANSIENT`, `HOST_BOUND` and `KNOWN_KEYS` in the
script, and the self-test moves a record holding all 88.

## Account-bound: dropped by every move to another account (and by export/adopt) (13)

| Field | What it is | Why this class |
|---|---|---|
| `answeredOffAppSignIn` | Boolean: the session has answered (run) under off-app sign-in i.e. managed/gateway credentials rather than the app's own first-party sign-in. | Encodes which account's credential mode the session committed to. |
| `answeredThroughLauncher` | Boolean: the session answers through the organization's managed launcher (managed sign-in). | Encodes the org-launcher posture (notice names 'your organization's launcher'). |
| `connectorKeyHolders` | Object mapping app-key-prefixed connector/MCP server names -> arrays (<=8) of cliSessionIds that hold that connector's key; feeds the first-session approval vouching gate. | Keeping the old account's holder records could vouch that a connector tool already passed first-session approval -> a connector action without fresh consent under the new account. |
| `interruptedAgentsOnly` | Set when the app quit with only agents/background work running (no foreground turn); shapes the quit-resume path. | Resume-behaviour modifier in the z1l quit-resume cluster, cleared atomically with it by V1l. |
| `interruptedAtPermissionsCard` | Set at quit when the macOS OS-permissions card was showing; causes that card to be re-shown on relaunch within 24h. | A quit-resume BEHAVIOUR flag (re-show the OS card as part of resume), gated by the ACCOUNT_BOUND interruptedByQuitAt and cleared with the z1l cluster, so it drops with that cluster on an account move rather than lingering (inert once interruptedByQuitAt is dropped). |
| `interruptedInMadeFolder` | Boolean set when a quit-interrupted session is moved into an app-made folder; a member of the quit/auto-resume state group that (with interruptedUnseenResume) drives auto-resume and the made-folder workspace-trust re-check. | Host-sounding name but it is a resume-state flag and a member of the interrupt/quit-resume group the tool already treats as ACCOUNT_BOUND. |
| `madeByPerson` | The signed-in person key of whoever created the session — a person/account identifier. | The old account's identity, carried into the new account's record because Desktop does not re-stamp it on load. |
| `pinCopyId` | The id of the server-side Remote Control copy that holds the pin/star for this session. | Desktop derives it from the session's bridge / Remote Control / cloud copy ids, keeps it only when it matches a live bridge id, and sends it as a remote id in a request to the account's server; kept under another account it risks a Remote Control action there without consent. Same class as its Remote Control siblings. (changed on review) |
| `remoteControlAwaitsSignIn` | Remote-Control reconnect ticket {at, accountId} used to resume the RC bridge after the user signs back in. | Literally stores an accountId and governs a Remote-Control/bridge reconnection; carrying it to another account is wrong and is a textbook RC-action-without-fresh-consent hazard. |
| `remoteControlCopyKeptToPark` | Holds a server-side bridgeId: the id of a kept server-side session copy that was parked (e.g. when another account became active / on quit). | A Remote-Control/bridge/server-side id belonging to the old account's server session; under another account it is meaningless/wrong and could drive the app to end or reattach to a server copy that is not the new account's. |
| `saidFirstParty` | Boolean: the CLI init reported its auth route as 'firstParty' (vs gateway/third-party). | First-party vs gateway routing is an account/org provider determination (its complement viaGateway is in the account/cloud/connectors group); a value from account A is wrong under a gateway account B until recomputed. |
| `servedLocalCalls` | Capped (last-512) log of local MCP tool calls this session served, each {toolUseId,server,serverKey,tool}; sibling of servedConnectorCalls. | Account-scoped served-call state tied to homeTenancy.accountId; meaningful only under the home account and already discarded by Desktop under another account. |
| `turnOpenAt` | Timestamp of the currently/last-open turn; gates quit-resume reconciliation on relaunch. | Member of the interrupt/quit-resume group (z1l). It makes Desktop treat an interrupted turn as resumable. |

## Transient: dropped by every move (Desktop recreates them) (2)

| Field | What it is | Why this class |
|---|---|---|
| `connectorsLeftOut` | Boolean derived status: some claude.ai connectors were left out/unavailable; drives a UI notice (claudeAiConnectorsOff). | Carries no account/org/server id or grant - just a derived boolean. |
| `lostWorkUntold` | Notice flag: on app relaunch a session that had armedWorkAtQuit is marked 'work was lost and the person hasn't been told yet'; cleared when the session next starts. | Short-lived error/notice-family flag tied to a relaunch event (same family as error*, restartErrorMark, coveredError). |

## Host-bound: kept by moves on this machine, dropped by `adopt --cwd` on another (23)

| Field | What it is | Why this class |
|---|---|---|
| `clearHistory` | /clear + rewind lineage: prior CLI conversations left behind, each tagged with the origin-host filesystem realpath it ran in. | (a) same-host other-account: folder realpaths and referenced transcripts still exist and still match the unchanged cwd, so /clear-restore keeps working. |
| `cloudMoveLeftFiles` | Boolean: when this session was moved to cloud it left local files (its worktree/checkout) behind on THIS machine. | On a same-host account move the left-behind files are still physically in that cwd, so the flag stays accurate (keep). |
| `cronConfirmedAt` | ssh-only timestamp: a cron was confirmed on this host's ssh remote; gates whether to keep the ssh remote process/daemon alive. | Written and read exclusively for ssh backends to decide holding this host's ssh remote process. |
| `cuGrantsLastActiveAt` | Last-active timestamp of computer-use grants to local apps; drives idle/age expiry of those grants. | Companion timestamp to the computer-use grants (cuAllowedApps = local app bundleIds, cuGrantFlags = clipboard/system-key — cuGrantFlags is already HOST_BOUND in the tool, cuSelectedDisplayId = a local display). |
| `cwdMoves` | Append-only history of landed cwd changes on this host: each record names a target directory, a timestamp, and whether scratch files were left behind. | Pure host filesystem move-history (directory paths + timestamps). |
| `devIntentsByFolder` | Per-folder heuristic memory: maps a host folder path to the dev-intent kinds observed while working there. | Keyed entirely on this host's folder paths and explicitly ignored/dropped for ssh/wsl sessions. |
| `enteredWorktree` | The LOCAL git worktree this session entered, stored as {path,cliSessionId}. | Absolute path of a worktree on THIS machine, paired with worktreePath (itself HOST_BOUND). |
| `enteredWorktreeOnHost` | The worktree path the session entered on the SSH REMOTE host (remote analog of enteredWorktree). | Filesystem path on the ssh remote host; rides with sshConfig (HOST_BOUND). |
| `glacier` | The worktree draft-'Keep' state for the session: pending approvals, asks, waiting/merging decisions and turn markers for uncommitted worktree changes. | State of the local worktree/folder 'Keep draft' workflow, intrinsically tied to this host's worktree and uncommitted changes (same family as worktreePath/scratchCarried). |
| `glacierChoices` | Draft-copies page-preview/selection state: the set of ends, the picked copy, and current page screenshot bookkeeping. | References local page previews (files or launch.json dev servers), a picked copy sessionId, and on-disk screenshots: all host-local. |
| `glacierMember` | This session's membership in a draft 'copies' set: its group id, order, name, the source it was copied from, and its page preview. | Describes this record's place in the host-local worktree draft 'copies' tree: of/from/set are local copy-session/group ids, page holds a host file path or a local dev-server ref, and the member's worktree is on this host. |
| `inheritedPick` | The working-folder 'pick' inherited down the fork / remote-control lineage, used to decide where the session opens. | Stores host filesystem folder paths. Valid on a same-host move (folders belong to the host, not the account); meaningless once adopted on another host/cwd, so adopt --cwd must drop it. |
| `lastWorktreeBranch` | The git branch the local pooled worktree was last checked out to (worktree-pool bookkeeping, not the live branch). | Describes the state of the local pooled worktree; reset together with worktreePath/worktreeName/branch. |
| `leftWorktreeSubfolder` | Boolean: the session left its worktree subfolder; gates rewind / file-checkpointing. | Worktree-subfolder state paired with worktreeSubfolder. The resume-set reason is not purely re-derivable, so not TRANSIENT. |
| `linkedLaunchFolder` | Object {folder, real} mapping a launch folder (cwd) to its realpath on THIS machine. | The value IS a filesystem path pair on the origin machine (same rationale as worktreePath/folderPlace, already HOST_BOUND). |
| `remoteWorktreeRemovalOwedAt` | Timestamp marking that a leftover worktree on a specific remote ssh host is owed for removal on next connection. | Drives a mutating worktree DELETE over ssh, but keyed to backend.remoteTarget/hostKey and the session's own lease, no claude.ai account identity -> not ACCOUNT_BOUND. |
| `scratchLeft` | List of host folder paths where the session left scratch files behind. | Just host folder paths used to find/clean leftover scratch files; no account id in the value. |
| `scratchNotesLeft` | Records that memory/notes files were left in folder `from` on a cwd move to `to`, so Desktop can offer to bring `total` of them (mossy_ladle_bring_offered). from/to are host folder paths. | Stored value is host folder paths + counts with no account id, so HOST_BOUND like its scratch siblings. |
| `startAddedFolders` | Additional working directories the person added to the session (from sessionPermissionUpdates type addDirectories), each with that folder's git remote URLs. | Value is this host's directory paths tied to LOCAL workspace-trust/listing grants (not account/org/server grants); remotes are git URLs for host-local repos. |
| `startListedFolders` | Additional directories listed at first start (derived from additionalDirectories). | List of this host's directory paths bound to local workspace-trust/listing, no account/org/server id in the value. |
| `viaGateway` | Boolean: this session's built environment routes through an AI gateway/proxy; disables Remote Control and affects first-party routing. | Reflects this machine's proxy/gateway environment. On a same-host account move the host env is unchanged so the value stays accurate (keep); adopted on another host/cwd the env likely differs so it should be dropped and re-derived. |
| `worktreeSubfolder` | Relative subfolder path inside the local worktree where the session's cwd sits. | A path component relative to this host's worktree; consistent with the kept worktreePath/cwd on a same-host move, but wrong once the worktree is gone after adopt --cwd. |
| `writtenRepositoriesOnHost` | Repository folder paths the session wrote to on the SSH REMOTE host (remote analog of writtenRepositories). | Names filesystem paths on the remote ssh host; rides with sshConfig. |

## Session state: kept (50)

| Field | What it is | Why this class |
|---|---|---|
| `acornLineCard` | Boolean capability flag: when true (and not remote-control/launcher/cloud), the session declares an extra supported dialog kind and passes the UI locale to the CLI. | A per-session UI capability flag (sibling of reportFindingsCard, violinBow, lanyardOfferPrompt). |
| `answerBox` | The post-answer 'box' attached to an assistant message: a recap plus optional follow-up ask and action buttons shown to the person. | Plain per-session conversational content tied to an assistant uuid. |
| `appSpokeLast` | Boolean: the app (assistant) sent the last message, i.e. the session is waiting on the person (vs the person spoke last). | Pure conversation turn-state, identical under any account/host. |
| `archivedInTerminalAtMs` | Epoch-ms time the CLI terminal archived the session, learned by reading archive marks from the CLI transcript. | Bare timestamp, names no host path. The CLI transcript it tracks is keyed by cliSessionId under ~/.claude/projects (not account-partitioned) and travels with the session, so the mark stays valid across account and host; Desktop re-reads it each load. |
| `archiveSetAtMs` | Epoch-ms timestamp of the last isArchived toggle. | Timestamp companion of isArchived (which the tool classifies KEEP). |
| `briefs` | Log of Desktop-Drafts briefs this session sent; each entry is {messageUuid, from}. | Local draft-tracking: messageUuid references a message in this session's own transcript and from is an originating session id (lineage). |
| `checkedToolCalls` | Bounded per-session ledger of tool calls that passed the permission check: array of {tool_use_id, tool_name, tool_input?, tool_input_left_out?}. | A dedup/audit ledger keyed by the unique tool_use_id; it does NOT auto-approve future distinct calls (new calls get new ids) and holds no account/org/server id or grant. |
| `cliMarkClearedAtMs` | Watermark ms: terminal archive marks older than this are ignored (set on unarchive/resume). | Plain watermark number, no path/identity. Valid against the same (travelling) transcript on any host; under another account same host the transcript is unchanged. |
| `cliSessionIdsLeftSinceAnswer` | Which cli (conversation) sessions have had text left/typed since the agent's last answer, so the next turn re-notifies them. | The ids are cli/conversation UUIDs — conversation-local, never touched by rehome, valid on the same host; not account identity. |
| `codeMode` | Boolean: the session runs in Code Mode. | Local execution-mode flag, same family as KEEP permissionMode. |
| `codeModeAuto` | Boolean: Code Mode 'auto' sub-state. | Local mode bit, no identity/path. Keeping it preserves the session's auto Code-Mode choice; harmless under any account/host. |
| `codeModeHasBeenAuto` | Sticky boolean: session has at some point been in auto Code Mode. | Sticky per-session history flag, retained only while codeMode on. |
| `cronJobsMade` | Array of the local recurring cron-job definitions this session registered (id, schedule, prompt, createdAt, recurring); re-registered on resume. | CLI /loop-style local session crons (run from the cwd transcript / .claude/scheduled_tasks.json), not server routines; entries carry no account/org id. |
| `cronMade` | Boolean flag that this session created at least one cron job. | Durable per-session fact and direct sibling of the already-known/kept durableCronMade with identical semantics; no account or host binding. |
| `displayParentSessionId` | The sessionId of the session this one is visually nested under in the sidebar ("Nest under"); a local pointer, not a spawn/lineage relation. | Plain per-session sidebar organization state. Value is a local sessionId (uuid), not account/org/server identity and not a host path. |
| `earlierToolsMarkRequired` | Boolean flag that a system-reminder marking 'earlier tools were used' is owed to the model this conversation. | Conversation-level flag about this session's own tool-use history; not tied to account/org/server or to this machine. |
| `earlierToolsNamed` | Array of names of tools used earlier in the conversation; injected into the prompt as earlier_tools_named. | Pure conversation content. Desktop itself preserves it when moving the session to the cloud, which confirms it is session state rather than account-bound. |
| `earlierToolsUnknown` | Boolean flag: the session used tools before the app had catalogued them (pairs with known key usedBeforeMcpScan). | Conversation/tool-history flag, not account- or host-specific. |
| `firstMessageFromElsewhere` | Boolean: the session's first message did NOT come from this app's text box -- it originated elsewhere (scheduled task, remote-control lineage, dispatch parent, @-mention, or slash command). | Immutable origin provenance -- the fact the first message came from elsewhere is true regardless of account or host. |
| `forkedFromPicked` | Boolean set when the session was forked from a transcript file the user picked (a .jsonl upload); gates CLI launch flags when sshConfig is present. | Per-session origin boolean; the picked path itself is not stored here, so no host path and no account identity. |
| `forkedWithBoxAfterAnswer` | Boolean turn-continuation flag (paired with answerBox): records a fork/clear carried a 'box after answer' and feeds the next turn's turn-box decision. | Benign per-session UI/turn state: not account-bound, not host-bound, still accurate after a move. |
| `forkOfOneClaudeBrought` | Boolean marking this session as an in-app fork that 'one Claude brought' (vs a plain side-session), computed by walking the spawnedFrom chain. | A durable per-session lineage fact about the session's own origin. |
| `gmailDownloadCalled` | Per-session privacy content-marker: a Gmail-download tool was invoked in this conversation, making Desktop conservative about auto-titling/outside-text. | The downloaded Gmail content lives in the transcript which travels on any move, so the safeguard must travel too. |
| `keepsShortSessionText` | Boolean selecting the 'short session text' prompt-append variant. | Prompt-shaping boolean tied to the KEEP promptAppendSnapshot; no account/org/server id, no host path. |
| `keptContextRows` | Pending context rows the session accepted to inject into the running CLI as user messages; delivered to the input stream when the needed capability is present. | Ordinary pending session input (user/@-mention context queued for the CLI). |
| `limitContinuesSincePerson` | Anti-runaway counter: number of automatic continuations after a usage/5-hour limit since the person last acted. | A safety brake. Keeping it preserves the brake across the move (a higher count stops auto-continuing sooner = safer); dropping would reset it and permit more unattended continuation. |
| `madeFromLauncherSession` | Boolean: the session was made from a launcher-governed session. | Lineage/provenance marker, peer of launcherMarked and _startedThroughHostCliLauncher (both already KEEP in the tool). |
| `memoryOff` | Boolean preference: start Claude Code with ~/.claude memory loading off. | Per-session preference about loading local memory files, not any account/server state. |
| `modeBeforePlan` | permissionMode enum to restore when the session leaves Plan mode. | A permissionMode value, same family as KEEP permissionMode; it is the restore target not a grant. |
| `outsideTextSinceAnswer` | Flag that outside text (person typed in the box, or a peer/side-session wrote) arrived since the agent's last answer and is not yet reported to the CLI. | Turn-race bookkeeping with no account/host identity. Coupled to peerInbound (TRANSIENT) but, unlike it, this is the only record that the person's own typed text still needs surfacing and nothing re-delivers it. |
| `personWroteAfterStart` | Marks that a human sent a message after a scheduled-task-started session began, so it is no longer treated as a pure scheduled run. | A boolean behavioural fact ('a human took over this run') that is true/false regardless of which account loads it; keeping it is correct and harmless. |
| `planRuleSent` | Dedup flag: the plan-mode system reminder/hook was already injected this session. | 'Already-notified' flag, same family as KEEP autoFixNoticeSent/surfaceNoticeUuid. |
| `pluginDrewAt` | Timestamp a mod/plugin last drew UI for this session; a warm-lifecycle/reap hint over a 14-day window. | A bare activity/lifecycle timestamp (serializer-clustered with endedIdleAsOf/tasksStoppedAt, not with host fields) that names nothing host- or account-specific and only affects warm-keeping/reap timing. |
| `quoteMayBeUnreported` | Tracks that a quote / answer-box message the person sent may not yet be reported to the CLI. | Sibling of outsideTextSinceAnswer: a turn-race flag with no account/host identity that protects surfacing of the person's own sent content. |
| `ranBehindRestrictedProgram` | Boolean: the session ran behind a 'restricted program' (a managed/locked-down launcher environment). | Same shape as madeFromLauncherSession: a provenance marker whose effect is a SAFETY restriction (restricted shell). |
| `recordKind` | The record-type discriminator; always the literal string "ccd" for a Code session record. | A required structural tag, not per-session data. A move keeps it verbatim; dropping or changing it makes Desktop refuse to load the record as a Code session. |
| `relayedLast` | Boolean: the last prompt was relayed (e.g. via a relay/remote client) rather than typed locally. | Conversation turn flag paired with appSpokeLast. Although 'relayed' has a remote-control flavor, the field triggers no RC/server action -- it only shapes how the next prompt is counted. |
| `rosyPuzzleId` | A per-conversation data-handling marker id (uuid), grouped with the 'earlier tools' / 'tools-used-before-summary' data-handling markers. | A locally-generated/carried uuid that tags this conversation with a data-handling marker (tools used before a context summary). |
| `scheduledTaskDeleted` | Boolean flag that the cloud scheduled task (routine) owning this session was deleted while the session was kept in use. | The premise 'scheduledTaskId must be dropped so this must drop with it' is false: scheduledTaskId is in the tool's KEEP set (ccd-rehome:301), NOT ACCOUNT_BOUND. (changed on review) |
| `sendToProjectRemoteControlOffer` | CLI-declared boolean capability/offer-eligibility flag: whether to offer the 'send to project + enable Remote Control' consent dialog. | Carries no account/org/server id or grant. Keeping it never performs an RC action - it can at most surface a dialog that still requires explicit user consent and sign-in, so the RC-without-consent hazard does not apply. |
| `sourceRepo` | Git repository slug host/owner/name cached for PR base-branch resolution. | A git-host repo identifier, not a local path and not the claude.ai account (gh auth is OS/gh-config level). |
| `standingAsk` | Marker that the agent asked the person a question and is awaiting a reply; drives the sidebar needs_input status. | Genuine awaiting-answer session status (up to a week), account/host-neutral; keeping it preserves the needs-input badge across the move, which is correct. |
| `starryFog` | Boolean session mode read at start: skip project hooks and the worktree pool and suppress auto-worktree creation (a lightweight/scratch-mode session). | A durable per-session mode flag. Although it influences host worktree/hook behavior, the value itself is account- and host-agnostic (a boolean preference). |
| `titleSetAtMs` | Epoch-ms timestamp of when the session title was last set; companion to title/titleSource. | Plain per-session title metadata, no account/org/server id and no host path. title & titleSource are already KEEP, so its timestamp is KEEP. |
| `toolsHeldFor` | The prompt text the tool-hold is waiting on (derived from the message) for the cc-plugin 'you should ask' gate. | Per-session conversation flow-control text; no account/host binding. |
| `toolsHeldUntilAnswer` | Boolean gate: block every tool except AskUserQuestion until the pending question is answered. | Conversation flow-control state, not account/host bound. KEEP over TRANSIENT: dropping it would un-gate tools the user wanted held pending their answer, which is not harmless. |
| `unansweredAsk` | A pending permission 'ask' — tool permission-denials awaiting the person's answer (includes an org-mandated variant). | It is a request FOR consent, not a grant: keeping it re-prompts the person under the new account (fresh consent) and never performs a silent action. |
| `usedBeforeMcpScan` | Boolean: this session's folder was in use before the MCP-scan workspace-trust feature -- a grandfather flag. | Ordinary per-session state (the session genuinely predates MCP scanning; completedTurns>0). |
| `workedBranches` | Ring buffer (<=20) of git branch names the session worked on; drives which PR cards show. | Branch-name history, portable across accounts and hosts (same repo). |
| `workedElsewhereAt` | Millisecond timestamp that the transcript was advanced outside this window (CLI/other device); folded into idle/auto-archive math. | A bare timestamp naming no host or account. 'Elsewhere' is the source of the edit, not a stored host identity. |

---

## Additional fields in build 19.39161.4 (70)

A newer macOS build (19.39161.4, first seen 2026-12-21 on a real Mac) serializes 70 record fields beyond the 88
above — a background-workflow/agents, memory/skills/plugins, system-prompt, permissions/egress, Spaces/lineage and
host/ssh/shells cluster. Classified the same way; the adversarial pass made no changes. Most of the account-bound
ones are Cowork-serialized and absent from Code records, but are dropped on a move in case a Code record ever
carries them. This build also adds a per-account `mod-commands.json` cache inside the Code store (a remembered
plugin-command cache Desktop rebuilds); it is a known entry, left in place by a move. `recordKind` and `sessionType`
are both `"ccd"` on a Code record and kept.

### Account-bound (19)

| Field | What it is | Why this class |
|---|---|---|
| `artifactHostGrant` | Grant of which artifact-hosted MCP servers + tools the session may use (frame-artifacts capability); array of {server, tools[]}. | Literally a grant (named 'Grant') authorizing MCP servers+tools for the account's artifacts, carried in the exact bundle of account/org-pushed config next to emailAddress and withheldConnectorHosts (both already ACCOUNT_BOUND). |
| `egressAllowedDomains` | Session network egress allowlist pushed from the organization's settings (or first-party hosts on an individual plan); may be ["*"]. | An org/account-pushed network-security policy. Kept under another account, the session enforces the OLD org's egress allowlist - could reach hosts the new org forbids or block hosts it allows (cross-org policy leak). |
| `imagineSystemPrompt` | System-prompt section string for the 'Imagine' feature, emitted only when the current org enables Imagine. | Org-gated prompt content in the account-synced prompt-text unit. |
| `interruptedByAppCrash` | Boolean: the last interruption was an app crash (vs a clean quit); part of the quit/crash auto-resume record. | A sub-flag of the interruption record whose whole RCu group (turnOpenAt, interruptedByQuit*, interrupted*) is ACCOUNT_BOUND and dropped together so no auto-continuation fires under a new account. |
| `localFormSessionId` | A server-side form/pane-task session id (despite the 'local' name) minted and deleted under the account's credentials. | A server-side (apiHost) id scoped to the minting account (accountId/orgId + per-account token/trustedDeviceToken). |
| `mainChatSessionId` | The sessionId of the Project/Space 'main chat' this Cowork session is a thread of; pairs with spaceId for thread grouping. | Thread grouping needs BOTH mainChatSessionId and spaceId, and spaceId is already ACCOUNT_BOUND (dropped on account move). |
| `memoryGuidelinesTemplate` | A rendered memory-guidelines prompt template in the account/org-pushed prompt family (sibling of systemPrompt/imagineSystemPrompt/spSectionPrompts). | Account/org-pushed rendered policy content, never seen assigned from user input. |
| `orgCliExecPolicies` | The organization's CLI/plugin execution allow/deny policy ({status, policies}) synced per account/org. | Name and code are unambiguous org execution policy synced per account/org. |
| `orgOtlpContentCapture` | The organization's OTLP (OpenTelemetry) telemetry content-capture policy; paired with otelConfig (the exporter endpoint). | Org-pushed observability policy; otelConfig (its pair) points at the org's collector. |
| `outboundCCRRemoteId` | String: the SERVER-SIDE id of this session's outbound cloud/remote copy ('has cloud copy'). | A server/cloud session identifier tied to the originating account (sibling of cloudSessionId). |
| `quitCutOthersTurn` | Boolean quit/auto-resume gate: the quit cut a turn that was NOT started by the current CLI process person. | Member of the quit/auto-resume machinery (adjacent to the ACCOUNT_BOUND interrupted* group in the serializer). |
| `relinkedToSpace` | Holds the Space id an imported session was relinked into. | It literally stores a claude.ai Space id, which is account/org server state (spaceId itself is ACCOUNT_BOUND in the tool). |
| `spaceIdSetBy` | Provenance of spaceId (user-placed vs auto-linked); a satellite of spaceId. | Pure satellite of the ACCOUNT_BOUND spaceId; Desktop itself nulls it when spaceId is absent, so keeping it after spaceId is dropped is an inconsistent state that also blocks the new account's auto-relink. |
| `spacePlacedByUser` | The user explicitly placed this session into (or kept it out of) a Project/Space. | A placement decision about this session within the account's Projects/Spaces (coupled to spaceId / userSelectedProjectUuids, both account/org state). |
| `spSectionPrompts` | The renderer's named system-prompt section texts (e.g. the computer-use safety-rules section) injected into tool-safety messages and subagent prompts. | Resolved from the account/org renderer config and synced across the account's sessions in the same prompt-text unit as systemPrompt. |
| `systemPrompt` | The session's resolved system prompt string; at spawn becomes {type:custom,prompt} when set else preset claude_code. | Account/org-resolved prompt content, kept in sync per-account and applied only while the live account/org match the record's. |
| `systemPromptRendererAppends` | Array of rendered prompt-append strings derived from the account/org base template + account conversation preferences + the Space. | Explicitly account/org/space-derived and re-resolved from the current account/org at every start. |
| `turnOpenFor` | The PERSON (cliProcessPerson string) whose turn was open when the app quit/crashed; drives the app-crash-look into the interrupt/quit auto-resume. | Carries the OLD account's person identity (cliProcessPerson) AND is a member of the RCu quit/crash-resume group that Desktop clears as one unit (zCu/BCu) so no auto-continuation fires under a new account. |
| `userSelectedProjectUuids` | claude.ai Project UUIDs (server-side, owned by the account/org, inside a Space) bound to this session; companion of spaceId. | These UUIDs name Projects owned by the old account/org, resolved only against that account/org's project cache dir pJt(accountId,orgId). |

### Transient (7)

| Field | What it is | Why this class |
|---|---|---|
| `errorConfigFile` | Error-card detail for a config_file_invalid error: {at, card:{file,backup,advice,hostLabel}}. | Part of the last-error card (the task's canonical 'error-card detail' TRANSIENT example). |
| `errorVersion` | String: the Desktop app version captured when the last error was recorded (e.g. '19.39161.4'). | Pure last-error provenance metadata; re-set with each new error, wiped on the next good turn. |
| `globalMemoryBaselineHash` | Baseline SHA-256 of the account's server-synced global instructions (CLAUDE.md) captured at session start, used only to detect in-session global-memory edits and decide whether to copy session edits back to global. | Derived digest that Desktop re-seeds at next start when absent, so dropping is harmless. |
| `pendingRewind` | In-flight rewind (undo-to-a-point) operation state. Completed rewinds live separately in rewindEdges (which the tool already KEEPs). | Ephemeral in-flight operation state (like TRANSIENT 'in-flight peer messages'), explicitly reconciled/cleared against the transcript at load. |
| `personsMessageFailed` | Notice that the person's last turn/message failed (API/stream error); feeds auto-resume/retry gating. | A recomputed turn-failure notice re-derived by scanning the transcript, in the tool's TRANSIENT error/notice family (error, coveredError, connectorsLeftOut, lostWorkUntold). |
| `simulatorSetupWaits` | Array of pending Android/iOS simulator-setup waits, each {platform, conversation:cliSessionId, until:now+24h}. | Short-lived (24h TTL), auto-expiring wait/notice that Desktop re-establishes whenever the simulator-setup condition recurs on the next qualifying CLI turn. |
| `turnUnderWay` | Live boolean mirror of lifecycle running/initializing for a session with a mainChatSessionId (side/page-chat); used only to compute display status. | A recomputed live-run status. A moved record is not running, so dropping yields the correct 'idle'. |

### Host-bound (11)

| Field | What it is | Why this class |
|---|---|---|
| `firstHostRepo` | String: the first git repo slug (owner/repo at a host) the HOST reported for this session's folder/worktree. | Names a repo keyed to this host's folder; the app itself keeps it on a same-folder relocation and clears it on a real cwd move. |
| `handedOffShellIds` | Array of background-task/shell ids (task_ids) handed off so they survive a HOST restart. | Ids of background shells/processes on THIS host that survive this host's restart. |
| `hostBranch` | String: the current git branch name reported by the HOST for this session's worktree. | Value derived from this host's working tree and recomputed by Desktop from worktreePath. |
| `hostHookTreeGivenAt` | Number: ms timestamp of when a host hook-based worktree was given to the session. | Times a host-side worktree hand-off; meaningful only on the host whose worktree it is. |
| `hostHookTreeRemoved` | String: the filesystem PATH of the hook-based worktree to be removed on this host. | A worktree filesystem path on this host (matches existing HOST_BOUND members worktreePath/worktreeName/folderWorktrees/keptWorktreeLeftover). |
| `pluginInstallPaths` | Array of absolute host filesystem paths to installed plugin directories, opened as workspaces to read .claude-plugin/plugin.json. | Host filesystem paths: invalid on another host, so dropped by adopt --cwd and recomputed there; on a same-host move they stay valid, are rewritten by Desktop's profile path-rewriter, and are recomputed per account/org at session setup anyway. |
| `processName` | The Cowork VM/sandbox process-user name; backs the in-VM cwd /sessions/<processName>, the VM mounts, the per-session storage dir and plugin-mount dirs. | Host-local VM identity, collision-checked against this host's active sessions and regenerated when absent → names a process on THIS machine. |
| `shellsHandedOffAt` | Number: ms timestamp of when the shells were handed off for a host restart. | Timestamp companion to the host shell-handoff state; meaningful only with handedOffShellIds on this host. |
| `spunOff` | Records the host folders/VM process-names this Cowork session was spun off from, so transcript content written before 'at' has its old /sessions/<name> paths rewritten. | Contents are host-local VM process names and session-storage folder basenames, meaningful only on the originating host for cosmetic transcript path rewriting. |
| `userApprovedFileAccessPaths` | Per-session file-access (READ) approvals keyed by absolute host filesystem path. | Values are absolute paths on THIS host; Desktop itself runs them through its cross-host relocation path-remapper beside cwd and fsDetectedFiles.hostPath. |
| `userApprovedFileOpenPaths` | Per-session file-OPEN approvals keyed by absolute host filesystem path (open-side twin of the read list). | Identical nature to userApprovedFileAccessPaths: absolute host paths remapped on relocation. |

### Session state (kept) (33)

| Field | What it is | Why this class |
|---|---|---|
| `agentPicks` | Array of {taskId,model,effort} recording each agent task's model/effort pick, slice(-100). | Per-agent historical bookkeeping; model names generic (claude-*), taskIds local. |
| `approvedToolNames` | Per-session always-allow permission allowlist of tool names (built-ins plus MCP entries shaped mcp__<server>__<tool>). | Plain per-session permission memory, same family the tool already KEEPs (sessionPermissionUpdates, alwaysAllowedReasons, permissionMode). |
| `artifactsMcpSources` | Set of resolved artifact SOURCE references this session verified/served via the artifacts MCP; sibling of publishedArtifacts[].sourcePath, used for the isSessionSource check. | Desktop treats it as the direct twin of publishedArtifacts (already KEEP, also holds local sourcePaths) - same gate and same carry/restore in every transform. |
| `checkInDueAt` | Number; the next cron/loop check-in time, snapshotted at quit from the session's own armed cron/loop schedule; shown in the UI. | Derived display timestamp, companion to armedWorkAtQuit (KEEP). |
| `chromePermsBeforeUnsupervised` | Saved snapshot {mode, domains?} of Chrome permission mode + allowed domains taken before the session entered unsupervised (skip_all_permission_checks) mode, used to restore on exit. | It is only the saved prior value of chromePermissionMode + chromeAllowedDomains, both already KEEP (Desktop-4 Chrome grants, session state). domains are URL domains (not host paths), mode is an enum. |
| `continuedAfterRunEnded` | Boolean: the person continued this scheduled-task session after its run ended, so it is no longer treated as an active scheduled run. | Sibling of scheduledTaskDeleted/scheduledRunContinued/personWroteAfterStart (all KEEP). |
| `cutHoldsNoAgents` | Boolean turn-cycle-health modifier: last turn was cut short and the hold had no agents; gates whether a cut-short recovery affordance is surfaced. | Companion of lastTurnCutShort (KEEP). Per-session turn-health UI state; no account/host identity. |
| `designSystemPick` | The user's selected design-system UUIDs for the Claude design feature. | User selection referencing org/account design-library uuids. |
| `docxEditingCarveout` | Per-session capability toggle enabling docx editing; re-supplied per message from the renderer send options and fed to the system-prompt/tools builder. | Boolean per-session capability toggle re-supplied by the renderer on each send; no stored account/org id and no org-policy-backend push on its write path. |
| `effortOverride` | Explicit per-session override of the model reasoning-effort level. | A plain model-behaviour knob, same family the tool already KEEPs (effort, effortInherited, lastSpawnEffort, model). |
| `finishedWorkflows` | Array of background local_workflow task_ids the session saw finish (completed/failed), slice(-64), used to suppress re-resume of already-finished workflows. | Conversation-local workflow task_ids, not claude.ai/server ids. |
| `frameArtifactsEnabled` | Per-session toggle for the frame-artifacts feature. The HIPAA/org gate lives in the separate sibling field frameArtifactsPastHipaaFloor plus the live product gate t. a helper. | Per-session capability toggle re-gated at runtime; the org/HIPAA enforcement is carried by the separate frameArtifactsPastHipaaFloor field (not in this group) and a live gate. |
| `hadConversationPlugin` | Sticky per-session flag: a conversation plugin was loaded at some point this session (companion of the live conversationPluginLoaded, which is already KEEP in KNOWN_KEYS). | Plain per-session UI/state boolean; no account identity, no host path. |
| `hostLoopMode` | Boolean: whether this session's Claude Code runs ON THIS HOST (host loop) vs in a cloud/Cowork VM. true=ccd_host_loop/cliRunsOnThisHost. | Benign per-session execution-mode flag; carries no account/org/server identity and no host path (it says 'runs on a host', not WHICH host). |
| `humbleKettleShowModes` | Array of 'show mode' strings passed to the in-app app-views/widget-tools MCP server. | Per-session UI/capability config for a local widget feature; no account identity, server id or host path. |
| `initialMessage` | The opening user message text of the session, cached for auto-title generation and pre-transcript display. | The user's own conversation text; carries no account identity and no host path, so it loads correctly under any account/host. |
| `mcqAnswers` | Map of the user's answers to in-conversation AskUserQuestion (multiple-choice) tool calls, keyed by tool-use block id. | Pure per-conversation content keyed by conversation-scoped block ids; no account or host binding. |
| `memoryEnabled` | Per-session memory toggle; whether the user left memory on for this session. | Plain per-session user toggle; the account/org memory switch (ht.t/ht.n) is consulted live with the current account. |
| `memoryOffForTask` | Per-session / per-scheduled-task flag: memory is off for this task; when set it forces memoryEnabled=false on start/branch. | Boolean per-task user choice, re-applied to memoryEnabled on the next branch/start. |
| `offersHumbleKettle` | Per-session boolean: whether this session offers the Humble Kettle app-views/widget feature. | Per-session capability flag for a local feature. Keeping it under another account is harmless because loading the local claude-app-views server is independently re-gated by t. a helper at load; the flag carries no identity/grant/server id. |
| `parentSessionId` | Dispatch/spawn lineage: the sessionId this session was spawned from (= spawnedFrom.sessionId). | Same family as dispatchParentId, displayParentSessionId, spawnedFrom, lineageDetached — all already KEEP in the tool, with the comment 'none carries account identity or a host path'. |
| `pendingBranchSession` | A not-yet-executed branch: branch from local session branchedFromSessionId at a message, resuming conversation cliSessionIdToResume. | Holds only local session/conversation UUIDs (no account/host identity). |
| `pinnedSpawnEffort` | Per-session pinned spawn effort; second in the effort-resolution chain after effortOverride. | Same family and reasoning as effortOverride - an effort-level value, model-behaviour state only. |
| `pluginsEnabled` | Per-session plugins toggle (!==false). Org gate evaluated separately and live. | Same as skillsEnabled: per-session toggle, org gate re-applied from current account. |
| `previousCliSessionIds` | The session's own history of prior CLI (conversation) ids, used to locate/forget transcript files when the session is deleted (the 'deletion record'). | Conversation-id history for this same session — same family as priorCliSessionIds / overflowCliSessionIds / givenUpCliSessionIds (all KEEP). |
| `promptRecordRefreshed` | Per-session flag marking that an IMPORTED session's prompt record was re-rendered; gated entirely by importedFrom and meaningless for a non-imported/rehomed session. | Import-lifecycle bookkeeping; only read when importedFrom is set, which a rehomed record lacks, so it is inert and harmless. |
| `questionAskedAt` | Number; timestamp when Claude last ended a turn with a question to the user, used to show a 'waiting on your answer' indicator for up to 7 days. | Per-session conversation state (local timestamp derived from the session's own last result). |
| `sessionType` | The session-kind string. For Code it is implied by recordKind:"ccd"; it is persisted on Cowork/Chat records where it is the kind and gates every tool server. | Load-bearing kind discriminator: dropping it disables the tool surface / mislabels the session kind, which breaks it. |
| `skillsEnabled` | Per-session skills toggle (!==false means skills allowed). Org 'skills off' policy is evaluated separately and live from the current orgId. | Plain per-session capability toggle; org gate re-applied from the current account/org. |
| `slashCommands` | Cached list of slash-command NAMES available to the session (built-ins + skill + plugin command names), used to render the slash menu. | A list of command names (not paths, not identity), re-reported by the CLI on the next run (commands_changed) and refreshed on skill reload. |
| `stoppedTasks` | Array of background task_ids NOT to resume, slice(-128); union of tasksNotToResume and endedWorkflows. | Local task_ids; keeping preserves the do-not-resume list and only generates a note, never an account action. |
| `titleRenamedRemotely` | Boolean: the title was last set by a remote/engine (CLI) source rather than a local auto-title, so the app should not overwrite it. | Benign title-provenance flag that travels with the (KEEP) title/titleSource/previousTitles; carries no account/org/server identity and no host path. |
| `wakeableAgents` | Array of agent task_ids that wake on message, slice(-1000); the session's own subagents/workflow agents. | Local subagent/workflow task_ids; plain per-session agent bookkeeping with no account or host identity. |

---

## Build 20.12914.0 (66)

A third build in the 19/20 line (first seen 2027-01-01). Classified in a single pass under a tight weekly-quota
budget, with **no multi-agent verification step** this time, so the classes lean on the safe direction (drop
identity and connector state, host-bind paths/worktrees/ssh, keep plain session state) and the families established
above. They should be re-verified when budget allows. Only `stoppedBySomebodyAt` appeared in live records; the rest
are latent. `recordKind`/`sessionType` (`"ccd"`) kept.

**Account-bound (3)** — dropped on an account move:
- `signInAskedOf` — identities a pending sign-in was asked of
- `startedWithConnectorApp` — the connector app a session was started with
- `untoldToMainChat` — flag that the session owes its Space main chat a notice

**Transient (2)** — dropped, Desktop recomputes:
- `agentNotFound` — error flag: the session's custom agent file was not found
- `errorModel` — the model captured on an error card

**Host-bound (11)** — kept on a same-host move, dropped by `adopt --cwd`:
- `addedFolderPlaces` — map of added working-folder placements on this host
- `disconnectedFolders` — folders disconnected from the session
- `leftRunning` — OS-keychain-encrypted left-running-at-quit blob (host keychain)
- `movedToHostFolder` — a session moved into a host folder
- `networkFiles` — network file paths used by the session
- `projectPlace` — repo/worktree placement for the project base repo
- `runsOnMachines` — per-machine/server run bookkeeping (runIds, toolUseIds)
- `sshUnseenAsk` — a pending ssh-host question
- `sshWorksElsewhere` — an alternate ssh host key the session also works on
- `userSelectedFiles` — file paths the person selected
- `worktreeOf` — the worktree this session belongs to

**Session state, kept (50):** `artifactsSaved`, `checkedInAfterStop`, `cliInPlanMode`, `closedByClaude`, `contextAfterSummary`, `continuedAsText`, `draftCalls`, `draftEndedNotice`, `draftsAside`, `earlierVersionIds`, `effortAsked`, `endedCliSessionIds`, `fastModeKept`, `goesOnFor`, `hasOpenCard`, `heldSkipApprovals`, `isThinkingOwn`, `isUnanswered`, `keepsRowsInBox`, `keepsStepsInBox`, `keptAutoBlock`, `keptForIgnoredFiles`, `lastSentUserUuid`, `laterMessages`, `laterMessagesInARow`, `leftAutoOn`, `lostSends`, `madeFile`, `openedOn`, `ownPlan`, `ownPlanTold`, `personWroteAt`, `personsWordsAt`, `pluginsSaved`, `quietWarned`, `restsSince`, `reviews`, `runEnd`, `savesInTurn`, `sentDrafts`, `stoppedByPerson`, `stoppedBySomebodyAt`, `stoppedLoopsEndAt`, `thinkingSent`, `titleTypedInEngine`, `toolSearchKeptIn`, `unbegunPickId`, `wasCutByStop`, `wentOnAfterStop`, `wovenHeronStarts`.
