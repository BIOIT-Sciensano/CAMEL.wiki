This page describes how to run a pipeline in `CAMEL`.

It assumes you have already:
 
- Configured your setup
- Verified your installation with:

```bash
camel --version
```

----

The basic command to run a pipeline is:
```bash
camel run <PIPELINE_NAME> [OPTIONS]
```

In this tutorial, we will run the [*Yersinia* pipeline](yersinia-pipeline).

----

## 1. Download a test dataset

For this example, we will use a FASTA file as input. You can download a test dataset from NCBI or use your own data.

```bash
curl -L -o GCA_051889295.1.fasta "https://www.ebi.ac.uk/ena/browser/api/fasta/GCA_051889295.1?download=true&gzip=false"
```

## 2. Explore available pipelines

To list all available pipelines and tools, run:

```bash
camel list
```

Example output:
```
abritamr                       Wrapper for AbritAMR
amrfinder                      Wrapper for NCBI AMRFinder+
...
yersinia_pipeline              Pipeline for the complete characterization of Yersinia isolates
```

The `yersinia_pipeline` is listed at the bottom.
To view its available options:

```bash
camel run yersinia_pipeline --help
```

## 3. Run the pipeline (first attempt)

For this tutorial, we will use FASTA input:

```bash
camel run yersinia_pipeline \
  --input-type fasta \
  --fasta GCA_051889295.1.fasta \
  --threads 1
```

At this stage, the pipeline will likely fail because required databases are not yet installed.

## 4. Downloading required databases

You may see errors such as:

```
ERROR - Required DB 'ref_fasta' missing
ERROR - Required DB 'ref_gff3' missing
...
ERROR - 2 required DB(s) missing: ref_fasta, ref_gff3
INFO - Essential databases are missing, aborting pipeline
```

To list the databases for this pipeline, use:
```bash
camel download_dbs --name yersinia_pipeline --list-only
```

To install the missing (required) databases, use:
```bash
camel download_dbs --name yersinia_pipeline --keys ref_fasta,ref_gff3,busco
```

By default, databases are stored in the directory defined in your config file. You can override this using `--out`.

## 5. Run the pipeline again

Now rerun the pipeline:

```bash
camel run yersinia_pipeline \
  --input-type fasta \
  --fasta GCA_051889295.1.fasta \
  --threads 1
```

You may still see warnings about missing *optional* databases:

```
WARNING - Optional DBs missing; corresponding analyses will be skipped
```

This is expected and does not prevent the pipeline from running.

## 6. Install optional databases (optional)

To enable additional analyses, download the corresponding databases:

```bash
camel download_dbs \
  --name yersinia_pipeline \
  --keys ncbi_human_read_scrubber,vfdb_core,mob_suite
```

**⚠️ Note**: The pipeline does currently not automatically verify that all required databases for selected analyses are 
present. Missing databases may cause failures later in the run.

## 7. Select specific analyses

You can control which analyses are executed using the `--analyses` option (comma-separated list).

```bash
camel run yersinia_pipeline \
  --input-type fasta \
  --fasta GCA_051889295.1.fasta \
  --analyses mob_suite,vfdb_core,human_read_scrubbing \
  --threads 1
```

If the pipeline fails, rerunning may work, but is not guaranteed. For reproducibility, it is recommended to restart 
from a clean working directory. 

## 8. First-time execution note

The pipeline automatically installs required tools using Pixi.

Important:
To avoid race conditions during tool installation, run the pipeline with a single thread the first time:

```
--threads 1
```

## 9. Output

After a successful run, the output directory will contain:

| Name          | Description                             | 
|---------------|-----------------------------------------|
| `report.html` | Output report with main findings        |
| `summary.tsv` | Tabular output file with main findings  |

Additional subdirectories contain detailed results for each analysis. Most of these are accessible via links in the HTML 
report.
