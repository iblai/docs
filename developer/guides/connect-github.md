# How to connect GitHub to Claude, ChatGPT, Gemini, Copilot and Grok with ibl.ai

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/systems/github.md`](https://github.com/iblai/ontology/blob/main/docs/systems/github.md). This page is generated — edit it in the repository, not here.

<img src="https://raw.githubusercontent.com/iblai/ontology/main/public/logos/github.png" alt="GitHub logo" width="56" height="56">

ibl.ai/ontology serves GitHub as 18 MCP tools from a server you run. An agent on os.ibl.ai, on any model (Claude, GPT, Gemini or an open-weight model on your own hardware), calls them to read GitHub with the credentials you gave the server, which stay on it.

**How it was checked:** Live, partly: some tools were called against a live system and answered; the others stand on the vendor's documents. Details under [What was verified and how](#what-was-verified-and-how).

![The GitHub tile picked under Systems, beside the HTTP API form it fills: name `github`, base URL `https://api.github.com`, the sign-in fields, the hint and the first endpoints](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/github.png)

## Which tools does it give an agent?

| Tool | Request | What it does |
| --- | --- | --- |
| `search_issues` | `GET /search/issues` | Searches issues and pull requests with GitHub’s search syntax, e.g. repo:acme/app is:open is:issue label:bug. |
| `search_code` | `GET /search/code` | Searches code on default branches, e.g. AuthProvider repo:acme/app language:typescript. |
| `list_org_repos` | `GET /orgs/{org}/repos` | Lists an organization’s repositories. |
| `get_repo` | `GET /repos/{owner}/{repo}` | Returns one repository: description, default branch, visibility, open issue count. |
| `get_readme` | `GET /repos/{owner}/{repo}/readme` | Returns a repository’s README, its text Base64-encoded in content. |
| `get_content` | `GET /repos/{owner}/{repo}/contents/{path}` | Returns a file (Base64-encoded in content) or a directory listing, at a branch, tag or commit given as ref. |
| `list_commits` | `GET /repos/{owner}/{repo}/commits` | Lists commits, newest first, on a branch or touching a path. |
| `list_issues` | `GET /repos/{owner}/{repo}/issues` | Lists a repository’s issues; pull requests come back too, marked by a pull_request key. |
| `get_issue` | `GET /repos/{owner}/{repo}/issues/{issue_number}` | Returns one issue or pull request by its number. |
| `list_issue_comments` | `GET /repos/{owner}/{repo}/issues/{issue_number}/comments` | Lists the comments on an issue or pull request, oldest first. |
| `list_pulls` | `GET /repos/{owner}/{repo}/pulls` | Lists a repository’s pull requests. |
| `get_pull` | `GET /repos/{owner}/{repo}/pulls/{pull_number}` | Returns one pull request: branches, mergeable state, additions and deletions. |
| `list_pull_files` | `GET /repos/{owner}/{repo}/pulls/{pull_number}/files` | Lists the files a pull request changes, each with its patch. |
| `list_releases` | `GET /repos/{owner}/{repo}/releases` | Lists a repository’s releases, newest first. |
| `list_workflow_runs` | `GET /repos/{owner}/{repo}/actions/runs` | Lists a repository’s GitHub Actions runs, newest first, with each one’s status and conclusion. |
| `create_issue` | `POST /repos/{owner}/{repo}/issues` | Opens an issue. Body: {"title", "body" (Markdown), "labels": [], "assignees": []}. |
| `add_issue_comment` | `POST /repos/{owner}/{repo}/issues/{issue_number}/comments` | Comments on an issue or pull request. Body: {"body"} in Markdown. |
| `update_issue` | `PATCH /repos/{owner}/{repo}/issues/{issue_number}` | Changes an issue: closes or reopens it, relabels or reassigns it. Body: {"state": "closed", "state_reason", "labels", "assignees", "title", "body"}. |

In a deployment each tool's name starts with the system's, e.g. `github_search_issues`. Leave out any tool the agents should not have when you add the system.

## Tools in detail

### `github_search_issues`

`GET /search/issues` · reads

