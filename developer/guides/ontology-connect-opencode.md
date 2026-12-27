# Guide: connecting opencode, and proving a server works

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/connect-opencode.md`](https://github.com/iblai/ontology/blob/main/docs/guides/connect-opencode.md). This page is generated — edit it in the repository, not here.

[opencode](https://opencode.ai) is an open-source coding agent that runs in a terminal (and as a
local web app). It is an MCP client that has nothing to do with ibl.ai, which makes it a fair
witness: if opencode can list a server's tools, call them and answer from what they return, the
server works for any MCP client, not only for ibl.ai agents.

This guide is the record of one such check, run on 2026-12-26 against a console on a laptop
(platform `highereducation`), with opencode 1.19.6 and a free hosted model. Every prompt, tool call
and answer below is copied from those runs, then checked against the server by hand. For Claude,
Codex, Cursor and the others, see [connect-agents.md](/developer/guides/ontology-connect-agents).

## What was connected

Two servers deployed from the console, both over streamable HTTP:

| opencode name | Endpoint                                           | Tools (`tools/list`) | Toolsets                                                           |
| ------------- | -------------------------------------------------- | -------------------- | ------------------------------------------------------------------ |
| `moodle`      | `http://localhost:3000/highereducation/moodle/mcp` | 13                   | Moodle                                                             |
| `proof`       | `http://localhost:3000/highereducation/proof/mcp`  | 49                   | Moodle, ClinicalTrials.gov, PubMed, USAspending, Salesforce (read) |

The data behind them is test or public data only: a local Moodle sandbox with made-up people, the
public ClinicalTrials.gov, PubMed and USAspending APIs, and a Salesforce Developer Edition org
holding two test Accounts. Keep it that way while you use a free hosted model (see
[what this proves](#what-this-proves-and-what-it-does-not)).

## 1. Install opencode

In an empty folder, so the check has its own config and nothing else:

```bash
mkdir opencode-check && cd opencode-check
npm install opencode-ai@1.19.6
./node_modules/.bin/opencode --version   # 1.19.6
```

`npm install -g opencode-ai` or the installer on opencode.ai work as well; the version above is the
one this guide was checked with.

## 2. Configure the servers

opencode reads `opencode.json` from the folder it runs in. The key never goes in the file: it is
read from the environment with `{env:ONTOLOGY_TOKEN}`.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "edit": "deny",
    "bash": "deny",
    "webfetch": "deny",
    "moodle_*": "allow",
    "proof_*": "allow"
  },
  "mcp": {
    "moodle": {
      "type": "remote",
      "url": "http://localhost:3000/highereducation/moodle/mcp",
      "enabled": true,
      "oauth": false,
      "headers": { "Authorization": "Api-Token {env:ONTOLOGY_TOKEN}" }
    },
    "proof": {
      "type": "remote",
      "url": "http://localhost:3000/highereducation/proof/mcp",
      "enabled": true,
      "oauth": false,
      "headers": { "Authorization": "Api-Token {env:ONTOLOGY_TOKEN}" }
    }
  }
}
```

For a server on a real host, use its `https://<host>/<platform>/<slug>/mcp` address instead. The
key is one that reaches the server's toolsets: issue it under the server's **Tokens & Origins** tab,
or with **Issue Token** under **Authentication** ([permissions.md](/developer/guides/ontology-permissions)).

Put the key in the environment without echoing it, for example from a file only you can read:

```bash
set -a; . ~/secrets/ontology.env; set +a    # the file holds ONTOLOGY_TOKEN=...
```

**The permission block matters.** opencode asks before it runs a tool, and in a non-interactive
`opencode run` nobody is there to answer, so the run waits forever. opencode names an MCP tool
`<server>_<tool>` (`proof_salesforce_query`), so `"proof_*": "allow"` lets it call that server's
tools without asking. `edit`, `bash` and `webfetch` stay denied: the check should prove the answer
came from the server, not from a shell or the open web.

## 3. Check the connection

```bash
./node_modules/.bin/opencode mcp list
```

![Terminal output of opencode mcp list: the moodle and proof servers, each marked connected, with their localhost endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/opencode-mcp-list.png)

Both servers show **connected**. To see the same tools a client sees, ask the server directly:

```bash
curl -sS -X POST http://localhost:3000/highereducation/proof/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

That returned 13 tools for `moodle` and 49 for `proof` (13 Moodle, 9 ClinicalTrials.gov, 14 PubMed,
5 USAspending, 8 Salesforce).

## 4. Ask questions that need the tools

Each check below is one non-interactive run, with the prompt telling the model to use the tools
and asking for something that can be checked:

```bash
./node_modules/.bin/opencode run --print-logs -m opencode/big-pickle \
  --title "ClinicalTrials.gov: recruiting type 1 diabetes studies" \
  "Use the proof server's ClinicalTrials.gov tools (do not answer from memory). ..." \
  </dev/null >run.out 2>run.log
