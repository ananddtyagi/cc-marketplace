---
description: Run 36 deterministic audio mastering, EBU R128 LUFS metering, Track Report, BPM/key, split sheet, royalty CSV audit, DJ & guitar rig tools via Bump Tools MCP (https://tools.bump.fm/api/mcp).
---

# Bump Tools — Artist Audio & Rig MCP (36 Tools + 8 Agent Skills)

Connect the Remote Streamable HTTP MCP server (`fm.bump.tools/bump-tools`, v3.1.0):

```bash
claude mcp add --transport http bump-tools https://tools.bump.fm/api/mcp \
  --header "Authorization: Bearer YOUR_BUMP_ARTIST_MCP_TOKEN"
```

Or install all 8 modular Agent Skills (`bump-tools-mcp`, `bump-mastering-release`, `bump-royalty-music-business`, `bump-mix-audio-repair`, `bump-production-songwriting`, `bump-dj-live-stage`, `bump-guitar-hardware-rig`, `bump-promo-clips-editing`):

```bash
npx skills add BumpIntoPresent/bump-tools-mcp
```

- Upstream repository: https://github.com/BumpIntoPresent/bump-tools-mcp
- Connect portal & free Bearer token / OAuth 2.1: https://tools.bump.fm/mcp
- 36 free browser-local web studio tools: https://tools.bump.fm
