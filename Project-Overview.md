# Project Overview

**Onshape Git Sync** is a Python-based pipeline that connects an Onshape document to a local archive, enabling version tracking, snapshotting, and assembly imaging.

### Goals

- Fetch all versions of a given Onshape document
- Archive API responses and version metadata
- Create deterministic, timestamp-based snapshots
- Discover assembly elements per version
- Generate shaded assembly images
- Support offline mode and robust logging

### Workflow

1. **Fetch versions** from the Onshape API (or load last good log in offline mode)
2. **Archive the response** to `logs/<timestamp>.json`
3. **Create snapshot folders** per version
4. **Archive elements** (`elements.json`) for each version
5. **Generate assembly images** in `snapshots/<timestamp>/img/`

