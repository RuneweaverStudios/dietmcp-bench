# dietmcp-bench

Dockerized benchmark suite validating token-reduction and behavior claims for dietmcp.

## Problem
Tool schemas and verbose outputs can bloat prompt context.

## Method
Compare native payloads versus compressed/summary representations in repeatable containerized runs.

## Reproducibility
```bash
docker build -t dietmcp-bench .
docker run --rm dietmcp-bench
```

## Limits
Use your own MCP/tool mix for production-significant conclusions.
