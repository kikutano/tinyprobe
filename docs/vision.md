# tinyprobe — vision

- **Status:** Agreed on 2026-12-12; the roadmap is planned from it
- **Date:** 2026-12-12
- **Replaces:** the principles at the top of [ROADMAP.md](../ROADMAP.md); [decision 0003](decisions/0003-endpoints-declare-workflows-run.md) is superseded by [decision 0005](decisions/0005-endpoints-first.md)

## Why we start again

From the user's own use of tinyprobe, the CLI, the tinyprobe-app and the VS Code extension, on 2026-12-12:

- **The engine is right.** Endpoints written as code (an API file is a collection), environments, auth sets, global variables, validation with `file:line:column`, workflows built on endpoints, the MCP server and the guide for agents: none of this needs to be redone.
- **The experience starts from the wrong place.** The app opens on the list of workflows; endpoints are a tree in the sidebar. Workflows are hard to explain and hard to create, and people coming from Postman or Bruno expect the opposite: open a request, send it, read the response. We added what they expect (history, an environment editor, global variables) as exceptions to a workflow-first design ([decision 0003](decisions/0003-endpoints-declare-workflows-run.md)), and it shows: every concept needs an explanation.
- **It is not clear that tinyprobe is meant to be written by AI.** Writing endpoints and workflows by hand is slow and no longer needed, yet the AI path is one section among many in the README and absent from the app.

So we start again from the goals and the experience, not from the code.

## Who it is for

1. **People who use Postman or Bruno** and want something lighter: no account, no cloud, files in their repository, reviewed in pull requests, run in CI. They start from requests.
2. **Developers who work with a coding agent** (Claude Code, Copilot, Cursor, Codex...). They want their API covered without writing the files, and kept up to date as the code changes.

## The killer features

### 1. Endpoints first, as code

Every endpoint is usable on its own, as in Postman: open it, fill in its values, send it, read the response. Environments, variables (environment and global), auth, cookies and history are always at hand. Endpoints are YAML files: easy to write, to review, to diff and to generate.

Scope: **HTTP, and all of the part of Postman that queries APIs**: requests grouped in collections, path and query parameters, headers, every kind of body (JSON, text, form, multipart), every common auth (bearer, API key, Basic, OAuth2), environments and variables, the response viewer (status, time, size, headers, body), history, cookies, values kept per request, export as `curl`. Not in scope: mock servers, monitors, published documentation, team workspaces, scripts. Other protocols (GraphQL, WebSocket, gRPC) come later, if asked for.

### 2. Workflows built on endpoints

A workflow is something more you can do with endpoints you already use: call them in order, pass values from one to the next, check the responses, poll, repeat over cases. It is never a requirement to use an endpoint. Workflows are written as code or built in the UI by picking endpoints and the values they pass; the diagram shows them.

### 3. Code and UI: the same files

Everything the UI does writes the YAML; everything written by hand shows in the UI. Nobody has to choose: an agent writes the project, a person fixes one endpoint in the form, another reviews the YAML in a pull request. This duality is a strength to show, not a compromise.

### 4. Written by AI, efficiently

The entry point is: *"This is my backend: create the tinyprobe project, with the tinyprobe MCP and its guide."* The agent writes the files, checks them with `inspect`, tries them with `call` and runs them with `run` until they pass.

