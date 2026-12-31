# Developing & integrating

This document is for developers who want to use `oparl-cli` as a **TypeScript
library**, build it from source, or understand how it is put together. For command
usage, see the [README](README.md) and [Usage.md](Usage.md).

## The one thing to know: there is no API host

Most maschinenlesbar.org clients talk to one API behind a `--base-url`. OParl is a
*standard*, not a service: every municipality runs its own server, found in the
registry at `https://dev.oparl.org/api/endpoints` or in the curated list this package ships
(see [The endpoint list](#the-endpoint-list)). So the client works on **absolute URLs**
throughout:

- the user supplies a System URL (or Body / object URL);
- the servers supply every further URL — `System.body`, a Body's list URLs, the
  `links.next` of each list page.

Following server-supplied URLs is the security-relevant part. `resolveLink` in
`packages/client/src/engine.ts` resolves every such link (and every redirect `Location`) against
the URL it came from and only follows it on the **same host and port**, upgrading
`http:` to `https:` on that host and never downgrading. A link it refuses ends the walk
with a note rather than an error, so the pages already fetched are not lost, and the
refused URL is never handed back as a continuation link. List walks also stop when a
`next` link repeats a page already fetched (compared as the URL actually requested,
filters included). OParl is anonymous, so any `user:password@`
in a URL — typed or handed out — is dropped: never sent as Basic auth, never echoed.
`OparlClient` does this itself for every URL a caller hands it (`get`, `system`, `bodies`,
`list`, `page`, `walk`, `registryUrl`): it works with `parseHttpUrl(url).href` from then on,
in the request and in its own messages, so a library caller gets the same messages as the CLI.
Credential headers a library caller sets in `defaultHeaders` go only to the origin a
request starts at: a same-origin redirect (relative or absolute `Location`) keeps them, the
http→https upgrade drops them for the rest of the chain — a 401/403 there says so and asks
for the https URL (`OparlApiError.credentialsDropped`) — and any other origin is refused
anyway. The transport is told `redirect: "manual"`; a response whose `url` shows that the
transport followed a redirect to another origin itself fails as an `OparlNetworkError`.
A URL typed without its scheme (`bob:hunter2@ris.example/oparl`) parses with the scheme
`bob:` and keeps its password in the path; `redactUrl` cuts it out by text, using
`credentialsIn`, which finds the exact userinfo of a URL whether it parses or not. Only a
value that starts with a scheme counts for `credentialsIn` (a bare `a:b@c` is a file name,
a search text or a User-Agent as often as a credential); `redactUrl`, whose value is a URL
by definition, reads one without a scheme as if it had one. The CLI goes further, because
commander quotes rejected arguments raw: `run()` wraps its output and builds the log
(`redactionFor`, `withRedactedOutput`) so that the exact userinfo of every URL in argv —
also in an `--option=value` token, a URL that starts anywhere inside a value (padded,
after a dash, mid-phrase: `urlsWithin`), and in its terminal-stripped, escaped and
JSON-escaped forms — is printed as `***` on stdout and stderr. Each `://` is found with `indexOf` and its scheme by walking back, so the search stays linear in a long argument, and at most 64 URLs are read from one argument. A URL argument (a positional, the `--registry-url`
value) typed without its scheme still counts; the value of any other option
(`-o run:2026-10-09@x.json`, `--user-agent`) does not. The log replaces it in each
record's *message*, before the record is cut and escaped, and writes to the raw stderr: the
frame (time, level, topic) is never touched, and a password with DEL, C1 or bidi characters
is matched in its raw form. A pattern can't delimit a password holding a space, `/`, `#` or
`@`; the exact strings can. Anything else shaped `scheme://user@` on stderr is redacted by
pattern (`redactUrlUserinfo` in `errors.ts`, one linear pass; the scheme regex it replaced was
quadratic on a run of scheme characters such as `a.a.a.…`).

A URL argument (`get <url>`, `--registry-url` and the other options that take a URL) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

"The URL it came from" is the URL the request **ended** on: `RequestEngine.fetchJson`
returns the last redirect target alongside the decoded body (`getJson` is the same call
without it), and `client.ts` resolves `System.body`, a Body's list URLs and `links.next`
against that, as RFC 3986 §5.1.3 requires. A server that redirects `/oparl` to
`/v1/system` and hands out a relative `"body": "bodies"` otherwise sends the client to
`/bodies`. The engine also re-applies the caller's query on every redirect hop, so a
server that redirects a filtered list URL to a path without the query cannot answer the
unfiltered list unnoticed; `walk()` hands it the query for every page, not only the
first (a page-2 redirect used to lose the filters, or send the server's stale ones), and
`get()`/`page()` hand it the OParl filters the URL itself carries, so `oparl get <next>`
stays filtered too (`apps/cli/test/redirect-filters.test.ts`, on two local servers). One rule for all of it: `carryQuery` **sets** the caller's
parameters, replacing whatever copy the URL carried — the requested URL, a redirect
target and a `next` link alike — and leaves the server's other parameters exactly as it
wrote them (no `%20` → `+`, no `flag` → `flag=`) (`withQuery`, which appends, is no longer used for
requests; sending `limit` twice with different values let the server choose).

What we found probing real servers (September 2026) and designed around:

| Server (product) | Behaviour |
| --- | --- |
| Solingen (SD.NET RIM, 1.1) | 38 s for one page of meetings; `modified_since` answered with an HTML 503, `limit` with a 400; 404s as `{ error, code }` JSON; `http` → `https` 301 |
| Köln (Somacos Session, 1.1) | fast; filters and `limit` honoured; no totals in `pagination`; 404 as `text/plain`; `links.next` echoes `modified_since=…+00:00` unencoded, and the server reads that `+` as a space (a different page, whose own `next` drops the filter) — so the engine sends a literal `+` in the four timestamp parameters as `%2B` (`encodeTimestampPlus`), which keeps `oparl get <.links.next>` filtered |
| Düsseldorf (Somacos Session, 1.1, `ris-oparl.itk-rheinland.de`) | the Body links `consultations` and `files` instead of the spec's `consultation` and `file`; `list` falls back to those two names |
| Freiburg (more! rubin, 1.0) | `limit` ignored; `created`/`modified` stamped with the current date on every object, so date filters match everything; paths like `/page/2`; unknown paths answer 200 with the System object; only four Body lists |
| Leipzig (ALLRIS) | System answered HTTP 500 on the day |
| Essen (SD.NET RIM, 1.1) | serves a bare `[]` for its `legislativeterm` list instead of a list page, which `page()` reads as one page |
| Bremen / Essen (SD.NET RIM, 1.1) | a date window with no objects in it answers HTTP **404** (`{ error, code }`), so the CLI exits 4 although the list exists. Documented in the README, Usage, the glossaries and the council-activity skill; never translated into an empty result in code, since a 404 also means a wrong URL |
| OWL-IT (SessionNet, 1.1) | serves all 27 bodies under every `?page=n`, with an ever-new `next`: the walk's unproductive-page counter ends it after four requests |
| Berlin BVV Mitte (ALLRIS, 1.0) | embedded legislative terms without the mandatory `created`/`modified`, so a local date filter can only keep them and say so; list URLs carry a query (`papers.asp?body=1`), which is why filters replace rather than append; `limit=n` returns `n` objects and **no `next` link** (checked 2026-09-26: 3 of 17 papers), so the walk adds a `note` when its first page holds exactly `limit` objects and no `next` link (not when a full last page follows `next` links) |
| Aachen (`ratsinfo.aachen.de`) | answers some list URLs with HTTP **200** `text/html` and an error page that begins with an HTML comment — hence the body *and* `Content-Type` sniffing in `decode` |

Hence: a 120 s default timeout, filters passed through with a clear caveat, type checks on
every object (`system` must be a System, `list` needs a Body, pages need a `data` array of
objects), and exit-1 hints for 400/5xx answers — the "retry without the filters" one only
when the failing request actually carried filters or `limit`, and never for the endpoint
registry (`endpoints --source registry`), whose `limit=100` is the client's own and which
gets a hint of its own on a 5xx.

## Build from source

```bash
git clone https://github.com/maschinenlesbar-org/oparl-cli
cd oparl-cli
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
npm test             # builds, then runs node --test over each workspace's dist/test
node apps/cli/dist/src/cli/index.js endpoints --search köln    # or: npm start -- endpoints --search köln
```

## Library usage

```ts
import { OparlClient, OparlApiError, OparlLinkError, checkEndpoint, findPapers } from "@maschinenlesbar.org/oparl-cli";

const client = new OparlClient();

const [cologne] = await client.endpoints({ search: "koeln", working: true });
const system = await client.system(cologne!.url);
const { data: bodies } = await client.bodies(system.id);

const papers = await client.list(bodies[0]!.id, "paper", {
  modifiedSince: "2026-09-01",
  maxPages: 2,
});
console.log(papers.data.length, papers.next);

const one = await client.get(papers.data[0]!.id);

// The skills' use cases, with their traps built in (see "MCP server" below): is the server up,
// its bodies with their lists and licences; papers new since a day (deleted stubs dropped, old
// papers only edited since told apart, an ignored filter or fake change dates named).
const check = await checkEndpoint(client, { url: cologne!.url });
const fresh = await findPapers(client, { body: check.bodies[0]!.id, since: "2026-09-01" });
```

### Client options

`new OparlClient(options)` accepts:

| Option | Default | Meaning |
| --- | --- | --- |
| `registryUrl` | `https://dev.oparl.org/api/endpoints` | Endpoint registry used by `endpoints()`; an http(s) URL, checked by the constructor (`Invalid registryUrl: …`), with any `user:password@` dropped |
| `curatedEndpoints` | `CURATED_ENDPOINTS` | Endpoints the registry lacks, appended by `endpoints()` |
| `registryChecks` | `REGISTRY_CHECKS` | Live checks applied to registry entries by `endpoints()` |
| `timeoutMs` | `120000` | Time limit per request, covering the whole response body, not only idle gaps (0 disables; capped at `MAX_TIMEOUT_MS`, 2^31 - 1 ms, where `--timeout` rejects a larger value). Enforced by the engine for every transport |
| `maxRetries` | `2` | Retries for 429/503 (see `retryDelayMs` for the waits) and for a connection reset (`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's `UND_ERR_SOCKET`, anywhere in the error's `cause` chain); 0 to `MAX_RETRIES` (10). A timeout is not retried |
| `retryDelayMs` | `500` | Backoff base, 0 to 30 000: linear per attempt for a 503 or a reset; a 429 waits at least 1 s, doubling per attempt. A `Retry-After` (seconds or an HTTP date) can lengthen a wait, never shorten it — `Retry-After: 0` or a past date doesn't make a burst — up to 30 s (`MAX_RETRY_AFTER_MS`); a longer one is not retried: the `OparlApiError` comes at once and names the wait the server asked for (retrying sooner won't help; the choice of most `*-cli` repos, and the MCP server's limiter pauses a host for at most 30 s too) |
| `maxRedirects` | `3` | 0 to `MAX_REDIRECTS` (10). Same-host redirects (301/302/303/307/308 with a `Location`) followed per request; any other 3xx is an `OparlApiError` naming the target (`redirect to … not followed`, `… (no Location header)`, and `(stopped after n redirects)` at the limit) |
| `maxResponseBytes` | 100 MiB | Response size cap (0 = unlimited), applied to the decompressed body too, and checked by the engine on the body any transport returns. The default transport joins small chunks as they arrive (1024 of them or 64 KiB), so an answer's memory follows its bytes, not the number of chunks a server sends |
| `onRetry` | none | `(event: RetryEvent) => void`, called once per retry right before the sleep (for a 429/503 and for a reset), never when there is none; a throw in it is swallowed, a non-function is an `OparlValidationError`. `RetryEvent` is `{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo redacted) `}`. The CLI's `action()` sets it to log one `WARN` record of `oparl.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`: host only, whole seconds, ms under 1 s); tests in `packages/client/test/engine.test.ts`, `apps/cli/test/retry-log.test.ts` |
| `onWarning` | none | `(message: string) => void`, called once per answer the engine delivered changed: characters that were not valid text (bytes invalid in the declared charset, UTF-8 by default, or a lone surrogate written as a JSON escape) are replaced with U+FFFD, and the message names the request and the count (`GET <url>: 2 characters of the answer were not valid text (invalid bytes or a lone surrogate) and replaced with U+FFFD.`). Without it the replacement is silent; a throw in it is swallowed. The CLI logs it as a `WARN` record of `oparl.api`. One bad character never sinks a whole answer, and the output is always well-formed, so `jq` reads it |
| `userAgent` | `oparl-cli` | `User-Agent` header; ASCII or Latin-1 and not blank, else an `OparlValidationError` (`Invalid userAgent: …`). Only an absent `userAgent` selects the default; `""` or whitespace is rejected, as `--user-agent` rejects it |
| `defaultHeaders` | none | Extra headers on every request. OParl is anonymous; a credential header (`Authorization`, `Proxy-Authorization`, `X-API-Key`, `Cookie`) is kept in a private field — `util.inspect`, `console.log` and `JSON.stringify` of a client don't show it — and its value is scrubbed (`***`) from error bodies, details, messages and `cause` chains that echo the request, and from the values of a 2xx answer a refusal quotes (an object `type`, an OParl error message): whole (a key with inner spaces too), and also as JSON and as a URL spell it. A Basic value's `user:password` and password (the user name when it has none: a token, `TOKEN:`) are taken as UTF-8 and as Latin-1. An error body that hides it behind a JSON escape (`\u0041`) is kept as its decoded JSON written again, scrubbed (`OparlApiError.body`); the detail is scrubbed again once decoded. A redirect's `Location` and a link a refusal quotes (`resolveLink`'s messages, the redirect target of an `OparlApiError`, the URL of a later hop that a message names) are scrubbed as sent, before they are resolved, since resolving spells what is left anew |
| `bigIntegerKeys` | none | Member names whose numbers may pass 2^53: such a member's number is delivered as its exact literal, as a string (`"size": "12345678901234567890"`), whatever its size; every other number stays exact or an `OparlParseError`. A set or list of non-empty names, else an `OparlValidationError`. OParl declares none, so the CLI passes none (`scanNumbers` in `engine.ts`: one linear pass, no reviver) |
| `transport` | node http/https | Swap the HTTP layer (tests inject a mock); see *Custom transports* below |

Every option, here and in the options of `list()`, `bodies()` and `endpoints()`, is typed
`?: T | undefined`: an option given as `undefined` means its default, exactly like an omitted
one, so a caller compiling with `exactOptionalPropertyTypes` can pass
`{ userAgent: process.env.X }` (`packages/client/test/types.test.ts`).

The numeric options must be integers in their range — `timeoutMs` and `maxResponseBytes`
non-negative, `retryDelayMs` from 0 to 30 000, `maxRetries` and `maxRedirects` from 0 to 10. Anything
else (NaN, Infinity, a fraction, a negative number) is an `OparlValidationError` from the
constructor, such as `Invalid maxRetries: Expected an integer from 0 to 10.`; it would
otherwise silently remove the timeout, the size cap or the end of the retry and redirect
loops. The CLI's flags take the same ranges. Wrong-typed input is the same
`OparlValidationError`, never a raw `TypeError`: a timestamp filter that is not a string (a
`Date`), `omitInternal` or `working` that is not a boolean, a `userAgent` or header value
that is not a string, `defaultHeaders` that is not an object, and a `transport` or `sleep`
that is not a function.

The constructor, `list()`, `bodies()` and `endpoints()`/`endpointsReport()` reject an
options key they don't take — an unknown or misspelled one, the OParl parameter name
instead of the option (`modified_since` for `modifiedSince`), or `__proto__` from parsed
JSON — with an `OparlValidationError` (`Unknown list option "modified_since" (did you mean
modifiedSince?).`). Such a key was ignored, so the filter was never sent and the server
answered the whole list. The CLI makes a repeated single-value option a usage error.

### Methods

| Method | Returns |
| --- | --- |
| `endpoints({ source, search, oparlVersion, working })` | `RegistryEntry[]` — the registry (all pages, projected, with the live checks applied) followed by the curated list; `source` `"registry"` or `"curated"` for one of them. The filters are the CLI's `--search`, `--oparl-version` and `--working` (`filterEndpoints` in `endpoints-search.ts`): `search` matches title, URL and note ignoring case and accents, with the umlaut spellings (`koeln` → `Köln`) as a fallback, then a city's English name by its German one (`ENGLISH_PLACE_NAMES`: `Cologne` → `Köln`); `oparlVersion` takes `1.1` or a version URI. A blank `search` or another version string is an `OparlValidationError`, before any request |
| `endpointsReport(options)` | `{ entries, registryError?, note? }` — as `endpoints`, but with `source` `"all"` a registry that cannot be read (any `OparlError` but a validation error) is not thrown: `entries` holds the curated list alone, filtered alike, and `registryError` says why. This is what `oparl endpoints` prints, with the error as a stderr note; `endpoints()` is the same call that throws `registryError`. `note` says that the registry walk stopped at `MAX_REGISTRY_PAGES` (50) with a `meta.next` still to follow, so the registry entries are incomplete; the CLI prints it on stderr |
| `system(url)` | `OparlSystem` — checks `type` and `body` |
| `bodies(systemUrl, { maxPages })` | `ListResult<OparlBody>` — all pages by default. `maxPages` (here and in `list` and `walk`) must be a non-negative integer, checked before any request |
| `list(bodyUrl, type, options)` | `ListResult` — one page by default; `LIST_TYPES` maps CLI names to Body fields. `type` must be one of its own keys (`isListType`), so an inherited name such as `constructor` or `__proto__` is an `OparlValidationError` (`Unknown list type …`) before any request, as the CLI's `<type>` choices reject it. `limit` must be an integer from 1 to `MAX_LIST_LIMIT` (1000), the bound `--limit` uses; anything else is an `OparlValidationError` before any request |
| `page(url, query?)` | one `OparlListPage`; every entry of `data` must be an object, and a bare JSON array is read as a single page |
| `walk(url, query?, maxPages)` | `ListResult` — follows `links.next` with the same-host rule |
| `get(url)` | any object; rejects arrays and `{ error }` objects |

`ListResult` is `{ data, pages, next }`, plus `looped: true` when the walk gave up before the
end of the list, and an optional `note` (one sentence for the user, which the CLI prints on
stderr) saying why. It gives up when a `next` link leads back to a page already fetched, or
when `MAX_UNPRODUCTIVE_PAGES` (3) pages in a row add no object that wasn't already listed —
the same page, or an empty one, under ever-new `?page=n` links. Two such pages are tolerated,
because an insertion into the list during a walk looks exactly like a repeat. `maxPages: 0`
fetches at most `MAX_PAGES_HARD_LIMIT` (10,000) pages, in case a server's `next` links never
end; a walk that stops there adds a `note` (not `looped`). `stoppedEarly: true` marks every
stop the caller did not choose (a loop, unproductive pages, a refused link, the 10,000-page limit,
a failed later page in the error's `partial`) and not the `note` after the caller's own `limit`
or a filter that could not be applied; the CLI's `noteWalk` logs a note with it as `WARN`, any
other note as `INFO` (both `oparl.api`). `next` is
whatever the last page fetched offered, so a walk that gave up on unproductive pages can be
resumed by hand — except after a `next` leading back to a page already fetched, where it is
`null` (following it would only go round the loop again); a
`next` the same-host rule refuses — or a redirect it refuses on page 2 or later — ends the
walk with a `note` and keeps the pages already fetched. Any other failure after the first
page (an HTTP error, a timeout, a page that is not a list) is thrown as it is, but carries
the walk so far in `err.partial` (`OparlError.partial`: the objects of the pages fetched,
`next` = the page that failed, and a `note`); the CLI prints that result and then reports
the error with its usual exit code. Objects are listed once per `id` across pages, keeping the **last** copy sent, since
that is the newer one (an object edited mid-walk, or the spec's `deleted: true` tombstone).
`normalizeTimestamp` writes every accepted input in
the form the spec uses, `YYYY-MM-DDThh:mm:ss±hh:mm`: `YYYY-MM-DD` becomes midnight UTC, `Z`
becomes `+00:00`, `±hhmm`/`±hh` offsets get their colon, missing seconds become `:00` and
fractional seconds are dropped. A date-time without an offset is rejected.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/oparl-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/oparl-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/oparl-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  scripts/           # check-endpoints.mjs: re-checks the endpoint list (not shipped)
  test/              # tests that only touch the client, + the transport helpers and fixtures (oparl.ts: recorded answers)
apps/mcp/            # @maschinenlesbar.org/oparl-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { OparlClient } from
  "@maschinenlesbar.org/oparl-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/oparl-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers and fixtures from
  the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # OParl object, list page, registry entry types (open records)
    query.ts     # dependency-free query-string builder
    http.ts      # Transport interface + default node:http/https transport
    engine.ts    # absolute-URL GETs, retries, same-host redirects, gzip/deflate/br
                 # decoding, JSON decoding, resolveLink (the same-host rule),
                 # sanitizeServerText, error mapping
    errors.ts    # OparlError / OparlApiError / OparlNetworkError / OparlParseError /
                 # OparlValidationError / OparlLinkError
    validate.ts  # Problem rules + assertValid (input checks before any request)
    client.ts    # OparlClient — endpoints, System, bodies, lists, get; bodyListUrl
    operations.ts # the skills' use cases: findEndpoints / checkEndpoint / findPapers /
                 #   findMeetings / listObjects / getObject; knownHosts, reachProblem, licenceOf
    endpoints-search.ts  # endpoints() filters: accent/umlaut search, OParl version, working
    endpoints-list.ts  # the curated endpoint list (generated, see below)
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (CliDeps / CliIO), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers (URLs, timestamps), global options, JSON rendering
    commands/oparl.ts
    program.ts   # assembles the commander program
    run.ts       # argv -> exit code (no process.exit; testable)
    index.ts     # bin shim
```

Zero runtime HTTP dependencies: built on `node:http`/`https`; the CLI's only runtime
dependency is `commander`.

### Error types

| Error | Raised when | CLI exit |
| --- | --- | --- |
| `OparlValidationError` | bad URL, timestamp, header value or option before any request | 2 |
| `OparlApiError` | non-2xx status, or a redirect not followed (`location` names its target) | 4 for 404, else 1 |
| `OparlNetworkError` | DNS, connection, timeout, size cap, a request that ends without a response | 6 |
| `OparlParseError` | not JSON (an HTML page, a PDF, a content coding it cannot decode), a number it can't carry exactly, wrong object type, `{ error }` object, an answer too large to read as text (512 MB and more, with `--max-response-bytes 0`: longer than V8's longest string) | 1 |
| `OparlLinkError` | a link or redirect to another host/port, or a non-http link | 1 |

Every `OparlParseError` names the request whose answer it is about, as `GET <url>: …` (the URL
as it went out, with the caller's filters, userinfo dropped, cut at 200 characters), like the
network errors' `GET <url> failed: …`: `GET <url>: empty response body`, `… the answer is not
valid JSON (content-type: text/plain).`, `… expected OParl JSON but received an HTML page`,
`… this is not an OParl System (type: …)`, `… the server answered with an error object: …`. On
page 7 of a walk the message says which page it was.

**The library owns the input rules.** Every check on what a request may contain lives in
`packages/client/src` and runs before any request, so a library caller and a CLI user get the same
answer for the same input. A rule is a pure, exported `…Problem(value)` function (in
`validate.ts` or next to the parameter it checks) returning the reason a value is invalid
or `undefined`; `assertValid(name, value, problem)` throws an `OparlValidationError`
reading `Invalid <name>: <reason>` (a method that returns a promise rejects with it). The
CLI's commander parsers call the same functions and turn the reason into a usage error, and
`run.ts` maps an `OparlValidationError` raised in an action to exit 2 and logs it as an
`ERROR` record of `oparl.cli`.

The kit's value rules are in `validate.ts` (fix round 2026-10-21, decision D8): `textProblem`
for free text (`--search`: blank, also only invisible characters or combining marks, a lone
surrogate, a control character but TAB/LF/CR, or a format character but ZWJ/ZWNJ is refused),
`tokenProblem`/`normalizeToken` for a code or enum (`--oparl-version`: any control or format
character is refused), `splitList`/`listProblem` for a comma list (none in oparl yet), and
`urlArgumentProblem` for a URL a caller gives (`parseUrlArgument`, used by every client method
and the CLI's URL arguments): an OParl id is used as given, not trimmed or normalised beyond
URL parsing, but a control, format or half character, which parsing would percent-encode
silently, is refused, and so is what parsing would repair silently into another URL: a
backslash (WHATWG ends an http(s) authority there, so `https://u:pw@a.example\@b.example` names
a.example) and an `http:`/`https:` not followed by exactly `//` and the host (`http:host`,
`http:/host`, `http:///host` parse as `http://host`). `credentialsIn` reads a URL's userinfo
where WHATWG does: after the slashes and backslashes a special scheme skips, up to a backslash. All exported from the package.

A refusal quotes the user's value with `quoteValue` (`errors.ts`): as JSON writes it, with
DEL, C1, U+2028/U+2029 and every format character (a zero-width space, a soft hyphen, a bidi
control) escaped (`"2026-09-0\u200b1"`), cut at 200 characters with the "…" after the closing
quote, so a value that looks valid but holds an invisible character reads as what it is.
commander's own echo of a refused value (`argument '…' is invalid`) is escaped the same way
before it becomes a record (`escapeCommanderError` in `run.ts`).

Server text that reaches an error message goes through `sanitizeServerText`: it reads at most
the first 16 384 characters (`MAX_SERVER_TEXT`), drops whole terminal escape sequences
(`ESCAPE_SEQUENCE`; a control string ends at the next introducer, so a run of them is cleaned
in linear time), then every other control character and every format character (bidi controls,
zero-width characters), collapses whitespace (newlines and the Unicode line separators
included) to single spaces, and cuts the result to 200 characters, never inside a surrogate
pair (`cutText`), so the message stays well-formed. Each step is one regex replace, so a 16 MB
error detail costs neither seconds nor the heap; the repair of lone surrogate escapes
(`wellFormedEscapes`) and the quoting of declared big integers (`scanNumbers`) collect their
pieces in a `TextBuilder` for the same reason. A value an own message
quotes from the user's input (a URL with another scheme, a timestamp, an unknown option
key) is cut the same way, at `MAX_SERVER_TEXT_LENGTH` (200, `cutForMessage`), and so is
the request URL a message names (`HTTP 500 for GET <url>`, `Refusing to follow … from
<page>`), which on page 2 of a walk is a `next` link the server chose: `err.message`
stays bounded for a library caller, while `OparlApiError.url` and a partial walk's `next`
keep the whole URL. A hostile or
man-in-the-middled endpoint would otherwise drive ANSI/OSC escape sequences into the
terminal, print a log record of its own next to the CLI's, or bury the diagnostic
under kilobytes of its own text. It applies to every server-derived string, the object
`type` of the type checks and a response's `Content-Type` included; the JSON output, on
stdout and in the `-o` file, escapes instead what `JSON.stringify` leaves raw: DEL, C1 and the
bidi controls (`isBidiControl`: U+061C, U+200E, U+200F, U+202A–U+202E, U+2066–U+2069), as
`\uXXXX` (`escapeControlChars`, which measures the escaped length first and builds it in
64 Ki chunks, so 20 MB of DEL characters print within a 512 MB heap; an answer whose escaped
form would pass V8's longest string is `The answer is too large to print (N characters once its
control characters are escaped).`, an ERROR of `oparl.output`, exit 1). Messages also quote the
user's own arguments as typed (`<url> is not an OParl System`), and the documented
workflows feed server data into those (`oparl get "$(jq -r .data[0].id)"`), so a log
record escapes every control and bidi character in its message (`escapeForRecord`, see
[The log on stderr](#the-log-on-stderr)), and anything else written to stderr has them
dropped (`stripTerminalControls`, in `run.ts`). JSON deeper than 256
levels is rejected before it can blow the stack. A number JSON.parse cannot carry exactly is
an `OparlParseError` too (`GET <url>: the number <N> cannot be represented
exactly.`), never a changed value: one out of a double's range (`1e400`), one
past 2^53 that would print differently from how the server wrote it
(`12345678901234567890`, `9007199254740993e0`, `9007199254740992.5`), and a non-zero one too
small for a double (`1e-400`), and a subnormal one (below 2.2250738585072014e-308) that does
not print as written (`3e-324` would print as `5e-324`). A double the server wrote in its
shortest form (`1e23`, `1.7976931348623157E308`, `5e-324`) passes, and between the smallest
normal double and 2^53 a decimal fraction keeps a double's precision, as JSON means it (`firstInexactNumber` in `engine.ts`). Since nothing deeper than
256 levels gets through, the pretty printer never overflows the stack. `--compact` prints with
V8's fast path (`JSON.stringify(value)`) unless the answer holds a string or key of 64 Mi
characters or more (`holdsHugeString` in `shared.ts`, an iterative walk without an allocation
per value): on Node 26 that path aborts the process on a string of some 250 MB, which
`--max-response-bytes 0` lets through, so such an answer takes the gap path (an empty gap, the
same text). A JSON text longer than V8's longest string (536870888 characters) can't be printed:
`The answer is too large (more than 536870888 characters of JSON) to pretty-print; try
--compact.`, an `OutputError` (ERROR of `oparl.output`, exit 1). "try --compact" is added only
when the compact form of that very answer prints (probed, not assumed); a library value nested
too deeply for the printer is `The answer is nested too deeply to pretty-print[; try
--compact].` The engine's own depth check (`jsonDepth`) keeps only nested containers, so an
answer of millions of numbers is checked within a small heap.

A non-JSON body is named by what it is — an HTML page (sniffed in the first 200
characters *and* by `Content-Type`, since Aachen's error page starts with an HTML comment
and Apache's with an XML declaration), an XML document or a PDF — and a body that starts
like JSON is reported as broken JSON whatever the server declared. A body is decoded by the
charset its `Content-Type` declares (UTF-8 when none; a byte order mark is dropped): JSON is
UTF-8 by RFC 8259, but a server that declares `ISO-8859-1` and sends Latin-1 would otherwise
have every umlaut turned into U+FFFD without a word. Bytes that are not valid in that charset,
and a lone surrogate written as a JSON escape (`"\ud800"`, which `jq` refuses), become U+FFFD
and are reported through `onWarning` (see the client options). An unknown charset is an
`OparlParseError`. JSON under a
`text/html` content type is still accepted: several servers send it that way. A
`Content-Encoding` of gzip, x-gzip, deflate (with or without the zlib wrapper) or br is
decoded with `node:zlib`; no `Accept-Encoding` is sent, but RFC 9110 §12.5.3 lets a
server compress anyway.

**Custom transports.** The engine holds the transport to the documented limits itself, so a
`fetch` or `node:http` transport gets the same guarantees as the built-in one. It runs every
call under the `timeoutMs` deadline and passes an `AbortSignal` (`HttpRequest.signal`) that
fires then, with the timeout error as its reason; the call rejects at the deadline whether
the transport stops or not. The built-in transport stops on that signal with its reason, and on
a signal some other caller aborted (the MCP server's limiter adds a tool call's) with "Request
aborted by its caller before it finished": never a timeout it didn't have. The operations take
the caller's `signal` too, so a list page missing after it aborted is noted as not read in
time ("Page 2 was not read: the call's time ran out …"), not as a failed request. It checks
`maxResponseBytes` on the body it gets back. It accepts the body as a Buffer, any
`ArrayBuffer` view (fetch's `Uint8Array`, from any realm) or an `ArrayBuffer`, and the
headers as a plain record in any case, a `Headers` object or a `Map` — `Location` and
`Retry-After` are found in all of them. A response without an integer status from 100 to
599, without a headers object or without a byte-array body is an `OparlNetworkError`, never
data; so is whatever the transport throws (a string, fetch's `TypeError`, an `AbortError`),
with the original as `cause`. Every network error names the request it ended, as
`GET <url> failed: <reason>` — a timeout, the size cap, a refused connection, a failed DNS
lookup and a reset alike, the built-in transport's errors included, so on page 7 of a walk
the message says which page it was; the transport's own error stays the `cause`.

The transport rejects a request that ends without a response — a server answering
HTTP 101 (`upgrade`), a socket closed after the headers — instead of leaving the promise
pending: with `timeoutMs` 0 nothing else would ever settle it, and the CLI exited 0 with
no output at all. Header values Node refuses (a `--user-agent` outside ASCII/Latin-1, a
control character, a name that is not a token) are rejected by the engine as an
`OparlValidationError`, and the transport's synchronous `request()` throw is wrapped as
well, so neither reaches the caller as an internal fault. The rules are exported —
`headerValueProblem`/`assertHeaderValue` for header values, `userAgentProblem` for the
User-Agent (that rule plus no blank value), `parseHttpUrl` for URLs (blank, malformed, not
http(s)) — and the CLI's `--user-agent` and URL parsers call them, so the CLI rejects the
same values with the library's words, at parse time.

## The endpoint list

The registry at dev.oparl.org is fed by
[OParl/resources](https://github.com/OParl/resources/blob/main/endpoints.yml) and is rarely
updated: in September 2026 it had 127 entries (3 duplicates), 103 of them working, while
many working servers weren't listed at all. So the package ships
`packages/client/src/endpoints-list.ts`:

- `CURATED_ENDPOINTS` — servers the registry lacks, each with the result of its last live
  check (`working`, `checked`, `problem`) and the System's version, vendor and body count;
- `REGISTRY_CHECKS` — the same check for every registry entry, with the version, name,
  vendor and body count the check read from its System (the registry's own cached copy of
  them is rarely refreshed, and missing for some endpoints), plus `replacedBy` (the new
  URL of a server that moved) and `note`.

`endpoints()` applies the checks to the registry entries and appends the curated ones,
leaving out any System listed twice (compared by `endpointKey`: scheme, host, port, path
and query, ignoring host case and a trailing slash). The scheme is part of the key because
the registry lists a few councils under both `http://` and `https://`, and those two don't
always answer alike. Where both lists hold a System — the registry can catch up with a
curated server — it is listed once, under the registry's entry, reporting whichever of the
two live checks is newer.

**Refreshing it.** `npm run check-endpoints` builds, then runs `packages/client/scripts/check-endpoints.mjs`.
The script checks every registry and curated endpoint live: an endpoint works when its
System and the first 20 pages of its bodies list load. It then rewrites the file. `title`,
`url`, `note` and `replacedBy` are kept as written, and `working`, `checked` and `problem`
always come from the run; the System's version, name, vendor and body count are refreshed
by a check that reached the System and keep their last known values when a check fails, so
an endpoint that is down still shows what it last served. A failing endpoint is checked a
second time after a short pause, so that one timeout doesn't record a healthy server as
down — the list ships to every user. It takes a few minutes, since some servers need 40
seconds for a page. The lists it starts from are read
from `packages/client/src/endpoints-list.ts` itself, not from `dist/`, so a hand-added entry is
checked and kept (keep such an edit in the same plain JSON as the rest of the file).
Options: `--dry-run` (report only), `--concurrency <n>` (default 4), `--timeout <ms>`
(default 60000), `--only registry|curated`, `--allow-shrink` (write even when the registry
answers with far fewer endpoints than are on record — without it, such an answer aborts the
run rather than deleting the checks and notes of the missing ones). An unknown or mistyped
option is a usage error, so a slip like `--dryrun` cannot rewrite the file.
Run it before a release and commit the result; it also reports entries that changed state.
A curated entry the registry has caught up with is folded into `REGISTRY_CHECKS` (keeping
its `note`, and its check where that is the newer one) and dropped from
`CURATED_ENDPOINTS`, so that the file keeps one record per System.

**Adding a server.** Verify it first (`oparl system <url>` and `oparl bodies <url>`). Then
append an object to `CURATED_ENDPOINTS` with `title` (the council's official name), `url`
(the System URL) and, if useful, a `note`. Set the other fields to `null`/`false` and
`checked` to today, and run the script. When a registry entry moved, set its `replacedBy`
in `REGISTRY_CHECKS` to the new URL, which must be an endpoint this package knows — a
curated entry or another registry entry (the test `the shipped curated list is consistent`
checks this). Good places to look for servers:
[mandari's source list](https://github.com/mandariOSS/mandari/blob/main/ingestor/src/sources.py),
the CKAN portals of GovData, Open.NRW and daten.berlin.de (search "oparl"), and the council
portal of the municipality itself.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test packages/client/dist/test/client.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`,
`endpoints-search`, `types`), with the transport helpers (`helpers.ts`, which
`apps/cli/test/helpers.ts` re-exports next to the CLI's own helpers) and the fixtures
(`fixtures.ts`); everything that drives the CLI is in `apps/cli/test/`.

The suite runs in-process on Node's test runner with a mock `Transport`
(`packages/client/test/helpers.ts`, `routes()` serves fixtures by URL);
`packages/client/test/http.test.ts` exercises the real transport against a loopback server.
`parity()` in `apps/cli/test/helpers.ts` drives one input through `run()` and through a
library call on the same recording transport, so a test can assert both reject without a
request or both send the same requests. Fixtures in `packages/client/test/fixtures.ts` are
shaped after real 1.1 and 1.0 servers and the registry, moved to example hosts.

- **`io.test.ts`** — `handleOutputErrors` on fake streams: a closed pipe, and a stdout
  write error as an ERROR record of `oparl.output`; `stderrAfterStdout` holding a record
  while stdout has a backlog.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.
- **`conformance-p*.test.ts`** — the checks shared across the `*-cli` repos (fix plan
  `.reviews/2026-10-05-exploratory/fix-plan.md` in the workspace), one file per pattern, the
  same code in every repo apart from an adapter block at the top: P1 credential redaction in
  CLI output, P2 in library objects and errors, P3 credentials across redirects (a two-port
  mock pair; oparl's adapter refuses cross-origin redirects and sends no URL userinfo),
  P4/P19 base-URL validation (both skipped here: no base URL, no environment variable), P5
  the transport contract (timeout, size cap, body types, header shapes, resets), P6 the
  retry floor (a `Retry-After` above 30 s is not retried, the error names the wait), P7 pipes and exit codes (spawns the built bin), P8/P9/P13 charset, 2xx body
  shapes and error classes, P10 strict option keys and repeated flags, P12 `-o -`. The
  follow-up round of 2026-10-06 added P20 (`conformance-p20-cleartext-warning`): oparl has no
  `--base-url`, so the shared cases that pass one are skipped (`BASE_URL_OPTION = false`, a
  flag the body reads) and the adapter's own cases check the start URL instead — the first
  URL argument, or the registry `endpoints` reads (`startUrl()` in `shared.ts`); `action()`
  logs `cleartextProblem(start)` as a `WARN` record of `oparl.http` once, before the client is built.
  P21 (`conformance-p21-readme-links`): every relative link in `README.md` points to a file
  `apps/cli/package.json` `files` ships, since npmjs.com shows the README; other documents are linked
  by their GitHub URL. The kit round of 2026-10-21 added P24 (`conformance-p24-input-corpus`:
  a text filter, token or list is canonicalised or refused — the three lists are empty here,
  since the one text filter, `endpoints --search`, and the one enum, `--oparl-version`, are
  matched client-side, and objects are addressed by absolute URL, never by an id in a path;
  `parity.test.ts` runs P24's REFUSED corpus through `--search`, `--oparl-version` and the URL
  arguments instead; the adapter maps `parity` to the kit's shape), P25
  (`conformance-p25-response-corpus`: a number a double can't carry exactly, a subnormal one
  that prints changed, and an empty answer, are errors on both sides that name the request;
  `get` on a File object's `size`; no `bigIntegerKeys`), P26
  (`conformance-p26-output-integrity`: `-o` under `ulimit -f` leaves the old file and no
  temporary file, and stdout redirected to a file and cut short exits 1; an existing file
  without `--force`, and a missing directory, are refused before any request; `/dev/null`, a
  FIFO and `/dev/stdout` are written in place; `--force` through a dangling link creates its
  target; a signal during the write leaves no claim and no temporary file; spawns the built
  bin against a local server; oparl's adapter points `get` at the mock instead of a
  `--base-url`) and, from the fix round of 2026-10-21, P27
  (`conformance-p27-big-and-odd-answers`: a large flat answer prints with `--compact` within a
  256 MB heap, 20 MB of DEL characters print escaped within 512 MB and 90 MB of them are an
  ERROR record, not a crash; a lone surrogate or invalid bytes become U+FFFD with a WARN; an
  answer in two million one-byte chunks is read within a 256 MB heap), and, from the security
  audit of 2026-10-27, P28 (`conformance-p28-hostile-error-answers`: a number with a long run
  of zeros and a run of control-string introducers are handled in linear time, millions of lone
  surrogate escapes within a 128 MB heap; a credential echoed behind a JSON escape, in a value a
  refusal quotes from a 2xx answer, or in a redirect's Location never reaches an error), P29
  (`conformance-p29-base-url-credentials`: a token is scrubbed in every echoed form; a URL with a
  backslash or without `//` after `http(s):` is refused, never echoing the password; requests go
  to the parsed host), P30 (`conformance-p30-output-links`: `--force` follows no other user's
  link in a shared directory, EACCES is not "exists", a stream is checked on its descriptor) and
  P31 (`conformance-p31-release-pipeline`: release.yml's three jobs and the locked
  `tools/sbom/`). oparl has no base URL, so the adapters of P28 and P29 read a base URL as the
  start of the URL `get` names, its userinfo as the Basic credential header it stands for (the
  only credential oparl sends), and `--base-url` in argv the same way; P28 skips the 16 MB
  record count (a 5xx adds an INFO hint record; `engine.test.ts` checks the heap bound) and P29
  the two stdout/echo cases a userinfo oparl never sends can't reach.
- **`redirect-filters.test.ts`** — a filtered walk whose later page redirects, against two
  real local servers: the filters are re-applied, nothing reaches the other host, the `-o`
  file holds only filtered objects.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — typecheck, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; its `interop` job runs the MCP
  server against the official client.
- **images.yml** — build, smoke-test and scan both container images on every push and weekly
  (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs. **pack** (read-only):
  verify the tag matches `apps/cli/package.json`, a changelog, test, `npm pack --workspace
  apps/cli`, and the tarball's and the notes' sha256 as job outputs. **sbom** (read-only):
  `npm ci --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned
  `tools/sbom/` toolchain (`npm ci --ignore-scripts --prefix tools/sbom`, run from its
  `node_modules/.bin`, never `npx`), two SBOMs scoped to the `apps/cli` workspace. **release**
  (the only job with `contents: write`): download both artifacts, check them against the pack
  job's digests, create the GitHub Release with `gh`. So no third-party code runs where the
  tarball is built or where the write token is. Update the tool by changing its version in
  `tools/sbom/package.json` and running `npm install --package-lock-only --ignore-scripts`
  there; don't chain its install into an npm script.
  The release also carries both image archives, their SBOMs, `SHA256SUMS` and signed
  provenance (see [Container image](#container-image)).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): publishes the release's own files, both tarballs to npm via OIDC **Trusted
  Publishing** (no stored `NPM_TOKEN`) with provenance and both images to ghcr.io, each checked
  first against the immutable release and the provenance `release.yml` signed.
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/oparl-mcp` (bin `oparl-mcp`),
released in lockstep with the CLI: `npm run bump` bumps every published app under `apps/`
together, one version, one tag. Its npm README is the root `MCP.md` (prepack packs `<APP>.md` for
an app that has one).

**Which servers.** OParl has no API host, so the tools take the URLs the servers publish (a
System, a Body, an object, a list's `next`). A URL is taken only on a host of the endpoint lists
that ship with the client (`knownHosts()`: the curated list and the registry entries
`check-endpoints` checked, their `replacedBy` URLs included; 124 hosts) or on the host of
`--base-url` (`extraHosts`); `reachProblem` refuses anything else before any request (a URL with
a user name or password too), so a caller can't make the server fetch an address of its choosing.
From there the client keeps every link and redirect on the same host (`resolveLink`,
`OparlLinkError`), and a `next` must be on the body's host. `--base-url` (the kit's option) is the
endpoint registry `findEndpoints` reads, the CLI's `endpoints --registry-url` (`api.ts` maps it to
the client's `registryUrl`; default dev.oparl.org's). A new registry entry the shipped checks don't
cover is listed but not reachable until `npm run check-endpoints` adds it in a release.

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions, with their traps built in. `findEndpoints`: the client's `endpointsReport` (registry and curated list; a registry that fails leaves the curated list, with a note), working first, paged by offset; an entry whose URL to use (`replacedBy`, else `url`) the other operations would refuse (`reachProblem`, with the caller's `extraHosts`) is marked `reachable: false`, with a note; no match is `empty` with what to try and the shipped lists' shared servers (bodyCount > 1; a server listed under http and https once, by its https URL); an offset past the end is `empty`, saying how many match. `checkEndpoint`: the System, then its list of bodies walked directly (two requests); a server that fails is `live: false` with the client's message and the skill's advice (timeout, connection closed or HTTP 101, a certificate, a 404, a 5xx, a broken System, not a System); a URL that answers with another OParl object or a list page (a Body, a paper) is `live: true` with a problem naming it and advice naming the System to pass (the object's own `system` link where it has one); the shipped list's entry (`known`); per body its lists (`bodyListUrl`, with the plural fallbacks) and its licence. `licenceOf`: a licence URL or recognisable name declares one (CC BY, CC0, DL-DE BY/Zero, ODbL, by URL or name), named with the restrictions read from the whole value (`CC BY-NC-SA 4.0`, `DL-DE BY-NC 1.0`: never the looser licence) and a note saying what they mean (CC0 and DL-DE Zero: no conditions); a URL to own terms is declared with a note; anything else ("Open", "Nutzung nur nach Genehmigung"), a negated licence ("Nicht CC BY"), a bare "Creative Commons" and a bare `licenseValidSince` declare nothing. `findPapers`: the body (name, licence) and its paper list walked with `modified_since` (the client's `listQuery`); deleted stubs dropped and counted; `dateFilter` honoured, ignored (objects modified before the day came back: filtered here), unusable (every change date today or yesterday though since is earlier: the paper's date decides; for since today or yesterday the check says nothing, as an honest server answers so) or emptyWindow (an HTTP 404 or 400 for the window while the list answers without the filter); `new` by `date`, else `created`, else null (kept); `only: changed` adds papers only edited since; words and a paper type matched over the pages read; a later page failing keeps the pages before it. `findMeetings`: the meeting list read a page at a time (`walk` with one page), up to the first page with no meeting of the window after one with some when it is open towards the future (a list that puts old meetings first is read up to maxPages, `complete: false` with a note), else up to maxPages (`complete`); sorted by start. `listObjects`: `client.list` (a 1.0 body's embedded terms included), deleted dropped, embedded objects named in `embedded`. `findPapers`, `findMeetings` and `listObjects` show at most `limit` of the matches of the pages read, from `offset`; `nextOffset` says where the rest start (a note says to call again with the same arguments: the same pages are read again), and the MCP tools declare those lists `paged`, so a size-capped answer gets a `nextOffset` too; `findMeetings` is not `complete` while one is set. `getObject`: `client.get`; a 404 is `empty`; a deleted stub is `ok` with a note saying it was deleted. A caller's `next` must be on the body's host, and the pages read from it must hold the list's kind of object and, where the objects name their body, this body (`checkNextObjects`): another list's or another body's page is an `OparlValidationError`; with `next`, the body isn't asked. Every answer keeps the requests it started (`requestsOf`). Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the six tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (per server, strictly read; § 5 UrhG, third-party files, person data; the link to DATA_LICENSE.md), the hints the server's messages give. A tool's maxPages is capped by `--max-pages`. A result's `source` is the one request its data came from (`requestsOf`), a URL that opens: `checkEndpoint`'s System, a list tool's list as asked (with `next`, that page), `getObject`'s object; `findEndpoints`' is the registry, followed by "(not read; the answer is the curated list shipped with this server)" when it failed. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`Client`: `OparlClient` with `baseUrl` as `registryUrl`; `OparlError` as `ClientError`, `OparlNetworkError` as `NetworkError`; `baseUrlProblem` from `parseUrlArgument`; `apiBase`: the registry URL up to its last path segment, whose host is the one extra host). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. No OParl server publishes a request limit; the kit's limiter (2 at a time, 120 a minute, over all servers) is the pace. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../oparl-cli` (run in create-cli-template; `--check` lists the drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped; M9's call is a
`getObject` on the registry's host: `findEndpoints` answers from the curated list when the registry
fails, so it is never an error); `tools.test.ts` holds this server's own. The mock is the client's
`test/oparl.ts` (`oparlApi`, `oparlAnswer`): live answers of the ITK Rheinland server (Düsseldorf:
System, bodies, the Body, a page of papers modified since 2026-11-16, the first meeting page cut
into three) and the registry's first page, recorded on 2026-11-20 and cut to the fields read; the
operation tests (`packages/client/test/operations.test.ts`) add the traps' variants (an ignored
filter, stamped change dates, undated papers, SD.NET's 404, a failing later page). `tools/interop/`
checks the built server against the official client 2.5.0 (stdio and HTTP; legacy, auto and pinned
2026-07-28) in ci.yml's `interop` job, with its own lockfile; `interop.json` serves a registry at
`/` and calls `findEndpoints` and refused URLs only (the mock's port isn't known in advance, and a
known server's URL would reach the real one).

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian
13, `nonroot`, uid 65532), so the image holds exactly the files npm users get. The base,
BuildKit, the test registry, skopeo (local runs only), syft and grype are pinned in `pins.json`;
bump them in the deps round. A Node or Debian security fix reaches the image only through a new
base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error (exit 6, the CLI's network exit code), one request to a mock upstream (`smoke.json`: `system {base}/Oparl/system` against the recorded System of the ITK Rheinland server; the oparl CLI has no `--base-url`, so the command carries `{base}`, the mock's address), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/oparl-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/oparl-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.

## Website

The project website — <https://maschinenlesbar.org/oparl-cli/> in English and
<https://maschinenlesbar.org/oparl-cli/de/> in German — is built from `site/` with
[Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components and
[Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/oparl-cli/
```

## License

Licensed under AGPL-3.0-or-later — see [LICENSING.md](LICENSING.md).

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `oparl.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, validation errors,
unexpected errors), `api` (the server's answers: an error status and its hints, and a
malformed answer, an `OparlParseError`: not OParl JSON, an HTML page, the wrong object type,
an OParl error object; the notes on a walk that stopped early or on the registry), `http` (the connection:
network errors and their hints, a refused link or redirect, the cleartext warning) and
`output` (`-o`: "Wrote N bytes", and every failure to write the file, an `OutputError`).
`-o` is checked before any request (`checkOutputTarget` in `shared.ts`): `--force` without
`-o`, a directory, an existing path (a dangling link too) without `--force`, and a file whose
directory is missing, not a directory or not writable (or, with `--force`, whose links loop)
are usage errors (exit 2, `cli`; `Cannot write to "<path>": the directory "<dir>" does not
exist.`). The write (`nodeFiles` in `io.ts`, behind `CliIO.writeFile`, `CliIO.outputState`
and `CliIO.outputParentProblem`) is atomic for a file: without `--force` the name is claimed
with an exclusive create, then a temporary file beside it (`.<name>.<pid>-<hex>.tmp`, the name
cut to stay within 255 bytes) is renamed over it; the old file's mode is kept, `--force`
writes through a symlink (`linkTarget`: to the file it points at, created if the link
dangles; the link stays) — but not through a link another user made in a directory others can
write to (sticky or writable by others, as `/tmp`), at any hop: the rule of Linux's
`fs.protected_symlinks`, which the kernel can't apply as the link is resolved by hand
(`nodeFilesFor(owners)`, `LinkOwners`; a usage error before the request, an `OutputError` at
the write). A path that can't be inspected (EACCES on the way) is reported as that, never as an
existing file. A failure leaves neither a temporary file nor the claimed name
behind (`Could not write to "<path>": …`, exit 1, without Node's tail naming the temporary
file). SIGINT, SIGTERM and SIGHUP during a file write remove the claim and the temporary file,
then exit 130, 143 or 129. A stream — a character device, a FIFO, a socket, `/dev/stdout`,
`/dev/fd/N` — is written in place (`writeInPlace`, every byte), with no claim, no temporary
file and no `--force` needed; it is opened without `O_CREAT` and checked on the descriptor, so
a path switched to a regular file after the check takes the way of a file (refused without
`--force`). A file that appears during the request is refused at the write
(`Refusing to overwrite existing file …`, exit 1).
A registry that cannot be read with `--source all` is a `WARN` of the failure's own area
(`http` for the connection, `api` for the registry's answer; `failureArea`), followed by
the failure's hint where it has one (`networkHint`: raise `--timeout` or
`--max-response-bytes`); the run still exits 0 with the curated list.
Code logs through `logOf(deps)` and never writes diagnostics with `io.err`
directly. `run()` builds the logger from argv before commander parses it, so commander's
own usage errors are records too, one per line (`writeCommanderErr`): its `error: …` an
ERROR of `cli`, with a `(Did you mean …?)` line joined to it, and the help it shows after an
error an INFO record per non-blank line. A run with options but no command, or `help` for
an unknown command, logs an ERROR "missing command: `oparl <subcommand>`" before that help,
so every failed run has an ERROR record (a bare `oparl` prints the help on stdout, exit 0).
Once commander has parsed argv, a `preAction` hook sets the format from its value, so an
option's value that looks like `--log-format` (`--user-agent --log-format=jsonl`) never
switches it; the scan of argv before parsing (`logFormatFromArgv`, which skips the values
of the program's own options and takes the first `--log-format`) is only for the records
of a parse error.
The logger carries the run's redaction (`withRedactedOutput`),
which replaces a secret in the message only, before it is escaped: the frame is never
touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the timestamps testable. stdout
carries data only. A stdout write error other than a reader that has gone (EBADF, EIO) is
an ERROR record of `oparl.output` too, `Could not write to stdout: …` (`handleOutputErrors`,
with the bin shim's `processLogger(argv)`: the format argv asks for, the run's redaction).
When stdout is a regular file (`> out.json`), `stdoutWriter` writes every byte itself
(`writeAll`): Node's stream ignored a short count, so a file-size limit or a full disk cut the
output short with exit 0; now EFBIG or ENOSPC is that ERROR record and exit 1.
Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN records of
`oparl.cli` too: the bin shim installs `installWarningLog`, which removes Node's default
`warning` listener and logs `(node) <name>: <message>` through `processLogger(argv)`.
In `defaultDeps` a record waits for stdout (`stderrAfterStdout`): it is held while stdout
has a backlog and written, in order, once it is gone, so with `2>&1 |` and a slow reader
it never lands inside the data.
One line stays raw: the bin shim's last-resort `Unexpected error: …`, written outside
`run()`.
Conformance test P23 checks all of this, and its body is shared across the *-cli repos;
oparl's adapter turns the shared cases' `--base-url` into the registry URL `endpoints`
reads; its secret (`secretArgv`) is the password of a rejected URL that commander echoes,
and the check of credentials a server echoes back is skipped (`BASE_URL_USERINFO =
false`): oparl drops a URL's userinfo before any request, so nothing is sent that a
server could echo.
