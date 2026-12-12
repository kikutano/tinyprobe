# 0005 — Endpoints first, workflows on top

- **Status:** Accepted
- **Date:** 2026-12-12
- **Supersedes:** [0003 — Endpoints declare, workflows run](0003-endpoints-declare-workflows-run.md)
- **See also:** [docs/vision.md](../vision.md)

## Context

[Decision 0003](0003-endpoints-declare-workflows-run.md) put workflows at the center: an API file only declares requests, every value passed between requests is saved by a workflow, and a single call remembers nothing. It kept workflows reproducible, which still matters, but it made workflows the way into tinyprobe.

Using tinyprobe every day showed the opposite need:

- Endpoints are used more and more on their own, as in Postman and Bruno: open one, send it, read the response. A workflow written only to log in and read one's profile is tedious (dogfooding on 2026-11-06 and 2026-11-23).
- 0003 was already bent twice, each time with a note: `run --resume` gives the state of a run back to its caller ([spec 0022](../specs/0022-resume-a-run.md)), and global variables keep values between single calls ([spec 0023](../specs/0023-global-variables.md)). Each was right, and each was an exception to a principle that no longer described the product.
- The tinyprobe-app and the extension followed 0003: they open on workflows, and workflows are hard to explain and to create. People coming from Postman or Bruno start from requests (feedback on 2026-12-12).

The [vision](../vision.md) agreed on 2026-12-12 starts from endpoints, with workflows as something more built on them.

## Decision

- **An endpoint is complete on its own.** It is the main unit of tinyprobe, in the files and in every UI: the app and the extension start from endpoints, and an endpoint is sent, read and changed without any workflow.
- **Single calls may keep values between calls, when nothing is hidden**: the values are declared in the files (what an endpoint saves, with `globals`) or kept in a file the user names, reads and edits (`--globals`). Today that is global variables ([spec 0023](../specs/0023-global-variables.md)); values kept per request may follow, under the same rule. A session kept by tinyprobe where nobody can see it stays ruled out.
- **API files describe requests.** No checks in them. `globals` is the only key that reads a response, and it is used only when the caller asks for it (`--globals`).
- **Workflows are built on endpoints and start from zero.** Every value a step uses is saved by a step of the same workflow (`save`), or comes from the environment or `variables`. A workflow gives the same result locally and in CI: CI runs without `--globals`.
- **Code and UI are two views of the same files.** What a UI does is written in the YAML; what is written by hand shows in the UI. A UI keeps only personal conveniences outside the files (history, the last values typed).

## Consequences

- 0003's "a single call is stateless" no longer holds; its rules for workflows (start from zero, values from `save`, the same result everywhere) stay, here.
- The tinyprobe-app is rebuilt endpoint-first, stage by stage on the shop of tinyprobe-playground (roadmap M8), and the extension follows (M10). The README and the guide present endpoints first, workflows as a layer, and the AI as the way in (M9).
- The guide keeps telling agents that workflows log in and `save` their values themselves, and never depend on global variables.
- A new value kept between calls needs, as global variables did: a declaration in the files or a file the user reads; no effect on `run` unless the caller asks; a note in this record.
- Tools that drive tinyprobe (the app, the extension, the MCP server) still keep the state of a run only in memory and pass it back with `--resume` (spec 0022): that part of 0003's notes stays.
