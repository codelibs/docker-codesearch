# Upgrading

Steps for moving an existing Code Search deployment to a newer version. For a fresh install, see [README.md](README.md).

## Upgrading from Fess 15.10 to 15.11

The `main` branch of this repository now follows the in-development build of Fess 15.11.
**To stay on Fess 15.10, use the `15.10.x` branch** (`git fetch && git checkout 15.10.x`).

`.env` now pins `snapshot`, `bin/setup.sh` downloads `fess-ds-git` 15.11.0-SNAPSHOT and fetches
the codesearch theme from the `main` branch of fess-themes. After `git pull` (add
`-f compose-production.yaml` to the `docker compose` commands if you use it):

```bash
bash ./bin/setup.sh
docker compose -f compose.yaml pull
docker compose -f compose.yaml up -d
```

A snapshot build is not a release: back up the data before you move an existing environment to it.
See the [Fess UPGRADING.md](https://github.com/codelibs/fess/blob/main/UPGRADING.md) for what changes in 15.11.

### Update the Git data stores

`bin/register_github.sh` wrote two settings into the data stores which it now writes differently. It
does not change a data store that already exists.

* Parameter: `delete_old_docs=false`. The first crawl on 15.11 indexes each repository as a whole
  again, and with this line it keeps the old documents of files which were renamed or deleted since the
  last crawl. Delete the line.
* Script: `digest=author.toExternalString()`. A result without a matching line, such as a file name
  match, shows the digest as its snippet, so searchers saw the author's e-mail address. Change the line
  to `digest=author.getName()`.

Once Fess is up on 15.11, and before the next crawl, open each Git data store on
[http://localhost:8080/admin/dataconfig/](http://localhost:8080/admin/dataconfig/) and make both
changes. Do not delete `delete_old_docs=false` while you are still on 15.10. If a crawl has already run
on 15.11, run `bash ./bin/setup.sh` again to get the current `fess-ds-git` and
`docker compose -f compose.yaml up -d --force-recreate fess01`, then make both changes, delete the
`prev_commit_id` line from Parameter as well, and run the crawl again.

## Upgrading from Fess 15.9 to 15.10

`.env` now pins Fess 15.10.0, and `bin/setup.sh` downloads `fess-ds-git` 15.10.0 and fetches the codesearch theme from the `15.10.x` branch of fess-themes. After `git pull` (add `-f compose-production.yaml` to the `docker compose` commands if you use it):

```bash
bash ./bin/setup.sh
docker compose -f compose.yaml pull
docker compose -f compose.yaml up -d
bash ./bin/verify.sh   # once Fess is up
```

OpenSearch moves from 3.9.0 to 3.10.1 (`OPENSEARCH_VERSION`). `docker compose pull` and `docker compose up -d` open the existing data volume as it is: the indices and the search results are unchanged, and no reindex or re-crawl is needed. A volume that 3.10.1 has opened cannot be opened by 3.9.0 again, so copy the volume first if you may need to go back.

## Upgrading from Fess 15.8 to 15.9

Fess 15.9 moved the Groovy script engine out of core into the `fess-script-groovy` plugin and made JavaScript the default script type. An upgrade does not rewrite stored settings, so a 15.8 install keeps Groovy on all of its scheduled jobs, and the data configs `register_github.sh` created on 15.8 carry no `script_type` — which also means Groovy. This deployment does not install `fess-script-groovy` (the `WEB-INF/plugin` bind mount hides the copy baked into the image, and `setup.sh` removes plugin jars it did not download), so on 15.9 those settings cannot run: the Default Crawler ends with `fail`, and `fess.log` shows `Settings use the script engine groovy, which is not registered` at startup and `groovy is not found` per job.

Switch them to JavaScript once, right after the upgrade:

```bash
# 1. check out the 15.9.x branch of this repository (git checkout 15.9.x), then
bash ./bin/setup.sh
docker compose -f compose.yaml up -d
# 2. once Fess is up (the documents in the index are kept as they are)
bash ./bin/migrate-to-javascript.sh --dry-run   # lists what would change
bash ./bin/migrate-to-javascript.sh
docker compose -f compose.yaml restart fess01   # optional: clears the startup warning
```

`migrate-to-javascript.sh` uses `fessctl` (same `FESS_ENDPOINT` / `FESS_ACCESS_TOKEN` as above) and:

* sets every scheduled job whose script type is Groovy to JavaScript. The two Groovy-only constructs in the bundled 15.8 jobs are rewritten on the way — the `1000L` long literal in *Thumbnail Purger* and the `org.opensearch` package Fess 15.9 renamed in *Index Exporter* — so the result is the job set Fess 15.9 ships;
* adds `script_type=javascript` to the Parameter of every data config that has none (or `groovy`). The handler script `register_github.sh` writes is valid JavaScript as is.

It prints every setting it changes. A job or handler script you customized with other Groovy syntax is switched as well and has to be rewritten by hand. The alternative is to keep Groovy: add `fess-script-groovy` to `fess_plugins` in `setup.sh`. On 15.9, `register_github.sh` records `script_type=javascript` itself, so repositories registered after the upgrade need nothing.

## Re-indexing after an upgrade

The schema and fields referred to below are described under [Index schema](README.md#index-schema-fess_indices_codesearch) in the README.

> **Existing indexes**: analyzer and mapping changes to this schema apply only to a newly created index. After updating from a version whose language analyzers lacked `line_number_filter`, run **Reindex** on [http://localhost:8080/admin/maintenance/](http://localhost:8080/admin/maintenance/) (it rebuilds the index from the current schema and keeps the documents), or delete the `fess.*` indices, restart `fess01` and re-crawl.

> **Re-index after a major version bump**: a Fess or OpenSearch major upgrade can change the index format. If search returns errors or stops returning results after upgrading, re-crawl your repositories with `fessctl scheduler start default_crawler` to rebuild the index. An index created by an older version keeps its original mapping — Fess applies a mapping only to an index that has none yet — so an in-place upgrade will not pick up the fields above until the index is rebuilt.
