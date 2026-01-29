# Model Context Protocol (MCP)
Frags supports MCP. Do we like it? We don't. Is it useful? Hell yeah.
Short summary for the ones living under a rock: MCP is a protocol that allows an LLM to use remote functions. To learn
and use them, a service needs to provide an MCP server Frags will connect to.
The enablement of MCP servers requires 2 steps:
1. Enabling and configuring the connection to the MCP server
2. Enabling specific MCP servers in each session

## CLI
Create or update the file `tools.json` and create the MCP section like this:
```json
{
  "mcpServers": {
    "lmx": {
      "url": "http://localhost:8081/sse",
      "headers": {
        "foo": "bar"
      },
      "disabled": true
    },
    "bigQuery": {
      "command": "toolbox.exe",
      "args": [
        "--prebuilt",
        "bigquery",
        "--stdio"
      ],
      "env": {
        "BIGQUERY_PROJECT": "testproject-436917",
        "GOOGLE_APPLICATION_CREDENTIALS": "bigQuery.json"
      },
      "disabled": true
    }
  }
}
```
In this example we're seeing two types of MCP servers: one is fully remote, the other one is a local application
offered by Google. The format is pretty standard and it's used by other tools like Claude.

Once this is done, the MCP servers are available for frags to use. The enablement of the server in the session is simple
and follows the same pattern you've seen in [[Functions and Collections|Functions_and_Collections]]:
```yaml
sessions:
  gh:
    prompt: 'list all pull requests'
    tools:
      - name: github-server
        type: mcp
```

Allowlisting and service discovery work the same as for [[Functions and Collections|Functions_and_Collections]].

## Go
MCP servers are a bit more complex than Collections.
First you need to create an `McpTool` that will manage the connection and invocation:
```go
mcpTool := frags.NewMcpTool(name, server)
err := mcpTool.Connect(ctx)
```
where `server` is an [MCP Server Config](https://github.com/theirish81/frags/blob/main/config.go#L51)
Next, you can have `mcpTool` provide the functions as in:
```go
functions := mcpTool.AsFunctions()
```
Once you have collected and merged all the functions you need, you can set them to the ai implementation as in:
```go
ai.SetFunctions(functions)
```
and in the runner, using the option `frags.WithExternalFunctions(functions)`
Session enablement works as described in the CLI section, as well as service discovery.