```

- `-m opencode/big-pickle` is one of opencode's free hosted models (`opencode models` lists the
  others).
- `</dev/null` keeps the run from waiting on the terminal; `--print-logs` writes every permission
  check, and so every tool call, to `run.log`.
- `opencode export <session-id>` prints the whole session as JSON, with each tool's arguments and
  result; `opencode session list` gives the ids.

To look at the runs afterwards, `opencode serve --port 4096` starts opencode's own web app at
`http://127.0.0.1:4096`, with every session. The screenshots below are taken from it.

"Verified" means the same tool was then called directly with `curl` (`tools/call`) and its result
compared with the model's answer.

### ClinicalTrials.gov

**Prompt:** find studies whose overall status is RECRUITING for "type 1 diabetes", report the
total, and list 3 with NCT ID and title.

**Tool calls:** one, `proof_clinicaltrials_gov_search_studies` with `query.cond=type 1 diabetes`,
`filter.overallStatus=RECRUITING`, `countTotal=true`, `pageSize=3`,
`fields=NCTId,BriefTitle,OverallStatus`.

**Answer:** 422 recruiting studies; NCT04428658 (supplemental telehealth for pediatric type 1
diabetes), NCT07434544 (non-nutritive sweeteners in T1D), NCT06387199 (closed loop with weekly
semaglutide).

**Verified: match.** The same call returned `totalCount` 422 and the same three studies, all
`RECRUITING`.

![opencode web app: the ClinicalTrials.gov session, showing one call to proof_clinicaltrials_gov_search_studies and the answer of 422 recruiting studies with three NCT IDs](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/opencode-clinicaltrials-gov.png)

### PubMed

**Prompt:** search PubMed for "retrieval-augmented generation large language model clinical",
report the hit count, and give 3 PMIDs with titles from the summaries.

**Tool calls:** `proof_pubmed_search_articles` (term only), a second `proof_pubmed_search_articles`
that was refused because the model sent `retmax` as a JSON number (`2`) where the tool declares
text ("Provided parameters were invalid"), then `proof_pubmed_get_summaries` with
`id=43241409,43239755,43238877`.

**Answer:** 732 hits; PMID 43241409 (cardiovascular follow-up plans with ReAct and
retrieval-enhanced agents), 43239755 (on-device LLMs predicting daily mental well-being), 43238877
(the CASSIE agent in chronic pelvic pain).

**Verified: match.** The search returned count 732 with those three PMIDs first, and the summaries
carry those titles. The model recovered on its own.

**Found by this run, and fixed.** Models send numbers for limit, page and count values, and every
HTTP tool declares its path and query values as text, so the runtime refused every such call on
every ready-made system. The gateway now writes a number or boolean sent for one of those values as
the text the URL carries (`2` → `"2"`, `true` → `"true"`) before the runtime reads it; what reaches
the API is unchanged, a request body keeps its JSON types, and a list, an object or null reaches the
runtime as it did before. `lib/library/numeric-args.e2e.test.ts` proves it against PubMed (`retmax: 2`) and
ClinicalTrials.gov (`pageSize: 3`). The screenshot below was taken before the fix, so it still
shows the refused call.

![opencode web app: the PubMed session, showing a search call, a second search refused before the fix, a get_summaries call and the answer of 732 hits with three PMIDs and titles](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/opencode-pubmed.png)

### USAspending

**Prompt:** find the Department of Education among the top-tier agencies and report its toptier
code, budget authority and share of the total, exactly as the tool returns them.

**Tool calls:** `proof_usaspending_list_agencies`, `proof_usaspending_get_agency` with
`toptier_code=091`, `proof_usaspending_list_agencies` again sorted by budget authority. The list
is 53 KB, more than opencode puts in the model's context, so opencode saved it to a file and the
model searched that file with its own `grep` and an `explore` sub-agent.

**Answer:** toptier code `091`, budget authority 162684326495.5, share 0.011502854782552321.

**Verified: match**, to the last digit, against a direct `usaspending_list_agencies` call.

