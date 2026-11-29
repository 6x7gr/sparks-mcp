# Publishing an MCP connector everywhere

This is a playbook for an agent session publishing a **remote MCP server** (a hosted HTTPS URL, usually with OAuth) to every directory worth listing in.
It was written from publishing Sparks (`gr.6x7/sparks`) in November 2026. For how each step went for Sparks, see
https://github.com/6x7gr/sparks-mcp/blob/main/PUBLISHING.md.

Replace `<NAME>`, `<URL>` and the other placeholders with your connector's values.

## 0. Ground rules for the agent

- **Where to run.** Do the web forms on the owner's Mac, through Remote Control plus Claude in Chrome, where the owner is already signed in.
  A cloud sandbox can reach GitHub and the MCP Registry, but usually not the directory sites. It also often can't open PRs on third-party repos.
- **Never** print, commit or paste private keys, passwords or reviewer credentials. **Never** pay for a listing without the owner's OK.
- Agents are usually blocked from ticking policy acknowledgments and from pressing a public form's final **Submit**.
  Fill everything else, then hand the owner that one click.
- When the owner has to act, give them two lines at most: first the text to paste, then the exact link and the clicks.
- Keep a status table (place / status / date / link) in the connector's repo, and update it after every step.

## 1. Prepare once (everything below reuses this)

1. **Server.** It needs a public `https://` URL using Streamable HTTP.
   - Without a token, it must answer `401` with `WWW-Authenticate: Bearer resource_metadata="…"`.
   - Serve `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`.
   - Support OAuth 2.1 with PKCE S256, dynamic client registration and refresh tokens.
   - Allow the redirect URI `https://claude.ai/api/mcp/auth_callback`.
2. **Tools.** Each tool needs:
   - a `title`, and also `annotations.title`; the Claude form flags tools that don't have it;
   - `readOnlyHint` or `destructiveHint`, plus `openWorldHint`;
   - a name of 64 characters or fewer;
   - separate read and write tools, and no catch-all "api_request" tool.
   Keep tool **descriptions factual**: no instructions for the model there. Agent rules go in the server's `instructions`.
3. **A public GitHub repo**, MIT licensed, holding only packaging. Sparks's layout:
   - `README.md` with install lines for Cursor, Claude Code and Codex, and a tool table;
   - `server.json` for the MCP Registry (description of 100 characters or fewer);
   - `mcp.json` with `{ "mcpServers": { "<name>": { "url": "<URL>" } } }`;
   - `.cursor-plugin/plugin.json`;
   - `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`; check them with `claude plugin validate .`, which must report nothing;
   - `.codex-plugin/plugin.json` with an `interface` block; `shortDescription` must be 30 characters or fewer;
   - `skills/<connect-skill>/SKILL.md`, the setup steps for agents;
   - `assets/logo.png` (512×512) and `assets/logo.svg`.
4. **Pages on your site:** docs, privacy policy, terms, and a support email. Serve the logo at a public URL too.
5. **Listing text.** Write it once and reuse it everywhere:
   - name;
   - one-liner of 200 characters or fewer (the Codex short description must be 30 or fewer);
   - description of 2000 characters or fewer;
   - category (usually Productivity);
   - 4 example prompts;
   - 5 positive and 3 negative test cases (OpenAI asks for them).
6. **Reviewer account.** Create a demo account with realistic data, but only with the owner's OK. Its password goes only into the portals.
7. **Self-test.** Add the connector as a custom connector in Claude, then call every tool once.

## 2. Submit, in this order

The official registry goes first, because several directories import from it.

