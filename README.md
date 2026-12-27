# Whimsical MCP Server

The official [Whimsical](https://whimsical.com) MCP server. Ask Claude, ChatGPT, Cursor or any MCP client for a flowchart, mind map, sequence diagram, wireframe or architecture diagram, and it builds an editable Whimsical board in your workspace. You get a real file your team can open, edit and comment on, not a static image. The server can also search, read, edit and comment on the boards and docs you already have.

- **Endpoint:** `https://mcp.whimsical.com/mcp` (hosted by Whimsical, Streamable HTTP, nothing to install)
- **Authentication:** OAuth 2.1 with PKCE. There's no API key to manage.
- **Plan:** every tool works on the free plan, which includes up to 50 board objects a month. Paid plans have no object limit.
- **Clients:** Claude, Claude Code, ChatGPT, Cursor, VS Code with GitHub Copilot, Grok, Codex, and any client that supports remote MCP servers.

**Diagram a codebase:** [Claude Code setup](#claude-code) · [Codex setup](#codex) · [Terraform to an editable architecture diagram](#diagram-a-codebase-in-claude-code-or-codex) · [Technical design doc](#technical-design-docs)

![Claude Code asked for a signup flowchart, and Claude drawing it on a Whimsical board, its cursor placing each step](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/demo.gif)

## Quick start

In Claude Code:

```bash
claude mcp add --transport http whimsical https://mcp.whimsical.com/mcp
```

In other clients that support remote MCP servers, add a server with this URL and sign in to Whimsical when prompted:

```
https://mcp.whimsical.com/mcp
```

Then try: *"Create a flowchart in Whimsical of our user signup flow."* Setup steps for each client are [below](#setup).

## Diagram a codebase in Claude Code or Codex

Your coding agent reads the repository. Whimsical MCP creates the editable shapes and connectors in your workspace. For example, compare Acme Shop's [Terraform](https://github.com/WhimsicalCode/skills/blob/main/docs/examples/architecture-diagram/acme-shop/infra/services.tf) with the [board Claude Code generated](https://whimsical.com/Qdz9P9mdKHpSZPRWMksiD3) using the [Architecture Diagram skill](https://github.com/WhimsicalCode/skills/blob/main/docs/architecture-diagram.md).

To try it with just MCP, open the [Acme Shop folder](https://github.com/WhimsicalCode/skills/tree/main/docs/examples/architecture-diagram/acme-shop) in a local clone of `WhimsicalCode/skills`. Connect [Claude Code](#claude-code) or [Codex](#codex) there and ask:

> Read infra/ and services/. Draw the production AWS architecture on a new Whimsical board. Show how POST /api/orders reaches the fulfilment worker through SQS. Label each ECS service with its desired task count and return the board URL.

### Update the diagram after a code change

In `infra/services.tf`, change `desired_count` from `2` to `4` only for `aws_ecs_service.worker`. Paste your own board URL with this follow-up:

> Compare the Terraform diff with this Whimsical board. Edit the worker label in place, keep its connectors and layout, then read back the board to confirm both counts.

The same board should now show four workers and three Orders API tasks. The agent updates it on request; there's no automatic Git sync.

### Technical design docs

> Write a technical design doc in Whimsical for scaling the workers from two to four. Link the updated board. Add a sequence diagram on a board nested in the doc, tracing one order from the API through SQS to invoice storage and email. Separate what the code shows from what we'd need to measure.

## What you can build

Each example below is a prompt you can try. The agent creates the file in your Whimsical workspace and replies with a link. Clients that support it also show a preview in the chat.

### Flowcharts

> Create a flowchart in Whimsical of a user login: login page, validate credentials, go to the dashboard if they're valid, show an error and retry if they're not.

You get an auto-laid-out flowchart with decision nodes, labeled connectors and a clean top-to-bottom layout. Ask for left-to-right and the agent re-runs the layout.

![Login flowchart created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/flowchart.png)

### Sequence diagrams

> Make a sequence diagram in Whimsical of the OAuth authorization code flow between the browser, our web app, the authorization server and our API.

The agent creates a sequence diagram with one lifeline per actor and the messages between them in order.

![OAuth sequence diagram created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/sequence-diagram.png)

### Architecture diagrams

> Create a technical diagram in Whimsical of our system: a React frontend calls an API gateway, which routes to auth, billing and notification services, each with its own database.

The agent lays out the components on a board with service boundaries and connectors showing how requests and data move between them.

![System architecture diagram created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/architecture-diagram.png)

### Mind maps

> Create a mind map in Whimsical to brainstorm features for a mobile app, with branches for onboarding, core features, monetization and growth.

You get a mind map with the central topic and its branches, laid out horizontally. Ask for a vertical layout to get a top-down tree.

![Mind map created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/mind-map.png)

### Wireframes

> Create a wireframe in Whimsical for a settings page with sidebar navigation, a profile section with an avatar and form fields, and a danger zone at the bottom.

The agent builds the screen from wireframe elements (containers, inputs, buttons, icons) with a flexbox layout, so follow-ups like "make the primary button full width" keep everything aligned.

![Settings page wireframe created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/wireframe.png)

### Sticky notes

> Create sticky notes in Whimsical for a retro on our last sprint, grouped into what went well, what didn't, and ideas to try next.

You get sticky notes on a board, grouped into the clusters you asked for and laid out automatically, ready for your team to add to and vote on.

![Sprint retro sticky notes created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/sticky-notes.png)

### Docs and tables

> Write up the technical spec for the new API as a Whimsical doc, with a table comparing the three options we discussed.

Docs support headings, lists, links, code blocks and tables. Tables can also go on a board.

![Technical spec doc created from a prompt](https://raw.githubusercontent.com/WhimsicalCode/mcp-server-guide/assets/doc.png)

### Work with what's already in your workspace

> Search my Whimsical workspace for anything about "API design" and summarize what you find.

> Add a rate limiting step to the API flow diagram, then leave a comment asking the team to review it.

The agent can search your workspace, read boards and docs (including a PNG snapshot of a board), edit existing diagrams, move files between folders, and read, write and resolve comment threads.

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Search the workspace by text, creation date or update date |
| `fetch` | Read a board, doc or folder by ID, or get a PNG snapshot of a board |
| `get_resources` | Browse workspace files and folders |
| `how_to` | Look up Whimsical syntax guides before creating flowcharts or wireframes (agents call this on their own) |
| `create_resource` | Create a board, doc or folder, including a board inside a doc |
| `add_board_content` | Add a flowchart, mind map, sequence diagram, sticky notes, table or wireframe to a board |
| `edit_board` | Update individual objects, such as a worker label, using IDs from `fetch` |
| `edit_flowchart` | Change the steps and connections in a flowchart |
| `layout_flowchart` | Re-run automatic layout on a flowchart |
| `edit_mindmap`, `edit_sequence_diagram`, `edit_wireframe` | Revise a mind map, sequence diagram or wireframe |
| `edit_doc` | Add or revise text in a technical design doc |
| `move_resource`, `delete_resource` | Move a file or folder, or send it to the trash |
| `get_comments`, `edit_comment` | Read and respond to review comments |

See the [tool reference](https://whimsical.com/learn/ai/mcp-tools) for details and more example prompts.

## Setup

### Claude

Whimsical works with Claude. Open the [Whimsical connector](https://claude.ai/directory/connectors/whimsical) in Claude, click **Connect** and sign in to Whimsical.

### Claude Code

```bash
claude mcp add --transport http whimsical https://mcp.whimsical.com/mcp
```

Run `/mcp` in Claude Code to sign in.

### Codex

```bash
codex mcp add whimsical --url https://mcp.whimsical.com/mcp
```

Sign in through the browser when prompted. If you need to restart sign-in, run `codex mcp login whimsical`. Start `codex` in your repository and try the [architecture diagram example](#diagram-a-codebase-in-claude-code-or-codex).

### ChatGPT

Use the [Whimsical app for ChatGPT](https://chatgpt.com/apps/whimsical/asdk_app_69c6561277188191a1beac515a4b2ea4):

1. In ChatGPT, open **Settings → Plugins**.
2. Search for Whimsical, or use the link above.
3. Click **Connect** and complete the authorization.

Then type `@Whimsical` in any chat. See the [ChatGPT guide](https://whimsical.com/learn/integrations/chatgpt) for more.

### Cursor

Install the [Whimsical plugin](https://cursor.directory/plugins/whimsical) from Cursor's plugin directory, or add the server by hand: open **Cursor → Settings → Cursor Settings → Tools & MCP**, add a new MCP server, and save this configuration:

```json
{
  "mcpServers": {
    "whimsical": {
      "url": "https://mcp.whimsical.com/mcp"
    }
  }
}
```

See [Cursor's MCP documentation](https://cursor.com/docs/mcp) for more.

### VS Code (GitHub Copilot)

1. Press `⌘ Shift P` (or `Ctrl Shift P`) and run `MCP: Add Server`.
2. Select `HTTP`.
3. Paste `https://mcp.whimsical.com/mcp` and press `Enter`.
4. When prompted for a server ID, enter `whimsical`.
5. Choose whether to add the server globally or only for the current workspace.

### Grok

1. Go to [grok.com/connectors](https://grok.com/connectors).
2. Click **New Connector**, then select **Custom**.
3. Enter `https://mcp.whimsical.com/mcp` and sign in to Whimsical.

See the [Grok guide](https://whimsical.com/learn/integrations/grok) for more.

### Other clients

Any client that supports remote MCP servers over Streamable HTTP can connect with this configuration:

```json
{
  "mcpServers": {
    "whimsical": {
      "url": "https://mcp.whimsical.com/mcp"
    }
  }
}
```

## Authentication

The server uses OAuth 2.1 with PKCE. The first time you connect, your client opens a browser window where you sign in to Whimsical and allow access to your workspace. The agent then works in Whimsical as you, with the access you allowed.

## Remote and desktop MCP

This repository covers the **remote** MCP server, which Whimsical hosts and recommends for most people. Whimsical also offers a **desktop** MCP server that runs inside the Whimsical desktop app and works on the file you have open. To set it up, [contact support](https://whimsical.com/learn/contact-us).

## FAQ

**Is this the official Whimsical MCP server?**
Yes. Whimsical builds, hosts and maintains it, and publishes it to the MCP Registry as `com.whimsical/mcp`. Community-built Whimsical MCP servers also exist; this is the one maintained by Whimsical.

**Do I need to install or run anything?**
No. The server runs at `https://mcp.whimsical.com/mcp`. You add the URL to your client and sign in.

**Do I need an API key?**
No. Sign-in uses OAuth, so there are no keys to create, store or rotate.

**Does it make images or editable diagrams?**
Editable diagrams. Everything the agent creates is a normal Whimsical file in your workspace that you and your team can open, change and comment on. The `fetch` tool can also return a PNG snapshot of a board.

**Can it read and update diagrams I already have?**
Yes. It can search your workspace, read boards and docs, edit them, re-run the layout and work with comments.

## Troubleshooting

- **Sign-in doesn't open or fails.** Run `/mcp` in Claude Code, or use your client's reconnect action, to sign in again. The browser redirects back to your client once you've signed in to Whimsical.
- **Tools don't appear after install.** Run `/reload-plugins` in Claude Code, or restart your editor in other clients.
- **`401` or "Missing Bearer token".** Your session has expired. Sign in again via `/mcp` or your client's reconnect action.
- **No Whimsical account.** Create one for free at <https://whimsical.com>. The server signs you in to your existing workspace.

## Links

- **Overview:** https://whimsical.com/mcp
- **Setup guide:** https://whimsical.com/learn/integrations/mcp
- **Tool reference:** https://whimsical.com/learn/ai/mcp-tools
- **Support:** help@whimsical.com
- **Privacy policy:** https://whimsical.com/terms/privacy