Efficiency is part of the product: **how many tokens it takes to create endpoints and workflows, and to run them, is measured and kept low** (see [Token benchmark](#token-benchmark)). The format is compact, validation errors are precise so an agent fixes a file in one round, and the MCP answers with what the agent needs and no more. "tinyprobe is the tool your AI uses to write API tests efficiently" is a claim we make only with numbers.

### 5. End-to-end checks in the development loop

tinyprobe is a step of the assembly line, like the tools that check new pull requests for security problems:

- **While developing**: when the agent changes a route, it updates the endpoints and workflows and runs them, so a regression in the new code is caught before the pull request. The rule lives in the repository's `AGENTS.md`, which `tinyprobe init` writes, so the agent does it without being asked.
- **In the pull request pipeline**: the GitHub Action (or the Docker image, or the binary) runs the workflows and annotates the failing steps.

This is where token efficiency matters most: the update is made on every change, so it must cost little.

## Principles

1. **The user's AI writes the files.** tinyprobe ships no AI model and no importers; it provides what makes any agent good at the job: the guide, precise validation, the MCP tools and prompts. (Unchanged: [decision 0001](decisions/0001-ai-does-the-import.md).)
2. **Endpoints first, workflows on top.** An endpoint is complete on its own: values kept between single calls (global variables, values per request) are allowed when they are declared in the files or visible in a file the user reads. Workflows still start from zero and pass their values with `save`, so they give the same result locally and in CI. (New decision, superseding 0003.)
3. **Code and UI are two views of the same files.** The UI never keeps anything a file cannot say, except personal conveniences (history, the last values typed).
4. **One engine: the binary.** The app, the extension and the MCP server drive `tinyprobe` through its JSON protocol. (Unchanged.)
5. **Plain text, Git and CI first; light and fast.** YAML files in the user's repository; one small binary with size and speed budgets. (Unchanged.)
6. **Cheap for agents.** The tokens an agent spends on the guide, on the MCP answers and on the runs are a budget, checked like the size of the binary.

## How we build it: the shop playground

A new repository, **tinyprobe-playground**: a fictional shop backend in C# (ASP.NET), written as a real backend would be: products, orders, users, images, an export job. It is not the test server of `docs/example`, which keeps its artificial routes for CI.

It grows **one stage at a time**. Each stage adds one capability to the backend and the UI that uses it, and is validated before the next one:

| Stage | The backend gets | What we validate |
|---|---|---|
| 1 | One public endpoint, `GET /products` | The new endpoint-first layout: open, send, read the response |
| 2 | Path and query parameters: `/products/{id}`, filters, pagination | Parameters in the form, values kept per request |
| 3 | A JSON body: `POST /products`, validation errors (`400`, `422`) | Bodies, error responses |
| 4 | Login and a bearer token | Auth sets, global variables |
| 5 | Full CRUD: `PUT`, `PATCH`, `DELETE` | Methods, a resource's lifecycle by hand |
| 6 | API key, Basic auth, a cookie session | The other auth kinds, cookies |
| 7 | Forms and an image upload | Form and multipart bodies |
| 8 | An asynchronous export job | Polling: the first natural workflow |
| 9 | — | Workflows built on the endpoints above, in the UI and as code |

At every stage:

1. **Backend**: the routes of the stage, with their code readable by an agent.
2. **Agent**: an agent generates (or updates) the tinyprobe project from the backend's code, with the MCP and the guide, until `run` passes; its tokens are measured.
3. **UI**: the app does what the stage needs, checked against a short list written from the user's side ("open the app, send it, change the environment, see the saved value"), by the user in the app and by us in a browser and with automated tests where possible.
4. **Reference**: the tinyprobe project we expect is kept on a branch of the playground, for people without an agent and to compare an agent's result against.

**The app first, then VS Code.** The app is the Postman replacement and leads the redesign; the extension follows once the app has passed the first stages. The UI is built in the code the two share (`web/shared/`), so VS Code is the same work adapted, not a rewrite.

The playground is also how people try tinyprobe in five minutes: clone the shop, start it (`dotnet run`, or a Docker image), ask your agent to create the tinyprobe project, open the app.

## Token benchmark

The question people will ask: *"How many tokens does it take to generate my collections with tinyprobe?"*

- **Tasks**, on the stages of the playground: **from scratch** (the whole project at stage N) and **incremental** (from stage N to N+1: one new route to cover, the "end of a pull request" case).
- **Measures**: input and output tokens, tool calls, rounds of fixing, time, and the quality of the result (endpoints covered, checks right, no invented syntax). The number we publish is **tokens per endpoint and workflow that pass**: few tokens for a wrong result are worth nothing.
- **Baselines**: the same tasks with tinyprobe through MCP, tinyprobe through the CLI only, and an agent writing a Postman collection (JSON, no validator); Bruno if useful. At least two models.
- **How**: agents run headless (Claude Code with `claude -p` reports the tokens of each run as JSON), so the runs are scripted. The method and the raw numbers live in the playground repository, like the scores of the Postman benchmark in the README.
- **In CI**: what needs no model is measured on every pull request, as a budget: the size of the guide and of the MCP answers on the examples, in tokens. The runs with models are made by hand for each release: they cost money and vary from run to run.

First places to look, as soon as the numbers exist: the guide is over 1,200 lines and an agent that reads it all starts with a high bill (the MCP `guide` tool could answer by section, with a short reference for common cases); `run` could answer compactly, with details only for failures.

## Entry points

Wherever people wonder "and now?", the answer is "ask your agent":

- **README**: opens with the prompt to give the agent and the MCP setup, before any YAML.
- **Installers**: end with the same prompt.
- **The app**: a folder without tinyprobe files shows "Let your AI create the project", with the prompt and the MCP setup for Claude Code, Copilot and Cursor, to copy.
- **`tinyprobe init`**: also sets up the agent (the rule in `AGENTS.md`, the MCP configuration).
- **The MCP server**: ready prompts, picked from a menu in the agent: "create the tinyprobe project of this backend", "migrate my Postman collection", "update tinyprobe for the changes of this branch".

The AI is the fast lane, never a gate: everything stays possible by hand, in the files and in the UI.

## What stays, what changes

- **Stays**: the CLI and its format, the protocol, environments, auth sets, global variables, workflows, the GitHub Action, the Docker images, the MCP server, the guide.
- **Changes**: the app is rebuilt endpoint-first, stage by stage; the extension follows; the README is rewritten around the AI entry point and the development loop; the guide and the MCP are made cheaper in tokens; decision 0003 is superseded; the roadmap is planned again from this document (the study and restyle of M5-11 and M5-12 become part of the stages).

## Open questions

Decided on 2026-12-12: the playground repository is **tinyprobe-playground**, and the term is **workflow** everywhere (format, CLI, UI, docs). The rest is decided when a stage needs it:


- The exact list of "Postman features that query APIs", and which come first.
- Values kept per request: in the files (named examples, shared through Git) or in the app (personal, like the history). See the inbox of the roadmap.
- How endpoints are grouped in the UI: by file, by folder of files, or by tags.

## Next steps

1. Agree on this document.
2. [Decision 0005](decisions/0005-endpoints-first.md), which supersedes 0003, and the roadmap planned again from here (M8, M9, M10).
3. The playground repository at stage 1, and the app's new endpoint-first layout at stage 1, together.