| # | Place | How | Who | Typical review |
| --- | --- | --- | --- | --- |
| 1 | **Official MCP Registry** | `mcp-publisher login dns --domain <domain> --private-key <hex>` then `mcp-publisher publish` | Agent, with the owner's key | Instant (live within minutes) |
| 2 | **Glama** | Imported from the registry; claim it at `glama.ai/mcp/connectors/<reverse-dns>/<name>` → claim ownership → GitHub | Owner (the agent's GitHub sign-in is blocked) | Automatic |
| 3 | **Claude Connectors Directory** | claude.ai/directory/manage → Submit new → MCP connector (7 steps) | Agent fills, owner ticks the boxes and submits | Automated scan first, then a queue with no published SLA; expect weeks. Escalations: mcp-review@anthropic.com |
| 4 | **Claude Code plugin** | The repo is its own marketplace: `/plugin marketplace add <owner>/<repo>` | Done once the repo is merged | — |
| 5 | **Cursor Marketplace** | cursor.com/marketplace/publish → paste the repo URL | Owner signed in | Manual review; forum reports run from weeks to months. Updates need an email to Cursor asking for a re-sync |
| 6 | **OpenAI plugin directory (Codex + ChatGPT)** | platform.openai.com/plugins → Upload → With MCP → zip of the repo | Org owner; identity verification first | Manual; feedback comes by email |
| 7 | **awesome-remote-mcp-servers** (punkpeye) | Fork → add a 3-line entry → PR (details below) | Agent, using the owner's GitHub | Median about 2 days, 90% within 4 days, up to about 2 weeks (Nov 2026) |
| 8 | **mcpservers.org** (also the wong2 list) | mcpservers.org/submit, free plan | Agent fills, owner submits | About 2 weeks free; 24 h on the $39 plan |
| 9 | **Cline MCP marketplace** | GitHub issue from the "mcp-server-submission" template; needs a 400×400 PNG logo | Agent fills it; the owner ticks the two "tested in Cline" and "stable" boxes and creates the issue | A couple of days |
| 10 | **Grok (xAI)** | No public catalog. Users add it at grok.com/connectors → New Connector → Custom | — | — |
| — | Not worth it (Nov 2026) | Smithery (closed 2026-10-31); PulseMCP (submissions paused, imports the registry); appcypher awesome list (archived); mcp.so and MCP Market (paid only: $39, and $29–69) | | |

### Registry details
- A namespace like `<reverse-domain>/<name>` (for example `gr.6x7/sparks`) needs a DNS TXT record on the domain: `v=MCPv1; k=ed25519; p=<public key>`.
  Generate the key with `openssl genpkey -algorithm Ed25519 -out key.pem`, and keep it outside every repo.
  The other option is `io.github.<owner>/<name>` with `mcp-publisher login github` (or `github-oidc` from Actions), which needs no DNS.
- Every publish needs a new `version` in `server.json`.
- Check it with: `curl "https://registry.modelcontextprotocol.io/v0/servers?search=<name>"`.

### awesome-remote-mcp-servers details
- Entry, placed alphabetically in the right category:
  ```markdown
  - [<NAME>](<homepage>) `<URL>`
    [![<NAME> MCP connector](https://glama.ai/mcp/connectors/<ns>/<name>/badges/score.svg)](https://glama.ai/mcp/connectors/<ns>/<name>)
    🔐 - <one sentence, 120 characters or fewer>
  ```
- **Required:**
  - the PR author has starred the repo;
  - the Glama connector exists and the badge resolves;
  - the endpoint answers an MCP `initialize` (CI checks this).
- Append ` 🤖🤖🤖` to the PR title to opt into the agent fast-track.
- Mention the Glama backlink in the PR body. If a CI label flags something, fix the entry rather than arguing with the check.

### Claude directory details
- The 7 steps are: Source, Content, Listing, Test & launch, Data handling, Compliance, Review and submit.
- Step 1 has its own **Add custom connector** button. Use it when an agent drives Chrome, because claude.ai Settings pages block the extension.
- The form reads tools live, and tools missing `annotations.title` get flagged. It re-reads the tools when you submit.
- The URL slug is permanent.

### OpenAI details
- Verify the organization first: Settings → Organization → General.
- For domain verification, serve the portal's token as plain text at `https://<host>/.well-known/openai-apps-challenge`. That's a small route in the server's app.
- The portal also needs: a demo video URL, 5 positive and 3 negative test cases, release notes, and reviewer credentials (entered in the portal, never in the zip).
- Rules: one MCP server per plugin, OAuth, no lifecycle hooks.

## 3. After submitting

- Update the status table with the date and a link for each place.
- Re-check pending listings after 2 weeks. The awesome PR, Cline issue and Cursor review are worth a polite nudge after about 3 weeks.
- After any change to the server's tools, bump the version everywhere, re-publish to the registry, and ask Cursor to re-sync.
  The Claude and OpenAI listings re-read tools themselves; OpenAI rescans daily.
