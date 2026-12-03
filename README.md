# UniProtKB Parquet

[![CI](https://github.com/ebi-uniprot/uniprotkb-parquet/actions/workflows/ci.yml/badge.svg)](https://github.com/ebi-uniprot/uniprotkb-parquet/actions/workflows/ci.yml)

UniProtKB as Parquet tables, which DuckDB, Polars, pandas, Spark, R and any other Parquet reader can query. The tables hold all of UniProt's data: every entry can be rebuilt exactly. Releases are on Hugging Face as [`uniprot/uniprotkb-parquet`](https://huggingface.co/datasets/uniprot/uniprotkb-parquet) (beta).

This repository holds this guide, a single-file DuckDB client (`uniprot_parquet.py`) and its plain-SQL equivalent (`setup_views.sql`). Both add views and helper macros over the tables.

We welcome feedback from everyone who uses the data, on GitHub or Hugging Face: see [Feedback](#feedback).

## Quick start

```bash
pip install -U duckdb
curl -LO https://raw.githubusercontent.com/ebi-uniprot/uniprotkb-parquet/v0.1/uniprot_parquet.py
```

```python
from uniprot_parquet import connect

con = connect("hf://datasets/uniprot/uniprotkb-parquet@2026_04/2026_04/lake")   # queries over the network, no download
con.sql("SELECT accession, gene_primary, protein_name_primary FROM entries WHERE organism_id = 9606 LIMIT 5").show()
```

The first `connect()` over the network takes 15–30 seconds. `@2026_04` pins the data release, and `v0.1` is the client for its schema (see [Releases](#releases)). To work offline, see [Download](#download).

---

## Tables

Six tables, each split into a Swiss-Prot and a TrEMBL directory (`review_status=swissprot|trembl`, Hive partitioning):

| Table | Description | Rows (2026_04) | File size (2026_04) |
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

### Column reference

Shortcut columns (snake_case) come first, then source columns (camelCase: UniProt's JSON keys). A source column is there only if some element of the input has that key. The descriptions follow the [UniProtKB user manual](https://www.uniprot.org/help/uniprotkb_manual), and each links to the help article it comes from. Each release's `SCHEMA.md` lists every column with its type and source path.

<details>
<summary><b>entries</b></summary>

| Shortcut column | Description | UniProt help |
| --- | --- | --- |
| `accession` | Primary (citable) accession number: a stable identifier, to be used to cite the entry (e.g. P05067) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `id` | Entry name: a mnemonic identifier (e.g. A4_HUMAN), not stable between releases | [Entry name](https://www.uniprot.org/help/entry_name) |
| `reviewed` | True if the entry was manually annotated and reviewed (Swiss-Prot), false if computer-annotated (TrEMBL) | [Entry status](https://www.uniprot.org/help/entry_status) |
| `organism_id` | NCBI taxonomic identifier (taxid) of the source organism (e.g. 9606) | [Taxonomic identifier](https://www.uniprot.org/help/taxonomic_identifier) |
| `organism_scientific_name` | Scientific name of the source organism | [Organism](https://www.uniprot.org/help/organism-name) |
| `gene_primary` | The 'Name' of each gene coding for the protein; NULL for a gene with only ordered locus or ORF names | [Gene names](https://www.uniprot.org/help/gene_name) |
| `protein_name_primary` | The recommended name (Swiss-Prot) or submitted name (TrEMBL) of the protein | [Protein names](https://www.uniprot.org/help/protein_names) |
| `length` | Number of amino acids in the canonical sequence | [Sequence length](https://www.uniprot.org/help/sequence_length) |
| `gene_synonym` | Gene name synonyms, across all genes | [Gene names](https://www.uniprot.org/help/gene_name) |
| `alt_protein_names` | Alternative names of the protein | [Protein names](https://www.uniprot.org/help/protein_names) |
| `ec` | Enzyme Commission (EC) numbers in the protein's names, including its domains' and chains', as in REST's `ec` | [Protein names](https://www.uniprot.org/help/protein_names), [Catalytic activity](https://www.uniprot.org/help/catalytic_activity) |
| `division` | Taxonomic division, derived from the lineage: `archaea`, `bacteria`, `fungi`, `human`, `invertebrates`, `mammals`, `plants`, `rodents`, `vertebrates`, `viruses` or `unclassified`. An approximation of the divisions of UniProt's FTP files, not yet checked against them | [taxonomic_divisions README](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/taxonomic_divisions/README) |
| `go_id` | Gene Ontology (GO) term IDs (e.g. GO:0005634) | [Gene Ontology (GO)](https://www.uniprot.org/help/gene_ontology) |
| `go_terms` | GO annotations as `{id, aspect, term, evidence_type}`; aspect is P (biological process), F (molecular function) or C (cellular component) | [Gene Ontology (GO)](https://www.uniprot.org/help/gene_ontology) |
| `xref_dbs` | Databases the entry has cross-references to (e.g. PDB, Ensembl) | [Cross-references section](https://www.uniprot.org/help/cross_references_section) |
| `proteome_id` | Proteome identifiers (UPIDs: 'UP' and 9 digits) of the proteomes the protein belongs to | [Proteome identifier](https://www.uniprot.org/help/proteome_id) |
| `keywordid` | Keyword IDs (e.g. KW-0418), from UniProtKB's controlled vocabulary | [Keywords](https://www.uniprot.org/help/keywords) |
| `keyword` | Keyword names (e.g. Kinase), in the same order as `keywordid` | [Keywords](https://www.uniprot.org/help/keywords) |
| `keyword_categories` | Keyword categories (e.g. Molecular function), in the same order as `keywordid` | [Keywords](https://www.uniprot.org/help/keywords) |
| `date_created` | Date of integration of the entry into UniProtKB (DATE) | [Entry history](https://www.uniprot.org/help/entry_history) |
| `date_modified` | Date of the last annotation modification ('Last modified'; DATE) | [Entry history](https://www.uniprot.org/help/entry_history) |
| `date_sequence_modified` | Date of the last sequence update (DATE) | [Entry history](https://www.uniprot.org/help/entry_history) |
| `feature_count` | Number of sequence annotations (features): the entry's rows in `features` | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `xref_count` | Number of cross-references: the entry's rows in `xrefs` | [Cross-references section](https://www.uniprot.org/help/cross_references_section) |
| `comment_count` | Number of general annotations (comments): the entry's rows in `comments` | [General annotation (Comments)](https://www.uniprot.org/help/general_annotation) |
| `reference_count` | Number of publications cited: the entry's rows in `publications` | [Publications section](https://www.uniprot.org/help/publications_section) |
| `lit_pubmed_id` | PubMed IDs of the publications cited, as strings | [Publications section](https://www.uniprot.org/help/publications_section) |

| Source column | Description | UniProt help |
| --- | --- | --- |
| `primaryAccession` | Primary (citable) accession number (the same as `accession`) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `secondaryAccessions` | Secondary accession numbers: those of entries merged into this one, or of an entry split into this and others | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `uniProtkbId` | Entry name (the same as `id`) | [Entry name](https://www.uniprot.org/help/entry_name) |
| `entryType` | Entry status: 'UniProtKB reviewed (Swiss-Prot)' or 'UniProtKB unreviewed (TrEMBL)' | [Entry status](https://www.uniprot.org/help/entry_status) |
| `entryAudit` | Entry history: dates of integration, last sequence update and last annotation modification, and the entry and sequence versions | [Entry history](https://www.uniprot.org/help/entry_history) |
| `annotationScore` | Annotation score, 1 to 5: a heuristic measure of the entry's annotation content, not of its accuracy | [Annotation score](https://www.uniprot.org/help/annotation_score) |
| `organism` | Source organism: scientificName, commonName, synonyms, taxonId, and its taxonomic lineage, most general first | [Organism](https://www.uniprot.org/help/organism-name), [Taxonomic lineage](https://www.uniprot.org/help/taxonomic_lineage) |
| `organismHosts` | Viral entries only: the host organisms the virus can infect | [Virus host](https://www.uniprot.org/help/virus_host) |
| `proteinExistence` | Type of evidence that supports the protein's existence (e.g. '1: Evidence at protein level'); says nothing of the sequence's accuracy | [Protein existence](https://www.uniprot.org/help/protein_existence) |
| `proteinDescription` | All names of the protein: recommendedName, alternativeNames, submissionNames, and those of its domains (includes) and chains (contains) | [Protein names](https://www.uniprot.org/help/protein_names) |
| `genes` | Names of the genes coding for the protein: geneName, synonyms, orderedLocusNames, orfNames | [Gene names](https://www.uniprot.org/help/gene_name) |
| `geneLocations` | Where the gene is encoded, when not in the main chromosome(s): hydrogenosome, mitochondrion, nucleomorph, a plastid or a plasmid | [Encoded in](https://www.uniprot.org/help/encoded_in) |
| `keywords` | Keywords: id, category, name, evidences | [Keywords](https://www.uniprot.org/help/keywords) |
| `sequence` | The canonical sequence: value (the amino acids), length, molWeight, and its crc64 and md5 checksums | [Sequences](https://www.uniprot.org/help/sequences), [Checksum](https://www.uniprot.org/help/checksum) |
| `extraAttributes` | countByCommentType, countByFeatureType, and uniParcId: the UniParc identifier (UPI) of the sequence | [UniParc identifier](https://www.uniprot.org/help/uniparc_id) |

</details>

<details>
<summary><b>features</b></summary>

| Shortcut column | Description | UniProt help |
| --- | --- | --- |
| `accession` | The entry's primary accession (`entries.accession`) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `reviewed` | True if the entry is reviewed (Swiss-Prot), false if unreviewed (TrEMBL) | [Entry status](https://www.uniprot.org/help/entry_status) |
| `organism_id` | NCBI taxonomic identifier (taxid) of the entry's source organism | [Taxonomic identifier](https://www.uniprot.org/help/taxonomic_identifier) |
| `organism_scientific_name` | Scientific name of the entry's source organism | [Organism](https://www.uniprot.org/help/organism-name) |
| `length` | Length of the entry's canonical sequence | [Sequence length](https://www.uniprot.org/help/sequence_length) |
| `feature_index` | Position in the entry's `features` array (0-based): `ORDER BY feature_index` gives UniProt's order |  |
| `start_pos` | Start position in the sequence (1-based, inclusive) | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `end_pos` | End position in the sequence (1-based, inclusive) | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `ligand_id` | Identifier (e.g. ChEBI) of the chemical entity a binding site binds; NULL for other features | [Binding site](https://www.uniprot.org/help/binding) |
| `evidence_codes` | Evidence codes (ECO IDs, e.g. ECO:0000269) of the feature's evidences | [Evidence](https://www.uniprot.org/help/evidences) |

| Source column | Description | UniProt help |
| --- | --- | --- |
| `type` | Feature type: a region or site of interest in the sequence (e.g. 'Domain', 'Binding site', 'Natural variant') | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `location` | `start` and `end` as `{value, modifier}`, and the isoform when not the canonical sequence | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `description` | Free-text description | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `featureId` | Feature identifier, for some types (e.g. PRO_ for chains, VAR_ for natural variants, VSP_ for alternative sequences) | [Sequence annotation (Features)](https://www.uniprot.org/help/sequence_annotation) |
| `evidences` | Evidences: evidenceCode, source, id | [Evidence](https://www.uniprot.org/help/evidences) |
| `featureCrossReferences` | Cross-references of the feature (e.g. dbSNP for a natural variant) | [Natural variant](https://www.uniprot.org/help/variant) |
| `ligand` | Binding sites: the chemical entity bound (name, id, label, note) | [Binding site](https://www.uniprot.org/help/binding) |
| `ligandPart` | Binding sites: the part of the ligand that binds (name, id, label, note) | [Binding site](https://www.uniprot.org/help/binding) |
| `alternativeSequence` | Natural variants, alternative sequences and mutagenesis: originalSequence and alternativeSequences | [Natural variant](https://www.uniprot.org/help/variant), [Alternative sequence](https://www.uniprot.org/help/var_seq), [Mutagenesis data](https://www.uniprot.org/help/mutagen) |

</details>

<details>
<summary><b>xrefs</b></summary>

| Shortcut column | Description | UniProt help |
| --- | --- | --- |
| `accession` | The entry's primary accession (`entries.accession`) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `reviewed` | True if the entry is reviewed (Swiss-Prot), false if unreviewed (TrEMBL) | [Entry status](https://www.uniprot.org/help/entry_status) |
| `organism_id` | NCBI taxonomic identifier (taxid) of the entry's source organism | [Taxonomic identifier](https://www.uniprot.org/help/taxonomic_identifier) |
| `xref_index` | Position in the entry's `uniProtKBCrossReferences` array (0-based) |  |

| Source column | Description | UniProt help |
| --- | --- | --- |
| `database` | The database cross-referenced (e.g. 'PDB', 'Ensembl', 'InterPro') | [Cross-references section](https://www.uniprot.org/help/cross_references_section) |
| `id` | The identifier in that database (e.g. '1ABC') | [Cross-references section](https://www.uniprot.org/help/cross_references_section) |
| `properties` | Database-specific properties, `[{key, value}]` | [Cross-references section](https://www.uniprot.org/help/cross_references_section) |
| `isoformId` | The isoform the cross-reference is specific to, where known | [Cross-references for isoform sequences](https://www.uniprot.org/help/isoform_crossreferences) |
| `evidences` | Evidences: evidenceCode, source, id | [Evidence](https://www.uniprot.org/help/evidences) |

</details>

<details>
<summary><b>comments</b></summary>

| Shortcut column | Description | UniProt help |
| --- | --- | --- |
| `accession` | The entry's primary accession (`entries.accession`) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `reviewed` | True if the entry is reviewed (Swiss-Prot), false if unreviewed (TrEMBL) | [Entry status](https://www.uniprot.org/help/entry_status) |
| `organism_id` | NCBI taxonomic identifier (taxid) of the entry's source organism | [Taxonomic identifier](https://www.uniprot.org/help/taxonomic_identifier) |
| `comment_index` | Position in the entry's `comments` array (0-based) |  |
| `text_value` | The `texts` values, joined; NULL for types whose text is in `note` | [General annotation (Comments)](https://www.uniprot.org/help/general_annotation) |

Source columns: every key of every comment type, NULL where a type lacks it.

| Source column | Description | UniProt help |
| --- | --- | --- |
| `commentType` | Type of general annotation (e.g. 'FUNCTION', 'DISEASE', 'SUBCELLULAR LOCATION') | [General annotation (Comments)](https://www.uniprot.org/help/general_annotation) |
| `texts` | Free-text paragraphs, `{value, evidences}` | [General annotation (Comments)](https://www.uniprot.org/help/general_annotation) |
| `note` | Notes, stored as JSON: their shape differs between types | [General annotation (Comments)](https://www.uniprot.org/help/general_annotation) |
| `molecule` | The isoform or chain the annotation applies to | [What is the canonical sequence? Are all isoforms described in one entry?](https://www.uniprot.org/help/canonical_and_isoforms) |
| `evidences` | Evidences: evidenceCode, source, id | [Evidence](https://www.uniprot.org/help/evidences) |
| `reaction` | The chemical reaction an enzyme catalyses: name, reactionCrossReferences (e.g. Rhea), ecNumber | [Catalytic activity](https://www.uniprot.org/help/catalytic_activity) |
| `physiologicalReactions` | The direction(s) in which the reaction occurs physiologically | [Catalytic activity](https://www.uniprot.org/help/catalytic_activity) |
| `cofactors` | Cofactors: non-protein substances the protein needs to be catalytically active | [Cofactor](https://www.uniprot.org/help/cofactor) |
| `interactions` | Binary protein-protein interactions, from IntAct | [Binary interactions](https://www.uniprot.org/help/binary_interactions) |
| `subcellularLocations` | Location and topology of the mature protein in the cell | [Subcellular location](https://www.uniprot.org/help/subcellular_location) |
| `events` | The biological events that generate the isoforms (e.g. 'Alternative splicing') | [Alternative products](https://www.uniprot.org/help/alternative_products) |
| `isoforms` | The isoforms: name, isoformIds, isoformSequenceStatus, sequenceIds | [Alternative products](https://www.uniprot.org/help/alternative_products) |
| `disease` | A disease associated with genetic variations in the protein: diseaseId, acronym, description, diseaseCrossReference (e.g. MIM) | [Involvement in disease](https://www.uniprot.org/help/involvement_in_disease) |
| `kineticParameters` | Kinetic parameters | [Biophysicochemical properties](https://www.uniprot.org/help/biophysicochemical_properties) |
| `phDependence` | pH dependence | [Biophysicochemical properties](https://www.uniprot.org/help/biophysicochemical_properties) |
| `temperatureDependence` | Temperature dependence | [Biophysicochemical properties](https://www.uniprot.org/help/biophysicochemical_properties) |
| `redoxPotential` | Redox potential | [Biophysicochemical properties](https://www.uniprot.org/help/biophysicochemical_properties) |
| `absorption` | Maximal absorption | [Biophysicochemical properties](https://www.uniprot.org/help/biophysicochemical_properties) |
| `method` | Mass spectrometry: the method | [Mass spectrometry](https://www.uniprot.org/help/mass_spectrometry) |
| `molWeight` | Mass spectrometry: the measured molecular weight | [Mass spectrometry](https://www.uniprot.org/help/mass_spectrometry) |
| `molWeightError` | Mass spectrometry: the error of the measured weight | [Mass spectrometry](https://www.uniprot.org/help/mass_spectrometry) |
| `locationType` | RNA editing: the type of the edited location | [RNA editing](https://www.uniprot.org/help/rna_editing) |
| `positions` | RNA editing: the edited positions | [RNA editing](https://www.uniprot.org/help/rna_editing) |
| `sequenceCautionType` | Sequence caution: the kind of difference from another sequence of the same gene (e.g. 'Erroneous initiation') | [Sequence caution](https://www.uniprot.org/help/sequence_caution) |
| `sequence` | Sequence caution: the other sequence's identifier (e.g. AAA83766.1) | [Sequence caution](https://www.uniprot.org/help/sequence_caution) |
| `resourceName` | Web resources: the name of a web resource relevant to the protein | [Web resources](https://www.uniprot.org/help/web_resource) |
| `resourceUrl` | Web resources: its URL | [Web resources](https://www.uniprot.org/help/web_resource) |
| `ftp` | Web resources: whether it is an FTP site | [Web resources](https://www.uniprot.org/help/web_resource) |

</details>

<details>
<summary><b>publications</b></summary>

| Shortcut column | Description | UniProt help |
| --- | --- | --- |
| `accession` | The entry's primary accession (`entries.accession`) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `reviewed` | True if the entry is reviewed (Swiss-Prot), false if unreviewed (TrEMBL) | [Entry status](https://www.uniprot.org/help/entry_status) |
| `organism_id` | NCBI taxonomic identifier (taxid) of the entry's source organism | [Taxonomic identifier](https://www.uniprot.org/help/taxonomic_identifier) |
| `reference_index` | Position in the entry's `references` array (0-based) |  |

| Source column | Description | UniProt help |
| --- | --- | --- |
| `referenceNumber` | Number of the reference in the entry's list | [Publications section](https://www.uniprot.org/help/publications_section) |
| `citation` | The publication: citationType, id, title, authors, publicationDate, journal, citationCrossReferences (e.g. PubMed, DOI), ... | [Publications section](https://www.uniprot.org/help/publications_section) |
| `referencePositions` | What the publication was cited for (e.g. 'NUCLEOTIDE SEQUENCE [MRNA]') | [On what basis are literature references inserted in UniProtKB/Swiss-Prot entries?](https://www.uniprot.org/help/literature_references) |
| `referenceComments` | The material studied: strain, tissue, plasmid, ... | [On what basis are literature references inserted in UniProtKB/Swiss-Prot entries?](https://www.uniprot.org/help/literature_references) |
| `evidences` | Evidences: evidenceCode, source, id | [Evidence](https://www.uniprot.org/help/evidences) |

</details>

<details>
<summary><b>accession_map</b> (shortcut columns only)</summary>

| Shortcut column | Description | UniProt help |
| --- | --- | --- |
| `accession` | Any primary or secondary accession number: the lookup key. A secondary accession maps to more than one primary when an entry was split | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `primary_accession` | The primary (citable) accession number it resolves to (`entries.accession`) | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `is_primary` | True when `accession` is the primary accession number | [Accession](https://www.uniprot.org/help/accession_numbers) |
| `reviewed` | True if the entry is reviewed (Swiss-Prot), false if unreviewed (TrEMBL) | [Entry status](https://www.uniprot.org/help/entry_status) |
| `organism_id` | NCBI taxonomic identifier (taxid) of the entry's source organism | [Taxonomic identifier](https://www.uniprot.org/help/taxonomic_identifier) |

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

Get the client for your release's schema from this repository's tags: `v0.1` for schema 0.1.x (see [Releases](#releases)). `v0.1` always holds the newest client for that schema, and `v0.1.0`, `v0.1.1`, ... are fixed versions to pin. `main` follows the latest schema. `connect()` warns when a lake's `schema_version` is not the one the client was written for, and names the tag to use.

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

The same views and macros in plain SQL, for any DuckDB client. Get it from the same tag as the client (`curl -LO https://raw.githubusercontent.com/ebi-uniprot/uniprotkb-parquet/v0.1/setup_views.sql`) and replace `${BASE}` with the lake's path:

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

## Releases

| Release | UniProtKB release | Schema | Client |
| --- | --- | --- | --- |
| [`2026_04`](https://huggingface.co/datasets/uniprot/uniprotkb-parquet/tree/2026_04/2026_04) | 2026_04 | 0.1.0 | [`v0.1`](https://github.com/ebi-uniprot/uniprotkb-parquet/tree/v0.1) |

Each release is a git tag of the Hugging Face dataset, and its schema is in its `lake/manifest.json`. The examples in this guide use the latest release; for another, change `2026_04`. To list the releases from Python: `huggingface_hub.list_repo_refs("uniprot/uniprotkb-parquet", repo_type="dataset").tags`.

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
  uniprot_parquet.py        2026_04 only: copies of the client it was built with (v0.1);
  setup_views.sql           later releases name their client in provenance.json instead
  validation_report.txt     the validator's report (also as validation_report.json)
  provenance.json           the source data, pipeline commit, tool versions, run parameters,
                            row counts, the client (version, tag, SHA-256), and the size and
                            SHA-256 of every file next to lake/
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

## Feedback

The lake is in beta, and your feedback shapes it: questions, problems, columns you expected but couldn't find, queries that were slow or awkward, values that don't match the UniProt website or REST API, and ideas. Use whichever site you prefer:

- **GitHub:** [issues](https://github.com/ebi-uniprot/uniprotkb-parquet/issues) for bugs and requests, [discussions](https://github.com/ebi-uniprot/uniprotkb-parquet/discussions) for questions and ideas.
- **Hugging Face:** the dataset's [Community tab](https://huggingface.co/datasets/uniprot/uniprotkb-parquet/discussions).

## This repository

This repository is exported from UniProt's pipeline, which builds the lake and is maintained separately. Changes made here directly are overwritten by the next export, so please suggest changes through an [issue](https://github.com/ebi-uniprot/uniprotkb-parquet/issues) instead. Each release's `provenance.json` names the pipeline commit that built it. `tests/fixtures/lake/` is a 52-entry test lake built by the pipeline.

```bash
pip install "duckdb>=1.5" pytest
python -m pytest tests/ -v          # the client on the test lake, including every SQL example in this README
ruff check . && mypy                # lint and strict type checking (configured in pyproject.toml)
```

## Licence and citation

The client is MIT-licensed (`LICENSE`). UniProtKB data is CC BY 4.0: every lake includes the licence text, and every Parquet footer names it. To cite, see `CITATION.cff`: it covers this software, with the UniProt Consortium's current paper as the preferred citation.