Searches issues and pull requests with GitHub’s search syntax, e.g. repo:acme/app is:open is:issue label:bug.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | The query contains one or more search keywords and qualifiers. Qualifiers allow you to limit your search to specific areas of GitHub. The REST API supports the same qualifiers as the web interface for GitHub. To learn more about the format of the query, see Constructing a search query |
| `sort` | query | no | Sorts the results of your query by the number of `comments`, `reactions`, `reactions-+1`, `reactions--1`, `reactions-smile`, `reactions-thinking_face`, `reactions-heart`, `reactions-tada`, or `interactions`. You can also sort results by how recently the items were `created` or `updated`, Default: [b |
| `order` | query | no | Determines whether the first search result returned is the highest number of matches (`desc`) or lowest number of matches (`asc`). This parameter is ignored unless you provide `sort`. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_search_code`

`GET /search/code` · reads

Searches code on default branches, e.g. AuthProvider repo:acme/app language:typescript.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `q` | query | no | The query contains one or more search keywords and qualifiers. Qualifiers allow you to limit your search to specific areas of GitHub. The REST API supports the same qualifiers as the web interface for GitHub. To learn more about the format of the query, see Constructing a search query |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_list_org_repos`

`GET /orgs/{org}/repos` · reads

Lists an organization’s repositories.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `org` | path | yes | The organization name. The name is not case sensitive. |
| `type` | query | no | Specifies the types of repositories you want returned. - `all`: All repositories the caller can access in the organization. - `public`: Public repositories. - `private`: Private repositories. - `forks`: Repositories that are forks of another repository. - `sources`: Repositories that are not forks.  |
| `sort` | query | no | The property to sort the results by. |
| `direction` | query | no | The order to sort by. Default: `asc` when using `full_name`, otherwise `desc`. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_get_repo`

`GET /repos/{owner}/{repo}` · reads

Returns one repository: description, default branch, visibility, open issue count.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |

### `github_get_readme`

`GET /repos/{owner}/{repo}/readme` · reads

Returns a repository’s README, its text Base64-encoded in content.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `ref` | query | no | The name of the commit/branch/tag. Default: the repository’s default branch. |

### `github_get_content`

`GET /repos/{owner}/{repo}/contents/{path}` · reads

Returns a file (Base64-encoded in content) or a directory listing, at a branch, tag or commit given as ref.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `path` | path | yes | path parameter |
| `ref` | query | no | The name of the commit/branch/tag. Default: the repository’s default branch. |

### `github_list_commits`

`GET /repos/{owner}/{repo}/commits` · reads

Lists commits, newest first, on a branch or touching a path.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `sha` | query | no | SHA or branch to start listing commits from. Default: the repository’s default branch (usually `main`). |
| `path` | query | no | Only commits containing this file path will be returned. |
| `author` | query | no | GitHub username or email address to use to filter by commit author. |
| `since` | query | no | Only show results that were last updated after the given time. This is a timestamp in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format: `YYYY-MM-DDTHH:MM:SSZ`. Due to limitations of Git, timestamps must be between 1970-01-01 and 2099-12-31 (inclusive) or unexpected results may be returned. |
| `until` | query | no | Only commits before this date will be returned. This is a timestamp in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format: `YYYY-MM-DDTHH:MM:SSZ`. Due to limitations of Git, timestamps must be between 1970-01-01 and 2099-12-31 (inclusive) or unexpected results may be returned. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_list_issues`

`GET /repos/{owner}/{repo}/issues` · reads

Lists a repository’s issues; pull requests come back too, marked by a pull_request key.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `state` | query | no | Indicates the state of the issues to return. |
| `labels` | query | no | A list of comma separated label names. Example: `bug,ui,@high` |
| `assignee` | query | no | Can be the name of a user. Pass in `none` for issues with no assigned user, and `*` for issues assigned to any user. |
| `creator` | query | no | The user that created the issue. |
| `sort` | query | no | What to sort results by. |
| `direction` | query | no | The direction to sort the results by. |
| `since` | query | no | Only show results that were last updated after the given time. This is a timestamp in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format: `YYYY-MM-DDTHH:MM:SSZ`. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_get_issue`

`GET /repos/{owner}/{repo}/issues/{issue_number}` · reads

Returns one issue or pull request by its number.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `issue_number` | path | yes | The number that identifies the issue. |

### `github_list_issue_comments`

`GET /repos/{owner}/{repo}/issues/{issue_number}/comments` · reads

Lists the comments on an issue or pull request, oldest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `issue_number` | path | yes | The number that identifies the issue. |
| `since` | query | no | Only show results that were last updated after the given time. This is a timestamp in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format: `YYYY-MM-DDTHH:MM:SSZ`. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_list_pulls`

`GET /repos/{owner}/{repo}/pulls` · reads

Lists a repository’s pull requests.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `state` | query | no | Either `open`, `closed`, or `all` to filter by state. |
| `base` | query | no | Filter pulls by base branch name. Example: `gh-pages`. |
| `head` | query | no | Filter pulls by head user or head organization and branch name in the format of `user:ref-name` or `organization:ref-name`. For example: `github:new-script-format` or `octocat:test-branch`. |
| `sort` | query | no | What to sort results by. `popularity` will sort by the number of comments. `long-running` will sort by date created and will limit the results to pull requests that have been open for more than a month and have had activity within the past month. |
| `direction` | query | no | The direction of the sort. Default: `desc` when sort is `created` or sort is not specified, otherwise `asc`. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_get_pull`

`GET /repos/{owner}/{repo}/pulls/{pull_number}` · reads

Returns one pull request: branches, mergeable state, additions and deletions.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `pull_number` | path | yes | The number that identifies the pull request. |

### `github_list_pull_files`

`GET /repos/{owner}/{repo}/pulls/{pull_number}/files` · reads

Lists the files a pull request changes, each with its patch.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `pull_number` | path | yes | The number that identifies the pull request. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_list_releases`

`GET /repos/{owner}/{repo}/releases` · reads

Lists a repository’s releases, newest first.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_list_workflow_runs`

`GET /repos/{owner}/{repo}/actions/runs` · reads

Lists a repository’s GitHub Actions runs, newest first, with each one’s status and conclusion.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `branch` | query | no | Returns workflow runs associated with a branch. Use the name of the branch of the `push`. |
| `status` | query | no | Returns workflow runs with the check run `status` or `conclusion` that you specify. For example, a conclusion can be `success` or a status can be `in_progress`. Only GitHub Actions can set a status of `waiting`, `pending`, or `requested`. |
| `event` | query | no | Returns workflow run triggered by the event you specify. For example, `push`, `pull_request` or `issue`. For more information, see "[Events that trigger workflows](https://docs.github.com/actions/automating-your-workflow-with-github-actions/events-that-trigger-workflows)." |
| `per_page` | query | no | The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |
| `page` | query | no | The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)." |

### `github_create_issue`

`POST /repos/{owner}/{repo}/issues` · writes: left unticked when the tile fills the form

Opens an issue. Body: {"title", "body" (Markdown), "labels": [], "assignees": []}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `body` | body | yes | The JSON body to send, as one object. |

### `github_add_issue_comment`

`POST /repos/{owner}/{repo}/issues/{issue_number}/comments` · writes: left unticked when the tile fills the form

Comments on an issue or pull request. Body: {"body"} in Markdown.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `issue_number` | path | yes | The number that identifies the issue. |
| `body` | body | yes | The JSON body to send, as one object. |

### `github_update_issue`

`PATCH /repos/{owner}/{repo}/issues/{issue_number}` · writes: left unticked when the tile fills the form

Changes an issue: closes or reopens it, relabels or reassigns it. Body: {"state": "closed", "state_reason", "labels", "assignees", "title", "body"}.

| Parameter | Where it goes | Required | Note |
| --- | --- | --- | --- |
| `owner` | path | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | path | yes | The name of the repository without the `.git` extension. The name is not case sensitive. |
| `issue_number` | path | yes | The number that identifies the issue. |
| `body` | body | yes | The JSON body to send, as one object. |

## How does the server sign in?

One fixed header on every call: `Authorization: Bearer <key>`.

What to have ready: A fine-grained personal access token, or a GitHub App installation token, with read access to the repositories (and Issues and Pull requests write access for the writes), from Settings, Developer settings.

What the form asks for once the tile is picked:

- **Upstream Auth Header**, filled with `Authorization: Bearer `: add the key after it. On save the key goes to the platform's env file on the server (mode 0600) as `GITHUB_API_KEY`; the stored definition keeps only `Authorization: Bearer ${GITHUB_API_KEY}`.

No secret is ever a tool parameter: an agent never sends, sees or receives one.

## Example

An agent calling `github_get_repo` sends the server this, with the platform key in the header:

```bash
curl -sS -X POST https://ontology.school.edu/<platform>/github/mcp \
  -H "Authorization: Api-Token $ONTOLOGY_TOKEN" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"github_get_repo","arguments":{"owner":"cli","repo":"cli"}}}'
