# UniProtKB Parquet

[![CI](https://github.com/ebi-uniprot/uniprot-parquet/actions/workflows/ci.yml/badge.svg)](https://github.com/ebi-uniprot/uniprot-parquet/actions/workflows/ci.yml)

UniProtKB as Parquet tables, which DuckDB, Polars, pandas, Spark, R and any other Parquet reader can query. The tables hold all of UniProt's data: every entry can be rebuilt exactly. Releases are on Hugging Face as [`uniprot/uniprotkb-parquet`](https://huggingface.co/datasets/uniprot/uniprotkb-parquet) (beta).

This repository holds this guide, a single-file DuckDB client (`uniprot_parquet.py`) and its plain-SQL equivalent (`setup_views.sql`). Both add views and helper macros over the tables.

## Quick start

```bash
pip install -U duckdb
curl -LO https://huggingface.co/datasets/uniprot/uniprotkb-parquet/resolve/2026_04/2026_04/uniprot_parquet.py
```

```python
from uniprot_parquet import connect

con = connect("hf://datasets/uniprot/uniprotkb-parquet@2026_04/2026_04/lake")   # queries over the network, no download
con.sql("SELECT accession, gene_primary, protein_name_primary FROM entries WHERE organism_id = 9606 LIMIT 5").show()
```

The first `connect()` over the network takes 15–30 seconds. `@2026_04` pins the release's git tag. To work offline, see [Download](#download).

---

## Tables

Six tables, each split into a Swiss-Prot and a TrEMBL directory (`review_status=swissprot|trembl`, Hive partitioning):

| Table | Grain | Rows (2026_04) | Parquet (2026_04) |
| --- | --- | --- | --- |
| `entries` | One row per protein | 154.2M | 52.1 GB |
| `features` | One row per positional annotation | 642.6M | 7.6 GB |
| `xrefs` | One row per cross-reference | 2.57B | 21.5 GB |
| `comments` | One row per comment | 314.2M | 7.0 GB |
| `publications` | One row per citation | 175.9M | 1.8 GB |
| `accession_map` | One row per primary or secondary accession | 155.4M (1.18M secondaries) | 0.8 GB |

```
lake/
  entries/
    review_status=swissprot/entries_00001.parquet …
    review_status=trembl/entries_00001.parquet …
  features/  xrefs/  comments/  publications/  accession_map/   (same layout)
  manifest.json  datapackage.json  LICENSE  SHA256SUMS.txt  RELEASE.metalink
```

- **`features`, `xrefs`, `comments` and `publications`** have one row per element of the entry's `features`, `uniProtKBCrossReferences`, `comments` or `references` array. Each row carries the entry's `accession`, `reviewed` and `organism_id`, so most queries need no join.
- **`comments`** has a column for every key of every comment type (`commentType`, `texts`, `note`, `reaction`, `isoforms`, ...), NULL where a type lacks it. `text_value` joins a comment's `texts`.
- **`accession_map`** maps every primary and secondary accession to its entry's primary accession (see [Looking up by accession](#looking-up-by-accession)).

### Sort order and partitioning

- `entries` is sorted by `reviewed` (Swiss-Prot first), then `organism_id`, then `accession`. The other tables add their `*_index`, so an entry's rows keep UniProt's order.
- Parquet records each row group's minimum and maximum of these columns, so a filter on `organism_id` lets any engine skip most of the data. A filter on `accession` alone skips little: every row group's accessions span the alphabet.
- A Swiss-Prot-only read never opens a TrEMBL file. `reviewed` is also stored in every file.
- There is no organism partition: organisms differ hugely in size, and the sort already keeps each one together.

<details>
<summary>Column reference</summary>

Shortcut columns first, then the **source** columns. A source column appears only if some element of the input has that key. The release's `SCHEMA.md` lists every column with its type, source path and description.

**entries.** Shortcuts: `accession`, `id`, `reviewed`, `organism_id`, `organism_scientific_name`, `gene_primary` (one element per gene, NULL for a gene with only ORF or locus names), `protein_name_primary` (falls back to the submitted name for TrEMBL entries), `length`, `gene_synonym`, `alt_protein_names`, `ec` (every EC number of the entry, its domains and its chains, as in REST's `ec`), `division` (UniProt's FTP taxonomic division: `archaea`, `bacteria`, `fungi`, `human`, `invertebrates`, `mammals`, `plants`, `rodents`, `vertebrates`, `viruses`, `unclassified`), `go_id`, `go_terms` (`{id, aspect (P/F/C), term, evidence_type}`), `xref_dbs`, `proteome_id`, `keywordid`, `keyword`, `keyword_categories`, `date_created`, `date_modified`, `date_sequence_modified` (DATEs), `feature_count`, `xref_count`, `comment_count`, `reference_count`, `lit_pubmed_id` (distinct strings, numeric ids in numeric order first). **Source:** `sequence` (`value`, `length`, `molWeight`, `crc64`, `md5`), `entryType`, `primaryAccession`, `secondaryAccessions`, `uniProtkbId`, `entryAudit` (dates and versions as strings), `annotationScore`, `organism`, `organismHosts`, `proteinExistence`, `proteinDescription`, `genes`, `geneLocations`, `keywords`, `extraAttributes`.

**features.** Shortcuts: `accession`, `reviewed`, `organism_id`, `organism_scientific_name`, `length`, `feature_index`, `start_pos`, `end_pos`, `ligand_id`, `evidence_codes`. **Source:** `type`, `location` (`start` and `end` as `{value, modifier}`), `description`, `featureId`, `evidences`, `featureCrossReferences`, `ligand`, `ligandPart`, `alternativeSequence`.

**xrefs.** Shortcuts: `accession`, `reviewed`, `organism_id`, `xref_index`. **Source:** `database`, `id`, `properties` (`[{key, value}]`), `isoformId`, `evidences`.

**comments.** Shortcuts: `accession`, `reviewed`, `organism_id`, `comment_index`, `text_value` (the joined `texts[*].value`; NULL for types whose text is in `note`). **Source:** every key of every comment type: `commentType`, `texts`, `note` (stored as JSON, since its shape differs between types), `reaction`, `cofactors`, `interactions`, `subcellularLocations`, `isoforms`, `disease`, ...

**publications.** Shortcuts: `accession`, `reviewed`, `organism_id`, `reference_index`. **Source:** `referenceNumber`, `citation` (`citationType`, `id`, `title`, `authors`, `publicationDate`, `journal`, `citationCrossReferences`, ...), `referencePositions`, `referenceComments`, `evidences`.

**accession_map** (shortcuts only): `accession` (the lookup key; a secondary accession can map to more than one primary), `primary_accession` (an `entries.accession`), `is_primary`, `reviewed`, `organism_id` (both from the primary entry).

</details>

## Columns: UniProt's JSON, and shortcuts

Every table holds UniProt's JSON, one column per key, plus a few typed shortcut columns. **camelCase columns are UniProt's JSON keys; snake_case columns are shortcuts.**

- **Source columns** are the top-level keys of the table's JSON element (an entry, feature, cross-reference, comment or reference), named and nested as in UniProt's JSON. Read a field where UniProt puts it: a ligand's ChEBI id is `features.ligand.id`, a citation's title `publications.citation.title`, the sequence `entries.sequence.value`. DuckDB reads only the struct fields a query names.
- **Shortcut columns** are keys (`accession`, `reviewed`, `organism_id`, `*_index`), UniProt's default result columns, and values derived from several fields (`ec`, `go_terms`, `division`, ...). Their names and types are the same in every release, and `schema_version` versions them.

A shortcut that shares its name with a UniProt REST API return field (listed at `rest.uniprot.org/configure/uniprotkb/result-fields`) holds that field's value: `accession`, `id`, `reviewed`, `organism_id`, `gene_primary`, `gene_synonym`, `length`, `ec`, `go_id`, `keyword`, `keywordid`, `date_created`, `date_modified`, `date_sequence_modified`, `lit_pubmed_id` (as typed values: `reviewed` is a boolean, lists are arrays, dates are DATEs). Two names are the exception: REST's `feature_count` and `comment_count` give a count per type ("Chain (1); Domain (2)"), where the lake's give the number of rows. Other shortcuts have names REST does not use, because REST's nearest field holds something else: REST's `organism_name` is "Homo sapiens (Human)", and its `protein_name` lists every name.

**When UniProt changes its JSON**, the columns follow:

- A key added, removed or retyped: so is its column. The release's validation report lists the change.
- A key whose type differs between entries: its column is stored as JSON. In DuckDB, `->` and `->>` read it without a cast.
- A change a shortcut cannot follow (a field it needs disappears or changes shape): the build stops, so a shortcut never silently changes meaning.

**Subsets.** In a subset of UniProtKB (a test lake, a custom slice), a key that no entry has is not a column, so a query naming it (`geneLocations`, say) fails instead of returning NULL. Shortcuts are in every subset (NULL when their source is absent), as are the keys every element has: `features.type` and `location`, `xrefs.database` and `id`, `comments.commentType`, `publications.referenceNumber` and `citation`. `DESCRIBE <table>` or the release's `SCHEMA.md` shows what a lake holds.

## Lossless

An `entries` row's source columns are the entry's JSON. A child row's are one element of the entry's array, placed by its `*_index`. Every release is checked by rebuilding 1,000 Swiss-Prot and 1,000 TrEMBL entries from the tables and comparing them with the source, array order included. Key order, a `null` key versus a missing one, an empty array versus a missing one, and `5` versus `5.0` count as equal.

---

## Using the lake

### Python client

`uniprot_parquet.py` is one file, and its only dependency is DuckDB. `connect()` creates a view per table and seven helper macros, and loads DuckDB's httpfs extension for remote lakes.

Each release publishes the client it was built with, next to `lake/`. Use that copy: `main` follows the latest schema, and `connect()` warns when a lake's `schema_version` is not the one the client was written for (see [Schema versioning](#schema-versioning)).

```python
from uniprot_parquet import connect

con = connect("/data/uniprot/2026_04/lake")                                     # local
con = connect("hf://datasets/uniprot/uniprotkb-parquet@2026_04/2026_04/lake")   # remote; https:// and s3:// work too

con.sql("SELECT accession, gene_primary, protein_name_primary FROM entries WHERE organism_id = 9606 LIMIT 5").show()
con.sql("SELECT * FROM organism_features(9606, 'Domain')").show()
# One protein: look the accession up, then query with the keys the table is sorted on
con.sql("SELECT primary_accession, reviewed, organism_id FROM accession_map WHERE accession = 'P04637'").show()
con.sql("SELECT * FROM entries WHERE reviewed = true AND organism_id = 9606 AND accession = 'P04637'").show()
```

`connect()` returns a standard `duckdb.DuckDBPyConnection` and takes optional `memory_limit` and `threads`. It works on a partial download: a query on a table you did not download fails with a message naming the directory to fetch. `schema()`, `tables()`, `manifest()`, `datapackage()` and `files_for_organism_id()` describe a lake without scanning it.

### setup_views.sql

The same views and macros in plain SQL, for any DuckDB client. Replace `${BASE}` with the lake's path:

```python
import duckdb

con = duckdb.connect()
base = '/path/to/2026_04/lake'
with open('setup_views.sql') as f:
    con.sql(f.read().replace('${BASE}', base))
```

It needs all six tables, on a file system DuckDB can list: local, `s3://` or `hf://`, but not `https://`. For a partial download or an `https://` lake, use `connect()`.

### Helper macros

```sql
-- Annotation card for one protein (filters on accession alone, so it reads every
-- row group of entries: on a remote lake, use the two-step lookup below)
SELECT * FROM protein_card('P04637');
-- All transmembrane features for human
SELECT * FROM organism_features(9606, 'Transmembrane');
-- PDB and AlphaFold cross-references for human
SELECT * FROM organism_xrefs(9606, ['PDB', 'AlphaFoldDB']);
-- Function comments for mouse
SELECT * FROM organism_comments(10090, 'FUNCTION');
-- Entries joined with their features, for one organism
SELECT * FROM entries_with_features(9606) WHERE type = 'Signal';
-- Entries joined with their cross-references to some databases, for one organism
SELECT * FROM entries_with_xrefs(9606, ['PDB', 'Ensembl']);
-- Isoforms of a protein, from its ALTERNATIVE PRODUCTS comment
-- (filters on accession alone, like protein_card)
SELECT * FROM unnest_isoforms('P04637');
```

### Looking up by accession

A filter on `accession` alone reads every row group of the table. That is fine locally on `entries`, slow on the larger tables, and remotely means one HTTP request per row group: about 2,000 for `entries`, which can hit Hugging Face's rate limit. Instead, look the accession up in `accession_map`, then query with the values it returns:

```sql
-- step 1: look up (also the way to follow a secondary accession)
SELECT primary_accession, reviewed, organism_id FROM accession_map WHERE accession = 'P04637';
-- step 2: skips all but the row groups of that organism
SELECT * FROM entries  WHERE reviewed = true AND organism_id = 9606 AND accession = 'P04637';
SELECT * FROM features WHERE reviewed = true AND organism_id = 9606 AND accession = 'P04637';
```

Write step 1's values into step 2 as literals: DuckDB 1.5 does not skip row groups on values from a subquery or a join.

### Direct access (no client)

The lake is plain Parquet in directories, so any Parquet reader works:

```python
# Polars (detects the Swiss-Prot/TrEMBL directories; review_status is a string)
import polars as pl
df = pl.scan_parquet("lake/entries/").filter(pl.col("organism_id") == 9606).collect()

# pandas / PyArrow
import pandas as pd
df = pd.read_parquet("lake/entries/", filters=[("organism_id", "==", 9606)])

# DuckDB: ** reads both directories
import duckdb
duckdb.sql("SELECT * FROM read_parquet('lake/entries/**/*.parquet') WHERE organism_id = 9606")
# Swiss-Prot only: no TrEMBL file is opened
duckdb.sql("SELECT count(*) FROM read_parquet('lake/entries/review_status=swissprot/*.parquet')")

# PySpark
df = spark.read.parquet("lake/entries/")
df.filter(df.organism_id == 9606).show()
```

```r
# R (arrow)
library(arrow)
ds <- open_dataset("lake/entries/")
ds |> filter(organism_id == 9606) |> select(accession, protein_name_primary, length) |> collect()
```

- `lake/entries/*.parquet` matches nothing: the files are one directory down. Use `lake/entries/*/*.parquet` or `lake/entries/**/*.parquet`.
- Most readers add a `review_status` column (`'swissprot'` or `'trembl'`) from the directory name, next to the stored boolean `reviewed`. With `hive_partitioning = false` you get only the stored columns. The client's views keep only `reviewed`.

### Example queries

```python
from uniprot_parquet import connect
con = connect('/path/to/2026_04/lake')

# All human kinases
con.sql("""
    SELECT accession, gene_primary, protein_name_primary, ec
    FROM entries
    WHERE organism_id = 9606
      AND list_contains(keyword, 'Kinase')
""").show()

# Features of one protein, in UniProt's order
con.sql("""
    SELECT feature_index, type, start_pos, end_pos, description
    FROM features
    WHERE accession = 'P04637'
    ORDER BY feature_index
""").show()

# Comment fields by type: each key of a comment is a column (NULL where a type lacks it)
con.sql("""
    SELECT accession, commentType,
           texts[1].value                           AS text,
           subcellularLocations[1].location.value   AS location,
           reaction.name                            AS reaction
    FROM comments
    WHERE accession = 'P04637'
    ORDER BY comment_index
""").show()

# Publications by an author: citation fields are where UniProt puts them
con.sql("""
    SELECT accession, citation.title, citation.publicationDate
    FROM publications
    WHERE list_contains(citation.authors, 'Levitsky A.A.')
""").show()
```

---

## Download

Each release is a directory of [`uniprot/uniprotkb-parquet`](https://huggingface.co/datasets/uniprot/uniprotkb-parquet) (`2026_04/`, laid out as [below](#what-a-release-contains)) and a git tag of the same name. Pin the tag: the schema may change between releases (see [Schema versioning](#schema-versioning)).

There are three tiers (sizes for 2026_04):

- **entries** (53 GB), the place to start: `entries/`, `accession_map/` and the metadata files. It has accessions, organisms, genes, names, sequences, GO terms, keywords, PubMed ids and proteomes.
- **Swiss-Prot only** (0.7 GB): every table's `review_status=swissprot/` directory.
- **Full release** (91 GB).

```bash
pip install -U huggingface_hub     # the hf CLI
R=2026_04
META=(--include "$R/lake/*.json" --include "$R/lake/SHA256SUMS.txt" --include "$R/lake/RELEASE.metalink" --include "$R/lake/LICENSE")
# entries tier
hf download uniprot/uniprotkb-parquet --repo-type dataset --revision $R --local-dir . \
    --include "$R/lake/entries/*" --include "$R/lake/accession_map/*" "${META[@]}"
grep -E '  (entries|accession_map)/' $R/lake/SHA256SUMS.txt | (cd $R/lake && sha256sum -c --quiet)
# Swiss-Prot only
hf download uniprot/uniprotkb-parquet --repo-type dataset --revision $R --local-dir . \
    --include "$R/lake/*/review_status=swissprot/*" "${META[@]}"
# full release: lake/, SCHEMA.md, the client, the validation report, provenance.json
hf download uniprot/uniprotkb-parquet --repo-type dataset --revision $R --local-dir . --include "$R/*"
```

- Each `--include` takes one pattern, and `*` also matches `/`.
- **Check a download** with `(cd lake && sha256sum -c --quiet SHA256SUMS.txt)` for the whole lake, or with the `grep` form above for a tier (`'review_status=swissprot/'` for Swiss-Prot only).
- **Mirrors** should copy a release only once `RELEASE_COMPLETE` is there, as it is written last. `provenance.json` records the size and SHA-256 of every file next to `lake/`. It also lists `sorted.jsonl.zst`, the pipeline's JSON input, which is not published. 2026_04's provenance predates the client copies, so it does not list them.

---

## What a release contains

Each release is a full rebuild in its own directory. Other releases are not touched.

```
<release>/
  lake/                     the six tables, plus manifest.json, datapackage.json, LICENSE,
                            SHA256SUMS.txt and RELEASE.metalink
  SCHEMA.md                 every column, with its type, source path and description
  uniprot_parquet.py        the client this release was built and tested with
  setup_views.sql
  validation_report.txt     the validator's report (also as validation_report.json)
  provenance.json           the source data, pipeline commit, tool versions, run parameters,
                            row counts, and the size and SHA-256 of every file next to lake/
  RELEASE_COMPLETE          written last, only if validation passed and every file matches
                            its checksum
```

- **`manifest.json`** lists every Parquet file with its size, checksums and `organism_id` range, and every table's schema, row count, sort order, partitioning and keys. Tools and LLM agents can use it to find data and write correct joins without scanning files.
- **`datapackage.json`** is a [Frictionless Data Package](https://specs.frictionlessdata.io/data-package/): every column's type, nullability and description, primary and foreign keys, licence and provenance.
- **Parquet footers** record the release, `schema_version` and licence, and every column's description, category and source path.
- **`SHA256SUMS.txt`** (`sha256sum -c` format) covers the whole lake. **`RELEASE.metalink`** (Metalink 4) lists the same files with sizes and SHA-256 and MD5 hashes.
- **`LICENSE`** is the CC BY 4.0 text, headed with UniProtKB as the source, so a copied directory keeps its terms.

## Schema versioning

`schema_version` versions the shortcut columns and the layout, not UniProt's data. It is in `manifest.json`, `datapackage.json` and every Parquet footer. Current: 0.1.0.

**During the beta (0.x), any release may change the schema.** A breaking change bumps the minor version; anything else bumps the patch:

- **Minor (breaking):** a shortcut column renamed, removed or retyped; a table renamed or removed; a change to partitioning or sort order; a change in how NULLs and empty lists are stored.
- **Patch:** a shortcut column or table added; a new manifest key; a bug fix that changes values but not the schema; compression or file-size changes; documentation.

1.0.0 will end the beta. From then on, a breaking change bumps the major version, an addition the minor, and anything else the patch.

Source columns follow UniProt's JSON and do not change `schema_version`. Each release's validation report lists the tables and columns added, removed or retyped since the previous release. (`manifest.json`'s integer `version` is the version of the manifest's format.)

---

## This repository

This repository is exported from UniProt's pipeline, which builds the lake and is maintained separately. Changes made here directly are overwritten by the next export, so please [open an issue](https://github.com/ebi-uniprot/uniprot-parquet/issues) instead. Each release's `provenance.json` names the pipeline commit that built it. `tests/fixtures/lake/` is a 52-entry test lake built by the pipeline.

```bash
pip install "duckdb>=1.5" pytest
python -m pytest tests/ -v          # the client on the test lake, including every SQL example in this README
ruff check . && mypy                # lint and strict type checking (configured in pyproject.toml)
```

## Licence and citation

The client is MIT-licensed (`LICENSE`). UniProtKB data is CC BY 4.0: every lake includes the licence text, and every Parquet footer names it. To cite, see `CITATION.cff`: it covers this software, with the UniProt Consortium's current paper as the preferred citation.
