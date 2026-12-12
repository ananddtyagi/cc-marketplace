---
description: Quote USPS carrier routes, proof designs, and mail physical postcards, letters, Certified Mail, checks, or EDDM drops via MCPMails (https://mcpmails.com/mcp).
---

# MCPMails Physical USPS Mail & Agent Email

Connect the Streamable HTTP MCP server:

```bash
claude mcp add --transport http mcpmails https://mcpmails.com/mcp
```

Install the 3 Agent Skills (`mcpmails-physical`, `mcpmails-hyper-abm`, `mcpmails-bespoke-negotiator`):

```bash
npx skills add FlicLabs/mcpmails-mcp
```

- Upstream repo: https://github.com/FlicLabs/mcpmails-mcp
- Documentation: https://mcpmails.com/docs