```

The server makes `GET /repos/{owner}/{repo}` on GitHub with its own credentials and answers:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "<GitHub's JSON answer, as text>"
      }
    ]
  }
}
```

Recorded answer: 200 with the repository's data (unauthenticated, a public repository), in the live read of 2026-12-26 recorded below.

An answer other than 2xx from the vendor comes back as an error in place of the result.

## What the customer provides

- **A fine-grained personal access token** for a machine or integration account, made like this:
  1. Profile picture, Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token.
  2. Name it and choose an expiration (an organization policy may cap the lifetime).
  3. Pick the resource owner: the organization whose repositories the agent reads.
  4. Under Repository access, choose only the repositories needed.
  5. Under Permissions, grant read on Contents, Metadata, Issues, Pull requests and Actions; add write on Issues (and Pull requests, for commenting on them) only if the agent should open, comment on and close issues.
  6. Generate the token and copy it.
  - If the organization requires approval for fine-grained tokens, the token stays pending, able to read only public resources, until an organization owner approves it.
  - Source: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
- **Or a GitHub App installation token.** Those last one hour and must be minted from the app's private key, which the host does not do today (see below).
- **GitHub Enterprise Server** customers use their own API root, `https://HOST/api/v3`, as the base URL instead of `https://api.github.com`.

