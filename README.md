# Testiny MCP Server
 
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Testiny_MCP-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=testiny&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.testiny.io%2Fapi%2Fv1%2Fmcp-server%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Testiny_MCP-24bfa5?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=testiny&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.testiny.io%2Fapi%2Fv1%2Fmcp-server%22%7D&quality=insiders)
 
The official [Model Context Protocol](https://modelcontextprotocol.io) server for **[Testiny](https://www.testiny.io)**, the test case management tool for QA and development teams.
 
It connects GitHub Copilot and other MCP-compatible AI assistants to your Testiny projects, so they can read and write test cases, create test runs, record results and report on testing progress, right from your editor or chat.
 
> **Note:** This repository documents the hosted Testiny MCP server. It does not contain server source code: the server is operated by Testiny and nothing needs to be installed or run locally.
 
| | |
|---|---|
| **Server URL** | `https://app.testiny.io/api/v1/mcp-server` |
| **Transport** | Streamable HTTP (remote) |
| **Authentication** | OAuth (browser sign-in) or API key |
| **MCP Registry name** | `io.testiny/testiny-mcp` |
| **Documentation** | [testiny.io/docs/mcp-server](https://www.testiny.io/docs/mcp-server/) |
 
---
 
## What you can do with it
 
- **Write test cases from requirements.** Turn a user story, spec or issue into structured test cases with steps and expected results, filed in the right folder.
- **Organize your test repository.** Create, rename and move folders and test cases.
- **Plan and run tests.** Create test runs for a sprint or release and add the relevant test cases.
- **Record results.** Mark tests as passed, failed, blocked or skipped, one at a time or in bulk, and add comments.
- **Report on progress.** Ask what failed in a run, who is assigned, and which areas are affected.
- **Generate automation code.** Use your Testiny test cases as the basis for Playwright, Cypress, Selenium or other automated tests.
 
Combine it with other MCP servers, such as GitHub, Jira or GitLab, to bring issues, pull requests and requirements into the same conversation.
 
## Requirements
 
- A Testiny account on a **paid or trial plan** with API access
- For OAuth sign-in: OAuth enabled in your Testiny organization settings. If your organization restricts redirect URLs, allow the redirect URLs your MCP client uses.
- An MCP client that supports remote (HTTP) servers, e.g. VS Code with GitHub Copilot, Visual Studio, JetBrains IDEs, Cursor, Claude or ChatGPT
 
## Setup
 
### VS Code with GitHub Copilot
 
**One click:** use the **Install in VS Code** button at the top of this page.
 
**Manually:** add the server to `.vscode/mcp.json` in your workspace, or to your user `mcp.json` (Command Palette → *MCP: Open User Configuration*):
 
```json
{
  "servers": {
    "testiny": {
      "type": "http",
      "url": "https://app.testiny.io/api/v1/mcp-server"
    }
  }
}
```
 
Start the server from `mcp.json` or the Extensions view. The first time, VS Code opens your browser so you can sign in to Testiny and approve access (OAuth). Then open Copilot Chat in **Agent** mode and the Testiny tools are available.
 
#### Using an API key instead of OAuth
 
If you prefer an API key (e.g. for a shared or automated setup), create one in Testiny under **Settings → API Keys** and pass it as a bearer token. Using an input variable keeps the key out of the file:
 
```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "testiny-api-key",
      "description": "Testiny API key",
      "password": true
    }
  ],
  "servers": {
    "testiny": {
      "type": "http",
      "url": "https://app.testiny.io/api/v1/mcp-server",
      "headers": {
        "Authorization": "Bearer ${input:testiny-api-key}"
      }
    }
  }
}
```
 
> An API key has the same permissions as the user who created it. We recommend a dedicated key with access limited to the projects the assistant needs.
 
### Other MCP clients
 
Any client that supports remote MCP servers can connect with the same URL.
 
**Cursor, Claude Desktop and other `mcpServers`-style configs:**
 
```json
{
  "mcpServers": {
    "testiny": {
      "url": "https://app.testiny.io/api/v1/mcp-server"
    }
  }
}
```
 
Add `"headers": { "Authorization": "Bearer <your-api-key>" }` to use an API key instead of OAuth.
 
**Claude Code:**
 
```bash
claude mcp add --transport http testiny https://app.testiny.io/api/v1/mcp-server
```
 
Then run `/mcp` and select `testiny` to sign in. To use an API key instead, append `--header "Authorization: Bearer <your-api-key>"`.
 
### Testiny Server (self-hosted)
 
If your organization runs Testiny Server, replace `app.testiny.io` with your own instance's address, for example:
 
```
https://testiny.example.com/api/v1/mcp-server
```
 
## Tools
 
| Area | Tool | What it does |
|---|---|---|
| **Browse** | `listProjects` | List the projects you have access to |
| | `listTestCaseFolders` | Browse the folder structure of a project |
| | `listTestCases` | List test cases, with keyword filter |
| | `listTestRuns` | List test runs, with keyword filter |
| **Test cases & folders** | `createFolder` | Create a test case folder |
| | `editFolder` | Rename or edit a folder |
| | `moveFolder` | Move a folder |
| | `createTestCase` | Create a test case (Steps, Text or BDD template) |
| | `editTestCase` | Update an existing test case |
| | `moveTestCases` | Move test cases to another folder |
| **Execution** | `createTestRun` | Create a test run |
| | `setTestResult` | Set a result: passed, failed, blocked or skipped |
| | `setTestResultBatch` | Set results for many test cases at once |
| | `getTestStatus` | Get results, step results, comments and assignee |
| | `addTestResultComment` | Add a comment to a test result |
 
All actions are performed with your Testiny permissions. Your MCP client may ask you to confirm tool calls that change data.
 
## Example prompts
 
- *"Create test cases for the password reset flow in the Web Application project."*
- *"Read the acceptance criteria in issue #142 and add matching test cases to the Checkout folder."*
- *"Create a regression test run for Sprint 24 with all authentication tests."*
- *"Mark all login tests in run 'Sprint 24 regression' as passed, except 'Login with expired password', which failed."*
- *"Show me all failed tests from test run 'Release v1.25.0' in project 'Demo' and summarize the affected areas."*
- *"Write Playwright tests for the test cases in the 'Shopping cart' folder."*
 
## Troubleshooting
 
- **Tools don't appear:** make sure the server is started in your client, and in VS Code that Copilot Chat is in *Agent* mode.
- **Sign-in fails or loops:** check that OAuth is enabled in your Testiny organization settings and that any redirect URL restrictions allow your client.
- **401 / unauthorized with an API key:** the header must be `Authorization: Bearer <key>`, and your plan must include API access.
- **Self-hosted:** confirm the URL points to your own instance, not `app.testiny.io`.
 
## Security
 
- The official server is registered as `io.testiny/testiny-mcp` and served from `app.testiny.io`. Only use that address (or your own Testiny Server instance).
- Prefer OAuth for personal use; it lets you revoke access at any time.
- Never commit API keys to a repository. Use input variables or your client's secret storage.
 
To report a security issue, contact [support@testiny.io](mailto:support@testiny.io).
 
## Support & links
 
- 📖 Documentation: [testiny.io/docs/mcp-server](https://www.testiny.io/docs/mcp-server/)
- 🌐 Website: [testiny.io](https://www.testiny.io)
- 💬 Community forum: [testiny.io/forum](https://www.testiny.io/forum/)
- ✉️ Support: [support@testiny.io](mailto:support@testiny.io)
 
---
 
Testiny is developed by [Mategra GmbH](https://www.testiny.io), Austria.
 
