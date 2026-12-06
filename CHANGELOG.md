# Changelog

## 1.5.0

- `secrets-service` 1.0.0 (`secrets/v1`, `ghcr.io/keystone-codes/keystone-secrets:0.3.0`).
- `atlassian`, `notion`, `tavily`, `yandex-tracker`, and `yandex-wiki` `2.0.0` on `stdio-box` 0.4.0: ES256 identity (requires `KEYSTONE_MCP_IDENTITY_SIGNING_KEY` and gateway service name in `KEYSTONE_MCP_ALLOWED_HOSTS`); optional shared secrets store.
- Credential store: accounts kept by 1.1.x are not moved; enter them again after the upgrade.
- Requires `keystonectl` 0.3.0.
- Catalog tag `v1.5.0`.

## 1.4.3

- `file-mcp` 1.0.4: `apt` 2.6.2 in the image (CVE-2026-109518).
- `atlassian` and `yandex-wiki` 1.1.4, `notion`, `tavily` and `yandex-tracker` 1.1.3 on `stdio-box` 0.3.3 (`ghcr.io/keystone-codes/stdio-box:0.3.3`): `apt` 2.6.2 in the box image (CVE-2026-109518). Image only; no dependency changes in packages.
- No credential store migration.
- Catalog tag `v1.4.3`.

## 1.4.2

- `atlassian` and `yandex-wiki` 1.1.3 on `stdio-box` 0.3.2 (`ghcr.io/keystone-codes/stdio-box:0.3.2`): `joserfc` 1.7.7 (GHSA-9pg5-8c7x-5hfx) now reaches the running box.
- `notion`, `tavily` and `yandex-tracker` 1.1.2: image 0.3.2 only.
- No credential store migration.
- Catalog tag `v1.4.2`.

## 1.4.1

- `file-mcp` 1.0.3: `joserfc` 1.7.7 (GHSA-9pg5-8c7x-5hfx).
- `atlassian` 1.1.2 and `yandex-wiki` 1.1.2 lock `joserfc` 1.7.7. On `stdio-box` 0.3.1 they still install 1.7.5, because the box takes package dependencies from the image. Use 1.1.3 from catalog 1.4.2.
- Catalog tag `v1.4.1`.

## 1.4.0

- `file-mcp` 1.0.2: `fastmcp` 4.1.4 and `authlib` 1.9.1 (security fixes); integration tests run in CI.
- `hello-upstream` 1.0.2: `mcp` 1.30.0 and `certifi` 2026.10.23; reproducible requirements.
- `minio` 1.0.2: the server runs as uid 10001 (a data volume created by an earlier version is handed over on first start), OS packages updated, the image carries a NOTICE with the MinIO and mc source tags. `minio` 1.0.0 is removed: its images have no license text. An installed 1.0.0 keeps working and can be upgraded.
- Version `1.1.1` of the five `stdio-box` credential boxes (`atlassian`, `notion`, `tavily`, `yandex-tracker`, `yandex-wiki`): built from `stdio-box` 0.3.1 (`ghcr.io/keystone-codes/stdio-box:0.3.1`, `mcp` 1.30.0, image security updates). `atlassian` and `yandex-wiki` take `fastmcp` security fixes, `notion` moves to `@notionhq/notion-mcp-server` 2.6.0, `tavily` overrides vulnerable transitive npm packages; `yandex-tracker` changes only the image. No credential store migration.
- Catalog tag `v1.4.0`.

## 1.3.0

- New version `1.1.0` of the five `stdio-box` credential boxes (`atlassian`, `notion`, `tavily`, `yandex-tracker`, `yandex-wiki`): built from `stdio-box` 0.3.0 (`ghcr.io/keystone-codes/stdio-box:0.3.0`). Adds `creds_desired_get`, `creds_desired_set`, and `creds_sync`; the latter two are `critical` and `requires_human_identity` in the package's `policy.example.yaml` — an API key or service account may not call them.
- Upgrading a box from `1.0.0` to `1.1.0` migrates its encrypted credential store to schema 4; `stdio-box` takes a backup before migrating (see the `stdio-box` CHANGELOG).
- `1.0.0` rows stay for rollback; the underlying upstream tool versions (mcp-atlassian 0.23.1, `@notionhq/notion-mcp-server` 2.5.2, tavily-mcp 0.2.22, `@fractalizer/mcp-server-yandex-tracker` 5.1.0, ya-wiki-mcp 0.3.1) are unchanged.
- Catalog tag `v1.3.0`.

## 1.2.0

- New packages `atlassian` (Jira and Confluence) and `notion` (Notion): credential boxes for stdio MCP servers, both from the `stdio-box` repository.
- Catalog tag `v1.2.0`.

## 1.1.0

- Docs: point README and CI at the published `keystonectl` 0.1.0 (PyPI/`v0.1.0` tag) instead of a pinned commit SHA.
- `check_refs.py` reads a package's manifest only from its `path`; it no longer falls back to the repository root.
- If an image reference carries a tag before the digest, `check_refs.py` verifies that tag instead of the package version; this lets several packages share one image.
- `minio` 1.0.1: images rebuilt with the AGPL-3.0 text at `/licenses` and the license label; new digests.
- `hello-upstream` 1.0.1: the manifest summary says three tools.
- `file-mcp` 1.0.1: the manifest no longer calls the published digest a placeholder.
- Catalog tag `v1.1.0`.

## 1.0.0

- Catalog `keystone-codes` with four packages: `file-mcp`, `hello-upstream`, and resource providers `minio` (s3/v1) and `postgres` (postgres/v1).
- Bundle `minimal` installs `file-mcp` only; resource providers are offered by the installer when a service declares `needs`.
