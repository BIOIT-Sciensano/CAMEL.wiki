This page explains the structure of the **CAMEL** repository.

----

## The `app` package

The `app` package contains the main functionality of the **CAMEL** package.

### `core`

The `core` package contains the base functionality of the **CAMEL** package.
It contains general-purpose components that are **not specific to any particular tool or script**, such as tool inputs 
and outputs, file system helpers, etc.

### `scriptutils`

This package contains utilities for scripts and pipelines. 
For example, the base class for command-line scripts is defined in `basescript.py`.

### `toolkits`

This package contains utilities for **specific tools**. 
For example, it includes helper functions to process and store hits for the sequence typing assay.

Note that this differs from the `toolutils` package (located in `core`), which provides **general-purpose utilities** 
that can be used by all tool classes.

### `tools`

Wrappers for command-line tools are defined here, grouped by tool package.
For example, `blastn`, `blastp`, and related components are grouped under the `blast` package.

All tool classes should inherit from the `Tool` base class defined in the `core` package.

### `wrappers`

This package contains wrappers for **stand-alone workflows**. 
For example, the 'TrimmingIlluminaWrapper' can be used to run the `trimming_illumina.smk` Snakemake workflow on input
FASTQ files.

### `config.py`

This module defines the **package-wide configuration structure** for **CAMEL**.
The actual configuration values are specified in the **user-editable** `config.yml` file located in the top-level 
`config` directory.

----

## The `scripts` package

This `scripts` directory contains **command-line scripts and pipelines** that can be executed directly by the user.

Functionality that is specific to a given script (including custom Snakemake workflows) is located within a 
subdirectory corresponding to that script.

For example, the ***Neisseria* pipeline** is organized under the `neisseriapipeline` directory, which includes:

- a **Python main script** defining the command-line interface
- a `snakefile/` directory containing custom workflows
- a `config/` directory with a template for the configuration file
- a `Markdown` documentation file describing the pipeline

----

## The `snakefiles` package

The `snakefiles` directory contains **Snakemake workflows** that are used by the CAMEL package to perform various 
analyses and data processing tasks.

Each workflow (`.smk` file) is accompanied by a corresponding **Python 'header' module**, which defines the workflow’s 
inputs and outputs.
For example, a workflow defined in `trimming_illumina.smk` may have a corresponding `trimming_illumina.py` header file.

The header modules may also include **helper functions** used within the Snakemake rules or utilities to **retrieve 
workflow inputs and outputs** programmatically.
These modules serve as an interface layer between CAMEL’s Python-based components and its Snakemake workflows.

----

## The `resources` directory 

The `resources` directory contains **data files** that are used by the **CAMEL** package.

Note that not all folders are explained in this section.

### `citations`

This directory contains citation for tools and workflows used in **CAMEL** in JSON format.
They can be introduced into the reports using `HtmlCitation` class.

### `tools`

Additional files used by `Tool` classes.

For example, this may include small template files used by tools such as `FigTree`.
These files are typically **modified or populated** at runtime by the corresponding `Tool` class.

**Note**: Only lightweight templates or auxiliary files should be stored here.
Large data files or external databases required by the tools should not be included in the repository.

----

## The `tests` package

The `tests` directory contains unit tests for the CAMEL package.
Its structure mirrors the layout of the main package to make it easy to locate corresponding test files for each module.

The `CamelTestSuite` class, which contains utility functions for testing, can be used in tests. 
This class is defined in the `core` package.
