<p align="center">
  <img src="docs/assets/banner.svg" alt="oseon-mcp" width="100%">
</p>

<h1 align="center">oseon-mcp</h1>

Ask an AI assistant which orders are late, which nestings are planned or where the remainder sheets are, and let it look that up in Oseon. An educational example of putting MCP on top of an existing REST API. It starts read-only; write access can change manufacturing data.

| Repository | Responsibility |
|---|---|
| oseon-mcp · you are here | MCP server that works from a locally supplied Oseon API file |
| [🔌 Official MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Server and client protocol implementation |
| [🏭 eryxon-flow](https://github.com/SheetMetalConnect/eryxon-flow) | Open MES example with its own MCP server |

## How it works

```mermaid
flowchart LR
    F[Local API file] --> R[Operation registry]
    H[MCP host] --> S[Stdio server]
    S --> R
    S --> V[Validation and write gate]
    V --> A[Configured Oseon API]
    A --> S
    S --> H
```

## Use

| Guide | Contents |
|---|---|
| [Install and configure](docs/setup.md) | Install and configure |
| [Implementation](ARCHITECTURE.md) and [changelog](CHANGELOG.md) | Components and changelogs |
| [Testing and contribution](CONTRIBUTING.md) | Reproducible checks |
| [Use the tools](docs/usage.md) and [recover](docs/setup.md#safety-and-recovery) | Operate and recover |

```sh
uv sync --locked
```

## Disclaimer

Shared as an open-source contribution under the [MIT licence](LICENSE), as is and without warranty of any kind. Things can change without notice. TRUMPF, Oseon and other product names are trademarks of their respective owners; naming them implies no affiliation or endorsement. Everything here is generic and contains no customer-specific information.

For customer-specific requests, contact [Sheet Metal Connect](https://sheetmetalconnect.com/contact).
