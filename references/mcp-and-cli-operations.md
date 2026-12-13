# MCP and CLI operations

## CLI scripts
The project package scripts are:
- `npm run trilha -- <id>`
- `npm run desafio -- <id> <nivel>`
- `npm run certificado -- <nome> <trilha>`
- `npm run mcp`
- `npm test`

The direct Node entry points are under `commands/`. The MCP server starts through `mcp/server.js` and uses `StdioServerTransport`.

## MCP tools
### trilha
Input: `idTrilha` string. Returns track name, description, and levels, or an error if the ID is not found.

### desafio
Inputs: `idTrilha` and `nivel` strings. Validates the track and level and returns a generic challenge prompt. The generated challenge is not a complete lesson or automated assessment.

### certificado
Inputs: `nomeUsuario` and `trilha` strings. Returns a formatted fictitious completion text. It does not validate attendance, learning, identity, or completion.

## Integration boundary
The skill does not itself start a local MCP process or connect to a user's environment. It may use a Geo-Explorer MCP tool only when the host agent exposes that tool and the connection is active. Otherwise, explain how the repository's documented CLI/MCP interface works and do not imply that an operation was executed.
