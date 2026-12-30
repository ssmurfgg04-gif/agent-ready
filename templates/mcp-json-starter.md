<!--
templates/mcp-json-starter.md — annotated project MCP template.
Adapt the fenced JSON before copying it to .mcp.json in your project's root.
This example does not install or run any software.
-->

# .mcp.json starter

This example uses the real [MCP filesystem server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) for read-only access to a project's documentation directory.
Before enabling it, verify that the executable is already installed, the pinned version supports both options, and your client resolves the example path `./docs` to the intended documentation directory.

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "mcp-server-filesystem",
      "args": ["--read-only", "--confine-roots", "./docs"]
    }
  }
}
```

<!--
The example command and path are illustrative values. For <command>, use the
trusted, already-installed filesystem server executable; change the example
mcp-server-filesystem if it has a different location on your machine. For
<repo-docs-path>, replace ./docs with the absolute path to the project's docs
directory, or a project-relative path if your client resolves it from the
project root.
Do not give the server access to your home directory or entire disk.
-->

## Where it belongs

- Save the configured JSON as `.mcp.json` at the repository root for clients that support it.
- Keep only shared, repository-specific tools such as documentation or local test helpers in this file.
- Client support and configuration locations differ. This shape follows [Claude Code's project-scoped MCP configuration](https://code.claude.com/docs/en/mcp#project-scope); consult your client's own documentation before copying it elsewhere.

## What to keep out

- Never commit literal API keys, personal access tokens, passwords, or credentials.
- Use your client's supported private credential or environment-variable mechanism, and avoid committing machine-specific settings.
- Review the command, arguments, version, and permissions before approving a server; a project MCP definition can launch local software, and some non-interactive clients do not prompt for approval.

<!--
Keep the shared config reproducible and least-privilege. Do not silently
download executable packages at agent startup. Verify the server against its
own documentation and leave personal MCP servers in private client settings.
-->