## How sign-in works

- **A fixed header:** `Authorization: Bearer <token>`. No refresh; the token lasts until its expiration or revocation.
- **API version:** without an `X-GitHub-Api-Version` header GitHub serves `2022-11-28` (the live response header `x-github-api-version-selected` said so). `GET /versions` answered `["2026-03-10", "2022-11-28"]` on 2026-12-26. The pick file is built from the 2022-11-28 description to match what is served by default.

## Add it from the console

1. Open **Systems**, choose **HTTP API** and pick the **GitHub** tile.
2. Enter the address (`https://api.github.com` is filled in) and what the vendor issued.
3. Untick the tools agents should not have, then **Save**. The server checks the address and signs in once before it keeps anything.
4. Put the tools in a server and deploy it: [adding data sources](/developer/guides/ontology-connect-data-sources).

## Seed it into a deployment

To add it with no form, for a new deployment or many at once, put it in a seed file and run the seed script against the deployment. Secrets are read from the environment, never from the file:

```json
[
  {
    "system": "github",
    "key": "${GITHUB_KEY}"
  }
]
```

```bash
ONTOLOGY_URL=https://ontology.school.edu ONTOLOGY_PLATFORM=<platform> ONTOLOGY_TOKEN=<admin token> \
  node scripts/seed.mjs systems.json
```

