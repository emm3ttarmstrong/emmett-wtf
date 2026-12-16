# Rive prototypes

Gotchas for building and rigging Rive prototypes in `emmett.wtf`. See `prototypes/search-party/art/` (`rive-client.mjs` and `rig.mjs`) for a working MCP client and rig script.

- **MCP server availability**: Rive Early Access serves its MCP at `http://localhost:9791/mcp` only while the desktop app is open with a file loaded, and the MCP cannot create or open a file.
- **Sandboxed file transfer**: The Rive editor is sandboxed, so upload and export go through the MCP as base64.
- **SVG import pivots**: SVG import centres every group's origin on its bounding box, so move pivots after import.
- **World positions before first frame**: Rive's computed world positions read as zero until the editor has drawn a frame, so calculate positions from the layer hierarchy.
- **Data-binding units**: Bound scales are percentages, bound rotations are degrees, and bound opacity is 0 to 1.
- **Container origin before binding**: A bound `x` or `y` is measured from the parent's origin, which SVG import places at the middle of the parent's contents. Move a container's origin to the artboard corner before binding its children.
