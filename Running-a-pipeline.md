This page describes how to run a pipeline in `CAMEL`.

It assumes you have already:
 
- Installed and configured CAMEL (see [Installation](Installation)), including Pixi
- Verified your installation with:

```bash
CAMEL --version
```

----

The basic command to run a pipeline is:
```bash
CAMEL run <PIPELINE_NAME> [OPTIONS]
```

In this tutorial, we will run the *Yersinia* pipeline. The same steps apply to the other pipelines.

## Supported pipelines

Usage by external users is currently in beta. The following pipelines have been tested with the setup described in 
[Installation](Installation) (Pixi + databases from the CAMEL FTP server):

| Pipeline              | Status  |
|-----------------------|---------|
| `salmonella_pipeline` | Tested  |
| `shigella_pipeline`   | Tested  |
| `yersinia_pipeline`   | Tested  |

The other pipelines listed by `CAMEL list` may work, but have not yet been tested outside our infrastructure, and 
their databases are not (all) available for download yet.

----

## 1. Download a test dataset

For this example, we will use a FASTA file as input. You can download a test dataset from ENA / NCBI or use your own data.

```bash
curl -L -o GCA_051889295.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_051889295.1?download=true&gzip=false"
```

Assemblies that can be used to test the other pipelines:

| Pipeline              | Accession         | Organism                                 |
|-----------------------|-------------------|------------------------------------------|
| `salmonella_pipeline` | `GCA_000006945.2` | *Salmonella* Typhimurium LT2             |
| `shigella_pipeline`   | `GCA_000006925.2` | *Shigella flexneri* serotype 2a str. 301 |
| `yersinia_pipeline`   | `GCA_051889295.1` | *Yersinia enterocolitica*                |

## 2. Explore available pipelines

To list all available pipelines and tools, run:

```bash
CAMEL list
```

Example output:
```
abritamr                       Wrapper for AbritAMR
amrfinder                      Wrapper for NCBI AMRFinder+
...
yersinia_pipeline              Pipeline for the complete characterization of Yersinia isolates
```

The `yersinia_pipeline` is listed at the bottom.
To view its available options (including the list of analyses):

```bash
CAMEL run yersinia_pipeline --help
```

## 3. Run the pipeline (first attempt)

For this tutorial, we will use FASTA input:

```bash
CAMEL run yersinia_pipeline \
  --input-type fasta \
  --fasta GCA_051889295.1.fasta \
  --threads 1
```

At this stage, the pipeline will fail because the required databases are not yet installed.

## 4. Downloading required databases

You will see errors such as:

```
ERROR - Pipeline cannot run because essential DB 'busco' is missing at: /path/to/camel/dbs/busco/odb10
ERROR - Pipeline cannot run because essential DB 'ref_fasta' is missing at: /path/to/camel/dbs/refgenomes/...
ERROR - Pipeline cannot run because essential DB 'ref_gff3' is missing at: /path/to/camel/dbs/refgenomes/...
INFO - Required databases are missing, aborting pipeline
```

To list the databases for this pipeline, use:
```bash
CAMEL download_dbs --name yersinia_pipeline --list-only
```

Databases marked `True` in the `required` column are needed for every run. To install them, use:
```bash
CAMEL download_dbs --name yersinia_pipeline --keys ref_fasta,ref_gff3,busco
```

By default, databases are stored in the directory defined in your config file (`dir_db`). You can override this using 
`--out`. Databases that are already present are skipped (use `--force` to download them again). If a database cannot be 
downloaded, the command reports `Error: N database(s) failed to download` at the end.

**Note:** running `CAMEL download_dbs` without `--keys` downloads *all* databases of the pipeline, including large ones 
such as Kraken2. Use `--keys` to only download what you need.

## 5. Run the pipeline again

Now rerun the pipeline:

```bash
CAMEL run yersinia_pipeline \
  --input-type fasta \
  --fasta GCA_051889295.1.fasta \
  --threads 1
```

Without the `--analyses` option, only the core steps (input QC, assembly evaluation with QUAST and BUSCO) are executed.

## 6. Install optional databases

