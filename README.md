# Satan's Annex cache

Game cache downloads for the Satan's Annex desktop client. Each release `cache-<version>` holds:

- `desktop-cache.json.gz`: the manifest (files as 1 MiB chunks with SHA-1 hashes)
- `desktop-cache.pack`: the chunks

The client downloads only the chunks it is missing. Published by `scripts/publish-cache.ps1` in the client repository.
