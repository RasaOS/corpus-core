# corpus-core

**Version:** 0.1.0 · `rasa.corpus.core` · public · template

The template every RasaOS **corpus** forks from (canon SA-038, ELEMENT_CONTRACT
§6a). A corpus holds data a brain uses, kept apart from what teaches the
brain. Use one when the material is large (about 100+ files or 10+ MB),
tabular or queried, grows on its own, has its own provenance, or is shared by
several brains.

| Path | What it is |
|---|---|
| `corpus.json` | The stores: `id`, `type` (`files` / `sqlite` / `postgres` / `vector`), `path` *or* `connection` (a secret's name), `access` (`read` / `write`), `description`; plus `entry_id` and `provenance`. |
| `data/` | The data for in-repo stores. |
| `content/skills/core-corpus/` | The skill telling brains how to use it. |
| `bin/init` | rasa.core's reference installer: read stores → `.rasa/corpora/<name>/` (gitignored), write stores → `corpora/<name>/` once, external stores never copied. |
| `bin/check-manifest` | Every file under `content/` is registered in `rasa.json`. |

## Making a corpus

1. Copy to `RasaOS/corpus-<name>`. Rename `core` → `<name>` in `rasa.json`, in `corpus.json` `name`, and in the skill folder and skill (`<name>-corpus`). Drop `rasa.template`.
2. Replace `data/` and the stores. Other store shapes:
   - `{ "id": "atlas", "type": "sqlite", "path": "data/atlas.db", "schema": "data/schema.sql", "description": "…" }`
   - `{ "id": "live", "type": "postgres", "connection": "MY_DB_URL", "access": "write", "description": "…" }` (never a URL or credential)
   - `{ "id": "search", "type": "vector", "path": "data/index/", "description": "…" }`
3. Brains that use it declare `{ "name": "<name>", "purpose": "…" }` in their `rasa.corpora`.
4. Gate: `<rasa.core checkout>/content/bin/rasa check --root .` must pass. Tag `v<VERSION>`.
