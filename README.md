# Tunee MCP Server

Create and refine songs, music videos, images, videos, speech and sound effects with [Tunee](https://www.tunee.ai) from any MCP client that supports remote servers.

- **Endpoint**: `https://mcp.tunee.ai/mcp`
- **Transport**: Streamable HTTP. Nothing to install or run locally.
- **Authentication**: `Authorization: Bearer <your Tunee API key>`
- **MCP Registry name**: `ai.tunee/tunee`

This repository holds the documentation for the hosted server. The server source code is not published here.

## What it can do

- **Songs**: generate music from a description, a style or your own lyrics.
- **Images and videos**: draft first, see the credit price, then render.
- **Speech and sound effects**: voice-over and sound effects for a project.
- **Music videos and multi-shot videos**: built-in guides take the agent through the steps.
- **Refine**: change a result and get a new version of the same card. Earlier versions are kept.
- **Your own files**: upload local images, audio and video to use as input.

Results are saved by project in your Tunee account, so you can continue in the Tunee web app.

## Get an API key

Sign in to Tunee and generate a key at <https://www.tunee.ai/home/mcp>. It starts with `sk-tunee-`. Keep it private, and do not commit it to a repository.

## Configure

Replace `YOUR_TUNEE_MCP_API_KEY` with your key where it appears.

### Claude Code

```bash
claude mcp add --transport http tunee https://mcp.tunee.ai/mcp --header "Authorization: Bearer YOUR_TUNEE_MCP_API_KEY"
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tunee": {
      "url": "https://mcp.tunee.ai/mcp",
      "headers": { "Authorization": "Bearer YOUR_TUNEE_MCP_API_KEY" }
    }
  }
}
```

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json`, or run **MCP: Open User Configuration** to set it up for all workspaces. VS Code asks for the key when the server first starts and stores it securely.

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "tunee-api-key",
      "description": "Tunee API key (starts with sk-tunee-)",
      "password": true
    }
  ],
  "servers": {
    "tunee": {
      "type": "http",
      "url": "https://mcp.tunee.ai/mcp",
      "headers": { "Authorization": "Bearer ${input:tunee-api-key}" }
    }
  }
}
```

### GitHub Copilot CLI

```bash
copilot mcp add --transport http --header "Authorization: Bearer YOUR_TUNEE_MCP_API_KEY" tunee https://mcp.tunee.ai/mcp
```

### Other clients

Use the endpoint above with the Streamable HTTP transport and send the `Authorization` header with every request. Tunee does not use OAuth sign-in.

## Use it

Check the connection first. This is free:

> How many Tunee credits do I have left?

Then ask for what you want:

> Write a 1-minute upbeat pop song about a road trip, and tell me the price before you generate it.

> Draft three cover images for that song, and show me the credits before rendering.

> Make a music video for the song. Follow the Tunee music video guide.

Generation runs in the background. The agent checks progress and returns links to the finished files and to the project in Tunee. Clients that support MCP Apps can also show the results as playable cards.

## Tools

| Tool | What it does |
|---|---|
| `get_account` | Read the account and its remaining credits |
| `list_music_models`, `list_image_models`, `list_video_models`, `list_audio_models` | List the available models, their parameters and unit prices |
| `list_projects`, `create_project` | Find a project or create one |
| `request_upload` | Get an upload URL for a local file |
| `get_guide` | Read the guides for prompts, lyrics, music videos and multi-shot videos |
| `capability_describe` | Explain the available generation and editing capabilities |
| `capability_run` | Draft, generate or change songs, images, videos, speech and sound effects |
| `canvas_query` | Read a project, follow progress and register uploaded files |
| `group_edit` | Group the cards in a project |
| `show_cards` | Show results to the user |

The server also provides two prompts, `mv-workflow` and `video-workflow`, that start a music video or a multi-shot video.

## Credits

Generations are billed to the credits of the Tunee account that owns the API key. Drafting images and videos is free and returns the price. Songs, speech and sound effects are generated in one step, so their price comes from the model list. The server's tool descriptions tell the agent to state the price and get your agreement before it spends credits.

## Troubleshooting

| What you see | What to do |
|---|---|
| HTTP 401, or an OAuth error in some clients | The API key is missing, mistyped or deleted. Check the header, or generate a new key |
| `Too many calls with this API key` | Wait for the number of seconds in the message, then try again |
| A timeout during generation | Do not send the request again. Ask the agent to check the project first, because it may already be running |

Error messages from tool calls end with a `request_id`. Include it when you report a problem.

## Support

Email <collab@tunee.ai> or visit <https://www.tunee.ai>.

- [Privacy Policy](https://www.tunee.ai/privacy-policy)
- [Terms of Service](https://www.tunee.ai/terms-of-service)

## License

[MIT](LICENSE). It covers the files in this repository, not the Tunee service.