It then shows under **Systems** beside every other system. More in [seeding systems](/developer/guides/ontology-systems#seeding-systems-into-a-deployment).

## Connect an agent on os.ibl.ai

Open the deployed server in the console and press **Attach** under **Connect**, pick the agent and the toolsets it may use, then ask the agent a question only this system can answer. The call shows under the server's **Activity** tab. Steps, and the same from the agent's own settings: [connecting agents](/developer/guides/ontology-connect-agents).

![A deployed server's page, the demo's `institution` server: its endpoint, its tool count and the Connect tab's snippets](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/_deployed-server.png)

![A tool run in the demo server's Playground, with the same sign-in a client would use](https://raw.githubusercontent.com/iblai/ontology/main/docs/systems/screenshots/_playground.png)

## Connect GitHub to Claude, ChatGPT, Gemini, Copilot and Grok

Once GitHub's tools are in a deployed server (here named `github`), any assistant that can send a header reaches it the way the server's **Connect** tab shows:

- **Endpoint:** `https://<your-ontology-host>/<platform>/github/mcp`, MCP over streamable HTTP: JSON-RPC in a POST, one message or a batch. A GET answers 405, as the spec allows a server with no stream to offer.
- **Header:** `Authorization: Api-Token <ibl.ai platform token>`. The gateway also takes `Authorization: Bearer <the same key>` (measured: both answer 200 for a platform API key), which is what a client that can only send a bearer token uses. A key comes from **Issue Token** on the server (or **API** in the console); a key for someone else should be issued for **Only the ticked toolsets**.
- **HTTPS or this machine only.** The gateway takes a credential only over HTTPS (behind a proxy, one that sends `X-Forwarded-Proto: https`) or from the machine it runs on. A browser-based client's `Origin` must be on the server's **Allowed Origins**.
- **No OAuth.** The server signs callers in by that header alone; it offers no OAuth sign-in to MCP clients. A product that can only do OAuth, or only call servers with no sign-in, cannot use it.
- **Cloud or local.** A product that connects from its vendor's cloud needs the server on a public HTTPS address ([deploy it live](/developer/guides/ontology-run-locally-and-deploy#6-deploy-to-a-live-system)); a product that runs on your machine also reaches a server at `http://localhost:3000`.
- **What the client sees:** the tools named `github_search_issues` and so on, only those in the toolsets the key reaches.

The examples use the host `ontology.school.edu`; put your own host, platform and key in their place, and keep the key in an environment variable where the client allows it. Each statement about an assistant is from its vendor's public documentation, linked beside it; the local run of this repository was proven with a real client in [connecting opencode](/developer/guides/ontology-connect-opencode).

| Assistant | Product | Sends the key | Reaches a localhost server | Fits |
| --- | --- | --- | --- | --- |
| Claude | Claude Code | yes, any header | yes | yes |
| Claude | claude.ai, Claude Desktop and mobile (custom connector) | yes, as an API key | no: Anthropic's cloud connects | yes, on a public HTTPS address on port 443 |
| Claude | Claude Desktop (local config, through `mcp-remote`) | yes | yes | yes |
| Claude | Claude API (MCP connector) | a token only, no custom header | no | yes, with the key as the token |
| ChatGPT | ChatGPT (custom MCP server) | no: OAuth or no sign-in only | no | no |
| ChatGPT | OpenAI Responses API (`mcp` tool) | yes, in `headers` | no: OpenAI connects | yes, on a public HTTPS address |
| ChatGPT | Codex CLI | yes, in `http_headers` | yes | yes |
| Gemini | Gemini CLI | yes, in `headers` | yes | yes |
| Gemini | Gemini API (`mcp_server` tool) | yes, in `headers` | no: Google connects | yes, on a public HTTPS address |
| Gemini | Gemini app (custom app) | not documented: dynamic registration or credentials | no | not confirmed |
| Gemini | Gemini Enterprise (custom MCP data store) | no: OAuth 2.0 or no sign-in only | no | no |
| Copilot | GitHub Copilot in VS Code, Copilot CLI | yes, in `headers` | yes | yes |
| Copilot | GitHub Copilot coding agent | yes, from a `COPILOT_MCP_` secret | no: GitHub connects | yes, on a public HTTPS address |
| Copilot | Microsoft Copilot Studio, and Microsoft 365 Copilot through it | yes, as an API key in a header you name | no: Microsoft connects | yes, on a public HTTPS address |
| Copilot | Microsoft 365 Copilot (declarative-agent MCP plugin) | no: OAuth, Entra SSO or none | no | no |
| Grok | xAI API (remote MCP tool) | yes, in `headers` | no: xAI connects | yes, on a public HTTPS address |
| Grok | Grok Build CLI | yes, `--header` | yes | yes |
| Grok | grok.com (custom connector) | not documented | no | not confirmed |

### How to connect GitHub to Claude

#### Claude Code

```bash
claude mcp add --transport http github https://ontology.school.edu/<platform>/github/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN" --scope user
```

`--scope` is `local` by default (this project, private), `project` (a `.mcp.json` shared through git) or `user` (every project). In `.mcp.json` the same server is `"github": {"type": "http", "url": "https://ontology.school.edu/<platform>/github/mcp", "headers": {"Authorization": "Api-Token ${ONTOLOGY_TOKEN}"}}` under `mcpServers`; an entry with a `url` and no `type` is read as a local command, so keep `"type": "http"`. It runs on your machine, so a localhost server works. Source: https://code.claude.com/docs/en/mcp

#### claude.ai, Claude Desktop and the mobile apps (custom connector)

Pro and Max: `claude.ai/customize/connectors`, **+ Add**, **Add custom connector**. Team and Enterprise: an Owner opens **Organization settings > Connectors**, **Add**, **Custom**, **Web**, and members then press **Connect**. Give the name `GitHub` and the URL `https://ontology.school.edu/<platform>/github/mcp`, choose the **API key** sign-in, and under **Send as** pick **Authorization (no prefix)** with the value `Api-Token <ibl.ai platform token>`, or **Authorization: Bearer** with the key alone. Free accounts get one custom connector.

Claude makes this connection from Anthropic's cloud for every app, desktop and mobile included, so the server must be reachable from the internet over HTTPS on port 443; a localhost or VPN-only server will not work this way. Source: https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp

#### Claude Desktop with a server only your computer reaches

Claude Desktop runs the `mcp-remote` bridge from `claude_desktop_config.json` (the value goes in `env` because some clients do not escape spaces in arguments):

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://ontology.school.edu/<platform>/github/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Source: https://github.com/geelen/mcp-remote

#### Claude API (the Messages API's MCP connector)

The connector takes one `authorization_token` and no custom headers, and the server must be public. Anthropic documents the token as an OAuth token and does not say how it is put on the wire; this server accepts the key as a bearer token, so pass the key alone. Send one beta header, `anthropic-beta: mcp-client-2026-11-21`:

```json
{
  "model": "<model>",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Which tools do you have from GitHub?"
    }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "url": "https://ontology.school.edu/<platform>/github/mcp",
      "name": "github",
      "authorization_token": "<ibl.ai platform token>"
    }
  ],
  "tools": [
    {
      "type": "mcp_toolset",
      "mcp_server_name": "github"
    }
  ]
}
```

Source: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector

More on Claude: [the Claude guide](/developer/guides/ontology-connect-claude).

### How to connect GitHub to ChatGPT

#### ChatGPT (custom MCP server)

ChatGPT's custom MCP servers offer **OAuth**, **No authentication**, or both; there is no API key or custom header. This server signs callers in by a header and offers no OAuth, so **ChatGPT itself cannot connect GitHub today**. OpenAI lists full MCP support for ChatGPT Business, Enterprise and Edu, on the web. Sources: https://developers.openai.com/api/docs/guides/developer-mode and https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt

Two ways to use GPT models with it all the same: the OpenAI API below, or an agent on os.ibl.ai set to a GPT model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

#### OpenAI Responses API (the `mcp` tool)

The `mcp` tool sends a header. OpenAI calls the server from its own side, so it must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from GitHub?",
  "tools": [
    {
      "type": "mcp",
      "server_label": "github",
      "server_url": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      },
      "require_approval": "always"
    }
  ]
}
```

`require_approval` is `always` by default; `never`, or a list of tool names, relaxes it, and `allowed_tools` keeps the model to some tools. Sources: https://developers.openai.com/api/docs/guides/tools-connectors-mcp and https://developers.openai.com/api/reference/resources/responses/methods/create

#### Codex CLI

`~/.codex/config.toml`, or `.codex/config.toml` in a trusted project. `env_http_headers` names the environment variable that holds a header's whole value, so set `ONTOLOGY_AUTH` to `Api-Token <key>`. It runs on your machine, so a localhost server works:

```toml
[mcp_servers.github]
url = "https://ontology.school.edu/<platform>/github/mcp"
env_http_headers = { "Authorization" = "ONTOLOGY_AUTH" }
```

Source: https://learn.chatgpt.com/docs/extend/mcp?surface=cli

More on ChatGPT: [the ChatGPT guide](/developer/guides/ontology-connect-chatgpt).

### How to connect GitHub to Gemini

#### Gemini CLI

`~/.gemini/settings.json` (every project) or `.gemini/settings.json` (this project); `httpUrl` is streamable HTTP. It runs on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "github": {
      "httpUrl": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  }
}
```

Or from the command line:

```bash
gemini mcp add --transport http --header "Authorization: Api-Token $ONTOLOGY_TOKEN" github https://ontology.school.edu/<platform>/github/mcp
```

Source: https://geminicli.com/docs/tools/mcp-server/

#### Gemini API (the `mcp_server` tool)

The Interactions API takes a remote MCP server as a tool, with headers sent on every request. It works with streamable HTTP servers only, which this is, and a server's `name` may not hold a hyphen. Google makes the call, so the server must be on a public HTTPS address. `POST https://generativelanguage.googleapis.com/v1beta/interactions`:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from GitHub?",
  "tools": [
    {
      "type": "mcp_server",
      "name": "github",
      "url": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

Source: https://aistudio.google.com/docs/function-calling (the Remote MCP section)

#### The Gemini app and Gemini Enterprise

The Gemini app adds a custom app by MCP server URL (**Settings > Connected Apps > Custom apps > Add a custom app**), for personal Google accounts in the United States, signed in by dynamic client registration or credentials entered under **Advanced features**; Google does not document a static header there, so connecting GitHub that way is not confirmed. Source: https://support.google.com/gemini/answer/17209137

Gemini Enterprise's custom MCP data store offers **OAuth 2.0** or **No authentication** only, so it cannot send this server's key. Source: https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server

For Gemini models with no such limit: the Gemini CLI or API above, or an agent on os.ibl.ai set to a Gemini model ([connect an agent on os.ibl.ai](#connect-an-agent-on-osiblai)).

More on Gemini: [the Gemini guide](/developer/guides/ontology-connect-gemini).

### How to connect GitHub to Microsoft Copilot and GitHub Copilot

#### GitHub Copilot in VS Code and Copilot CLI

Both read `~/.copilot/mcp-config.json` (every project) or `.mcp.json` at the workspace root, in the `mcpServers` format; `${NAME}` is read from the environment. They run on your machine, so a localhost server works:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "Api-Token ${ONTOLOGY_TOKEN}"
      },
      "tools": [
        "*"
      ]
    }
  }
}
```

From the Copilot CLI:

```bash
copilot mcp add --transport http github https://ontology.school.edu/<platform>/github/mcp \
  --header "Authorization: Api-Token $ONTOLOGY_TOKEN"
```

VS Code's older `.vscode/mcp.json` (`servers`, with `inputs` that ask for the key once) still works and is now marked deprecated:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "ontology-token",
      "description": "ibl.ai platform token",
      "password": true
    }
  ],
  "servers": {
    "github": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "Api-Token ${input:ontology-token}"
      }
    }
  }
}
```

Sources: https://code.visualstudio.com/docs/agents/reference/mcp-configuration and https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers

#### GitHub Copilot coding agent

In the repository: **Settings > Copilot > MCP servers**, the **MCP configuration** JSON. Add an Agents secret named `COPILOT_MCP_ONTOLOGY_AUTH` holding `Api-Token <key>`. The coding agent does not support OAuth servers, so a header is the fit; it runs tools without asking, so issue the key for read toolsets only. GitHub makes the call, so the server must be public:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "$COPILOT_MCP_ONTOLOGY_AUTH"
      },
      "tools": [
        "*"
      ]
    }
  }
}
```

Source: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/extend-coding-agent-with-mcp

#### Microsoft Copilot Studio and Microsoft 365 Copilot

In the agent: **Tools**, **Add a tool**, **New tool**, **Model Context Protocol**. Give the server name `GitHub`, a description and the URL `https://ontology.school.edu/<platform>/github/mcp`; for authentication choose **API key**, type **Header**, header name `Authorization`; **Create**, **Add tool**, **Create a new connection**, where the key is entered, then **Add to agent**. Enter `Api-Token <key>` as the key; Microsoft does not say whether a value with a scheme in front is passed as typed, and `Bearer <key>` is the other form this server takes. Copilot Studio supports streamable HTTP only, which this is, and Microsoft makes the call, so the server must be public. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent

