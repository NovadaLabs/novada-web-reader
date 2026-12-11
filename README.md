# Novada Web Reader — Claude Code plugin marketplace

This repository is a Claude Code plugin marketplace with one plugin,
**novada-web-reader**. The plugin connects Claude to the Novada hosted MCP server
at `https://mcp.novada.com/claude/mcp`, which offers four read-only tools:

- `novada_extract` — read one web page as clean markdown
- `novada_crawl` — read several pages under one site or section
- `novada_map` — list a site's URLs without reading the pages
- `novada_account` — show your Novada wallet balance or wallet usage history

Pages are fetched with a plain HTTP request made by Novada's server. Pages that
refuse automated requests or need JavaScript to show their content usually come
back with a short message saying the page could not be read; now and then a
block page comes back as ordinary text, so check the content.

## Install

```
/plugin marketplace add NovadaLabs/novada-web-reader
/plugin install novada-web-reader@novada-web-reader
```

Then run `/mcp`, select the `novada` server, and sign in by pasting your Novada
API key on the Novada sign-in page. No key goes into any config file. Create a
Novada account at <https://www.novada.com> and copy your API key from
<https://dashboard.novada.com/api-key/>.

Tool details, limitations, and the network and data disclosure are in
[plugins/novada-web-reader/README.md](plugins/novada-web-reader/README.md).

## Without the plugin

The same endpoint also accepts a Novada API key as a `Bearer` token. To add it
to Claude Code by hand:

```bash
claude mcp add --transport http novada https://mcp.novada.com/claude/mcp \
  --header "Authorization: Bearer YOUR_NOVADA_API_KEY"
```

## Links

- MCP endpoint: <https://mcp.novada.com/claude/mcp>
- API key: <https://dashboard.novada.com/api-key/>
- Privacy policy: <https://novada.com/privacy>
- Support: <support@novada.com>

## License

MIT © Novada
