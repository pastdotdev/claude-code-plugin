# past.dev for Claude Code: working on the plugin

The past.dev plugin for Claude Code and the marketplace that carries it. It runs on the developer's
machine and talks to past.dev's public Memory API. Nothing here is privileged: anyone can
write the same connector against the same endpoints with the same key. What a user reads is in
`README.md`, and in full in `plugins/past/README.md`; this file is the rules the code keeps, for
whoever changes it.

## How it fits together

```
Claude Code
  hooks/hooks.json, .mcp.json
  commands/*.md, skills/past
              |
            scripts/past-hook.mjs <mode>
              |
  session start   brief        recall into context; sends idle sessions left behind
  every prompt    prompt       recall into context: ten memories, the block naming the tool
  on demand       mcp          past_recall, the model's own recall, on a local MCP server
  every turn      stop         stamps the activity file, keeps one waiter on the session
  compaction      precompact   sends the sittings that closed; the one still open at most once an hour
  session end     end          hands the send to a detached process (flush)
  detached        idle         the waiter: sends once Claude Code's process is gone, or after idleMinutes
  detached        counts       once: the token counts of the sittings already sent
              |
  ~/.past/config.json          the connection
  ~/.past/state.json           what was sent and what is open
  ~/.past/activity/            one file per open session
              |
  POST /api/v1/recall · POST /api/v1/ingest/batch · GET /api/v1/audiences/{slug}
  PUT /api/v1/agent-tokens
```

```
.claude-plugin/marketplace.json   the catalog — this repository is the marketplace
plugins/past/
  .claude-plugin/plugin.json      the manifest, including the settings form (userConfig)
  .claude-plugin/icon.png         the directory listing's icon, taken once at the first save
  hooks/hooks.json                SessionStart, UserPromptSubmit, Stop, PreCompact, SessionEnd
  .mcp.json                       past_recall: the script's mcp mode, started by Claude Code
  scripts/past-hook.mjs           the whole connector, one file, no dependencies
  commands/                       /pastdotdev:connect, :status, :cut, :ingest, :backfill
  skills/past/SKILL.md            teaches Claude when to search history
  LICENSE                         the same license: an install copies this folder and nothing else
.github/workflows/check.yml       every pull request: the script parses and runs, the manifests validate
```

When past.dev refuses a call for lack of credits, the script records a pause for that kind of
operation in this plugin's part of `state.json`, under `creditPauses`. Each pause stores a
fingerprint of the connection, the credits the call needed, and when to check the balance next.
Use `updateState` for every change. A refusal leaves the transcript hashes and the pending sessions
as they are. `status --refresh` reads `/api/v1/usage` before it clears a pause. A pause on writes
still lets recall run. A pause also keeps the console links the refusal's `data` names
(`buyCreditsUrl`, `startFlexUrl`; http or https addresses only). While any pause holds, the block
before each prompt and the session's brief carry one notice line under the header, with those links
(`creditNotice`). The notice rides inside the recall block, so it changes nothing that travels
(rule 2). `past_recall`, `search` and `status` show the same links; with none, they say to add
credits in the past.dev console, or on Enterprise to ask the account manager.

## The rules this code keeps

1. **A hook never breaks the session.** Every mode exits 0, prints valid JSON or nothing, and
   swallows its own failures. `/pastdotdev:status` is where a person learns something is wrong, so a
   failed send is kept in `state.lastError` for it.
2. **Only prose travels.** A session is ~10 MB on disk and ~30 KB of prose. Tool results, file
   contents, diffs, subagent threads and harness-injected turns are cut. Sending the transcript
   would cost about three hundred times more and recall worse.
3. **The hash gates the send.** `state.json` holds, per session, the hash of the whole session
   rendered in one piece (`hash`) and one hash per sitting (`sittings`). A session whose whole
   hash has not changed is not sent; one that changed sends only the sittings whose hash differs.
   The server charges nothing for an unchanged re-send, but the call still spends a request from
   the key's per-minute budget. Do not remove it.
