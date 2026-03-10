---
name: kql
description: "Composable KQL tools for Azure Data Explorer. MCP tools for running .kmain files (with #load directive support), previewing merged KQL, opening queries in ADX web UI, and converting CSV to KQL datatable snippets."
license: MIT
compatibility: "Requires .NET 10+ SDK. Kusto CLI is auto-downloaded on first use. Works best alongside the Azure MCP server for ad-hoc kusto_query / kusto_sample."
metadata:
  author: DevDiv
  version: "0.1.0"
---

# KQL Composable Query Tools

## Setup

### MCP Server Configuration

This skill includes a `.mcp.json` file in its directory that defines both required MCP servers. If your editor supports skill-level MCP config, the servers will be registered automatically.

Otherwise, add both MCP servers to your repo's `.vscode/mcp.json` manually:

1. **kql** — provides `.kmain` tools (`kmain_run`, `kmain_generate`, `kmain_open_adx`, `csv_to_ksnip`)
2. **azure-mcp** — provides ad-hoc Kusto tools (`kusto_query`, `kusto_sample`, `kusto_table_schema`, etc.)

```jsonc
{
  "servers": {
    "kql": {
      "type": "stdio",
      "command": "dnx",
      "args": [
        "DevDiv.KqlMcp",
        "--yes",
        "--prerelease",
        "--source",
        "https://devdiv.pkgs.visualstudio.com/Engineering/_packaging/DevDivKustoMCP/nuget/v3/index.json",
        "--",
        "mcp"
      ]
    },
    "azure-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@azure/mcp@latest",
        "server",
        "start"
      ]
    }
  }
}
```

Both servers start automatically when Copilot needs them — no manual install required.

### CLI Installation (Optional)

Install the `kc` CLI tool globally for terminal access:

```powershell
dotnet tool install DevDiv.KqlMcp --global --prerelease --source https://devdiv.pkgs.visualstudio.com/Engineering/_packaging/DevDivKustoMCP/nuget/v3/index.json
```

This provides the `kc` command for running queries, generating KQL, and opening ADX from any terminal:

```powershell
kc help
kc run query.kmain -scripted
kc generate-kql query.kmain
kc adx query.kmain
kc csv-to-ksnip data.csv output.ksnip my_data
```

To update: `dotnet tool update DevDiv.KqlMcp --global --prerelease --source https://devdiv.pkgs.visualstudio.com/Engineering/_packaging/DevDivKustoMCP/nuget/v3/index.json`

> The MCP server (used by Copilot) is started automatically via `dnx` and does not require a global install.

## MCP Tools

This skill provides four MCP tools via the `kql` MCP server:

| Tool | Description |
|------|-------------|
| `kmain_generate` | Parse a `.kmain` file, resolve all `#load` directives, output merged KQL |
| `kmain_run` | Execute a `.kmain` query against a Kusto cluster and return results |
| `kmain_open_adx` | Open a merged `.kmain` query in Azure Data Explorer web UI for visualization |
| `csv_to_ksnip` | Convert a CSV file to a KQL datatable `.ksnip` file |

### When to Use Each Tool

| Use Case | Tool |
|----------|------|
| Run a `.kmain` query and get results | `kmain_run` |
| Preview merged KQL without executing | `kmain_generate` |
| Visualize data as charts/graphs | `kmain_open_adx` |
| Export query results to CSV | `kmain_run` with `csvOutputPath` |
| Convert CSV data to a reusable KQL snippet | `csv_to_ksnip` |

For **ad-hoc queries** (not `.kmain` files), use the Azure MCP tools (`kusto_query`, `kusto_sample`, `kusto_table_schema`) if available.

### Connection String Priority

For `kmain_run`, the connection string is resolved in order:

1. Explicit `connectionString` parameter
2. `#connection` directive in the `.kmain` file
3. Default: `https://1es.kusto.windows.net/AzureDevops;Fed=true`

## Composable KQL Files

Three file types for composable queries:

| Extension | Description |
|-----------|-------------|
| `.kql` | Standard KQL file |
| `.ksnip` | KQL snippet — a reusable fragment |
| `.kmain` | Enhanced KQL file with `#load` and `#connection` directive support |

