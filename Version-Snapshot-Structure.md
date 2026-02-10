# Version Snapshot Structure

Each version is stored in a deterministic folder named by the **version creation timestamp**:

```
snapshots/
  <version_timestamp>/
    snapshot.json # Metadata for version
    elements.json # Metadata for elements
    img/ # Shaded images for assembly elements
```

### Example

```
snapshots/
  20260209_053125/
    snapshot.json
    elements.json
    img/
      67cc15177a87419bc84dbe56_view1.png
      67cc15177a87419bc84dbe56_view2.png
```

**Notes:**

- Avoids ambiguity from user-defined version names
- Supports idempotency — re-running the pipeline will not create duplicates
- Provides a clear structure for future Git commits or CI/CD integration