To use it in Microsoft 365 Copilot and Teams, publish that agent: **Channels**, **Microsoft 365 and Microsoft Teams**, **Make agent available in Microsoft Copilot**. Source: https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams

A declarative agent's MCP plugin in Microsoft 365 Copilot signs in by OAuth, Entra SSO or nothing; an API key is listed as not supported for MCP plugins, so that route cannot send this server's key. Source: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication

More on Microsoft Copilot and GitHub Copilot: [the Microsoft Copilot and GitHub Copilot guide](/developer/guides/ontology-connect-copilot).

### How to connect GitHub to Grok

#### xAI API (remote MCP tools)

Grok calls a remote MCP server as a tool of the Responses API, over streaming HTTP, with headers of your choosing. xAI makes the call, so the server must be on a public HTTPS address:

```json
{
  "model": "<model>",
  "input": "Which tools do you have from GitHub?",
  "tools": [
    {
      "type": "mcp",
      "server_url": "https://ontology.school.edu/<platform>/github/mcp",
      "server_label": "github",
      "headers": {
        "Authorization": "Api-Token <ibl.ai platform token>"
      }
    }
  ]
}
```

With the `xai-sdk` Python package the same tool is:

```python
import os
from xai_sdk.tools import mcp

tool = mcp(
    server_url="https://ontology.school.edu/<platform>/github/mcp",
    server_label="github",
    extra_headers={"Authorization": "Api-Token " + os.environ["ONTOLOGY_TOKEN"]},
)
```

