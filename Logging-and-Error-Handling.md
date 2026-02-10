### All logs
- Stored in `logs/` to preserve history
- Successful API calls for versioning yield `<timestamp>.json`
- (Other successful API calls yield artifacts in `logs/`)
- Failures yield `<optional_information>_<timestamp>.error.json`

### Offline Mode
- Skips API fetches
- Loads the last successful log
- Allows pipeline to continue despite network/API failures
