# Client setup

Install `lhcb` for the three LHCb Run 3 skills. Install `hep-tools` only when
you also want the generic HEP/Python skills and local HEP MCP tools. The latter
requires [`uv`](https://docs.astral.sh/uv/getting-started/installation/) and
downloads its version-pinned MCP packages with `uvx` on first use.

## Codex CLI

Codex can install both plugins from the repository's native marketplace:

```bash
codex plugin marketplace add MohamedElashri/lhcb-marketplace
codex plugin add lhcb@lhcb-marketplace
codex plugin add hep-tools@lhcb-marketplace  # optional
codex plugin list
```

Start a new Codex session after installation. For a local clone, pass its
absolute path to `codex plugin marketplace add` instead of the GitHub
`owner/repo`. Run `codex plugin marketplace upgrade lhcb-marketplace` to fetch
updates. You can also browse configured marketplaces with `/plugins` inside
Codex CLI. Plugins are not currently loaded by the Codex IDE extension; see
the [official Codex plugin guide](https://learn.chatgpt.com/docs/plugins).

## Claude Code

Use the equivalent native Claude marketplace commands:

```bash
claude plugin marketplace add MohamedElashri/lhcb-marketplace
claude plugin install lhcb@lhcb-marketplace
claude plugin install hep-tools@lhcb-marketplace  # optional
claude plugin list
```

Inside an interactive Claude Code session, the same operations are available
as `/plugin marketplace add ...` and `/plugin install ...`. Run
`/reload-plugins` after installation. A local clone path also works, and
`claude plugin marketplace update lhcb-marketplace` fetches updates. See
Claude Code's [marketplace guide](https://code.claude.com/docs/en/discover-plugins)
for scopes and private repositories.

## Agent Plugins clients

Each directory below is also an independent
[Agent Plugins 1.0](https://agent-plugins.org/specification) package:

```text
plugins/lhcb       # all LHCb skills
plugins/hep-tools  # generic skills plus portable HEP MCP servers
```

Clients listed by the standard as
[compatible](https://agent-plugins.org/compatible-clients), including Cursor,
VS Code, GitHub Copilot, and Kiro, can import either directory using their own
plugin installation flow.

For a local Cursor installation, follow Cursor's
[local-plugin flow](https://prod.cursor.com/docs/plugins#test-plugins-locally):
copy the desired package into its local plugin directory, then run
**Developer: Reload Window**:

```bash
mkdir -p ~/.cursor/plugins/local/lhcb ~/.cursor/plugins/local/hep-tools
cp -R /absolute/path/to/lhcb-marketplace/plugins/lhcb/. ~/.cursor/plugins/local/lhcb/
cp -R /absolute/path/to/lhcb-marketplace/plugins/hep-tools/. ~/.cursor/plugins/local/hep-tools/
```

The portable `hep-tools/mcp.json` contains CERN GitLab, INSPIRE, and HEPData.
The ROOT server remains in the native Codex/Claude configuration because
its allowed directory comes from a user-selected environment variable, which
the portable format intentionally does not expand.

## ROOT and credentials

Before starting Codex or Claude Code with the ROOT tool enabled, expose one
absolute directory containing the files it may read:

```bash
export ROOT_MCP_DATA_PATH=/absolute/path/to/root-files
```

Public searches work without credentials where the service permits it. For
native Codex and Claude sessions, set optional variables such as
`CERNGITLAB_TOKEN`, `CERN_CLIENT_ID`, and `CERN_CLIENT_SECRET` in the launching
shell. Other clients may sanitize their subprocess environments; never commit
credentials to a plugin configuration.

## Quick check

Start a fresh session and try one request from each installed plugin:

```text
Use the lhcb-software-environment skill to plan a minimal released DaVinci setup.
Use the funtuple skill to review this Run 3 tuple configuration.
Search INSPIRE for recent public LHCb papers about charm CP violation.
```

If a plugin is missing, refresh its marketplace and restart or reload the
client. If an MCP server does not start, first confirm that `uvx --version`
works in the same shell used to launch the client.
