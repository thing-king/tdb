# tdb
Lightweight local database and index system for storing and querying JSON `“Thing”` objects

Each project or user environment may host a scoped database hierarchy with automatic indexing

## Structure & Behavior
`tdb` manages a data root (`tdb/`) and a metadata file (`tdb.json`)

The `tdb/` directory contains all persistent stores:
 * `db_things` - serialized thing data
 * `db_hashes` - file hashes for change detection
 * `db_name_idx`, `db_desc_idx`, `db_path_idx` - tokenized indices for lookup

`tdb.json` defines metadata such as project dependencies:
```json
{ "dependencies": ["../other_project"] }
```
Dependencies are read-only databases merged into queries.

### `tdb init`
Running `tdb init` creates a local `tdb/` and `tdb.json`, isolating the project from the global `~/.tdb`

Without initialization, queries and stores use the global DB only.