4. **Send when a session ends, goes idle, closes or compacts; never from `Stop` itself.** `Stop`
   fires every turn and a session that grew sends its last sitting again as a new revision.
   - `PreCompact` sends the sittings that closed since the last send, once each, and the one still
     open only when the session's last send is an hour old (`COMPACTION_RESEND_MS`). A session that
     never goes quiet compacts every few minutes. Sent whole at each compaction, it would be a new
     paid revision every time. The transcript on disk loses nothing at a compaction. A sitting held
     back keeps its old hash in `state.json` and the session's whole hash stays as it was. So the
     sitting goes out with the session's end or idle send.
   - `Stop` only stamps `~/.past/activity/<session>.json` and keeps one detached waiter (`idle`
     mode) per session. The waiter sends once the last turn is `idleMinutes` old (720 by
     default), measured on the wall clock. It sleeps in one-minute slices, because a timer does
     not count the time the machine is asleep. One long timer once fired about eight hours late
     after a night with the lid closed.
   - `Stop` also records the session's owner: the agent's process that started the hook, found by
     walking up the process tree past any shells.
     Claude Code has one per conversation, in the CLI, the desktop app and the VS Code extension.
     Closing a window or quitting the app kills it without a `SessionEnd`; the waiter sees it gone
     within the minute and sends the session as ended. There is no `ps` on Windows, so no owner
     there and the idle timer alone applies.
   - `ensureWaiters` (`Stop`, `SessionStart`, `/pastdotdev:status`) replaces a waiter that died, or
     one that an older `WAITER_VERSION` started (bump it whenever the waiter changes). A
     replacement that starts after its deadline sends at once. A waiter that a newer copy started is left alone.
   - In Claude Code, `SessionEnd` clears the stamp and detaches the send (`flush` mode), because
     Claude Code gives exit hooks about 1.5 s and plugin timeouts do not extend it.
   - `PreCompact` flushes before the context is summarised; the session stays *pending*, as it
     does after an idle send. After a compaction `SessionStart` fires again with source
     `compact` and there the recall query is this session's own last prompts.
   - `tidyPending` (status and every session start) drops a pending session whose transcript is
     gone or empty, or that is in past.dev unchanged and idle; `Stop` re-adds one that resumes.
     `SessionStart` sends idle sessions that never ended cleanly, never one still being written
     in another window.
5. **Redact the query, not only the content.** A recall query crosses the network exactly as
   ingested content does. Both go through `redact()`. A prompt that pastes a key must not put that
   key into a query string.
6. **Backfill estimates before it sends and never sends the session it runs in.** `backfill`
   lists; `backfill --confirm` sends them all. The current session is left out: the hooks send
   it and a second send would pay for it twice. The command file names it (`--current
   ${CLAUDE_SESSION_ID}`).
   One session is `ingest`, which sends at once (running it is the consent) and may send the
   current one, which then stays pending. `cut` defaults to the current session, then to the most
   recently written transcript, never the largest.
7. **Two ways in, one store.** `/pastdotdev:connect` works wherever Claude Code runs and is the one the
   docs lead with. The settings form (`userConfig`, opened by `/plugin configure pastdotdev@pastdotdev` in the
   terminal CLI only; the key masked and kept in the system credential store) is the alternative.
   Both end in `~/.past/config.json`, which every mode reads. Claude Code
   passes form values to hooks only, as `CLAUDE_PLUGIN_OPTION_*` variables. So a value takes
   effect at the next hook rather than when the form closes. Commands run through Bash never
   see it. The script copies a form value into the file when the value changed since the last copy
   (`state.json` keeps its hash) or when the file lacks it. So whichever changed last wins and a
   deleted file is restored. Clearing a form field clears nothing. Commands and the skill call the
   script through `${CLAUDE_PLUGIN_ROOT}`. The script lives in `scripts/`, never `bin/`: claude.ai
   refuses a plugin with files in its `bin/` folder, and `claude plugin validate` warns about one
   since Claude Code 2.1.336.
