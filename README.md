# LingoStories MCP server

Short graded stories and grammar lessons for learning 12 languages, levels A1 to B1.

LingoStories (https://www.lingostories.app) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://www.lingostories.app/mcp` (Streamable HTTP)

## Tools

- `find_story`: Find a short graded story to learn a language
- `grammar_lesson`: Find a grammar lesson for a language

Every answer is a short summary with a link to the full page on LingoStories.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://www.lingostories.app/mcp`.
- **Claude Code:** `claude mcp add --transport http lingostories https://www.lingostories.app/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://www.lingostories.app/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/lingostories`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "lingostories": { "url": "https://www.lingostories.app/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "lingostories": { "type": "http", "url": "https://www.lingostories.app/mcp" } } }
  ```
- **Any other MCP client:** use `https://www.lingostories.app/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `app.lingostories/lingostories`.

## Privacy

The server is read only and keeps no conversation data. See https://www.lingostories.app/privacy.

## Support

https://www.lingostories.app/contact
