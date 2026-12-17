# nf-core/bamtofastq: Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v2.3.0 - Maria Mitchell

### `Added`

- [#154](https://github.com/nf-core/bamtofastq/pull/154) - Add manifest.diagram to nextflow.config
- [#149](https://github.com/nf-core/bamtofastq/pull/149) - Add GATK.GRCh38 and test genome keys to igenomes.config
- [#158](https://github.com/nf-core/bamtofastq/pull/158) - Add fasta_fai for iGenomes entries
- [#159](https://github.com/nf-core/bamtofastq/pull/159) - Add `--references` datasheet input (alternative to iGenomes)
- [#173](https://github.com/nf-core/bamtofastq/pull/173) - Add `tests/lib/UTILS.groovy` and use it for pipeline tests

### `Changed`

- [#150](https://github.com/nf-core/bamtofastq/pull/150) - Template update for nf-core/tools v4.0.3
- [#152](https://github.com/nf-core/bamtofastq/pull/152) - Template update for nf-core/tools v4.1.0
- [#161](https://github.com/nf-core/bamtofastq/pull/161) - Template update for nf-core/tools v4.2.1
- [#156](https://github.com/nf-core/bamtofastq/pull/156) - Move FASTA `.fai` generation out of BAMTOFASTQ workflow
- [#156](https://github.com/nf-core/bamtofastq/pull/156) - Move bam/cram indexing directly into BAMTOFASTQ workflow
- [#164](https://github.com/nf-core/bamtofastq/pull/164) - Update nf-core modules and subworkflows
- [#165](https://github.com/nf-core/bamtofastq/pull/165) - Bump minimal Nextflow version to 26.04.0, nf-schema to 3.0.0 and update subworkflow utils_nfschema_plugin
- [#168](https://github.com/nf-core/bamtofastq/pull/168) - Template update for nf-core/tools v4.2.2
- [#166](https://github.com/nf-core/bamtofastq/pull/166) - Convert paired-end input with a single `samtools collate | samtools fastq` pass, replacing the `ALIGNMENT_TO_FASTQ` subworkflow; paired-end reads are now published as `*_{1,2}.fq.gz` instead of `*_{1,2}.merged.fastq.gz`
- [#159](https://github.com/nf-core/bamtofastq/pull/159) - Update nf-schema to 3.1.0 and add the nf-core-utils 0.8.0 plugin
- [#176](https://github.com/nf-core/bamtofastq/pull/176) - Drop trailing slash from `pipelines_testdata_base_path`; interpolate it in test profiles

### `Fixed`

- [#149](https://github.com/nf-core/bamtofastq/pull/149) - Fix test profile to contain fasta reference
- [#174](https://github.com/nf-core/bamtofastq/pull/174) - Prepare release 2.3.0
- [#175](https://github.com/nf-core/bamtofastq/pull/175) - Add the bioconda channel to the CI conda setup
- [#176](https://github.com/nf-core/bamtofastq/pull/176) - Pin `nf-schema@3.0.0` in the AWS full test launch config, matching `nextflow.config`

### `Removed`

- [#156](https://github.com/nf-core/bamtofastq/pull/156) - Remove PREPARE_INDICES subworkflow

### `Parameters`

| Params                         | Status |
| ------------------------------ | ------ |
| `--references`                 | Added  |
| `--references_base_path`       | Added  |
| `--references_datasheets_path` | Added  |

### `Dependencies`

| Dependency    | Old version | New version |
| ------------- | ----------- | ----------- |
| fastqc        | 0.12.1      | 0.13.0      |
| htslib        | 1.23.1      | 1.25        |
| multiqc       | 1.34        | 1.35        |
| nf-core-utils |             | 0.7.0       |
| nf-schema     | 2.6.1       | 3.1.0       |
| nft-utils     | 0.0.9       | 1.2.1       |
| samtools      | 1.23.1      | 1.25        |

## v2.2.1 - Radia Perlman

### `Added`

### `Changed`

- [#132](https://github.com/nf-core/bamtofastq/pull/132) - Template update for nf-core/tools v3.3.2
- [#133](https://github.com/nf-core/bamtofastq/pull/133) - Template update for nf-core/tools v3.4.1
- [#134](https://github.com/nf-core/bamtofastq/pull/134) - Template update for nf-core/tools v3.5.1
- [#135](https://github.com/nf-core/bamtofastq/pull/135) - Fix nextflow lint and update all modules
- [#138](https://github.com/nf-core/bamtofastq/pull/138) - Template update for nf-core/tools v4.0.2
- [#139](https://github.com/nf-core/bamtofastq/pull/139) - Update all modules, adjust fasta_fai input channels, remove `{modules/subworkflows}/nf-core/**/tests/`
- [#144](https://github.com/nf-core/bamtofastq/pull/144) - Prepare release 2.2.1

### `Fixed`

- [#137](https://github.com/nf-core/bamtofastq/pull/137) - Recover help message
- [#141](https://github.com/nf-core/bamtofastq/pull/141) - Update local sbwf and module to adhere to directory structure, update nf-test plugins
- [#142](https://github.com/nf-core/bamtofastq/pull/142) - Add tests to local subworkflows, improve `.fai` generation
- [#143](https://github.com/nf-core/bamtofastq/pull/143) - Improve `fai` again and address review comments
- [#147](https://github.com/nf-core/bamtofastq/pull/147) - Address review comments

### `Dependencies`

| Dependency  | Old version | New version |
| ----------- | ----------- | ----------- |
| fastq_utils | 0.25.2      | 0.25.3      |
| multiqc     | 1.28        | 1.34        |
| samtools    | 1.21        | 1.23.1      |
| nft-utils   | 0.0.5       | 0.0.9       |
| nft-bam     | 0.4.0       | 0.6.1       |

Bump minimal Nextflow version to 25.10.4 and nf-schema to 2.6.1

## v2.2.0 - Kathleen Booth

### `Added`

- [#108](https://github.com/nf-core/bamtofastq/pull/108) - Setup nf-test and convert default and cram test to nf-test
- [#110](https://github.com/nf-core/bamtofastq/pull/110) - Convert chr tests to nf-test
- [#110](https://github.com/nf-core/bamtofastq/pull/110) - Convert no_bai and no_crai tests to nf-test
- [#112](https://github.com/nf-core/bamtofastq/pull/112) - Convert collate_fast, no_stats and no_qc tests to nf-test
- [#114](https://github.com/nf-core/bamtofastq/pull/114) - Add contributors to nextflow.config
- [#120](https://github.com/nf-core/bamtofastq/pull/120) - Add fastqutils/info to check for truncated or quality-mismatched files
- [#122](https://github.com/nf-core/bamtofastq/pull/122) - Add @FriederikeHanssen @maxulysse @famosab as CODEOWNERS

### `Changed`

- [#90](https://github.com/nf-core/bamtofastq/pull/90) - Template update for nf-core/tools v2.14.0
- [#91](https://github.com/nf-core/bamtofastq/pull/91) - Template update for nf-core/tools v2.14.1
- [#93](https://github.com/nf-core/bamtofastq/pull/93), [#94](https://github.com/nf-core/bamtofastq/pull/94) - Update samtools to v1.20
- [#90](https://github.com/nf-core/bamtofastq/pull/90) - Template update for nf-core/tools v3.0.1
- [#107](https://github.com/nf-core/bamtofastq/pull/107) - Template update for nf-core/tools v3.2.1
- [#110](https://github.com/nf-core/bamtofastq/pull/110) - Update nf-test GHA
- [#115](https://github.com/nf-core/bamtofastq/pull/115) - Update modules cat/fastq, fastqc and multiqc
- [#116](https://github.com/nf-core/bamtofastq/pull/116) - Update samtools to v1.21
- [#119](https://github.com/nf-core/bamtofastq/pull/119) - Update samtools version in local module to v1.21
- [#123](https://github.com/nf-core/bamtofastq/pull/123) - Prepare release 2.2.0
- [#128](https://github.com/nf-core/bamtofastq/pull/128) - Template update for nf-core/tools v3.3.1

### `Fixed`

- [#109](https://github.com/nf-core/bamtofastq/pull/109) - Fix snapshots
- [#118](https://github.com/nf-core/bamtofastq/pull/118) - Edit pattern for fasta_fai check
- [#125](https://github.com/nf-core/bamtofastq/pull/125) - Address review comments for release 2.2.0

### `Dependencies`

| Dependency  | Old version | New version |
| ----------- | ----------- | ----------- |
| cat         | 8.3         | 9.5         |
| fastq_utils | -           | 0.25.2      |
| MultiQC     | 1.21        | 1.28        |
| Samtools    | 1.19.2      | 1.21        |

## v2.1.1 - Joy Buolamwini

### `Added`

- [#73](https://github.com/nf-core/bamtofastq/pull/73) Template update for nf-core/tools v2.12
- [#75](https://github.com/nf-core/bamtofastq/pull/75), [#78](https://github.com/nf-core/bamtofastq/pull/78) Template update for nf-core/tools v2.13
- [#80](https://github.com/nf-core/bamtofastq/pull/80), [#84](https://github.com/nf-core/bamtofastq/pull/84) Template update for nf-core/tools v2.13.1

### `Changed`

- [#74](https://github.com/nf-core/bamtofastq/pull/74) Update samtools to v1.19.2
- [#76](https://github.com/nf-core/bamtofastq/pull/76) Update modules cat/fastq and samtools/view
- [#88](https://github.com/nf-core/bamtofastq/pull/88) Update subworkflow utils_nfcore_pipeline

### `Fixed`

- [#77](https://github.com/nf-core/bamtofastq/pull/77) Fix detection of paired-end or single-end for input with less than 1000 reads
- [#81](https://github.com/nf-core/bamtofastq/pull/81) Add function `getGenomeAttribute` to `main.nf` and remove it from `subworkflows/local/utils_nfcore_bamtofastq_pipeline/main.nf`

### `Dependencies`

| Dependency | Old version | New version |
| ---------- | ----------- | ----------- |
| Samtools   | 1.17        | 1.19.2      |
| MultiQC    | 1.15        | 1.21        |

## v2.1.0 - Grace Hopper

### `Added`

- [#61](https://github.com/nf-core/bamtofastq/pull/61) Template update for nf-core/tools v2.9
- [#64](https://github.com/nf-core/bamtofastq/pull/64) Template update for nf-core/tools v2.10

### `Changed`

- [#63](https://github.com/nf-core/bamtofastq/pull/63) Replace extract_csv with nf-validation plugin

### `Fixed`

- [#62](https://github.com/nf-core/bamtofastq/pull/62) Adjust subway map for dark mode.

### `Dependencies`

| Dependency | Old version | New version |
| ---------- | ----------- | ----------- |
| MultiQC    | 1.14        | 1.15        |

### `Deprecated`

## v2.0.0 - Annie Easley

Initial release of nf-core/bamtofastq, created with the [nf-core](https://nf-co.re/) template.

### `Added`

- [#49](https://github.com/nf-core/bamtofastq/pull/49) Add descriptions to main options
- [#48](https://github.com/nf-core/bamtofastq/pull/48) Add igenomes
- [#45](https://github.com/nf-core/bamtofastq/pull/45) Add `test.yml` files with md5sums
- [#44](https://github.com/nf-core/bamtofastq/pull/44) DSL2 conversion

### `Changed`

- [#55](https://github.com/nf-core/bamtofastq/pull/55) Code review suggestions & formatting
- [#54](https://github.com/nf-core/bamtofastq/pull/54) Code review changes
- [#53](https://github.com/nf-core/bamtofastq/pull/53) Code review & updated modules
- [#52](https://github.com/nf-core/bamtofastq/pull/52) Code review changed resources in configs
- [#47](https://github.com/nf-core/bamtofastq/pull/47) Template update for nf-core/tools v2.8

### `Fixed`

- [#49](https://github.com/nf-core/bamtofastq/pull/49) Fixed release version
- [#45](https://github.com/nf-core/bamtofastq/pull/45) Minor bugfix with chromosome extraction

### `Dependencies`

| Dependency | Old version | New version |
| ---------- | ----------- | ----------- |
| `multiqc`  | 1.9         | 1.14        |
| `samtools` | 1.10        | 1.17        |

### `Deprecated`

- Option `--cram_files` not needed anymore due to automatic format detection.

## v1.2.0 - Anna Winlock

- [#36](https://github.com/qbic-pipelines/bamtofastq/pull/36) Add options `--cram_files` and `--reference_fasta` to add support for CRAM files.
- [#31](https://github.com/qbic-pipelines/bamtofastq/pull/31) Add option `--samtools_collate_fast` and improve speed of cat.
- [#32](https://github.com/qbic-pipelines/bamtofastq/pull/32) Added `--samtools_collate_fast` to sortExtractMapped and changed cat command to append.
- [#33](https://github.com/qbic-pipelines/bamtofastq/pull/33) Added flag `--reads_in_memory` to specify how many reads shall be stored in memory.

## v1.1.0 - Katherine Johnson

- [#21](https://github.com/qbic-pipelines/bamtofastq/21) Allows bam indices as additional input files
- [#23](https://github.com/qbic-pipelines/bamtofastq/23) Fix documentation: `--bam` is `--input` now
- [#23](https://github.com/qbic-pipelines/bamtofastq/23) Make stats computation optional with parameter `--no_stats`. Use at own risk.
- [#26](https://github.com/qbic-pipelines/bamtofastq/26) `BAM` index is now also used for processes dealing with separating reads based on the mapping status of both mates

## v1.0.0 - Ada Lovelace

Initial release of qbic-pipelines/bamtofastq, created with the [nf-core](http://nf-co.re/) template.