![opencode web app: the USAspending session, showing list_agencies and get_agency calls, two searches of the saved output and the Department of Education's code, budget authority and share](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/opencode-usaspending.png)

### Salesforce

**Prompt:** run
`SELECT Id, Name, CreatedDate FROM Account WHERE Name LIKE 'ibl.ai ontology live test%'`, list the
records, then describe Account and say how many fields it has.

**Tool calls:** `proof_salesforce_query` (the SOQL above), `proof_salesforce_describe_object` with
`object=Account`, then, because the describe result is 251 KB and was saved to a file, two
sub-agents that tried to count the fields in it, `proof_salesforce_query` on `FieldDefinition`,
and `proof_salesforce_query` with `SELECT FIELDS(ALL) FROM Account LIMIT 1`. About 12 minutes in all.

**Answer:** two Accounts, `001gL00002QJmSLQA1` and `001gL00002QJmTxQAL`, both named "ibl.ai
ontology live test 2026-12-26"; "72 fields".

**Verified: the records match; the field count does not.** The describe returns 70 fields, and the
`FIELDS(ALL)` row the model itself fetched also holds 70 fields besides `attributes`. One
sub-agent had said 71. The server returned the right data every time; the model miscounted it.
Ask for a count the server computes (a `COUNT()` in SOQL) rather than one the model has to make
from a large result.

![opencode web app: the Salesforce session, showing the SOQL and describe calls, two sub-agents, a FieldDefinition count and a FIELDS(ALL) query, then the two test Accounts and a field count of 72](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/opencode-salesforce.png)

### Moodle

**Prompt (to the `moodle` server):** for course 2, list every enrolled user (id and name) and every
assignment (name and module id).

**Tool calls:** `moodle_moodle_list_enrolled_users` and `moodle_moodle_get_course_contents`, both
with `courseid=2`.

**Answer:** user 2, Admin User (editing teacher), and user 3, Полина Козлова (student); one
assignment, "Assignment 1", module id 1.

**Verified: match.** Course 2 has exactly those two enrolments and one `assign` module (id 1,
instance 1); its other modules are a page, a forum and two files.

![opencode web app: the Moodle session, showing calls to list_enrolled_users and get_course_contents for course 2 and the answer of two enrolled users and one assignment](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/opencode-moodle.png)

## 5. See the calls in the console

Every call opencode made shows on the server's **Activity** tab, with the tool, the caller the key
belongs to, and the result. The 50 calls below are the runs in this guide.

![The proof server's Activity tab in the console: 50 agent tool calls in 24 hours across 49 tools, the latest rows salesforce_query, salesforce_get_limits and salesforce_get_record, each with the result ok](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/console-activity.jpg)

The same deployment also carries two servers nobody created by hand. They were seeded as the
server started, from `ONTOLOGY_SEED_SECTORS=government,healthcare-life-sciences`
([sectors](/developer/guides/ontology-sectors)), and each answered a live call with the same key.

![The console's MCP Servers list on the local deployment: government (13 tools), healthcare-life-sciences (23 tools), moodle (13 tools) and proof (49 tools), all enabled](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/opencode/console-servers.jpg)

## What this proves and what it does not

**It proves** that a client with no ibl.ai code in it reached the gateway with an `Api-Token` key,
was served the tools of both servers (13 and 49), called them with arguments it chose itself, and
got live data back from five systems: a Moodle site, three public government APIs and a Salesforce
org. Every value the servers returned was correct when checked by hand.

**It does not prove**:

- **That the model will read the data right.** Four answers out of five were exact; the fifth
  misreported a count from a result it had in hand. That is the model, not the server, and another
  model may do better or worse. Results depend on the model.
- **That the data stays private.** With a hosted model, opencode sends the prompt and every tool
  result to that model's provider; a free model's provider may keep it. Use test or public data,
  as here, or point opencode at a model you run yourself.
- **Anything about writes.** These servers' toolsets only read.
- **Anything about a remote host.** The servers here answer on `localhost`; a server on a real
  host adds TLS, Allowed Hosts and, for browser clients, Allowed Origins
  ([connect-agents.md](/developer/guides/ontology-connect-agents#troubleshooting)).

To see the calls from the server's side, open the server's **Activity** tab in the console: each
call opencode made is listed there.

## Troubleshooting

| What you see                                                     | Meaning                                                                                                                                                                 | Fix                                                                                                                                  |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `✗ failed`, `SSE error: Non-200 status code (405)` in `mcp list` | no key reached the server: `ONTOLOGY_TOKEN` is not set in this shell. The gateway answered `401`; opencode then tried SSE                                               | load the key into the environment and run again; `curl` without the header shows the real `401 {"error":"Authentication required."}` |
| `opencode run` never ends                                        | it is waiting for permission to call a tool                                                                                                                             | add `"<server>_*": "allow"` under `permission`, and run with `</dev/null`                                                            |
| "The tool call succeeded but the output was truncated"           | the result is bigger than opencode puts in the model's context; it saved it under `~/.local/share/opencode/tool-output/`                                                | expected; the model searches the file. Ask narrower questions (`fields`, `pageSize`, a SOQL `COUNT()`) to keep results small         |
| a tool call refused, "Provided parameters were invalid"          | the model sent an argument of the wrong type (a list or an object for a single value). A number or boolean for a path or query value is accepted since this guide's run | nothing to fix on the server; the model usually retries                                                                              |
| a tool result with `tls: failed to verify certificate`           | seen once in five identical ClinicalTrials.gov calls; the server's call to the public API failed, not opencode's                                                        | call again; if it persists, check the network between the server and that API                                                        |
| `The runtime does not answer on port …`                          | seen once, a few seconds after a run; the server's runtime was not answering for a moment                                                                               | call again; if it persists, check the server in the console                                                                          |
| `opencode serve` warns `OPENCODE_SERVER_PASSWORD is not set`     | its API is open to anything on the machine, including `/config`, which returns the MCP headers with the key filled in                                                   | set `OPENCODE_SERVER_PASSWORD` before `opencode serve` or `opencode web`, keep it on `127.0.0.1`, and stop it when you are done      |
