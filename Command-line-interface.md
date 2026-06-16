This document describes how to use the CAMEL command-line interface (CLI).

## Basic usage

### Check the version

```bash
CAMEL --version
```

Expected output: 

```
CAMEL 1.4.0
```

-----

### List available scripts:

```bash
CAMEL list
```

Example output:

```
abritamr                       Wrapper for AbritAMR
amrfinder                      Wrapper for NCBI AMRFinder+
...
viral_consensus_pipeline       Extracts the consensus sequence from viral sequencing data
yersinia_pipeline              Pipeline for the complete characterization of Yersinia isolates
```

The first column is the script name, the second is a short description.

----

### Run a script or pipeline

```bash
CAMEL run amrfinder --help
```

This prints the available options and parameters:

```
Usage: cli.py run amrfinder [OPTIONS]

  Wrapper for NCBI AMRFinder+.

Options:
  --fasta PATH        Input FASTA file  [required]
  --fasta-name TEXT   Name of the input FASTA file
  --output-html PATH  Output HTML file  [required]
  --output-dir PATH   Output directory
  --output-tsv PATH   Output TSV file
  --db PATH           Path to AMFinder+ database  [required]
  --working-dir PATH  Working directory  [default: working]
  --min-id INTEGER    Minimum identity threshold (defaults to curated cutoffs if not specified)
  --min-cov INTEGER   Minimum coverage threshold  [default: 50]
  --organism TEXT     Organism
  --threads INTEGER   Number of threads  [default: 1]
  --help              Show this message and exit.
```

Each script defines its own options, but a consistent style should be followed (e.g., always use `--threads`, not 
`--nthreads` or `--num-threads`).

----

## Implementation details

Scripts in CAMEL define their input, output, and options using frozen dataclasses that inherit from shared base classes. 
These dataclasses are then passed to the script instance.

```python
@dataclasses.dataclass(frozen=True)
class MyScriptInput(BaseInput):
    fasta: Path

@dataclasses.dataclass(frozen=True)
class MyScriptOutput(BaseOutput):
    fasta: Path

@dataclasses.dataclass(frozen=True)
class MyScriptOptions(BaseOptions):
    min_length: int | None = None
    keep_best: bool = False

my_script = MyScript(input=MyScriptInput(), output=MyScriptOutput(), options=MyScriptOptions())
```

Each module containing a script class must define a main function, which acts as the CLI entry point. 

Options are parsed with Click and automatically generated from the dataclass definitions.

```python
@click.command(name='my_script', short_help='My script description')
@cliutils.add_click_options_from_dataclass(MyScriptInput)
@cliutils.add_click_options_from_dataclass(MyScriptOutput)
@cliutils.add_click_options_from_dataclass(MyScriptOptions)
def main(**kwargs) -> None:
    my_script = MyScript(
        input=MyScriptInput(cliutils.from_kwargs(MyScriptInput, kwargs), 
        output=MyScriptOutput(cliutils.from_kwargs(MyScriptOutput, kwargs), 
        options=MyScriptOptions(cliutils.from_kwargs(MyScriptOptions, kwargs)
    )
    my_script.run()
```

### Option metadata

The `add_click_options_from_dataclass` method converts dataclass field types into corresponding Click option types. 
Option behavior can be overridden using metadata. For example, to define a valid range for an integer:

```python
site_cov_cutoff: int = dataclasses.field(default=10, metadata={
    'help': 'Minimum site coverage',
    'type': click.IntRange(0, 100)
})
```

Resulting CLI help:

```
--site-cov-cutoff INTEGER RANGE   Minimum site coverage  [0<=x<=100]
```
---- 

### Pipelines

Pipelines share the same input and output dataclasses, but their options are defined in a separate options class.
They support a variety of input types (FASTA, ILLUMINA, ONT, etc.) and include helper functions to add relevant Click 
options.

General options (e.g., threads, working directory) are separated from pipeline-specific options.

Example:

```python
@click.command(name='bacillus_pipeline', short_help='Pipeline for the complete characterization of Bacillus isolates')
@basescriptutils.add_input_opts()
@basescriptutils.add_output_opts
@basescriptutils.add_general_opts
@click.option(
    '--analyses',
    type=str,
    help=f"Comma-separated list of analyses to run ({', '.join(a for _, analyses in CUSTOM_ANALYSES.items() for a in analyses)})"
)
@cliutils.add_click_options_from_dataclass(Options, skip=['analyses'])
def main(**kwargs) -> None:
    """
    Pipeline for the complete characterization of Bacillus isolates.
    """
    script_input = basescriptutils.parse_script_input(kwargs)
    script_out = basescriptutils.parse_script_output(kwargs)
    script_opts = basescriptutils.parse_script_opts(kwargs)
    custom_opts = Options(
        analyses=kwargs['analyses'].split(',') if kwargs['analyses'] else [],
        species=kwargs['species'],
    )
    pipeline = MainBacillusPipeline(script_input, script_out, script_opts, custom_opts)
    pipeline.run()
```
