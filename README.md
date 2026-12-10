# Anjin Media MCP Server

Official [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Anjin Media](https://anjin.media)**, the AI video editor that turns long-form interviews, podcasts, and webinars into finished, on-brand video edits from a plain-language brief.

Nothing is generated. Every segment is lifted directly from your own footage and returned in a machine-readable cut plan with exact source timecodes that your agent or team can inspect and revise before rendering.

- **Website:** [https://anjin.media](https://anjin.media)
- **MCP Overview:** [https://anjin.media/mcp](https://anjin.media/mcp)
- **API & MCP Docs:** [https://anjin.media/docs](https://anjin.media/docs)
- **36 Free Browser Video Tools:** [https://anjin.media/tools](https://anjin.media/tools)

## Capabilities (55 Tools)

- **Archive & Transcripts:** Search source recordings, inspect transcripts, and identify speakers across long-form footage (`list_source_groups`, explore tools).
- **Reviewable Cut Plans:** Submit a brief up to 2,000 characters via `create_cut` and receive an ordered, source-linked cut plan (`get_cut_plan`) naming every segment, source file, and timecode.
- **Zero-Cost Plan Revisions:** Apply synchronous structural edits (`update_cut_plan` to remove, reorder, or pin segments) or plain-language full revisions (`revise_cut_plan`) before spending export minutes.
- **Explicit Render Controls:** Preview export minutes first with `quote_render_cut`, then trigger multi-format rendering (`render_cut`) with brand kits, `mp4`, `srt` captions, `edl`, and QC checks.
- **Safe Agent Guardrails:** The `render_cut` tool schema carries an explicit spend warning (`THIS SPENDS MONEY`) so agents keep final renders behind human review.

## Remote Server Connection

Anjin Media hosts a managed **Streamable HTTP** MCP server supporting OAuth or Bearer API keys:

```text
https://anjin-media-api.fly.dev/mcp
```

### Claude Desktop / Cursor / Claude Code Configuration

Add the following to your MCP client configuration (replace `mk_live_...` with your Anjin Media API key from [app.anjin.media](https://app.anjin.media/sign-in)):

```json
{
  "mcpServers": {
    "anjin-media": {
      "type": "http",
      "url": "https://anjin-media-api.fly.dev/mcp",
      "headers": {
        "Authorization": "Bearer mk_live_YOUR_API_KEY"
      }
    }
  }
}
```

## Example Agent Workflow

Ask your connected MCP client:

> "Use my webinar in Anjin. Turn the clearest answer we gave on data residency into a 45-second vertical clip. Show me the source timecodes before you render."

Typical tool loop:
1. `list_source_groups` -> locates the ingested recording
2. `create_cut` -> plans segments against your brief asynchronously
3. `get_cut_plan` -> returns ordered segments and source timecodes
4. `revise_cut_plan` / `update_cut_plan` -> refines hook, pacing, or pinned moments
5. `quote_render_cut` -> previews export minutes
6. `render_cut` -> exports `9:16` / `16:9` / `1:1` video with `srt`, `edl`, and `qc`

## Free Browser Video Tools

Looking for quick, no-signup browser utilities? Anjin Media also publishes [36 free browser video tools](https://anjin.media/tools), including:

- [Speaking Time Calculator](https://anjin.media/tools/speaking-time-calculator)
- [Audiogram Maker](https://anjin.media/tools/audiogram-maker)
- [Social Safe Zone Checker](https://anjin.media/tools/safe-zone-checker)
- [16:9 to 9:16 Video Converter](https://anjin.media/tools/16-9-to-9-16)
- [Aspect Ratio Calculator](https://anjin.media/tools/aspect-ratio-calculator)

## Support & Security

- Documentation: [https://anjin.media/docs](https://anjin.media/docs)
- Security & Data Handling: [https://anjin.media/security](https://anjin.media/security)
- Contact: [https://anjin.media/contact](https://anjin.media/contact)

## License

MIT License. Copyright (c) 2026 Anjin Ltd.
