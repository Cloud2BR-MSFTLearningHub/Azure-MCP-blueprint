# Connect an MCP Server to Microsoft Copilot Studio

Copilot Studio can discover and call tools exposed by a trusted remote MCP
server. Use synthetic data for this blueprint and validate the integration in
a non-production environment.

!!! warning "Secure the complete server first"
    The sample server checks its optional `MCP_API_KEY` only on `POST /mcp`.
    Its legacy `POST /mcp/execute` endpoint can execute tools without that
    check. The Container Apps Terraform configuration enables external ingress
    and does not configure this key. Do not expose this sample to untrusted
    networks or connect sensitive data without independently securing **all**
    routes, enforcing authorization and testing the resulting deployment.
    A shared key alone does not provide per-user data authorization.

## Prerequisites

- A Copilot Studio environment, license and permissions to create an agent and
  connections; applicable Power Platform data policies must allow the connector.
- A trusted MCP server reachable by Copilot Studio using Streamable HTTP.
- An authentication method that the server actually implements and an approved
  network design. Availability and connection requirements can vary.

## Add the server

Follow Microsoft's [Connect an existing MCP server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
guide for the current onboarding wizard and connector options:

1. In the agent, select **Tools**, **Add a tool**, **New tool**, and
   **Model Context Protocol**.
2. Provide the server name, description and URL ending in `/mcp`.
3. Configure the server's authentication and create the connection. The wizard
   supports none, API key and OAuth 2.0; this sample's `POST /mcp` implements
   only an optional shared key header (default `x-api-key`), not OAuth.
   Choosing OAuth in the wizard does not add OAuth support to the server.
4. Review the exposed tools and their input schemas, configure the agent's
   instructions and appropriate approvals, then test discovery and tool calls
   with synthetic, non-sensitive data.
5. Publish only after validating identity, authorization, error handling,
   auditing, data governance and the intended channels.

The sample's `search_documents` tool takes `query`, optional `top`, and
optional `filter`; tool availability depends on the configured services.
Avoid building SQL or filters by interpolating user input. Parameterization
helps prevent injection but does not replace server-side authorization.

## Deployment and governance

An agent connection is not a substitute for application-level access controls.
Use least privilege for both the calling user and downstream resources, limit
tool access, protect credentials, and review tool output before consequential
actions. The sample does not implement row-level authorization or payment or
appointment workflows. Do not place Direct Line secrets in browser code.

See Microsoft's [Copilot Studio security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
guidance and [channel publication documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels).
