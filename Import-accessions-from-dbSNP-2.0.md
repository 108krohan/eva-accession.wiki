dbSNP and EVA represent data differently, so it is necessary to transform dbSNP data in order to be able to ingest it into the EVA.

## Main import stages
1. [Preparing input](https://github.com/108krohan/eva-accession/wiki/Import-accessions-from-dbSNP-2.0/#preparing-input)
2. Build data model
3. Replace contig with Genbank accession
4. Storing the results

---
### 1. Preparing input

Input location: [ftp/NCBI/latest_release/JSON](https://ftp.ncbi.nih.gov/snp/latest_release/JSON/)
Input type: New line delimited JSON

Input parameters `Application.properties`:

```
spring.batch.job.names=IMPORT_DBSNP_JSON_VARIANTS_JOB

# DbSNP JSON input source
parameters.input=
# Reference sequence accession
parameters.assembly=

parameters.chunkSize=
parameters.forceRestart=false

# MongoDB for storing imported accessions
spring.data.mongodb.host=
spring.data.mongodb.port=
spring.data.mongodb.authentication-database=
spring.data.mongodb.username=
spring.data.mongodb.password=
spring.data.mongodb.database=

mongodb.read-preference=primaryPreferred
```
JSON Schema: [link](https://docs.google.com/spreadsheets/d/1mztm11rHi12eucm9BFMoTFQ5qFVExeLTHm8diClGRNU/edit#gid=0)

### 2. Build data model

From each JSON in the New-line delimited JSON `.json.bz2` file, 1 clustered variant is generated. The clustered variant is wrapped in a `DbsnpClusteredVariantEntity` class. 

Following key fields are derived: 
- Contig
- Start **Note** EVA is 1 base, JSON is 0 base. So add 1 to the JSON co-ordinate
- Created date
- Assembly accession
- Taxonomy accession (9606 for human)
- Type (One of EVA Variant Types)

### 3. Replace contig with Genbank accession

Contig Refsnp accessions are replaced with associated Genbank accessions in this step.

### 4. Storing the results

Results stored in mongoDb collection: `dbsnpClusteredVariantEntity`

---
## References
- Schema [link](https://docs.google.com/spreadsheets/d/1mztm11rHi12eucm9BFMoTFQ5qFVExeLTHm8diClGRNU/edit#gid=0)
- NCBI dbsnp 2.0 Schema API spec [link](https://api.ncbi.nlm.nih.gov/variation/v0/)
- NCBI ftp input [link](https://ftp.ncbi.nih.gov/snp/latest_release/JSON/)