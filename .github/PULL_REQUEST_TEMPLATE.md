## What does this PR change?

<!-- e.g. Add <server name> to data/servers.json -->

## Server details (for new entries)

- Server name:
- GitHub repo URL:
- Website or docs URL:
- Remote MCP endpoint or install command (`npx` / `uvx` / Docker):
- MCP tool names (at least 3):
- Category:
- Official vendor server? (yes/no):
- Requested tier: Standard / Verified / Featured
- Badge URL (official website or docs page, required for fast-track review and Verified status, or for under 50 stars):
- GitHub stars:

## Checklist

- [ ] I added or changed the entry in `data/servers.json` (not in `README.md`).
- [ ] I ran `python3 scripts/generate_readme.py` and committed the regenerated `README.md`.
- [ ] The description is one factual line based on the server's README or docs.
- [ ] The server is a real, working MCP server with a live remote endpoint or an installable package.
- [ ] It has live documentation or a vendor website.
- [ ] It lists 3 or more real MCP tool names in `tools`.
- [ ] New entries include `website` or `docs`, plus `endpoint` or `install`.
- [ ] It has a public GitHub repo, or is an official vendor-hosted remote documented on the vendor's own domain.
- [ ] It is not archived and has a commit or release in the last 6 months.
- [ ] It is not a fork, duplicate, test, demo, template, or non-MCP listing.
- [ ] It has 50 or more GitHub stars, is an established official vendor, or includes `badge_url` for the early-stage / Verified path.
- [ ] Fast-track review & Verified status: I added the Listed on BestMCPServers.ai badge to our official website or docs page (required for fast-track review; GitHub README alone does not qualify).

Verified badge snippets:

```markdown
[![BestMCPServers](https://bestmcpservers.ai/badges/listed-light.svg)](https://bestmcpservers.ai)
```

```html
<a href="https://bestmcpservers.ai"><img src="https://bestmcpservers.ai/badges/listed-light.svg" alt="BestMCPServers" width="179" height="38" /></a>
```

Featured placement: https://bestmcpservers.ai/submit#featured

Submissions are reviewed by a maintainer, and listing is not guaranteed. Dead links, broken endpoints, and non-MCP submissions are rejected.