`allowed_tools` (`allowed_tool_names` in the SDK) keeps the model to some tools; `require_approval` is not supported, so issue the key for read toolsets unless writes are meant. xAI also documents an `authorization` field, a token put in the Authorization header, without saying whether a scheme is added; the header above leaves no doubt. Source: https://docs.grok.com/docs/guides/tools/remote-mcp-tools

#### Grok Build (the `grok` CLI)

It runs on your machine, so a localhost server works:

```bash
grok mcp add --transport http github https://ontology.school.edu/<platform>/github/mcp \
  --header "Authorization: Api-Token ${ONTOLOGY_TOKEN}"
```

The same in `~/.grok/config.toml` (or `.grok/config.toml` with `--scope project`) is a `[mcp_servers.github]` table with `url` and `headers`. Source: https://docs.grok.com/build/features/mcp-servers

#### grok.com (custom connector)

grok.com adds a custom MCP connector at `grok.com/connectors`, **New Connector**, **Custom**, for a server on the public internet. xAI's page says only to "complete any required authentication" and documents no static header, so connecting GitHub that way is not confirmed; the API and the CLI above are. Source: https://docs.grok.com/grok/connectors

More on Grok: [the Grok guide](/developer/guides/ontology-connect-grok).

### How to connect GitHub to opencode, Cursor and other clients