### The #load Directive

In `.kmain` files, use `#load` to include snippet files:

```kql
// my-query.kmain
#load "common/devdiv-filters.ksnip"
#load "common/pr-fields.ksnip"

Build
| where OrganizationName == devdiv_org  // defined in devdiv-filters.ksnip
| extend PrId = get_pr_id(Data)         // function from pr-fields.ksnip
| take 10
```

### The #connection Directive

In `.kmain` files, use `#connection` to specify the default Kusto connection string:

```kql
// my-query.kmain
#connection "https://1es.kusto.windows.net/AzureDevops;Fed=true"
#load "common/devdiv-filters.ksnip"

Build
| where OrganizationName == devdiv_org
| take 10
```

### Ksnip Contract Convention

Every `.ksnip` file **must** begin with a header comment block documenting its contract:

```kql
// Short description of what this ksnip does
//
// Required variables (define before #load):
//   - variable_name: type - description
//   - table_name: table - from source-ksnip.ksnip (Column1, Column2, ...)
//
// Produces:
//   - result_table: Column1, Column2, Column3
```

**Rules:**
- `type` is one of: `string`, `int`, `long`, `timespan`, `datetime`, `table`
- For `table` requirements, include the source ksnip and expected columns
- Constants ksnips that only define `let` bindings just need a description comment

### Visualizing Query Results

For charts and graphs, use `kmain_open_adx` to open the query in Azure Data Explorer web UI. Include `| render timechart` (or `barchart`, `piechart`, etc.) at the end of the `.kmain` file so it renders automatically.

## AzureDevops Database Reference

### Common Clusters

| Cluster | Connection String |
|---------|-------------------|
| 1ES AzureDevops | `https://1es.kusto.windows.net/AzureDevops;Fed=true` |

### Well-Known IDs

| Entity | Name | ID |
|--------|------|-----|
| Organization | DevDiv | `devdiv` |
| Project | DevDiv | `0bdbc590-a062-4c3f-b0f6-9383f67865ee` |
| Repository | VS | `a290117c-5a8a-40f7-bc2c-f14dbe3acf6d` |

### Well-Known Build Definitions

| Definition Name | Definition ID | Description |
|-----------------|---------------|-------------|
| DD-CB-PR | `10310` | DevDiv CloudBuild PR validation pipeline |
| Required Tests | `14458` | DevDiv Required Tests PR check |
| Optional Tests | `14456` | DevDiv Optional Tests PR check |
| Experimental Tests | `14451` | DevDiv Experimental Tests PR check |

### Build Table Key Columns

- `BuildId` (long), `OrganizationName` (string), `ProjectName` (string)
- `DefinitionName` (string), `DefinitionId` (long)
- `Result` (string): succeeded, failed, canceled
- `Status` (string): completed, inProgress
- `Reason` (string): manual, pullRequest, schedule
- `SourceBranch` (string), `QueueTime`/`StartTime`/`FinishTime` (datetime)
- `Data`, `Parameters`, `Tags` — JSON columns, parse with `parse_json()`

**Extracting PR info from PR builds:**

```kql
Build
| where Reason == 'pullRequest'
| extend params = parse_json(Parameters)
| project BuildId,
    PullRequestId = tostring(params['system.pullRequest.pullRequestId']),
    SourceBranch = tostring(params['system.pullRequest.sourceBranch']),
    TargetBranch = tostring(params['system.pullRequest.targetBranch'])
```

### PullRequest Table Key Columns

- `PullRequestId` (int), `OrganizationName` (string), `RepositoryName` (string)
- `Title` (string), `Status` (string): active, completed, abandoned
- `SourceRefName`/`TargetRefName` (string), `CreatedByDisplayName` (string)
- `CreationDate`/`ClosedDate` (datetime), `Data` (JSON)

### CSV to Ksnip

Use `csv_to_ksnip` to convert CSV files to KQL datatable snippets. Supported types: `string`, `int`, `long`, `real`, `datetime`, `bool`, `guid`, `timespan`. Types are auto-detected but can be overridden via the `typeOverrides` parameter.