8. **`state.json` changes only through `updateState`.** Hooks and waiters are separate processes
   running at once. `updateState` takes a lock, reads the file again, applies the change and
   renames the new file into place. The lock is a directory, `~/.past/state.lock`. A lock older
   than 5 s is taken over. A hook gives up waiting after 3 s, so a hook never hangs. Two waiters
   once sent at the same time. Each saved a copy it had read before its send. The second
   erased the first one's "sent". Never `saveState` a copy. A
   file that does not parse is read again a few times and, if it still does not, left as it is:
   written over, it would lose every agent's sessions and the next backfill would send them all.
9. **No dependencies.** Node 16 or later, standard library only, so install is `git clone` and
   Windows works. The hooks call `node` directly rather than relying on a shebang. The script uses
   `fetch` where Node has it and the `http` modules where it does not. An agent started from the
   Dock finds the Node of a login shell, which is often an old one. A call that throws there fails
   without a sound. On Node 16 an `http` request obeys its abort signal only while its body is
   being written. So the fallback destroys the request itself when its time is up. Otherwise a
   stalled call would hold up a prompt, or a waiter's send, for ever. The script uses no syntax that
   Node 14 cannot parse (no `||=`), so on an older Node the hooks stay silent rather than fail.
10. **What Claude Code sends does not change by a byte.** The heading and the speaker names that
    `renderTranscript` prints are part of the content hash. A changed byte makes `backfill` send
    every session already in past.dev again, as a paid revision. The same holds for `SOURCE`, `AGENT`
    and `SPEAKER` at the top of the script. `sittingId` and the way a session is cut
    (`sittingsOf`, `silenceMeter`, the size measured on the turns' own text) are fixed for a related
    reason. If they changed, every session that grows afterwards would get new sitting boundaries.
    Its sittings would be sent again under new ids and the old ones would stay in past.dev beside
    them. A person's `sittingMinutes` and `sittingKilobytes` cannot do that (rule 12). The one
    exception made so far is the branch a sitting is rendered with (rule 12, 5 November 2026). It
    affects only sessions that switched branches and still grow.
11. **`~/.past` is the person's alone and the key never travels in the clear unnoticed.** The
    folder is made `700` and every file in it is created `600` (`privateDir`, `writePrivate`).
    A file is never created open and narrowed afterwards, since a file that holds the key would be
    readable by others in between. An `apiUrl` over plain http, on a host other than this machine, sends the key
    unencrypted: `connect` warns and `status` says so on its first line. It is a warning, since a
    self-hosted deployment on a private network may have no certificate.
12. **A session is sent in sittings.** past.dev dates every memory at the time of the data point it
    was drawn from. It uses those times to decide which of two statements is the later one. So the
    plugin cuts a session where it went quiet. A sitting starts at the first turn after the
    transcript was silent for `sittingMinutes` (30 by default, 5 at least), whoever speaks: a
    resumed session ("Continue from where you left off") or a permission approved the next morning
    starts with the agent. Silence is measured over the conversation's own entries, tool calls and
    their results included (`silenceMeter`), and over nothing else. Other lines, such as a pull
    request's status, are written while nobody is there. So a prompt stays with its reply while the
    agent works. The one case that separates them is a single tool call that writes nothing for
    longer than the sitting length. A new sitting also starts once the one so far holds `sittingKilobytes` of prose (50 by
    default, 10 at least), measured on the turns' own text, and only once the agent has answered:
    between two of its turns, or before the person's next prompt, never between a prompt and its
    first answer. So a session that never goes quiet, such as an agent in a loop for hours, is
    still cut. When it is sent again, the send carries one sitting rather than the whole session. Each sitting is
    one data point timed at its first turn. A session only grows at its end, so a sitting never
    changes once the next has begun.
    - `state.json` pins `sittingMinutes` and `sittingKilobytes` per session at its first send. A
      changed value applies to the sessions sent after it: moving the boundaries of one already in
      past.dev would send its sittings again under shifted ids and leave the old ones beside them.
      A session sent in sittings before the size existed is pinned to no size (`0`), for the same
      reason.
    - A sitting is rendered and labelled with the branch current at its first turn (`turn.branch`,
      the transcript's `gitBranch` at that entry). The whole session keeps the last branch, because
      its hash is how the script recognises a session that was sent whole. Until 5 November 2026 every sitting carried the session's
      last branch, so a switch mid-session changed every sitting's head line and sent every closed
      sitting again as a paid revision. A session that never switched renders as it did; one that
      switched and still grows sends its closed sittings once more, under their own branch.
    - The first sitting keeps the id a whole session had (`claude-code:<sessionId>`); the others
      are `claude-code:<sessionId>:<n>`. A session sent whole before sittings existed is left
      alone while it is unchanged (its whole hash still matches). When it grows, its first sitting
      replaces it under the same id, with no copy left behind.
    - Every changed sitting goes in one `/api/v1/ingest/batch` call, so a session spends one
      request from the per-minute budget however many sittings it has.
    - `cut` prints every sitting under its own heading and prices what a send would carry now;
      `backfill` counts sittings, since each is one ingestion toward the project's monthly cap.

13. **The product is written past.dev.** Every sentence a person reads says past.dev: the READMEs,
    the manifests' display names, the commands' and the skill's text, what a mode prints.
    An identifier that cannot hold the dot says `pastdotdev`: the plugin and marketplace names
    (`pastdotdev@pastdotdev`, since 0.3.0) and so the commands (`/pastdotdev:connect`). A few
    identifiers keep `past` because changing them would break what is already in place: `~/.past`
    (shared with the other past.dev plugins), the key prefix `past_sk_`, the data point ids, the MCP
    server `past` in `.mcp.json` and its tool `past_recall`, and the recall block's header,
    `=== past · recalled from memory ===`. The script drops a block by that exact text from the
    sessions it sends, so a changed header would change how old sessions render and send them all
    again (rule 10).
14. **A hook answers Claude Code's own events alone.** Another agent can load this plugin's hooks
    and run them on events of its own, about a conversation that is not Claude Code's. Claude Code
    names the event in every hook's input (`hook_event_name`), so each hook mode checks that it is
    the one it was written for (`SessionStart`, `UserPromptSubmit`, `Stop`, `PreCompact`,
    `SessionEnd`) and otherwise stays silent: no recall is spent on that agent's prompts and none
    of its conversations is booked as a session. What Claude Code's own sessions send is unchanged.
15. **The recall tool speaks JSON-RPC alone on stdout.** `mcp` mode is a stdio MCP server, started by
    Claude Code from `.mcp.json` and alive as long as the session. Nothing else may print there:
    like every mode it swallows its own failures and a failed recall is a tool result that says so
    (`isError`), never a crash. Each call makes one recall. Its query is redacted as every query is
    (rule 5) and it reads the same `~/.past/config.json`. Its page (up to a hundred memories within 2,000 tokens, each with
    its moment, a "replaced" mark and the source excerpts) and the prompt hook's ten memories were
    set by measurement: change them with a measurement.
    - The block tells the model to call the tool with its own question before it answers or starts
      work, even when the block shows nothing related. The block at the start of a session says it
      for the session's requests and the block before a prompt says it for that request. The
      tool's description and the server's instructions say the same.
    - Both blocks say it because one is not enough (0.5.3). While the line only named the tool, a
      model at medium effort called it for a question about history and skipped it before a piece
      of work, so the code it wrote ignored what the team had decided. With the directive before
      the prompt alone, it still skipped the tool before a piece of work, in 5 sessions of 6.
    - When past.dev answers with nothing, both blocks are still printed, with the directive and a
      line that says nothing came back. When past.dev could not be asked (recall off, no identity,
      a failed or refused call), nothing is printed: the tool would fail the same way. `recall`
      returns `null` for that case and an empty list for the other.
    - Change the wording with a measurement, on more than one model, with prompts that need no
      recall beside the ones that do.
    - The lines ride inside a block the script already drops from what it sends (rule 13), so they
      change nothing that travels.
16. **A sitting is sent with the connection it was typed under.** For each session,
    `state.json` keeps the connections its prompts were typed under (`connections`). A connection
    is a fingerprint of the key and the address, or empty while the machine has no key. Each has
    the time it began. The first one covers the session from its start. Every hook of a session
    records a change of connection (`noteConnection`) and `connect` records one for the sessions
    still open. A prompt typed under a different connection from its sitting's starts a new
    sitting. A sitting is sent only while its connection is the one in force, whichever way the
    send starts (a hook, the waiter, `ingest`, `backfill`). `cut` does not print the others. So what
    a person typed before connecting, or under another project's key, stays on the machine. Some
    sessions have no record from the hooks: those from before the plugin was installed or before
    0.4.1. They name no connection, so they are cut and sent as before. Nothing already in past.dev
    moves and `backfill` still sends the history. A sitting kept back keeps its last hash in
    `sittings` (or `null`). The session's whole hash is written only once every sitting is in
    past.dev. The folder's path is never sent: `metadata.project` is the folder's
    name. `WAITER_VERSION` went to 7 with it.
17. **What a session cost travels beside it, never in it.** While `modelUsage` is on (the default),
    a send carries each sitting's token counts in its item's `agent` object, and a send or a recall
    carries three headers: `X-Past-Model`, `X-Past-Model-Billing` and `X-Past-Agent-Memory`.
    past.dev works out from them what it saved. None of it is rendered, so no hash moves (rule 10),
    and a sitting whose text has not changed is not sent again for its counts.
    - The counts are the `usage` Claude Code writes on each of the agent's entries. It writes one
      reply on several lines, each repeating the reply's usage, so a reply is counted once, by its
      `message.id` (`noteReply`). A reply that only calls a tool counts, and so do the replies in
      the session's `subagents` folder (`withSubagents`): a subagent often runs on a smaller model.
      A reply belongs to the sitting that was open when it was written (`sittingTokens`).
    - The model on a recall is the one that wrote the transcript's last reply, read from the end of
      the file (`tailModel`), and before the first reply the one `SessionStart` named, kept on the
      session's `pending` entry. The tool and `search` take the most recently written transcript
      of their folder. A model nobody can name sends no header.
    - How the model is paid for is read from whether a variable or a setting is present, never from
      its value. Any of the three `CLAUDE_CODE_USE_*` variables means a cloud provider. An API key
      or token variable, or an `apiKeyHelper` setting, means paying by the token. None of them
      means a subscription. Claude Code's own memory is on unless `autoMemoryEnabled` is false in
      its settings or `CLAUDE_CODE_DISABLE_AUTO_MEMORY` is set. The settings are read from the
      person's file, then the folder's two files. The later one wins.
    - `counts` mode sends, once, the counts of the sittings already in past.dev whose transcript is
      still here: ids and counts through `PUT /api/v1/agent-tokens`, with no content. It never goes
      through ingest. A re-send through ingest carries the audience in force now, so it would move a
      sitting sent under another audience. Under another project's key it would be a new paid data
      point. The route keeps counts for the data points the project holds and ignores every other
      id. `SessionStart` starts it as a detached process while `state.counts` holds no `doneAt`. It
      first calls with no items. Where the deployment has no such route, it tries again a day later.
      A session in a folder that `deny` names is left out, even one sent before the folder was added
      to `deny` (0.5.1; 0.5.0 sent its ids and counts).
    - `cut` and `status` say what travels beside the text, since that is where a person reads what
      leaves. `WAITER_VERSION` went to 8 with it.

## Beside other past.dev plugins

`~/.past` can be shared with another past.dev plugin on the same machine. `config.json` is then one
connection for both. In `state.json` this plugin's sessions are at the top while another plugin's
sit under `hosts`: they are never read here and every write puts them back as they were, which is
one more reason `state.json` changes only through `updateState` (rule 8). In `activity/` this
plugin's files are at the top; a folder in it belongs to another plugin and the waiters only look
at `.json` files.

## Hooks first, and a tool beside them

Hooks are shell commands and cannot speak MCP, so the plugin writes through the API. Recall comes two ways.
The hooks inject it on every prompt, whether or not the model would have looked: that
guarantee is the product. Beside them the plugin serves `past_recall` on a local MCP server,
so the model can ask again, with its own question, for what the block does not hold. The block
tells it to do so before it answers or starts work (rule 15). The tool calls
the same `/api/v1/recall` with the project key in `~/.past/config.json`; it needs no MCP server on
the project's side. MCP alone stays the right surface for Claude web and desktop, where past.dev
cannot read the conversation and can only be recalled from.

## Contracts this depends on

- `POST /api/v1/ingest/batch`: one item per sitting. An item with an `id` already sent replaces
  the earlier one, `timestamp` dates
  every memory drawn from the item, `label` names the session, `metadata` carries
  `conversationId`, `sessionId`, `project`, `gitBranch`, `sitting`, and `model` and `effort` where
  the transcript names them. A batch takes up to 1,000 items and 16 MB of content.
- An ingest item takes an optional `agent` object beside `metadata`,
  `{"tokens": {"<model id>": {"input", "cached_input", "cache_write", "cache_write_1h", "output"}}}`,
  where `input` is the input not read from the cache and `cache_write_1h` is the part of
  `cache_write` kept for an hour, which the provider prices higher. Ingest and recall read the three `X-Past-*` headers of rule
  17. A deployment that knows neither ignores both.
- `PUT /api/v1/agent-tokens`: `items` of `id` and `agent`, up to 1,000, with no content. It answers
  how many it kept (`recorded`), how many ids the project does not hold (`unknown`) and how many
  it could not read (`ignored`); a call with no items answers zeros.
- `402 out-of-credits`: `data.creditsNeeded`, and on deployments that name them
  `data.buyCreditsUrl` and `data.startFlexUrl`, each a console address or absent.
- `POST /api/v1/recall`: **`identity` is required**. Recall stays off until `/pastdotdev:connect`
  sets one. The response is one result per document in rank order; the hooks read each result's
  `content` and `occurredAt`, and the tool also its sources' `excerpts` and `metadata.localTime`
  and its artifact's `supersededAt`. The prompt hook sends `limit` 10; the tool sends `limit` 100
  and `maxTokens` 2,000.
- `audience` on ingest: a slug; absent means the whole project. `connect --audience` checks it
  with `GET /api/v1/audiences/{slug}` (404 when unknown); a later `audience-unknown` refusal is
  kept in `state.lastError` for `/pastdotdev:status`, like every failed send.
- `UserPromptSubmit` gives the prompt as `prompt` on stdin.
- Claude Code writes, on each of the agent's entries in a transcript, the model that wrote it
  (`message.model`) and the effort it ran at (`effort`). It documents neither field, so the script
  takes a string where it finds one and otherwise sends nothing. A sitting carries what its last
  turn ran on; neither is rendered, so neither changes a hash (rule 10).
- Claude Code gives a hook `session_id`, `transcript_path`, `cwd` and `hook_event_name`, and
  takes `hookSpecificOutput.additionalContext` at session start and on a prompt. `SessionStart`
  also carries `model`, which Claude Code can leave out (after `/clear`, on a restored session).
- Claude Code writes, on each of the agent's entries, the reply's `message.id` and its
  `message.usage`: `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens` and
  `output_tokens`, the three kinds of input counted apart, and under `cache_creation` the part of
  the cache writes kept for an hour (`ephemeral_1h_input_tokens`). A subagent's thread is a file of the same
  shape in `<transcript without .jsonl>/subagents/`. Checked on 2.1.321; the script takes numbers
  where it finds them and otherwise counts nothing.
- Claude Code's own memory is the `autoMemoryEnabled` setting, on by default, and
  `CLAUDE_CODE_DISABLE_AUTO_MEMORY` turns it off.
- A project API key (`past_sk_…`) names its own project. The plugin never sends a project id.
- `engines` in `plugin.json` names the Claude Code versions the plugin installs on, `>=2.1.76`.
  Claude Code 2.1.323 and later install, update and load a plugin from a git marketplace only
  inside the range; 2.1.76 to 2.1.322 ignore the field; 2.1.75 and older refuse the manifest. They
  already did so before this field, because of `displayName`, `icon` and the listing links. Raise the range in
  the release that first needs a newer Claude Code and prove it both ways: an install inside the
  range, and a refusal (`engine_range`) from a git marketplace outside it. A plugin read from a
  local folder loads outside its range, so a folder install proves nothing here.
- `VERSION` in the script is the version in `plugin.json` and in the marketplace entry, in every
  release, including one that changes only wording. The `User-Agent` and the recall tool's server
  name it. 0.4.2
  left the script at 0.4.1; 0.5.0 names itself.
- Claude Code starts a plugin's MCP server from the `mcpServers` file its manifest names, expands
  `${CLAUDE_PLUGIN_ROOT}` in its arguments, and names its tool `mcp__plugin_pastdotdev_past__past_recall`.

If any of these contracts changes, this file changes with it.

## Testing

By hand: there is no test suite. `claude plugin validate .` checks the marketplace and
`claude plugin validate plugins/past` the plugin's manifest; CI runs both on every pull request,
with the script parsed on Node 14 and run on Node 16 and 22 (rule 9). The two checks that matter,
from the repository root:

```bash
node plugins/past/scripts/past-hook.mjs cut          # what would be sent, from a real transcript
node plugins/past/scripts/past-hook.mjs backfill     # the estimate, sending nothing
```

Feed a crafted transcript to `cut` when changing the filter or the
redaction and confirm that tool results, sidechains, synthetic turns and secret-shaped strings are
all absent.

For the hooks and the waiter, point a throwaway home at a local stand-in for the API, so nothing
touches your real `~/.past` or a real project: `HOME=/tmp/past-test` with a `config.json` whose
`apiUrl` is `http://127.0.0.1:<port>`, a few lines of Node answering `POST /api/v1/ingest/batch` and
logging what arrives, and the mode under test fed its stdin JSON by hand (`echo
'{"hook_event_name":"Stop","session_id":…,"transcript_path":…,"cwd":…}' | node plugins/past/scripts/past-hook.mjs stop`). A
small `idleMinutes` in that config makes the idle timer testable in seconds.

For the tool, pipe JSON-RPC lines (`initialize`, `tools/list`, `tools/call`) into `node
plugins/past/scripts/past-hook.mjs mcp` in the same throwaway home, with a stand-in answering `POST
/api/v1/recall` and check what the request carried; then install the plugin from the folder into a
throwaway `CLAUDE_CONFIG_DIR` and see `claude mcp list` report `plugin:pastdotdev:past` connected.

**A change to the script is checked against what it sent before.** Run the old script and the new
one over the same transcripts, each in a throwaway home with its own stand-in, and compare what each
mode prints, what each request carries and what `state.json` keeps, byte for byte (rule 10).

For rule 17, run a send in a throwaway home against the stand-in and read the `agent` object of each
item and the three headers; then set `"modelUsage": false` and check that neither is there. For
`counts`, link a few sent transcripts under the throwaway home's `.claude/projects/`, make the
stand-in answer `PUT /api/v1/agent-tokens` with 404, then with 200, and run the mode twice each
time: one empty call and nothing more on 404, one empty call and the items on 200, and nothing at
all on the second run.

For rule 16, run the hooks in a throwaway home with no key, then `connect`, then add a prompt to the
transcript and run the prompt hook and `flush`: one sitting goes, the one after connecting. Do the
same with a second key in place of no key and check the key each request carries.