Most analyses need an additional database. The tables [below](#analyses-and-databases) list the database key(s) to 
download for each analysis. For example, to enable MLST typing and virulence gene detection:

```bash
CAMEL download_dbs \
  --name yersinia_pipeline \
  --keys typing_mlst_achtman,typing_mlst_mcnally,vfdb_core
```

Typing schemes (MLST / cgMLST) are downloaded directly from their source (e.g., EnteroBase, BIGSdb Pasteur) and indexed 
locally.

## 7. Select specific analyses

You can control which analyses are executed using the `--analyses` option (comma-separated list).

```bash
CAMEL run yersinia_pipeline \
  --input-type fasta \
  --fasta GCA_051889295.1.fasta \
  --analyses mlst_achtman,mlst_mcnally,vfdb_core \
  --threads 1
```

If the database for one of the selected analyses is missing, the pipeline aborts before running:

```
WARNING - mob_suite assay(s) cannot be executed because DB 'mob_suite' is missing
INFO - Required databases are missing, aborting pipeline
```

Download the missing database(s) with `CAMEL download_dbs` (step 6), or remove the analysis from `--analyses`.

If the pipeline fails, rerunning may work, but is not guaranteed. For reproducibility, it is recommended to restart 
from a clean working directory. 

## 8. First-time execution note

The pipeline automatically installs required tools using Pixi.

Important:
To avoid race conditions during tool installation, run the pipeline with a single thread the first time:

```
--threads 1
```

The first run of a pipeline takes considerably longer (typically 30 minutes to 1 hour), as most of the time is spent 
creating the tool environments. Subsequent runs reuse these environments and are much faster.
The pipeline logs are only written once each step has finished, so the output may appear to hang for several minutes
during the first run.

## 9. Output

After a successful run, the output directory (`out` by default, see `--output-dir`) will contain:

| Name          | Description                             | 
|---------------|-----------------------------------------|
| `report.html` | Output report with main findings        |
| `summary.tsv` | Tabular output file with main findings  |

Additional subdirectories contain detailed results for each analysis. Most of these are accessible via links in the HTML 
report.

----

## Analyses and databases

The tables below list, for each supported pipeline, the analyses that can be passed to `--analyses` and the database 
key(s) to download for them with `CAMEL download_dbs --keys`. The required databases (`ref_fasta`, `ref_gff3` and 
`busco`) are always needed and are not repeated.

Analyses marked *not available* use a database that cannot be downloaded from the CAMEL FTP server yet.
`human_read_scrubbing` and `confindr` only apply to read (FASTQ) input. Kraken2 and cgMLST databases are large.

### Salmonella (`salmonella_pipeline`)

| Analysis               | Database key(s)                |
|------------------------|--------------------------------|
| `abritamr`             | `abritamr`                     |
| `amrfinder`            | `amrfinder`                    |
| `cgmlst`               | `typing_cgmlst`                |
| `confindr`             | *not available*                |
| `human_read_scrubbing` | `ncbi_human_read_scrubber`     |
| `kraken2`              | `kraken2`                      |
| `mlst`                 | `typing_mlst`                  |
| `mob_suite`            | `mob_suite`                    |
| `mykrobe`              | `mykrobe`                      |
| `resfinder4`           | `resfinder4`                   |
| `rmlst`                | *not available*                |
| `serotype`             | `sistr`, `seqsero`             |
| `spifinder`            | `spifinder`                    |
| `variant_calling`      | -                              |
| `vfdb_core`            | `gene_detection_vfdb_core`     |

### Shigella (`shigella_pipeline`)

| Analysis               | Database key(s)                                                                  |
|------------------------|----------------------------------------------------------------------------------|
| `amrfinder`            | `amrfinder`                                                                      |
| `cgmlst`               | `typing_cgmlst`                                                                  |
| `confindr`             | *not available*                                                                  |
| `human_read_scrubbing` | `ncbi_human_read_scrubber`                                                       |
| `kraken2`              | `kraken2`                                                                        |
| `mlst_pasteur`         | `typing_mlst_pasteur`                                                            |
| `mlst_warwick`         | `typing_mlst_warwick`                                                            |
| `mob_suite`            | `mob_suite`                                                                      |
| `mykrobe`              | `mykrobe`                                                                        |
| `plasmidfinder`        | `gene_detection_plasmidfinder`                                                   |
| `resfinder4`           | `resfinder4`                                                                     |
| `rmlst`                | *not available*                                                                  |
| `shigatyper`           | -                                                                                |
| `shigeifinder`         | -                                                                                |
| `variant_calling`      | -                                                                                |
| `virulencefinder`      | `gene_detection_virulencefinder_ecoli`, `gene_detection_virulencefinder_shiga`   |

### Yersinia (`yersinia_pipeline`)

| Analysis                | Database key(s)                                   |
|-------------------------|---------------------------------------------------|
| `ampc`                  | `ampc`                                            |
| `amrfinder`             | `amrfinder`                                       |
| `cgmlst_enterobase`     | `typing_cgmlst_enterobase`                        |
| `cgmlst_ye`             | `typing_cgmlst_ye`                                |
| `cgmlst_yp`             | `typing_cgmlst_yp`                                |
| `cgmlst_yersinia_spp`   | `typing_cgmlst_yersinia_spp`                      |
| `confindr`              | *not available*                                   |
| `human_read_scrubbing`  | `ncbi_human_read_scrubber`                        |
| `kraken2`               | `kraken2`                                         |
| `mlst_achtman`          | `typing_mlst_achtman`                             |
| `mlst_mcnally`          | `typing_mlst_mcnally`                             |
| `mob_suite`             | `mob_suite`                                       |
| `resfinder4`            | `resfinder4`                                      |
| `rmlst`                 | *not available*                                   |
| `species_determination` | `taxonomic`, `typing_cgmlst_yersinia_spp`         |
| `vfdb_core`             | `vfdb_core`                                       |

### Example: small test runs

The following commands run each supported pipeline with a set of analyses that only require small databases:

```bash
# Salmonella
CAMEL download_dbs --name salmonella_pipeline --keys ref_fasta,ref_gff3,busco,typing_mlst,gene_detection_vfdb_core,sistr,seqsero
CAMEL run salmonella_pipeline --input-type fasta --fasta GCA_000006945.2.fasta --analyses mlst,vfdb_core,serotype --threads 1

# Shigella
CAMEL download_dbs --name shigella_pipeline --keys ref_fasta,ref_gff3,busco,typing_mlst_pasteur,typing_mlst_warwick,gene_detection_plasmidfinder
CAMEL run shigella_pipeline --input-type fasta --fasta GCA_000006925.2.fasta --analyses mlst_pasteur,mlst_warwick,plasmidfinder,shigatyper --threads 1

# Yersinia
CAMEL download_dbs --name yersinia_pipeline --keys ref_fasta,ref_gff3,busco,typing_mlst_achtman,typing_mlst_mcnally,vfdb_core
CAMEL run yersinia_pipeline --input-type fasta --fasta GCA_051889295.1.fasta --analyses mlst_achtman,mlst_mcnally,vfdb_core --threads 1
```
