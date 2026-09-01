# Security Policy

Report vulnerabilities through GitHub private vulnerability reporting rather
than a public issue.

The bundled MCP servers run locally over stdio. They must not be exposed as
shared network services by this marketplace. ROOT access is restricted by
`ROOT_MCP_DATA_PATH`; authenticated CERN tools retain the permissions of the
user's own account.

Never include live tokens, certificates, private repository content,
restricted documents, or sensitive ROOT data in a report. Rotate any exposed
credential immediately.
