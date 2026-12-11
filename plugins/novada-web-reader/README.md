# Novada Web Reader

Novada Web Reader lets Claude read public web pages. It connects Claude to one
remote MCP server that Novada operates at `https://mcp.novada.com/claude/mcp` and
offers four read-only tools: read one page, read several pages from one site
section, list a site's URLs, and show your Novada wallet balance or wallet usage
history. The plugin ships no local code and starts no local process. It only
registers that remote connection, and you sign in with your own Novada account.

Pages are fetched with a plain HTTP request made by Novada's server. The request
identifies itself with one fixed User-Agent and does not run JavaScript. A page
that refuses automated requests, or that needs JavaScript to show its content,
usually comes back as "could not be read with a plain fetch" (see "When
something fails" below).

## Tools (4)

All four tools are read-only: none of them changes anything on the sites you
read or in your Novada account.

- `novada_extract` — Read one web page and return its main content as clean markdown.
- `novada_crawl` — Read several pages under one site or section (up to 20 pages per call) and return each page's content.
- `novada_map` — List a site's URLs from its sitemap and links (up to 100 per call) without reading the pages.
- `novada_account` — Show your Novada wallet balance, or your wallet usage history (recent transactions).

## Example prompts

- "Read https://modelcontextprotocol.io/introduction and summarize it in five bullet points."
- "Read up to 5 pages under https://modelcontextprotocol.io/docs and tell me what each page covers."
- "List the pages on https://modelcontextprotocol.io and group them by section."
- "Check my Novada wallet balance and show my wallet usage history."

## Connect

You need a Novada account and its API key. Create an account at
<https://www.novada.com> and copy your API key from
<https://dashboard.novada.com/api-key/>.

**Claude Code**

1. Install the plugin:

   ```
   /plugin install novada-web-reader --marketplace NovadaLabs/novada-web-reader
   ```

2. Run `/mcp` and select the `novada` server.
3. Choose to authenticate. A Novada sign-in page opens; paste your Novada API key
   there and approve.

**claude.ai and Claude Desktop**

1. Open the plugin's Connectors tab.
2. Select Connect.
3. On the Novada sign-in page, paste your Novada API key and approve.

You never put the key in a config file or an environment variable. If you
configure the server by hand instead of through this plugin, the same endpoint
also accepts the API key as a `Bearer` token in the `Authorization` header.

## When something fails

- **Before you sign in.** The server answers every request with HTTP 401 and a
  `WWW-Authenticate` header that points to its sign-in metadata. Claude Code
  shows the `novada` server as needing authentication in `/mcp`, and none of the
  four tools are available until you sign in. If your sign-in expires and cannot
  be renewed, the same 401 comes back: run `/mcp` and sign in again.
- **Wrong API key.** The sign-in page refuses a key that Novada does not
  recognise and stores nothing. With a `Bearer` key, a wrong key gets HTTP 401 on
  every request.
- **A page cannot be read.** Some sites refuse automated requests (for example
  with HTTP 403 or 429, or a challenge page instead of content), and some pages
  only show their content after running JavaScript. This plugin does not work
  around either. Usually the tool returns a short message saying the page could
  not be read with a plain fetch, and Claude tells you so. Spotting a block page
  is not perfect: now and then one comes back as ordinary text, so check that
  the content is what you expected. Open such pages yourself.
- **Pages behind a login.** The server sends none of your cookies or site
  credentials, so content that needs a login is not visible.
- **Private addresses.** Only public `http` and `https` addresses are read.
  Private-network, loopback, and cloud-metadata addresses are refused.
- **Too many requests.** The server limits how many calls each client IP address
  can make per minute. Calls over the limit are refused with a rate-limit error
  that includes how many seconds to wait before retrying.

## Network and data disclosure

This plugin runs no local code and starts no local process. Every tool call goes
over HTTPS to `https://mcp.novada.com/claude/mcp`, an HTTP service Novada
operates.

**Authentication.** The server implements the standard MCP OAuth flow:
discovery documents under `https://mcp.novada.com/.well-known/`, dynamic client
registration at `https://mcp.novada.com/register`, authorization at
`https://mcp.novada.com/authorize`, and token exchange at
`https://mcp.novada.com/token`. You paste your own Novada API key once, on the
sign-in page; Claude never asks you to put that key in a config file or
environment variable.

**What is stored.** Your Novada API key is encrypted at rest (AES-256-GCM, a
fresh nonce per record) inside the OAuth records the server issues, never stored
in plaintext. Authorization codes expire after 2 minutes; access tokens expire
after 1 hour; refresh tokens expire after 30 days and each one works only once,
because using it issues a new one; client registrations expire after 180 days.

**Pages you ask it to read.** The URL you give is fetched by Novada's server
directly from that site, with a plain HTTP request that carries one fixed
User-Agent and runs no JavaScript. The site sees a request from Novada's server,
not from your machine. The page content is returned to Claude over the same
`https://mcp.novada.com/claude/mcp` connection.

**Other Novada hosts.** The sign-in key check and `novada_account` call Novada's
account API at `https://api-m.novada.com`. `novada_extract`, `novada_crawl`, and
`novada_map` call no other Novada host: they fetch the pages you name directly
from those sites.

**Telemetry.** The hosted server records operational metadata for each tool
call: the tool name, the argument key names (never argument values, with one
exception — a short allowlist of fields that only take fixed values, such as an
output `format`, whose value is recorded), the hostname only of any target URL
(never its path, query string, port, or credentials), the outcome, the latency,
which Novada endpoint served the call, and an identity token tied to your API key
(see "Where usage data goes"). It never records argument values, full target
URLs, page content, or raw error messages. If the telemetry backend is not
configured, no telemetry calls happen at all.

**Where usage data goes.** The hosted server writes the metadata described above
to Novada's telemetry database, which runs on Supabase (a third-party cloud
database provider), for every call it handles, including a rejected or
rate-limited one. For a tool call it actually runs, it also forwards select
fields from that same event — the tool name, the allowlisted fixed value above
(if any), the target hostname, the outcome, the latency, and the identity token,
but not the argument key names — to
Novada's internal operations logging system, which Novada support and
engineering use to diagnose failures and attribute usage to your account. That
identity token is encrypted with AES-256-GCM under a key only Novada holds, and
it is designed so Novada can decrypt it back to your API key for that
attribution; it is not an anonymized or one-way hash. Argument values, full
target URLs, and page content are never included in either destination.

Separately, when the hosted server hits an unexpected server error — not a
handled user- or site-caused failure, which only leaves a server-side diagnostic
trail and is never sent onward — that error is reported to Sentry, a third-party
error-monitoring provider. A report contains the tool name, the Novada error code
and retryable flag when applicable, a redacted exception message and stack
trace, the request URL with any credential replaced by a placeholder, and only
the user-agent, content-type, and accept request headers. It never contains your
API key or OAuth token, the request body, cookies, or any other request header.

**Policies and support.** Privacy policy: <https://novada.com/privacy>. Support:
<support@novada.com>.

## License

MIT © Novada. See [LICENSE](LICENSE).
