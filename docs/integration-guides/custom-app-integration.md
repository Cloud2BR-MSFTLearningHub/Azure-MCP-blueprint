# Custom Application Integration with the MCP Server

Use a Streamable HTTP MCP client to initialize a session, discover the server's
tools, and call only the tools your application is authorized to use. The
repository also includes legacy HTTP endpoints, which are not MCP client APIs.

!!! warning "Demo security limitations"
    `MCP_API_KEY` protects only `POST /mcp` in the checked-in server; legacy
    `POST /mcp/execute` does not enforce it. Terraform's Container App has
    external ingress and does not configure the key. Restrict access to all
    routes and implement and test authentication and authorization before
    connecting real data or exposing the server to untrusted networks. The
    sample does not implement OAuth or per-user data authorization.

## Try the included client

The [sample HTTP client](https://github.com/Cloud2BR-MSFTLearningHub/Azure-MCP-blueprint/tree/main/samples/mcp-http-client)
uses JSON-RPC `initialize`, `tools/list` and `tools/call` over `POST /mcp`.
With the sample server running in a controlled environment and the optional
key disabled:

```bash
cd samples/mcp-http-client
python -m pip install -r requirements.txt
python client.py --endpoint https://<YOUR_MCP_ENDPOINT> --list-tools
python client.py --endpoint https://<YOUR_MCP_ENDPOINT> --tool health_check
```

The included client does not configure the optional `x-api-key` header. If
enabled, use an appropriately configured client or extend the sample to send
the configured header securely. Do not put keys in source code or URLs.

For general-purpose clients, use a maintained [MCP SDK](https://modelcontextprotocol.io/docs/sdk)
and verify compatibility with the server's supported protocol versions
(`2025-03-26` and `2025-06-18`). The server responds to `POST /mcp`; it
returns HTTP 405 for `GET /mcp` and does not provide an SSE stream.
Availability of SDK features and protocol versions can change.

## Tool calls and safeguards

- Inspect the returned tool schema. For example, `search_documents` accepts
  `query`, `top`, and `filter`, not `search_text`.
- `cosmos_query_items` accepts a SQL query and optional `parameters`. Use
  parameterized queries and implement server-side authorization; never treat
  a user-supplied SQL filter as a security boundary.
- Handle HTTP errors, JSON-RPC errors, tool-level errors, timeouts, and
  cancellation explicitly. Retry only when the operation is safe to repeat.
- Use TLS, limit accessible tools, minimize logging of sensitive input and
  output, and apply least privilege to downstream service identities.
- The server's optional key uses `MCP_API_KEY_HEADER` (default `x-api-key`),
  not a bearer token. A Microsoft Entra token for Azure Resource Manager is
  not an MCP server credential. OAuth requires a separately implemented and
  validated authentication layer.

See the [deployment and configuration guide](../deployment-and-configuration.md)
and [agent samples](../agent-samples.md) for additional examples.
