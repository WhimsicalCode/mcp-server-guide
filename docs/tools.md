# Whimsical MCP server: tool reference

This page documents every tool the remote Whimsical MCP server lists, with what it reads or changes, the
permissions it needs, its side effects and its errors. Each tool is classified as **Read** (changes nothing),
**Write** (creates, changes or deletes content in the connected workspace) or **Sensitive write** (reaches other
people, sends data outside the workspace, or can make a file visible to people who couldn't see it before).

## Setup

- **Endpoint:** `https://mcp.whimsical.com/mcp`, Streamable HTTP. Replies are JSON; the server doesn't stream.
- **Authentication:** OAuth 2.1 with PKCE. Discovery is at `https://mcp.whimsical.com/.well-known/oauth-protected-resource`
  (RFC 9728), which points to the authorization server metadata (RFC 8414). Clients can register dynamically or use a
  client ID metadata document. A request without a valid token gets `401` with a `WWW-Authenticate` challenge.
- **Account:** any Whimsical account, free or paid. The user signs in to Whimsical, picks one workspace and allows
  access on the consent page. Workspace guests can't connect, and a workspace admin can turn OAuth integrations off.
- **One workspace per connection.** The token is bound to the workspace the user picked, so tools take no
  `workspace_id`. To work in another workspace, connect again.
- **Revoking access:** the user disconnects the integration in Whimsical under Settings → Integrations, and a
  workspace admin can remove it for every member. Clients can also call the revocation endpoint named in the
  authorization server metadata.

### Scopes

| Scope       | Grants                                                                                                    |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| `profile`   | The user's name and the workspace's members                                                               |
| `mcp:read`  | Every Read tool: search, read and list files in the connected workspace that the user can open            |
| `mcp:write` | Every Write and Sensitive write tool                                                                      |
| `mcp:panel` | Signing a host's side panel in to the Whimsical app. Granted only to hosts that show Whimsical in a panel |

A token without `mcp:write` can call every Read tool. A call to any other tool gets HTTP `403` with
`WWW-Authenticate: Bearer error="insufficient_scope", scope="mcp:write"`, and changes nothing.

### Roles and file permissions

Tools act as the signed-in user, with that user's permissions. Read tools return only files the user can open in
the app. Write tools also need the **editor** or **admin** role in the workspace; viewers can only read. Locked
objects and files, and anything in the trash, can't be edited.

## Tools

| Tool                    | Classification  | Summary                                                                                           |
| ----------------------- | --------------- | ------------------------------------------------------------------------------------------------- |
| `search`                | Read            | Find files by title, content, or creation or update date                                          |
| `fetch`                 | Read            | Read a board, doc, folder, card or attachment by URL or ID                                        |
| `get_resources`         | Read            | List the workspace's sections, channels, folders and files                                        |
| `get_backlinks`         | Read            | List files, comments and outside sources that link to a file                                      |
| `get_comments`          | Read            | Read comment threads on a board, doc, object or block                                             |
| `get_history`           | Read            | Read a board's or doc's edit history                                                              |
| `get_user_view`         | Read            | Read which file the user has open in Whimsical and what is selected                               |
| `how_to`                | Read            | Look up Whimsical syntax, icons and colors                                                        |
| `create_resource`       | Write           | Create an empty board, doc, folder or multipage file                                              |
| `add_board_content`     | Write           | Add a laid-out flowchart, mind map, sequence diagram, sticky notes, table or wireframe to a board |
| `edit_board`            | Write           | Add, change or delete individual objects on a board                                               |
| `edit_doc`              | Write           | Write or change a doc's blocks                                                                    |
| `edit_mindmap`          | Write           | Edit a mind map's nodes in place                                                                  |
| `edit_sequence_diagram` | Write           | Edit a sequence diagram's participants and messages in place                                      |
| `edit_flowchart`        | Write           | Edit a flowchart's nodes and edges and lay it out again                                           |
| `edit_wireframe`        | Write           | Edit or reflow a wireframe                                                                        |
| `layout_flowchart`      | Write           | Lay out a flowchart's shapes again and reroute its connectors                                     |
| `arrange_objects`       | Write           | Arrange existing board objects in rows, columns or a grid                                         |
| `update_resource`       | Write           | Rename a file or change its icon                                                                  |
| `delete_resource`       | Write           | Move a file or folder to the trash                                                                |
| `upload_attachments`    | Write           | Get single-use links to upload files to a board or doc                                            |
| `move_resource`         | Sensitive write | Move a file or folder to another folder, section, channel or doc                                  |
| `copy_resource`         | Sensitive write | Copy a file or folder, optionally into another location                                           |
| `edit_comment`          | Sensitive write | Create, reply to, edit, resolve, reopen or delete comments                                        |
| `send_feedback`         | Sensitive write | Send feedback about the tools to the Whimsical team                                               |

Some hosts also see `open_in_side_panel` and `open_frame_session` (Read). They open and sign in Whimsical's side
panel and are listed only for tokens with `mcp:panel`.

Every tool replies with text content; `fetch`, `search`, `create_resource`, `add_board_content` and the `edit_*`
tools also return structured content described by their output schema in `tools/list`. Inputs are described by each
tool's input schema in `tools/list`; the key ones are below.

### Read tools

These need `mcp:read`. None of them changes content, sharing or account state.

**`search`**. Inputs: `query`, `mode` (`all` searches titles and content, `files` titles only), `limit` (1 to 100),
`created_after`/`created_before`/`updated_after`/`updated_before`, `include_metadata`. Output: ranked files and
folders with their IDs, links and, on request, who created and updated them.

**`fetch`**. Inputs: `id` (a whimsical.com URL or an ID; a URL to an object, block or board area narrows the read),
`image` (a PNG snapshot of a board instead of text), `scope`, `select_kinds`, `grep_text`, `cursor` and other
filters. Output: a board's objects and connectors, a doc as Markdown, a folder's contents, or an attachment's name,
type, size and, for images, the picture. Boards over 200 objects and long docs come in pages with a cursor.
Side effect: with `download_url: true` on an attachment, the reply includes a short-lived download link, and
Whimsical records the download, as it does when someone downloads the file in the app.

**`get_resources`**. Inputs: `folder_id`, `filter: "channels"`, `depth` (up to 5), `limit`, `cursor`,
`include_metadata`. Output: the tree of sections, channels, folders and files, with IDs.

**`get_backlinks`**. Inputs: `id`, `limit`, `cursor`. Output: files, comments and outside sources (such as pull
requests and AI conversations) that link to the file, newest first, limited to those the user can see.

**`get_comments`**. Inputs: `item_id` (a board, doc, object, block, row or comment), `row_id`, `cell_id`, `cursor`,
`limit`. Output: comment threads with author, time, content and what each thread is attached to.

**`get_history`**. Inputs: `id`, `view` (`timeline` or `diff`), `since`, `until`, `author`, `limit`, `cursor`.
Output: edit sessions or each item's net change, with who made them. Needs edit access to the file. History goes
back as far as the workspace's plan keeps it: 7 days on Free, 90 days on Pro, all of it on Business and Enterprise.

**`get_user_view`**. No inputs. Output: the board, doc, folder or channel open in the user's most recently focused
Whimsical tab or desktop window, and the objects or text selected in it. A file the token can't read, such as one in
another workspace, is not named.

**`how_to`**. Inputs: `topic`, `query`, `queries`. Output: syntax guides, examples and ranked icon matches. Reads no
user data.

### Write tools

These need `mcp:write` and the editor or admin role. Each changes content in the connected workspace only, and the
change is recorded in the file's history as the user's, in a session marked as made through MCP. Collaborators who
have the file open see the edits as they are drawn, with the text of the optional `say` input next to the user's
cursor. Free plans limit how many board objects and doc blocks a workspace can create; an edit that would go past
the limit is refused before anything is saved.

**`create_resource`**. Inputs: `resource_type` (`board`, `doc`, `folder`, `multipage`), `title`, `parent_id` (a
folder, channel, multipage or doc; the default is the user's Private section), `add_page_to_id`, `icon`,
`icon_color`, `default_mode`, `conversation_url`. Output: the new file's ID and link. Side effect: a
`conversation_url` is stored as a backlink on the new file, and workspace members who can open the file can see it.

**`add_board_content`**. Inputs: `board_id`, `type` (`flowchart`, `mindmap`, `sequence_diagram`, `sticky_notes`,
`table`, `wireframe`), `data`, `title`, `x`/`y` or `placement`, `image`. Output: the IDs and bounds of what was
added, and a picture of it on request.

**`edit_board`**. Inputs: `board_id`, `operations` (add, update, delete, group, ungroup, find and replace, table and
component operations), `image`. Output: what was created, updated and deleted. Side effects: adding an image by URL
fetches that URL. Setting a card's `assignee` sends that person a notification, by email or Slack when their
notification settings ask for it, as assigning a card in the app does.

**`edit_doc`**. Inputs: `doc_id`, `operations` (append, insert, update, replace, move and delete blocks; replace
text; embeds, nested files, attachments and tables). Output: what was created, updated and deleted. Mentions written
into a doc's text don't send notifications.

**`edit_mindmap`**, **`edit_sequence_diagram`**, **`edit_flowchart`**. Inputs: `board_id`, `id` (any node of the
diagram) and the changes. Output: what was created, updated and deleted. Existing IDs and untouched styling stay.

**`edit_wireframe`**. Inputs: `board_id`, `target_id`, `layout` or `operations`. Output: the changed wireframe.

**`layout_flowchart`**. Inputs: `board_id`, `parent_id`, `orientation`, `spacing`, `wrap`, `main_path`. Moves
shapes and reroutes connectors; creates and deletes nothing.

**`arrange_objects`**. Inputs: `board_id`, `layout`, `target_id`, `x`/`y`, `resize`. Moves (and with `resize`,
resizes) existing objects; creates, deletes and changes the content of nothing.

**`update_resource`**. Inputs: `id`, `title`, `icon`, `icon_color`. Changes only what is given.

**`delete_resource`**. Inputs: `id`. Moves the file or folder to the trash, where the user can restore it. Nothing
is deleted permanently.

**`upload_attachments`**. Inputs: `board_id` or `doc_id`, `count`. Output: single-use upload links that expire after
10 minutes. Files up to 24 MiB, or the workspace's limit if smaller. Placing an uploaded file is a separate
`edit_board` or `edit_doc` call.

### Sensitive writes

These need `mcp:write` and the editor or admin role, and each can reach people other than the user.

**`move_resource`**. Inputs: `id`, `parent_id`. Moving a file changes who can open it when the destination's access
differs: moving a file from the Private section into Shared or a channel makes it visible to that section's
members.

**`copy_resource`**. Inputs: `id`, `parent_id`, `title`, `copy_comments`. Output: the copy's ID and link. The copy is
made at once and its content arrives in the background, usually within seconds. A copy placed in another location
can be seen by that location's members. Sharing settings are not copied.

**`edit_comment`**. Inputs: `action` (`create`, `reply`, `edit`, `resolve`, `unresolve`, `delete`), `item_id`,
`thread_id`, `comment_id`, `content`, `row_id`, `cell_id`. Comments are visible to everyone who can open the file.
Creating a comment or a reply notifies the people the app notifies: those mentioned, those following the file and
those in the thread, by in-app notification and, per their settings, email or Slack. Editing and deleting are
limited to the comment's author.

**`send_feedback`**. Inputs: `category`, `message` (up to 4,000 characters), `tool`. Sends the message to the
Whimsical team. It doesn't open a support request and nobody replies to it.

## Errors and status

| Situation                              | Reply                                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Missing or expired token               | HTTP `401` with a `WWW-Authenticate` challenge; sign in again                                    |
| Write tool without `mcp:write`         | HTTP `403`, `insufficient_scope`; nothing changes                                                |
| Viewer or guest calls a write tool     | Tool error naming the role; nothing changes                                                      |
| File not found or not accessible       | Tool error                                                                                       |
| Locked object or file, or in the trash | Tool error naming what is locked; nothing changes                                                |
| Free plan object or block limit        | Tool error; nothing changes                                                                      |
| Rate limit reached                     | HTTP `429` with `Retry-After` and `retryAfterSeconds`                                            |
| Server busy                            | HTTP `503`; retry later                                                                          |
| Edit failed part way                   | Tool error saying whether part of the edit may have been saved; `fetch` the file before retrying |

Every tool call returns once its change is saved, or with an error; there are no pending states. The exception is
`copy_resource`, whose copy fills in after the call returns. An interrupted call may have saved its change: read the
file with `fetch` before sending it again.

## Rate limits

Each connection can make 300 requests a minute and 3,600 requests an hour. Board edits are also limited by board
size: `edit_flowchart` handles up to 500 items a call, and `get_comments` returns pages of about 100,000 characters.

## Support

[help@whimsical.com](mailto:help@whimsical.com) · [Privacy policy](https://whimsical.com/terms/privacy) ·
[Terms](https://whimsical.com/terms)
