# Microsoft Foundry Integration with an MCP Server

This guide describes a current integration path for connecting a Microsoft
Foundry agent to a remote Model Context Protocol (MCP) server. Earlier versions
of this page used classic agent APIs and illustrative function definitions that
did not establish an MCP connection.

> **Classic agent retirement:** Foundry agents (classic) retire on March 31,
> 2027. Migrate existing workloads using the
> [Foundry Agent Service migration guide](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate).
> Tool availability differs between the classic and current services.

> **Sample security limitation:** Terraform enables external Container App
> ingress and does not configure `MCP_API_KEY`. The server's optional key
> protects `POST /mcp` but not the legacy tool-execution endpoint. Secure all
> routes and implement authorization before using real data or exposing the
> sample to untrusted networks; the sample does not itself implement OAuth.

## Architecture Pattern

```text
User -> Foundry agent -> remote MCP tool -> trusted MCP server -> authorized service
```

An agent uses the MCP tool to discover and call server-provided tools.
Multiple specialized agents or a router are optional application design
choices; adding a function definition or mentioning an endpoint in an
instruction does not itself implement an MCP client or agent handoff.

## Prerequisites

- An Azure subscription and Microsoft Foundry project.
- A deployed, supported model and the required project permissions.
- A trusted remote MCP server, an accessible endpoint, and the server's
  authentication and authorization requirements.
- A supported SDK or the Foundry portal. Networking requirements differ for
  public and private MCP endpoints.

See the [Foundry MCP tool guide](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol)
for current roles, supported SDKs, networking, authentication, and limitations.

## Quick Start

1. Follow the [Foundry agent quickstart](https://learn.microsoft.com/en-us/azure/foundry/quickstarts/get-started-code)
   to prepare a project and agent.
2. Follow the [MCP tool guide](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol)
   to configure the remote server and an appropriate project connection when
   authentication is required.
3. Configure tool-call approvals and permitted tools for the risk of the
   actions. Confirm the agent can discover and invoke only intended tools.
4. Test with non-sensitive data; inspect tool calls and responses, handle errors,
   and evaluate results before enabling consequential actions.
5. Remove test resources when no longer needed.

Use the maintained Microsoft examples for the exact current SDK signatures.
The older `create_agent`/threads-and-runs patterns require migration; do not
assume an old sample works with the current API.

## Industry-Specific Multi-Agent Setups

For healthcare, finance, or retail, start with a narrow read-only use case.
Identify the data owner, applicable regulatory requirements, approved data
locations, and the human approval process. Add domain-specific agents only
after defining their responsibilities, access boundaries, and evaluation
criteria. The architecture is a design pattern, not a compliance guarantee.

## Model Router Pattern

A router can select among specialized agents, but model selection, routing,
handoffs, and access control must be implemented and tested explicitly. Review
the [Foundry Agent Service overview](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)
and current [migration guide](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate)
for supported orchestration options.

## Deployment to Azure

Deploy the agent and MCP server using supported project and networking
configurations. For private endpoints, follow the private MCP networking
requirements in the [MCP tool guide](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol).
Configure the connection identity and grant only the target-resource permissions
needed. Avoid putting tokens, keys, or patient/customer data in source code.

## Best Practices

- Treat MCP servers and their tool output as untrusted unless vetted.
- Apply least privilege, tool approvals, and network restrictions; audit actions.
- Separate test and production environments and protect sensitive data.
- Evaluate agent output and failure handling; do not assume generated answers
  or autonomous actions are correct.
- Verify model, region, licensing, tool, and SDK availability before deployment.

## Complete Example

Microsoft maintains end-to-end examples in the
[Foundry MCP tool guide](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol).
Adapt the sample to your server, identity, network, and approval requirements;
validate it in a non-production environment first.

