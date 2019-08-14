

### Error handling

The perl module handles a handful of edge cases:
1. **Inconsistent ref/start** sometimes there can be 'alleles' list, with say, two given alleles with different 'deleted_sequence', or 'pos' of SPDI
   1. in this case: vf_allele_string = dbSNP_variant
   2. ref_differ? $allele_errors{2} = 1
   3. pos_differ? $allele_errors{3} = 1
   4. code_ref: https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl#L377
2. **No variation** sometimes there is just one object in alleles object_list. that singleton list element is: deleted_sequence eq inserted_sequence
   1. in this case: vf_allele_string = dbSNP_novariation
   2. $allele_errors{4} = 1
   3. code_ref: https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl#L379
3. **Alternates > threshold** sometimes it might be the case number of alternates can be > 50000 (what's the rationale for this one?)
   1. in this case: vf_allele_string = dbSNP_variant
   2. $allele_errors{5} = 1;
   3. code_ref: https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl#L384
4. **Ref not found** sometimes it can be the case that there isn't an allele with same 'deleted_sequence' and 'inserted_sequence'
   1. in this case: vf_allele_string = REF1st/ALT1/ALT2/ALT3/etc.
   2. $allele_errors{1} = 1;
   3. $ref_allele = $first_del_seq || "-";
code_ref: https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl#L368
happy case for conforming variants
   4. in this case: REF/ALT1/ALT2/ALT3

### Resources

- [FTP source](ftp://ftp.ncbi.nih.gov/snp/.redesign/latest_release/JSON)
- [Reference Repo dbSNP v1.0](https://github.com/EBIvariation/eva-accession/tree/master/eva-accession-import)
- [Reference Repo dbSNP v2.0](https://github.com/Ensembl/ensembl-variation/blob/master/scripts/import/dbSNP_v2/load_dbsnp.pl)
- [Schema](https://docs.google.com/spreadsheets/d/1mztm11rHi12eucm9BFMoTFQ5qFVExeLTHm8diClGRNU/edit#gid=0)
- [Meeting minutes](https://docs.google.com/document/d/13wm5XUiz9aTcvEwimQCpyeKpz0PAbAZkx0Xi60HFZPA/edit#)
