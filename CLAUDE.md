# Forma-Test

## Sculta (3D modeling)

- Default model unit is **millimetres**. Start every Sculta-Pipe script with `units("mm")`
  (CLI: `sculta eval --unit mm`), so `.3mf`/`.step` declare mm. `.glb` is always scaled to metres.
- Dimensions in scripts are therefore in mm (e.g. `box(40, 30, 5)` is 40x30x5 mm).
- MCP server is configured in `.mcp.json`; usage rules are in `.claude/skills/forma/SKILL.md`.
