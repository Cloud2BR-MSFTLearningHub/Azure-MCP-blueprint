# MCP Blueprint (Azure) <br/> Deployment & Configuration Best Practices - Overview

> This blueprint supports running the MCP server in multiple ways.

!!! warning "Not a production security boundary"
    The Container App uses external ingress, and Terraform does not set
    `MCP_API_KEY`. The optional key is checked only on `POST /mcp`; legacy
    `POST /mcp/execute` can execute tools without it. Independently secure
    every route, enforce user and data authorization, and test the deployment
    before connecting sensitive data. This sample does not implement OAuth.

<details markdown="1">
<summary><strong>Table of contents</strong></summary>

- [What this repo deploys](#what-this-repo-deploys)
- [Standard configuration contract (env vars)](#standard-configuration-contract-env-vars)
- [Secrets best practices](#secrets-best-practices)
- [Observability best practices](#observability-best-practices)
- [Deployment options](#deployment-options)
- [Data modeling & Cosmos DB best practices (when using Cosmos)](#data-modeling-cosmos-db-best-practices-when-using-cosmos)
- [Validation](#validation)
- [Common pitfalls (and how this blueprint avoids them)](#common-pitfalls-and-how-this-blueprint-avoids-them)

</details>

## What this repo deploys

- **MCP Server**: [src/mcp-server/main.py](https://github.com/Cloud2BR-MSFTLearningHub/Azure-MCP-blueprint/blob/main/src/mcp-server/main.py) (FastAPI + HTTP transport)
- **Industry templates**: [industry-templates/](https://github.com/Cloud2BR-MSFTLearningHub/Azure-MCP-blueprint/tree/main/industry-templates) (Cosmos DB + Search index names/schemas)
- **Provisioning (recommended)**: [terraform-infrastructure/](terraform.md) (Azure resources + Key Vault + optional “zero-touch” Container Apps deploy)
- **Optional scripts**: [scripts/](https://github.com/Cloud2BR-MSFTLearningHub/Azure-MCP-blueprint/tree/main/scripts) (deploy/validate/sample data)

## Standard configuration contract (env vars)

<details markdown="1">
<summary><strong>Required (any deployment)</strong></summary>

- `PORT`
  - Container Apps / App Service: typically `8000`
  - Functions: typically `80` (fronted by Functions runtime)

</details>

<details markdown="1">
<summary><strong>Data + Search (when enabled)</strong></summary>

- `COSMOS_ENDPOINT`
- `COSMOS_KEY` *(optional)*
  - If set, the server uses **key-based** auth.
  - If not set, the server uses **Managed Identity / DefaultAzureCredential**.
- `COSMOS_DATABASE`
- `COSMOS_CONTAINER`

- `SEARCH_ENDPOINT`
- `SEARCH_ADMIN_KEY` *(optional)*
  - If set, the server uses **admin key** via `AzureKeyCredential`.
  - If not set, the server uses **Managed Identity / DefaultAzureCredential**.
- `SEARCH_INDEX_NAME`

</details>

<details markdown="1">
<summary><strong>Microsoft Foundry (Azure AI Foundry) (when enabled)</strong></summary>

> This repo treats **Foundry** (Azure AI Foundry) as the **model endpoint**.
> The runtime uses an **OpenAI-compatible API surface**, so configuration uses `OPENAI_*` env vars, with `FOUNDRY_*` supported as aliases.
> Learn more: <https://learn.microsoft.com/azure/foundry/what-is-foundry>

- `OPENAI_ENDPOINT` *(preferred)* or `FOUNDRY_ENDPOINT` *(alias)*
- `OPENAI_API_KEY` *(optional)* or `FOUNDRY_API_KEY` *(alias)*
  - If set and not equal to `managed_identity`, the server uses **key-based** auth.
  - Otherwise, the server uses **Managed Identity / DefaultAzureCredential** (AAD token provider).

</details>

<details markdown="1">
<summary><strong>Common</strong></summary>

- `AZURE_KEY_VAULT_URI` (recommended in Azure)
- `APPLICATIONINSIGHTS_CONNECTION_STRING` (recommended)
- `SELECTED_INDUSTRY` (used to keep infra + data consistent)

- `MCP_API_KEY` *(optional)*
  - If set, requests to `POST /mcp` must include this value in the header specified by `MCP_API_KEY_HEADER`.
- `MCP_API_KEY_HEADER` *(optional, default: `x-api-key`)*
- `MCP_ALLOWED_ORIGINS` *(optional)*
  - Comma-separated allowlist for the `Origin` header (DNS rebinding protection). If unset and an `Origin` header is present, the request is rejected.

</details>

## Secrets best practices

- Use **Azure Key Vault** for secrets (`COSMOS_KEY`, `SEARCH_ADMIN_KEY`, `OPENAI_API_KEY`).
- Prefer **Managed Identity** to access Key Vault (no secrets in repo).
- Keep “non-secret config” (e.g., `COSMOS_DATABASE`, `SEARCH_INDEX_NAME`) as plain app settings.

## Observability best practices

- Emit structured logs and avoid logging request bodies that may contain PII.
- In production, enable:
  - Application Insights (`APPLICATIONINSIGHTS_CONNECTION_STRING`)
  - Log Analytics (Container Apps environment)

## Deployment options

<details markdown="1">
<summary><strong>Option A (recommended): Terraform + Azure Container Apps (zero-touch)</strong></summary>

> Terraform can build the container image and configure the Container App when
> automated deployment and the container registry are enabled. This does not
> establish that the overall integration is production-ready.

1. Configure [terraform-infrastructure/terraform.tfvars](https://github.com/Cloud2BR-MSFTLearningHub/Azure-MCP-blueprint/blob/main/terraform-infrastructure/terraform.tfvars)
   - `selected_industry`
   - `mcp_deployment_type = "container-app"`
2. Deploy:
   - `az login`
   - `cd terraform-infrastructure`
   - `terraform init`
   - `terraform plan`
   - `terraform apply`

!!! note
  - The container image is built in Azure using **ACR Tasks** (`az acr build`).
  - The Container App is configured with Key Vault-backed secrets.
  - The build and refresh `local-exec` provisioners use Windows PowerShell.
    If the registry is disabled, Terraform selects a hello-world image rather
    than this MCP server.

</details>

<details markdown="1">
<summary><strong>Option B: Terraform provisions infra, then deploy code separately (Functions)</strong></summary>

> Terraform can provision the Function App + Key Vault + dependent services, but code deployment is best done via CI/CD (or your preferred release process).

> The checked-in `src/api/function_app.py` exposes industry metadata routes,
> not the MCP server's `/mcp` endpoint. Publishing that Function App does not
> deploy the MCP server; an appropriate Functions implementation is needed.

- Set `mcp_deployment_type = "function"` in `terraform.tfvars`.
- Deploy code using one of:
  - GitHub Actions / Azure DevOps (recommended)
  - Manual publish (requires Azure Functions Core Tools): `func azure functionapp publish <name> --python`

</details>

<details markdown="1">
<summary><strong>Option C: Terraform provisions infra, then deploy code separately (App Service)</strong></summary>

- Set `mcp_deployment_type = "app-service"` in `terraform.tfvars`.
- Deploy code using CI/CD or your chosen packaging method.

</details>

## Data modeling & Cosmos DB best practices (when using Cosmos)

- Choose partition keys that match your access patterns (high-cardinality; avoid hotspots).
- Model to minimize cross-partition queries.
- Keep items under the 2 MB item limit.
- Capture Cosmos SDK diagnostics for latency spikes and unexpected status codes.
- Handle `429` with backoff/retry.

## Validation

- Health endpoint: `GET /health`
- MCP Streamable (recommended for Copilot Studio):
  - `POST /mcp` (JSON-RPC: `initialize`, `tools/list`, `tools/call`, ...)
- Legacy HTTP endpoints (kept for backward compatibility):
  - `GET /mcp/tools`
  - `GET /mcp/resources`
  - `GET /mcp/prompts`
  - `POST /mcp/execute`

!!! tip
    You can also run the built-in validator: [scripts/validate-mcp.py](https://github.com/Cloud2BR-MSFTLearningHub/Azure-MCP-blueprint/blob/main/scripts/validate-mcp.py)

## Common pitfalls (and how this blueprint avoids them)

- **Hard-coded Cosmos/Search names** → Terraform + server now read these from the selected industry template and env vars.
- **Key vs Managed Identity mismatch** → server supports both, based on presence of key env vars.
- **Functions/App Service require additional work** → Terraform provisions
  infrastructure only for those options; validate the application packaging
  and deployment separately. The included Functions code is not an MCP server.
