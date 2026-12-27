# How to give an AI agent read-only access to a folder of files over MCP

> Mirrored from [`iblai/ontology`](https://github.com/iblai/ontology) · [`docs/guides/filesystem-mcp.md`](https://github.com/iblai/ontology/blob/main/docs/guides/filesystem-mcp.md). This page is generated — edit it in the repository, not here.

ibl.ai/ontology can serve a folder on your own server as MCP tools. An agent on os.ibl.ai, or Claude, ChatGPT, Gemini, Copilot or Grok through the same MCP address, can then list the folder, find a file by name, search the text inside the files and read the part it needs. Nothing is copied off the server, nothing is indexed anywhere else, and no tool can write, move or delete.

The folder can hold text files (policies, handbooks, runbooks, exports, source code) and documents: PDF, Word, Excel, PowerPoint and OpenDocument files are read as their text. This page walks through one worked example, a folder of company documents, from the folders on disk to an agent's answer. Then it sets out every security rule and limit, and how each was tested.

## What does a filesystem give an agent?

One filesystem is one folder (or one file). It becomes one toolset named `<name>-files` with four tools, all of them reads:

| Tool                                      | What it answers                                                                       | Limits                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `<name>_list_files(path?)`                | One folder's entries: name, folder or file, size, modified time                       | 1,000 entries                                       |
| `<name>_read_file(path, offset?, limit?)` | A piece of a text file, or of a document's text, with `next` to continue from         | 64 KiB by default, 256 KiB at most                  |
| `<name>_find_files(query, path?)`         | Files and folders whose name contains `query`, through every folder below             | 200 names                                           |
| `<name>_search_files(query, path?)`       | Lines of text files and documents that contain `query`, with the path and line number | 100 lines, 10 per file, first mebibyte of each file |

![The four tools one filesystem adds, as the server builder lists them: list_files, read_file, find_files and search_files](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-tools.png)

An agent usually chains them: search for a phrase, then read the file around the line that matched. A path that find or search answers is one `read_file` takes as it is.

## What does the example folder look like?

The example assumes a Docker install, where the one folder the server may read is `/opt/iblai-ontology/files`, mounted read-only into the container. Put the documents under it:

```text
/opt/iblai-ontology/files/
└── company-docs/
    ├── contracts/
    │   ├── vendor-agreement.odt
    │   ├── scanned-letter.pdf    (a scan: one picture, no text of its own)
    │   ├── not-really.pdf        (a text file named .pdf: refused)
    │   └── oversized.docx        (a zip bomb: refused)
    ├── handbooks/
    │   ├── employee-handbook.md
    │   └── onboarding-guide.docx
    ├── policies/
    │   └── 2026/
    │       ├── leave-policy.txt
    │       ├── expense-policy.txt
    │       └── travel-policy.pdf
    ├── reports/
    │   ├── vendors.csv
    │   ├── q3-budget.xlsx
    │   ├── q3-review.pptx
    │   └── chart.bin             (binary: listed, never read or searched)
    ├── .hidden-notes.txt         (dot name: never listed, found, searched or read)
    ├── .private/.env             (dot folder: the same)
    └── hosts-link -> /etc/hosts  (link: never followed)
```

```bash
sudo mkdir -p /opt/iblai-ontology/files/company-docs
sudo cp -r ./company-docs/. /opt/iblai-ontology/files/company-docs/
sudo chown -R 1000:1000 /opt/iblai-ontology/files/company-docs
```

The server runs as uid 1000 in Docker, so the files must be readable by it. Where the root is on each kind of install:

| Install                                        | The folder the server may read (`ONTOLOGY_LOCAL_ROOT`)              |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| Docker ([install.md](/developer/guides/ontology-install))           | `/opt/iblai-ontology/files`, mounted read-only                      |
| From source with systemd                       | `/home/ontology`, unless `ONTOLOGY_LOCAL_ROOT` names another folder |
| On your own machine (`pnpm dev`, `pnpm start`) | Your home folder, unless `ONTOLOGY_LOCAL_ROOT` names another folder |

Set `ONTOLOGY_LOCAL_ROOT` to the narrowest folder that holds what you mean to share. `/` is refused.

## How do I configure it?

There are three settings in all, and only the first is on the server:

| Setting                          | Where                                                                                     | What it does                                                                                                     |
| -------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ONTOLOGY_LOCAL_ROOT`            | The server's environment (`deploy/.env` in Docker, the service's environment from source) | The one folder below which filesystems may be added. Changing it needs a restart.                                |
| `ONTOLOGY_PLATFORM`              | The same file                                                                             | Filesystems need a server that serves one platform, so this must be set.                                         |
| The filesystem's folder and name | The console, **Systems → Filesystem**                                                     | Which folder below the root is shared, and what its tools are called. Add as many as you need, one per audience. |

In Docker the root on the host is mounted read-only into the container; this is the line in `deploy/.env`:

```bash
ONTOLOGY_LOCAL_ROOT=/opt/iblai-ontology/files
```

To share a second folder later, put it under the same root and add another filesystem in the console; no restart is needed. To stop sharing one, remove the filesystem under **Systems**, and its tools leave every server that carried them.

## How do I add the folder in the console?

![The catalog under Systems, with a tile for each kind of system](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/catalog-logos.png)

1. Open **Systems** and click **Filesystem** in the catalog. The form shows `local://` and a file picker that starts at the root above.
2. Pick `company-docs`. The address becomes `local:///opt/iblai-ontology/files/company-docs`.
3. Name it `company-docs` and click **Connect & Expose**.

![The Filesystem form under Systems: the local:// address and the file picker open on the shared folder, showing company-docs](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-add.png)

![The picker inside company-docs: handbooks, policies and reports, and nothing hidden](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-picker.png)

The picker shows only what can be shared: the hidden file, the hidden folder and the link in the example are not in it.

The name is lowercase letters, digits and `-`, starting with a letter. It names the toolset (`company-docs-files`) and prefixes the tools (`company_docs_list_files`, and so on).

4. The console opens **New MCP Server** (under **MCP Gateway**) with `company-docs-files` and its four tools already ticked. Name the server, untick any toolset it should not carry, and click **Deploy**. The example server is named `company-files` and carries the filesystem alone.

![The deployed company-files server: its MCP address, four tools in one toolset, and the Connect tab's snippets](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-server.png)

5. Try it before any agent does: the server's **Playground** tab runs a tool with your own session.

![The Playground listing the top of the folder with company_docs_list_files](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-playground-list.png)

![The Playground searching the files for the word approval and answering the lines that hold it](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-playground-search.png)

A filesystem can also be one file: pick the file instead of a folder, and the four tools answer for that file alone.

## What do the calls look like?

Every example below is a real call to the example folder through the server's MCP address, `https://<your-host>/<platform>/<server>/mcp`, with an ibl.ai API key as `Authorization: Api-Token <key>`.

**Find a file by name.** The query is plain text and matches whatever its case:

```json
{ "name": "company_docs_find_files", "arguments": { "query": "expense" } }
```

```json
{
  "path": "",
  "query": "expense",
  "matches": [
    {
      "path": "policies/2026/expense-policy.txt",
      "type": "file",
      "size": 208,
      "modified": "2026-12-27T12:47:36.937Z"
    }
  ],
  "truncated": false
}
```

**Search the text inside the files.** Hidden files and the binary are passed over, and the link is not followed:

```json
{ "name": "company_docs_search_files", "arguments": { "query": "approval" } }
```

```json
{
  "path": "",
  "query": "approval",
  "matches": [
    {
      "path": "handbooks/employee-handbook.md",
      "line": 5,
      "text": "Any expense above 500 dollars needs manager approval before the purchase."
    },
    {
      "path": "policies/2026/expense-policy.txt",
      "line": 5,
      "text": "Approval: a manager approves every claim above 500 dollars."
    },
    {
      "path": "policies/2026/leave-policy.txt",
      "line": 3,
      "text": "2. Manager approval is needed within five working days."
    }
  ],
  "files": 4,
  "truncated": false
}
```

`.hidden-notes.txt` and `.private/.env` both hold the word and neither appears. `files` is how many text files were read.

**Read the file that matched:**

```json
{ "name": "company_docs_read_file", "arguments": { "path": "policies/2026/expense-policy.txt" } }
```

The answer carries `text`, the file's `size`, the `offset` read from and `next`, which is `null` at the end of the file or the offset to ask for next.

**List a folder:**

```json
{ "name": "company_docs_list_files", "arguments": { "path": "policies/2026" } }
```

**What a refusal looks like.** Asking to leave the folder is an error the agent can read, never a file:

```json
{ "name": "company_docs_search_files", "arguments": { "query": "root", "path": "../.." } }
```

```text
../.. is outside the folder this server shares.
```

## How do I connect an assistant to it?

The filesystem's tools are part of an ordinary ontology MCP server, so every client connects the same way as for any other system:

- ibl.ai agents on os.ibl.ai: [connect agents](/developer/guides/ontology-connect-agents)
- [Claude](/developer/guides/ontology-connect-claude), [ChatGPT](/developer/guides/ontology-connect-chatgpt), [Gemini](/developer/guides/ontology-connect-gemini), [Copilot](/developer/guides/ontology-connect-copilot), [Grok](/developer/guides/ontology-connect-grok)
- A coding agent on the same machine: [opencode](/developer/guides/ontology-connect-opencode)

To keep one agent to the files alone, give its API key only the `company-docs-files` toolset ([permissions](/developer/guides/ontology-permissions)), or send the header `x-ontology-toolsets: company-docs-files`.

## How are PDF, Word, Excel and other documents read?

A PDF or an Office file is not text on disk: a PDF is compressed page drawings, and Word, Excel and PowerPoint files are zip archives of XML. The server turns each into text, and from then on the four tools treat it like any text file: `read_file` answers the text a piece at a time, and `search_files` finds lines inside it.

| File                                  | What an agent gets                                                                       |
| ------------------------------------- | ---------------------------------------------------------------------------------------- |
| PDF (`.pdf`)                          | Each page's text under a `--- page N ---` line, then the text read from its pictures     |
| Word (`.docx`, `.docm`)               | One paragraph a line; table cells separated by tabs; text deleted with tracking left out |
| Excel (`.xlsx`, `.xlsm`)              | Each sheet under `# Sheet: <name>`, one row a line, cells separated by tabs              |
| PowerPoint (`.pptx`, `.pptm`)         | Each slide's text under a `--- slide N ---` line                                         |
| OpenDocument (`.odt`, `.ods`, `.odp`) | The same shapes, for files saved by LibreOffice                                          |

For a document, the answer of `read_file` has a `format` (such as `pdf`), and `size`, `offset` and `next` count bytes of the text, not of the file on disk.

```json
{ "path": "policies/2026/travel-policy.pdf" }
```

```json
{
  "path": "policies/2026/travel-policy.pdf",
  "format": "pdf",
  "size": 179,
  "offset": 0,
  "next": null,
  "truncated": false,
  "text": "--- page 1 ---\nTravel policy 2026\nFlights over $800 need approval from a director.\nBook through the travel desk.\n\n--- page 2 ---\nHotels\nThe nightly limit is $240 in most cities.\n\n"
}
```

![The Playground reading a PDF in the shared folder: the answer is the PDF's text, page by page](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-playground-document.png)

A search now reaches inside documents too. Searching the example folder for "approval" answers lines from the text files and from the PDF, the Word file, the workbook and the OpenDocument file:

![The Playground searching the shared folder for a word: matches come from a PDF, a Word file, a workbook and text files alike](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-playground-search-documents.png)

### How are scanned pages and pictures in a PDF read?

A scanned page is a picture, so it has no text to copy out. When `read_file` reads a PDF, the server also reads the words in each picture on a page (OCR) and puts them after the page's own text, under a `[text read from a picture]` line.

It uses [Tesseract](https://github.com/tesseract-ocr/tesseract), the open-source OCR engine Google maintained for over a decade, compiled to WebAssembly. It needs nothing special from the server:

| Question            | Answer                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------------------- |
| Hardware            | An ordinary server's processor. No GPU                                                                   |
| Accounts or keys    | None                                                                                                     |
| Where the page goes | Nowhere: it is read on your server, and no picture is sent to any service                                |
| System packages     | None. The engine and its English language file come with `pnpm install`, and are inside the Docker image |
| Speed               | About half a second for a typed page scanned at 200 dpi, measured on a laptop processor                  |
| Memory              | Allow about half a gigabyte of headroom while a scan is being read                                       |
| Switching it off    | `ONTOLOGY_OCR=0` in the server's environment                                                             |

The example folder's `contracts/scanned-letter.pdf` is one picture of a signed letter, with no text of its own:

![The scanned letter as a person sees it: a picture of a typed, signed page](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-scanned-letter.jpg)

Read through the tool, the picture comes back as its words:

```json
{ "path": "contracts/scanned-letter.pdf" }
```

```json
{
  "path": "contracts/scanned-letter.pdf",
  "format": "pdf",
  "size": 516,
  "offset": 0,
  "next": null,
  "truncated": false,
  "text": "--- page 1 ---\n\n[text read from a picture]\nNorthwind Supply Co.\n\n14 Harbor Road, Portland\n\n12 March 2026\nRe: Signed renewal of service agreement NW-2291\n\nThis letter confirms that the service agreement between Northwind\nSupply Co. and the customer is renewed for twenty-four months,\nstarting 1 April 2026. The monthly fee stays at 4,850 dollars.\n…"
}
```

![The Playground reading a scanned letter: the answer is the words in the picture](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-playground-scan.png)

What to expect from it:

- **A read does it; a search does not start it.** Reading pictures takes longer than a search's five seconds allow, so `search_files` finds the words in a scan only after that scan has been read once (the text is kept until the file changes or the server restarts). A PDF's typed text is always searched.
- **A scan with a text layer is not said twice.** When a page's own text already holds what its picture says, the picture's text is left out.
- **English, and Latin-alphabet text.** The language file is English. Typed and printed pages read well; handwriting, tiny print and poor photographs do not.
- **Thirty seconds for the pictures of one PDF.** No new picture is started after that, and the answer says `truncated: true`. At most 200 pictures are read in one PDF.
- **PDF only.** Pictures inside Word and PowerPoint files, and image files on their own (`.png`, `.jpg`), are not read.

### What makes reading a document safe?

A parser that opens files other people wrote is the riskiest part of any file tool, so this one is built to assume every document is hostile.

| Measure                                                                                                                                                                     | What it stops                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Parsing runs in a separate worker thread with its own memory ceiling (384 MB)                                                                                               | A file built to use up memory takes down one read, not the server                     |
| A document that takes more than 10 seconds ends the worker (3 seconds during a search)                                                                                      | A file built to make a parser loop forever                                            |
| One document at a time                                                                                                                                                      | Many hostile files asked for at once adding up                                        |
| The worker gets the file's bytes and nothing else: no environment, no path, no network call                                                                                 | A parser bug being steered into reading other files or calling out                    |
| Nothing a document carries is run: no macro, no PDF script, no formula, no embedded file                                                                                    | Code hidden in a document                                                             |
| PDFs are read with Mozilla's [pdf.js](https://mozilla.github.io/pdf.js/), the reader inside Firefox, with script evaluation switched off                                    | Using an untested PDF parser on untrusted files                                       |
| Office and OpenDocument files are unpacked with Node's own zlib under fixed ceilings: 32 MiB a part, 64 MiB an archive, 5,000 parts; the size a zip claims is never trusted | A zip bomb: a few kilobytes that unpack to gigabytes                                  |
| The XML inside is walked in one pass, and no entity a file defines is ever expanded or fetched                                                                              | "Billion laughs" expansion, and XML that names a local file or a URL to pull in (XXE) |
| The kind is chosen by the file's name and then checked against its bytes                                                                                                    | A text file renamed `.pdf`, or one format passed off as another                       |
| A document over 32 MiB on disk is refused before it is opened                                                                                                               | Very large inputs                                                                     |
| At most 4 MiB of text, 2,000 pages, 200 sheets or 2,000 slides come back, marked `truncated`                                                                                | A document flooding a model's context                                                 |
| Control characters are dropped from the text                                                                                                                                | Terminal escape codes hidden in a document                                            |
| The OCR engine is handed bare pixels that pdf.js decoded, never an image file to parse, and runs inside the same worker                                                     | A malformed image aimed at an image-file parser                                       |
| A picture over 25 megapixels is not decoded, larger ones are shrunk to 6 megapixels before they are read, and what a picture claims to hold is checked against its bytes    | A picture a few bytes long that claims to be enormous                                 |
| The pictures of one PDF get 30 seconds; if a picture never finishes, the worker is ended and the PDF's typed text is still answered                                         | A picture built to keep the OCR engine busy                                           |
| Every rule of the folder still applies first: no link, no dot name, nothing outside the folder                                                                              | A document reached by a path the text tools would refuse                              |

What a refusal looks like, each in the caller's own words and never with the real path:

```text
contracts/not-really.pdf is named as a PDF and is not one.
contracts/oversized.docx unpacks to more than this server reads.
```

![The Playground asked to read a zip bomb named as a Word file: the read is refused in one line](https://raw.githubusercontent.com/iblai/ontology/main/docs/guides/screenshots/filesystem-playground-refused.png)

Text already worked out is kept in memory (64 MiB at most) until the file changes, so paging through a long PDF parses it once.

## What are the security rules?

Every rule is checked again on every call, against the disk as it is at that moment.

| Rule                                                                                                        | What it stops                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Nothing outside `ONTOLOGY_LOCAL_ROOT` is listed, found, searched or read; `/` is refused as a root          | A filesystem added by mistake, or by a compromised console account, reaching the rest of the disk |
| A tool's path cannot leave its own filesystem: `..`, an absolute path and a link that leads out are refused | An agent, or text injected into an agent's prompt, asking for `/etc/passwd` or `../../secrets`    |
| Links are never followed, and special files (pipes, devices, sockets) are never opened                      | A link planted in the folder pointing outside it; a read that hangs on a pipe                     |
| A name that starts with a dot is never listed, found, searched or read                                      | `.env`, `.ssh`, `.git`, `.aws` and editor backups leaking                                         |
| The server's own folder is refused, wherever it sits                                                        | The server's stored credentials being read through its own tool                                   |
| A file with a NUL byte that is not a document it reads is refused by read and passed over by search         | Binary files, and their bytes ending up in a model's context                                      |
| A document is parsed in a separate worker with a memory ceiling and a clock, and nothing it carries is run  | A PDF or Office file built to crash, stall or take over whatever opens it                         |
| A query is plain text, never a pattern                                                                      | A query written to make the search run for minutes                                                |
| Every tool is a read; there is no write, move, rename or delete                                             | Any change to the files, by anyone, through the server                                            |
| In Docker the folder is mounted read-only                                                                   | A bug that tried to write would still be refused by the kernel                                    |
| An error names the path as the caller gave it, never the real path on disk                                  | The server's folder layout leaking through error text                                             |
| Only a server that serves one platform takes filesystems                                                    | One customer's files being reachable from another's server                                        |
| Every call needs an ibl.ai credential that holds the toolset                                                | An anonymous call reaching the files                                                              |

## What limits keep a call small?

| Limit                                  | Value                                          | What happens at the limit                                  |
| -------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| Names looked at by one find or search  | 20,000                                         | The answer says `truncated: true`                          |
| Folders deep below the starting folder | 24                                             | Deeper folders are not entered; `truncated: true`          |
| Time for one find or search            | 5 seconds                                      | `truncated: true` with what was found so far               |
| Bytes read by one search               | 32 MiB in all, the first mebibyte of each file | `truncated: true`                                          |
| Names answered by a find               | 200                                            | `truncated: true`                                          |
| Lines answered by a search             | 100, and 10 from one file                      | `truncated: true`                                          |
| Characters kept of a matching line     | 240                                            | The line is cut                                            |
| Characters of a query                  | 200 (2 at least for a search)                  | The call is refused                                        |
| Bytes answered by one read             | 256 KiB                                        | The call is refused above it; `next` continues a long file |
| Size of a document on disk             | 32 MiB                                         | The read is refused; a search passes the file over         |
| Text read from one document            | 4 MiB, 2,000 pages, 200 sheets, 2,000 slides   | The text is cut and the answer says `truncated: true`      |
| Time to parse one document             | 10 seconds for a read, 3 during a search       | The read is refused; a search passes the file over         |
| Time for the pictures in one PDF       | 30 seconds, 200 pictures                       | The typed text is answered; `truncated: true`              |
| Size of a picture in a PDF             | 25 megapixels                                  | The picture is not read                                    |
| Entries answered by one listing        | 1,000                                          | `truncated: true`                                          |

When an answer says `truncated`, the agent should narrow `path` or lengthen `query`. The limits are fixed in the code, not settings, so no caller can raise them.

## What should I still decide myself?

- **Share the narrowest folder.** The rules confine a tool to the filesystem's folder, so the folder you pick is the boundary. Do not share a home folder to reach one subfolder.
- **Everything in the folder that is text is readable** by any caller granted the toolset. There are no per-file permissions. Put documents with different audiences in different filesystems and grant them to different roles.
- **A file's text reaches the model.** A document can hold text written to steer an agent. Share only folders whose authors you trust, as you would with any source an agent reads.
- **Who can write to the folder matters.** A hard link is a file like any other: someone who can already write into the shared folder, on the same disk, could link in a file from outside it that they can already read. Keep write access to the folder with the people who own its contents. This is the one known gap; it is recorded in the code and in a test.
- **Search reads the disk each time.** There is no index. A folder of many large files will often answer `truncated`; share a narrower folder, or search under a `path`.

## What does it not do?

- No image files on their own, no pictures inside Word or PowerPoint files, and no audio. Pictures inside a PDF are read ([how](#how-are-scanned-pages-and-pictures-in-a-pdf-read)), in English. The old binary Office formats (`.doc`, `.xls`, `.ppt`) and password-protected files are refused; save them as `.docx`, `.xlsx`, `.pptx` or PDF.
- No formulas, macros or scripts: a spreadsheet gives each cell's last saved value, and a date cell gives the number Excel stores, not a formatted date.
- No patterns or regular expressions, no fuzzy matching, no ranking: a find or search is a plain, case-blind "contains".
- No writing of any kind.
- No remote disks by address (S3, SharePoint, Google Drive): those are separate systems, such as the SharePoint, OneDrive and Google Drive tiles. A network drive mounted under the root is read like any folder.

## How does this compare with OpenAI's mcpfs?

[openai/mcpfs](https://github.com/openai/mcpfs) solves the opposite problem. It takes MCP servers and presents them as a read-only Linux filesystem (through FUSE or virtio-fs), so a program with a shell can `ls` a server's resources and run its tools as commands. It does not read your folders and serve them over MCP. Its README calls it a developer demo that is not production ready, to be used only with servers you trust.

|                  | ibl.ai/ontology filesystems                                              | openai/mcpfs                                |
| ---------------- | ------------------------------------------------------------------------ | ------------------------------------------- |
| Direction        | A folder on disk becomes MCP tools                                       | MCP servers become a folder on disk         |
| Who it serves    | Any MCP client: os.ibl.ai agents, Claude, ChatGPT, Gemini, Copilot, Grok | A Linux process or VM guest with a shell    |
| Runs on          | Wherever the console runs                                                | Linux with FUSE, or a QEMU guest            |
| Sign-in          | ibl.ai credentials and roles, per toolset                                | One bearer token in an environment variable |
| Stated readiness | Part of the product, tested                                              | Developer demo                              |

So there is nothing in mcpfs to swap in for reading files. Two of its ideas were worth having here and are now part of the filesystem tools: a catalog `search` that matches a plain, case-blind substring, and fixed budgets with a five-second patience on every request. The two also compose: because mcpfs mounts any MCP server reached over HTTP with a bearer token, it could mount an ontology server's address on a Linux machine and show these tools as commands. That pairing has not been tested here.

## How was this tested?

- **Unit tests** (`lib/host/local.test.ts`) run every tool against real folders on disk: a link out of the folder, a link that loops, `..` and absolute paths, dot names, the server's own folder, a named pipe, a binary file, an unreadable folder and file, 26 nested folders, a 34 MiB folder, a file larger than a mebibyte, a query written as a slow pattern, accented text, bytes that are not valid text, each limit, and a clock that runs out.
- **Documents** (`lib/host/documents.test.ts`, 29 tests): each kind read for its text; a zip bomb whose claimed size is a lie; many parts that add up past the total; a "billion laughs" file and one that names `/etc/passwd` as an entity; a part marked encrypted; an unknown packing; a truncated and a corrupted archive; an archive that claims 65,535 parts; a part whose header points outside the file; a megabyte of unclosed tags; a text file named `.pdf` and each kind passed off as another; a PDF with a script as its open action; a torn PDF; a 32 MiB file; a document cut off by the clock, with the next one still read; thirty reads at once. Real PDF, Word, Excel and PowerPoint files made by ordinary office software were read as well.
- **End to end** (2026-12-27): the example folder above, added in a console running in Docker and called through its MCP address with an ibl.ai API key. The answers in this page are those calls' answers. Beside the ordinary calls, 23 hostile ones were sent and every one was refused or answered empty: finding and searching for the hidden file, the `.env` and the link's target; `..`, `/etc`, the server's own data folder, percent-encoded dots and a NUL byte as the path; the link and the dot folder as the path; a slow pattern, an empty, a one-character, a 201-character and a non-text query; a list as the path; reading the binary; and calling a write tool that does not exist. A call with no key and a call with a wrong key both got 401. A call naming another toolset in `x-ontology-toolsets` was shown no tools. Inside the container, creating a file in the shared folder failed with "Read-only file system".

- **Pictures in a PDF** (`lib/host/documents.ocr.test.ts`, 15 tests): a scanned page read for its words, in grey and in black-and-white; a page's own text kept ahead of its picture's; a scan with a text layer not said twice; a picture too small, too large, shorter than it claims or of an unknown kind refused; a picture claiming 40,000 by 40,000 pixels in 64 bytes not decoded, with the rest of the PDF still answered; a page of noise giving no text; no picture started after the time is up; `ONTOLOGY_OCR=0`; and a scan read after a search has seen it. Ten pages of full-page noise cost 6.5 seconds and gave no text.

- **Documents, end to end** (2026-12-27): in the same Docker console, a PDF, a Word file, a workbook, a deck and an OpenDocument file were each read and searched through the MCP address, and a text file named `.pdf` and a zip bomb named `.docx` were each refused in one line, with the next read still answering. The 23 hostile calls above were sent again afterwards with the same results. The server's own rate limit (30 tool calls a minute for one caller) cut in during that run, as it should.

## What if it does not work?

| What you see                                                     | Why                                                                             | What to do                                                                 |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| The file picker is empty                                         | The root folder is empty, or its files are not readable by the server's account | Put files under the root; in Docker make them readable by uid 1000         |
| "A filesystem needs a server that serves one platform"           | `ONTOLOGY_PLATFORM` is not set                                                  | Set it and restart                                                         |
| "… is outside the folder this server shares"                     | The path leaves the filesystem or the root                                      | Use a path relative to the filesystem's folder                             |
| "… is hidden"                                                    | The path has a name that starts with a dot                                      | Rename it if it is meant to be shared                                      |
| "… is not a text file"                                           | The file holds a NUL byte                                                       | Convert it to text first                                                   |
| `truncated: true`                                                | A limit above was reached                                                       | Narrow `path` or lengthen `query`                                          |
| A server made before find and search shows two tools in a client | The client cached the old list                                                  | Reconnect the client; a server that holds tools by name keeps its own list |
