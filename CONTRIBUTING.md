# Contributing

Keep pull requests small and keep the marketplace split simple:

- Put LHCb-specific workflow guidance in `plugins/lhcb`.
- Put reusable, experiment-independent HEP tooling in `plugins/hep-tools`.
- Do not add other experiments' (for example, CMS or ATLAS) specific skills or workflows.
- Prefer a skill over a new plugin unless it needs a genuinely separate installation or security boundary.
- Cite authoritative public documentation for LHCb behavior.
- Preserve upstream authorship and license notices for adapted material.
- Never commit credentials, private documentation, restricted data, or user-specific paths.

Validate a changed skill with the Agent Skills reference validator:

```bash
uvx --from skills-ref agentskills validate plugins/<plugin>/skills/<skill>
```

Also parse any changed JSON before opening a pull request:

```bash
python -m json.tool path/to/file.json >/dev/null
```

Runtime checks for `DaVinci` and `FunTuple` require an appropriate LHCb software environment and representative input. Static checks do not replace those runtime checks.
