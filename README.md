# SocialMediaScraper MCP — MSYS2 packaging proposal

An original, AI-assisted source-packaging proposal maintained by `shisan12323`.
The existing MIT Node adapter is published upstream by `aistudio12`; this
repository does not claim to be an official MSYS2 package or a new SDK.

[SocialMediaScraper website](https://socialmediascraper.org/) ·
[API documentation](https://socialmediascraper.org/docs/) ·
[20 scenario guides](https://github.com/aistudio12/socialmediascraper-mcp/blob/724ae6103d7f12b5212e3e60ad5399f2b64fd36e/docs/skills/index.md)

## Status and installation scope

This proposal is not in the official MSYS2 repository. Do not expect `pacman -S`
to find it. [PR #34108](https://github.com/msys2/MINGW-packages/pull/34108) is open
for review; it is not an upstream approval or registry release.

On 3 December 2026, [the actual public workflow](https://github.com/shisan12323/socialmediascraper-msys2/actions/runs/47029369113)
passed in UCRT64 and CLANG64 on Windows 2025 x64, and CLANGARM64 on Windows 11 ARM.
All used MSYS2-managed Node 26.13.1. The tested code commit is
`e90e53fc4a907f5fe6d1cc6e192004ce1f4949fa`; subsequent documentation-only edits do
not extend its test coverage. These are real MSYS2 results, independent of the
previous Scoop/Homebrew experiments. Setup's standard warning to terminate other
MSYS2 processes during its isolated runner update is retained in the evidence.

After inspecting the recipe and a successful workflow at the exact commit,
experienced MSYS2 users can build it in an existing MSYS2 environment:

```sh
git clone https://github.com/shisan12323/socialmediascraper-msys2.git
cd socialmediascraper-msys2/mingw-w64-socialmediascraper-mcp
MINGW_ARCH=ucrt64 makepkg-mingw --cleanbuild --syncdeps --force --noconfirm
pacman -U mingw-w64-ucrt-x86_64-socialmediascraper-mcp-0.1.1-1-any.pkg.tar.zst
```

Building needs MSYS2 `base-devel`, Git and the matching MSYS2-managed Node/npm.
Source/dependency downloads use GitHub and the public npm registry. The original
35,283-byte v0.1.1 source archive and separate dependency shrinkwrap are fixed by
SHA256; `npm ci --ignore-scripts` uses the locked eight production packages.
Packaging bundles those dependencies and performs its staged install offline.
The adapter is MIT; its bundled dependencies also include Apache-2.0 and
BSD-3-Clause components. Their license texts are retained, and the package's
SPDX expression records all three licenses.
No provider credential or paid social-data execution is involved in packaging.

## MCP use

The installed command is a stdio MCP server, not an interactive help/version CLI.
For a native Windows MCP client, use MSYS2's `node.exe` as the command and the
installed `src/cli.js` as its first argument. Obtain the actual package root with
`npm root --global --prefix "$MINGW_PREFIX"` and convert paths with `cygpath -w`.
Do not copy a runner's temporary absolute paths into another machine.

To generate actual local paths for a client using the `mcpServers` JSON shape,
run this inside the selected MSYS2 environment after installation:

```sh
root=$(cygpath -m "$(npm root --global --prefix "$MINGW_PREFIX")")
node - "$root" <<'JS'
const {join} = require('node:path');
console.log(JSON.stringify({mcpServers: {socialmediascraper: {
  command: process.execPath,
  args: [join(process.argv[2], 'socialmediascraper-mcp', 'src', 'cli.js')],
  env: {
    SOCIALMEDIASCRAPER_ENABLE_PAID_REQUESTS: 'false',
    SOCIALMEDIASCRAPER_PROCESS_BUDGET_USD: '0'
  }
}}}, null, 2));
JS
```

Adapt the shape to the chosen client. The workflow verifies the native stdio
transport; it does not claim a tested GUI configuration or model session.

Set `SOCIALMEDIASCRAPER_ENABLE_PAID_REQUESTS=false` and
`SOCIALMEDIASCRAPER_PROCESS_BUDGET_USD=0`. The Node tools are
`search_operations`, `inspect_operation`, `preview_request` and `execute_request`.
Search the bundled, dated 197-operation catalog, inspect an input schema, and then
preview synthetic input such as:

```json
{"operation_id":"tiktok_profile","parameters":{"handle":"synthetic_msys2_example"},"idempotency_key":"msys2-synthetic-preview"}
```

This is synthetic input, not user data or a real provider response. Previews
return a planned URL, dated price metadata and `request_sent:false`. Unknown
operations and unexpected parameters are errors. The archive is version 0.1.1;
its unchanged MCP server handshake reports version 0.1.0. Current provider
headers, fields, prices and availability may differ from the dated catalog.

## Costs, verification and removal

The MIT client is free software; actual social-data execution needs a separate
provider account, API key and payment. Execution is disabled by default, but can
be deliberately enabled with a positive process budget and explicit price/version
confirmation. Local estimates and process budgets are not account billing caps.
An uncertain paid failure must not be automatically retried.

The workflow uses 18 real stdio assertions on source and installed entry points,
checks original source hashes and all eight installed dependency versions, then
removes the package. Repeated environments/transports are the same 18 checks,
not extra unique cases. GUI/model clients, hosted OAuth and live paid API requests
are not tested. A green own workflow is not upstream acceptance or publication.

```sh
pacman -R mingw-w64-ucrt-x86_64-socialmediascraper-mcp
```

Use the corresponding prefix for other actually tested environments. Separately
managed Node/npm and MSYS2 remain installed. Preserve failures and actual runner
warnings in any verification report.