#### opencode

`opencode.json` in the project, or the global config; current opencode puts servers under `mcp.servers` and needs `oauth: false` for a server signed in by a header, since it tries OAuth on remote servers otherwise:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "github": {
        "type": "remote",
        "url": "https://ontology.school.edu/<platform>/github/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Api-Token {env:ONTOLOGY_TOKEN}"
        }
      }
    }
  }
}
```

Source: https://opencode.ai/docs/mcp-servers/

#### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (this project):

```json
{
  "mcpServers": {
    "github": {
      "url": "https://ontology.school.edu/<platform>/github/mcp",
      "headers": {
        "Authorization": "Api-Token ${env:ONTOLOGY_TOKEN}"
      }
    }
  }
}
```

Source: https://cursor.com/docs/mcp

More, with ibl.ai agents and your own code: [connecting agents and clients](/developer/guides/ontology-connect-agents).
A worked run with a real client, with screenshots: [connecting opencode](/developer/guides/ontology-connect-opencode).

## Quirks

- **Paging:** `per_page` (max 100) and `page`; follow the `Link` header.
- **Rate limits:** 60 requests an hour unauthenticated (per IP), 5,000 with a personal token, 5,000 to 15,000 for app installations. Secondary limits: at most 100 concurrent requests, 900 points a minute per endpoint (writes cost 5), about 80 content-creating requests a minute and 500 an hour. Search has stricter limits of its own. Source: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- **Issues include pull requests.** `list_issues` and `search_issues` return pull requests too; they carry a `pull_request` key. Comments on a pull request's conversation go through the issue comment tools.
- **File contents are Base64.** `get_content` and `get_readme` return `content` Base64-encoded; a directory path returns a list instead.
- **Nested paths.** `get_content`'s `{path}` may contain slashes; a live call with the slash encoded (`cmd%2Fgh`) returned the directory, as did the unencoded form for a single segment.
- **Code search needs a token.** `search_code` answered 401 "Requires authentication" without one.

## What was verified and how

- **Every path and query parameter** comes from GitHub's own OpenAPI description, https://raw.githubusercontent.com/github/rest-api-description/main/descriptions/api.github.com/api.github.com.2022-11-28.json; `node scripts/library.mjs github --check` passes.
- **Live, unauthenticated reads on 2026-12-26** against public repositories (cli/cli, octocat/Hello-World, the github organization), all 200 with real data: `search_issues`, `list_org_repos`, `get_repo`, `get_readme`, `get_content` (a file and two directories), `list_commits` (with `path`), `list_issues`, `get_issue`, `list_issue_comments`, `list_pulls`, `get_pull`, `list_pull_files`, `list_releases`, `list_workflow_runs`.
- `search_code` answered 401 without a token, as GitHub documents.

## Not verified

- **No authenticated call**, so `search_code` and the three writes (`create_issue`, `add_issue_comment`, `update_issue`) were not exercised, nor private-repository access.
- **GitHub Enterprise Server** paths were not tried.

## Free test access

- **A free GitHub account** with a free organization and private repositories: https://github.com/signup (the page refused the fetcher; it is GitHub's standard sign-up).
- Public repositories can be read with no account at all, within 60 requests an hour.

## Host support needed

- Only for GitHub App installation tokens, which need a JWT signed with the app's private key exchanged at `POST /app/installations/{installation_id}/access_tokens`. A personal access token fits the host as it is.

## Vendor documents the tools were cut from

- https://raw.githubusercontent.com/github/rest-api-description/main/descriptions/api.github.com/api.github.com.2022-11-28.json (version 1.1.4)
