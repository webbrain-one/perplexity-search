

# Perplexity Search MCP

[![smithery badge](https://smithery.ai/badge/@arjunkmrm/perplexity-search)](https://smithery.ai/server/@arjunkmrm/perplexity-search)

A simple Model Context Protocol (MCP) server for Perplexity's web search with sonar or sonar-pro.

## Features

- Provides a `search` tool for AI assistants to perform web searches
- Uses Perplexity's chat completions API with the sonar/sonar-pro models

## Tool: search

The server provides a `search` tool with the following input parameters:

- `query` (required): The search query to perform
- `search_recency_filter` (optional): Filter search results by recency (options: month, week, day, hour). If not specified, no time filtering is applied.

## Configuration

- `perplexityApiKey` (required): Your Perplexity API key
- `model` (optional): Perplexity model to use (`sonar` or `sonar-pro`). Defaults to `sonar-pro`.
- `maxTokens` (optional): Maximum tokens for response. Defaults to `8192`.
- `temperature` (optional): Temperature for response generation. Defaults to `0.2`.

## Response Format

The response from the `search` tool includes:

- `content`: The search results content
- `citations`: Array of citations for the information

## License

MIT
