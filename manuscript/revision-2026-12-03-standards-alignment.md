# Revision Note — 2026-12-03

## Standards Alignment: MCP 2026-07-28, the Stable EMA Extension, and the OWASP Agentic Top 10

This substantive but non-normative revision brings the book's external references up to date and adds one cross-reference table. **No requirement changes.** Nothing was added or retired, and no SHALL became a SHOULD or the reverse. TH-01 through TH-10, CT-01 through CT-16, and every REQ and VT identifier keep their meaning.

### What's new

- **Chapter 5 — MCP 2026-07-28.** The chapter now tracks the 2026-07-28 revision of the Model Context Protocol. That revision removes protocol-level sessions and the initialization handshake. It requires clients to validate the issuer returned in an authorization response before redeeming the code, which closes the OAuth mix-up attack (SEP-2468). It binds client credentials to the authorization server that issued them (SEP-2352). It deprecates Dynamic Client Registration in favor of Client ID Metadata Documents, and it deprecates the Roots, Sampling, and Logging features. The chapter explains what the stateless core means for session-scoped authorization and for server-minted handles that travel through the model's context.
- **Chapter 5 — Enterprise-Managed Authorization.** EMA has been a stable MCP extension since June 2026. The chapter describes how it actually works: the IdP issues an Identity Assertion JWT Authorization Grant (ID-JAG), and the MCP server's own authorization server exchanges it.
- **Appendix A — OWASP Agentic Top 10 crosswalk.** A fourth table maps the OWASP Top 10 for Agentic Applications (2026 edition, ASI01..ASI10) to this book's threat classes, controls, and requirements. It states the gaps the mapping reveals in both directions.
- **Appendix B.** The MCP entry now points to the current specification and the EMA extension. The OWASP Agentic Top 10 is added as an external reference.
- **Front matter.** The scope note is updated to match.

### Correction

Earlier editions said that EMA "is realized through an MCP Gateway." That mixed up a protocol extension with a deployment architecture. The two work together but are independent, and Chapter 5 now treats them separately. The error was descriptive: no requirement or Chapter 10 test depended on it. Under REQ-068 it is therefore recorded as an erratum, not as a finding that requires a new verification test.

### Carried forward

The crosswalk shows that ASI09 (Human-Agent Trust Exploitation) has no dedicated threat class in this book. Whether it should get one is recorded as an open question under "Known items carried forward" in the Changelog. This revision does not decide it.

The historical Changelog that follows is kept as it was. This dated note summarizes the 2026-12-03 revision without rewriting earlier revision records.
