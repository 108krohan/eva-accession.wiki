dbSNP and EVA represent data differently, so it is necessary to transform dbSNP data in order to be able to ingest it into the EVA.

# Main import stages
1. [Preparing input](https://github.com/108krohan/eva-accession/wiki/Import-accessions-from-dbSNP-2.0#1-preparing-input)
2. [Build data model](https://github.com/108krohan/eva-accession/wiki/Import-accessions-from-dbSNP-2.0#2-build-data-model)
3. [Replace contig with Genbank accession](https://github.com/108krohan/eva-accession/wiki/Import-accessions-from-dbSNP-2.0#3-replace-contig-with-genbank-accession)
4. [Storing the results](https://github.com/108krohan/eva-accession/wiki/Import-accessions-from-dbSNP-2.0#4-storing-the-results)

![index](https://user-images.githubusercontent.com/13679243/62546249-c3188700-b880-11e9-8bd5-1e4f7297ee71.jpeg)

---
## 1. Preparing input

The EVA only stores a subset of information held in dbSNP.
The pipeline expects a new-line delimited JSON BZ2 file as the input source. This is the format of the latest human chromosome data available at NCBI ([link](https://ftp.ncbi.nih.gov/snp/latest_release/JSON/)).

- **Input location** [ftp/NCBI/latest_release/JSON](https://ftp.ncbi.nih.gov/snp/latest_release/JSON/)
- **Input type** New line delimited JSON
- **Sample input parameters** via `application.properties`

```
spring.batch.job.names=IMPORT_DBSNP_JSON_VARIANTS_JOB

# DbSNP JSON input source
parameters.input=input=src/test/resources/input-files/test-dbsnp.json.bz2
# Reference sequence accession
parameters.assembly=GhChr38.p13

parameters.chunkSize=500
parameters.forceRestart=false

# MongoDB for storing imported accessions
spring.data.mongodb.host=localhost
spring.data.mongodb.port=27017
spring.data.mongodb.authentication-database=admin
spring.data.mongodb.username=username
spring.data.mongodb.password=password
spring.data.mongodb.database=

mongodb.read-preference=primaryPreferred
```
JSON Schema: [link](https://docs.google.com/spreadsheets/d/1mztm11rHi12eucm9BFMoTFQ5qFVExeLTHm8diClGRNU/edit#gid=0)

## 2. Build data model

From each JSON line in the New-line delimited JSON `.json.bz2` file, 1 clustered variant is generated. The clustered variant is wrapped in a `DbsnpClusteredVariantEntity` class. The pipeline makes use of the **Jackson** library to parse the JSON documents.

### Clustered Variant (RefSnp or RS)

Periodically, all submitted variants are compared, and for all those that share taxonomy, reference sequence, contig or chromosome, start position and variant class; a clustered variant is created to relate those submitted variants.

Below there is a list of the fields of a clustered variant:

#### Accession
Integer (64 bits). Numeric identifier for a clustered variant. This field stores the rs IDs.

#### Taxonomy accession
Integer. Because this pipeline is only for human, this field is set to a constant. The constant is `9606` (for human). [source](https://www.ncbi.nlm.nih.gov/taxonomy)

#### Assembly accession
String. The clustered variant is mapped against this reference assembly.

#### Contig
String. GenBank contig accession if available, otherwise RefSeq contig accession.

#### Start
Integer (64 bits). 1-base position of the variant.

**Note** JSON is 0 base. So 1 is added at the time of processing to make clustered variant data in accordance with the EVA.

### Type
VariantType. Mapping

| dbSNP 2.0       | EVA                    |
|:---------------:|:----------------------:|
| SNV             | SNV                    |
| MNV             | MNV                    |
| INS             | INS                    |
| DEL             | DEL                    |
| DELINS          | INDEL                  |
| IDENTITY        | NO_SEQUENCE_ALTERATION |

dbSNP and EVA use different variant classifications: EVA uses the Sequence Ontology, whereas dbSNP has its own classification. However, they are similar enough so that we can do a mapping and not lose any information.

#### Created Date
Date stored in `LocalDateTime` format. The date in JSON document is of format: `ISO-8601` with pattern as `yyyy-MM-d'T'HH:mm'Z'`

If any given JSON document does not have any **preferred top level placement** information present, the processor returns a null to the writer. Returning null indicates that the item should not be written out. [source](https://docs.spring.io/spring-batch/trunk/reference/html/domain.html#domainItemProcessor) 

Table summary of field derivation:

| Field              | JSON tree                                                       |
|:------------------ |:----------------------------------------------------------------|
| Accession          | refsnp_id                                                       |
| Taxonomy accession | 9606                                                            |
| Assembly accession | primary_snapshot_data > placements_with_allele (list) > placement_annot > seq_id_traits_by_assembly (list - 1st element) > assembly_accession                    |
| Contig             | primary_snapshot_data > placements_with_allele (list) > alleles (list - 1st element) > allele > spdi > seq_id                                                                          |
| Start              | primary_snapshot_data > placements_with_allele (list)  > alleles (list - 1st element) > allele > spdi > position                                                                      |
| Type               | primary_snapshot_data > variant_type                            |
| Created date       | create_date                                                     |

Logic of derivation similar to Ensembl script ([source](https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl#L331))

Also referenced NCBI DBSNP python JSON parsing program ([source](https://github.com/ncbi/dbsnp/blob/master/tutorials/rsjson_demo.py))

## 3. Replace contig with Genbank accession
Contig Refsnp accessions of the clustered variants are replaced with associated Genbank accessions in this step. If no matching Genbank accession found for the contig, the contig name is retained.

## 4. Storing the results
Clustered Variants are finally stored in mongoDb database. The collection they go to is `dbsnpClusteredVariantEntity`.

---
## References
- Schema [link](https://docs.google.com/spreadsheets/d/1mztm11rHi12eucm9BFMoTFQ5qFVExeLTHm8diClGRNU/edit#gid=0)
- NCBI dbsnp 2.0 Schema API spec [link](https://api.ncbi.nlm.nih.gov/variation/v0/)
- NCBI ftp input [link](https://ftp.ncbi.nih.gov/snp/latest_release/JSON/)
- NCBI JSON python parsing program [link](https://github.com/ncbi/dbsnp/blob/master/tutorials/rsjson_demo.py)
- Ensembl script [link](https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl#L331)
- Assembly Report URL [link](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.38/)

---
# Appendix

## Testing
The testing file that unit tests make use of has 25 documents in total - with 5 clustered variant ND JSON lines of each variant type. The following assumptions have been tested and verified for all the chromosomes in NCBI FTP:
- All the `position` and `seq_id` fields in `primary_snapshot_data > placements_with_allele > alleles` are the same across all the array entries for a given RS ID regardless of the variant type
- 'is_ptlp' (primary top level placement) will be true for only 1 document inside `primary_snapshot_data`
- Test results analysis verified against Ensembl results. Source: [Schema](https://docs.google.com/spreadsheets/d/1mztm11rHi12eucm9BFMoTFQ5qFVExeLTHm8diClGRNU/edit#gid=0) > Samples Sheet