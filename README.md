# LHCb Marketplace

A small plugin marketplace for LHCb analysis and reusable HEP tooling. It is
inspired by the [USATLAS marketplace](https://github.com/usatlas/marketplace)
and is a community project, not an official LHCb product.

The marketplace deliberately has only two plugins:

| Plugin | What it contains |
| --- | --- |
| `lhcb` | Focused LHCb Run 3 skills for the software environment, DaVinci, and FunTuple |
| `hep-tools` | Generic HEP/Python development skills and read-only tools for ROOT, CERN GitLab, INSPIRE, and HEPData |

Browse the complete linked inventory in the [skill catalog](SKILLS.md).

## Installation

Install the focused LHCb plugin, then optionally add the generic HEP tools:

### Claude Code

```bash
claude plugin marketplace add MohamedElashri/lhcb-marketplace
claude plugin install lhcb@lhcb-marketplace
claude plugin install hep-tools@lhcb-marketplace  # optional
```

Start a new Claude Code session after installation.

### Codex CLI

```bash
codex plugin marketplace add MohamedElashri/lhcb-marketplace
codex plugin add lhcb@lhcb-marketplace
codex plugin add hep-tools@lhcb-marketplace  # optional
```

Start a new Codex session after installation.

See the [client setup guide](docs/clients.md) for local-clone, update, MCP, and
compatible-client details.

## LHCb skills

The `lhcb` plugin contains:

| Skill | Purpose |
| --- | --- |
| `lhcb-software-environment` | Select and verify released or development LHCb environments |
| `davinci-run3` | Create and review modern `lbexec`-based DaVinci jobs |
| `funtuple` | Configure FunTuple fields, functors, and output checks |

The guidance targets Run 3. The selected release and the input sample's
processing and conditions metadata remain authoritative.

## Generic HEP tools

The optional `hep-tools` plugin contains 28 experiment-independent skills:

| Area | Skills |
| --- | --- |
| Python engineering | `cli-creator`, `code-quality-tools`, `pytest-speedup`, `python-packaging`, `python-testing`, `standalone-script` |
| Columnar data and I/O | `awkward`, `coffea`, `fsspec-xrootd`, `hist`, `servicex`, `uproot`, `vector`, `xcache` |
| Physics objects and events | `decaylanguage`, `fastjet`, `hepunits`, `particle`, `pyhepmc`, `pylhe` |
| Statistics | `cabinetry`, `iminuit`, `pyhf`, `pyhs3`, `roounfold` |
| Environments, interoperability, and plotting | `cpp-bindings`, `lcgenv`, `mplhep` |

It also exposes these local, stdio MCP servers through `uvx`:

| Server | Purpose |
| --- | --- |
| `cerngitlab` | Search and inspect CERN GitLab projects |
| `root` | Inspect ROOT files under an explicitly allowed directory |
| `inspirehep` | Search HEP literature and citations |
| `hepdata` | Browse public HEPData records and tables |

The MCP packages are version-pinned in the native and portable configurations.
Public search works without credentials where supported. Authenticated access
never grants more access than the user's own account.

ROOT access is intentionally restricted to one directory:

```bash
export ROOT_MCP_DATA_PATH=/absolute/path/to/root-files
```

Optional credentials can be supplied through the MCP packages' documented
environment variables, such as `CERNGITLAB_TOKEN`, `CERN_CLIENT_ID`, and
`CERN_CLIENT_SECRET`. Never commit credentials.

## Contributing

Keep additions focused. LHCb workflow guidance should cite public,
authoritative documentation and avoid guessing sample metadata. Generic
content should be useful across experiments and must preserve upstream license
notices. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Original repository content is MIT licensed. Vendored skills retain their
upstream notices in `plugins/hep-tools/VENDORED-LICENSES.md`.
