# dietmcp-bench

Docker benchmark suite for [dietmcp](https://github.com/RuneweaverStudios/dietmcp). Verifies token reduction claims against real MCP servers in an isolated container.

## What It Tests

| Test | What | Pass Criteria |
|------|------|---------------|
| Schema size | Native JSON schema tokens vs skill summary tokens | >= 75% reduction |
| Response sizes | Raw vs summary/minified/csv across small/medium/large files | Large files >= 90% reduction |
| Output formats | summary, minified, csv all produce valid output | No errors |
| Cache performance | Cold (--refresh) vs warm discovery | Warm faster than cold |
| Error exit codes | Unknown server, unknown tool, bad JSON, MCP tool error | All exit non-zero |
| File redirect | --output-file writes to disk and returns pointer | File exists, pointer shown |

## Run

```bash
docker build -t dietmcp-bench .
docker run --rm dietmcp-bench
```

## Latest Results

```
Server: filesystem
Tools discovered: 14
Native JSON schema: 2,345 tokens
dietmcp skill summary: 438 tokens
Reduction: 81.3%

Large file (50KB): 99.6% reduction (auto-redirected)
Cache speedup: 4.9x (1.58s → 0.32s)
Error exit codes: ALL PASS
File redirect: PASS

ALL CHECKS PASSED
```

## How It Works

1. Installs `dietmcp` + `@modelcontextprotocol/server-filesystem` in a `python:3.12-slim` container
2. Creates test data (small/medium/large files, 500-file directory)
3. Runs each dietmcp command and measures token counts with `tiktoken` (cl100k_base)
4. Compares native JSON schema tokens vs skill summary tokens
5. Verifies all output formats, caching, error handling, and file redirect

## Requirements

- Docker
- That's it. Everything runs inside the container.

## License

MIT
