# planpicker

Search, read and compare published mobile data plans on sale, with terms and data dates. planpicker is a local forwarding client for the hosted MCP service at www.kayoupu.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_plans`** — 按收货省份、运营商、预算、通用流量和通话筛选本站在售套餐，返回条件、资料日期和详情链接。默认按月租升序，不保证可办或全市场最优。
- **`get_plan`** — 用 search_plans 返回的 slug 读取在售套餐。保留首充、优惠、合约等已知条款、未知项和渠道资料日期；不提交申请。 Required: `slug`.
- **`compare_plans`** — 对比两到三款不同 slug 的在售套餐，包括月租、通用及定向流量、通话和已知办理条件。未知项不推断为免费或无限制，不比较信号质量。 Required: `slugs`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/planpicker mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "planpicker": {
      "command": "npx",
      "args": ["-y", "@reneturcios/planpicker", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/planpicker
docker run --rm ghcr.io/cloudcorprecords/planpicker search_plans '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
planpicker search_plans '{}'
planpicker get_plan '{"slug":"example-slug"}'
planpicker --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `PLANPICKER_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.kayoupu.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so planpicker sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `planpicker error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
