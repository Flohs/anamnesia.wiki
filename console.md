# Console

A browser view of what memory holds and what the workers are doing. It ships
inside the binary, so there is nothing to install and nothing to start:

```bash
anamnesia ui
```

That brings the stack up if it is down and opens your browser. Over SSH, or
anywhere without a browser to open, ask for the URL instead:

```bash
anamnesia ui --no-open
```

## Where it is served

By `anamnesia serve`, on the same address as the API. With the default
`server.addr` of `127.0.0.1:8181` the console is at
<http://127.0.0.1:8181>, and the API it reads is at `/v1` on that same
port.

There is no second port, no second process and no second container. That
also means the console cannot be on a different version from the server it
is reading, because they are the same executable.

## When `server.token` is set

A browser cannot send an `Authorization` header, so the console uses a
cookie. `anamnesia ui` spends the token you already have on a single-use
link, opens it, and the server trades it for an HttpOnly session cookie
lasting twelve hours. The token itself never reaches page JavaScript.

The link works once and expires after five minutes. Visiting the console
without a session answers:

```
The console needs a session. Run `anamnesia ui` to open it.
```

which is the fix. An expired or reused link says so too, rather than
rendering a console whose every call quietly fails.

The cookie is not only tidiness. The activity feed is an `EventSource`, and
EventSource cannot set request headers at all, so a token held in the page
would leave the live feed failing while everything else worked.

## What it shows

| View | What it answers |
|---|---|
| Now | What the six loops, the extractor and the retriever have been doing, newest first |
| Trace | One checkpoint step by step, with the material each step worked on |
| Memory | The stored facts and experiences, and the machinery underneath them |
| Shape | How the store folds, when it grew, what it is forgetting, how it clusters |
| Constellation | Every artifact this memory has produced, ringed around the store |
| Signals | The states that tell "quietly working" apart from "quietly broken" |

## If it does not load

Check the server is up and healthy:

```bash
anamnesia status
anamnesia doctor
```

A console that loads but shows errors everywhere is usually a session
problem: run `anamnesia ui` again for a fresh one. A console that does not
load at all is the server being down, which `anamnesia logs` will explain.

## Working on it

The source is in `ui/` in the repository, and the bundle the binary embeds
is committed at `internal/ui/dist`. Node runs only in a container:

```bash
make ui-dev      # vite dev server on http://localhost:5173
make ui-check    # typecheck, eslint, vitest
make ui-build    # rebuild the embedded bundle
make ui-verify   # fail if the committed bundle is stale
```

`make ui-build` writes into `internal/ui/dist`, and that output is committed:
`go:embed` needs it at compile time, and `go install` has to work on a
machine with no Node. CI rebuilds it and fails if it differs from what is
committed, so a console lagging its own source cannot ship.

`make ui-dev` runs Vite with `/api` proxied to `ANAMNESIA_URL`, which is the
same shape the binary serves, so the browser is same-origin either way.

### Layout

```
ui/src/
  api/          the server contract, the transports, the query hooks
  components/
    ui/         design-system primitives with no domain knowledge
    layout/     the shell, top bar and navigation
    activity/   worker lane, trace feed, trace strip, step timeline
    memory/     the stored-memory tables
    figures/    the SVG visualisations
    constellation/  the artifact ring
  lib/          pure logic: formatting, tone mapping, strip maths, diagnostics
  views/        one file per screen, composing the above
  styles/       the design tokens
```

`ui/src/api/types.ts` is the contract, and the only definition of a server
shape in the console. It is not generated from the Go types, so a change to
a response shape has to be made in both places.

## See also

- [CLI reference](reference-cli)
- [HTTP API](reference-http-api)
- [Architecture](architecture)
