# WARNING
This project is under active development. Function names may change. This is an overview. For true current function names, parameters, etc, please examine the scripts directory.

## fetch_versions_from_api(document_id)
- Fetches all versions for the given Onshape document
- Returns JSON of version metadata
- Writes API response to `logs/<timestamp>.json`

## get_all_versions(log_file)
- Reads JSON log file
- Returns a list of all versions

## get_latest_version(versions)
- Returns the latest version from a list of versions

## archive_elements(version)
- Fetches element data for a given version
- Writes `elements.json` to snapshot folder

## generate_assembly_image(version, element)
- Fetches shaded images for an assembly element
- Writes images to `snapshots/<version_timestamp>/img/`
- Base64-decoded images
