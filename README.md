# Mélange Yarns patterns for MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-rasat-io-melange-patterns-mcp-d079d470/badge.svg)](https://www.tensorblock.co/mcp/servers/github-rasat-io-melange-patterns-mcp-d079d470)

Search [Mélange Yarns](https://melangeyarns.com/) knitting and crochet patterns from an MCP client. You can filter by the yarn you have, then read the instructions for a specific size. Browse the same [free pattern library](https://patterns.melangeyarns.com/) on the web.

## Connect

Add a remote MCP server with the URL `https://patterns.melangeyarns.com/mcp`. Choose Streamable HTTP. The server is read-only and accepts requests without an account or API key.

In VS Code, use this configuration in `.vscode/mcp.json`. If the file already has a `servers` object, add only the `melange-patterns` entry to it.

```json
{
  "servers": {
    "melange-patterns": {
      "type": "http",
      "url": "https://patterns.melangeyarns.com/mcp"
    }
  }
}
```

## Try it

> I have 200 grams of yarn. Find an easy knitting pattern and tell me how much yarn I need for my size.

1. Call `search_patterns` with the following arguments.

   ```json
   { "craft": "knit", "level": "easy", "max_grams": 200, "limit": 3, "language": "en" }
   ```

2. Pick a result and pass its `id` as a string in `pattern` to `get_pattern`. Set `part` to `"overview"` to check sizes, gauge, yarn and tools. The weight filter uses the smallest size, so check the amount for the size you want.
3. Call `get_pattern` again with the same `pattern`, the size label from `materials[].size.value` and `part` set to `"steps"`.

For example, this request returns the steps for the [Little sushi counter](https://patterns.melangeyarns.com/little-sushi-counter) set.

```json
{ "pattern": "5516", "part": "steps", "size": "Set of 8", "language": "en" }
```

For crochet, use `"craft": "crochet"`. Both tools support English (`en`), German (`de`), Spanish (`es`), French (`fr`), Italian (`it`), Dutch (`nl`) and Polish (`pl`).

This repository contains connection examples and registry metadata for the hosted service. The pattern library and server run on Mélange Yarns infrastructure.
