This document describes how CAMEL scripts and pipelines are structured and executed from the command line.

Scripts and pipelines are command line programs:

- Scripts generally run one or a small number of CAMEL tools.
- Pipelines perform more advanced processing and typically execute Snakemake workflows.

List available scripts and pipelines:

```bash
camel list
```

Run a script or pipeline:

```bash
camel run <script_name>
```

# Scripts

All scripts must inherit from `BaseScript`.

Each script typically defines three dataclasses: `Input`, `Output`, and `Options`.
These can be used to automatically generate the CLI.

Additionally, scripts need to implement the `run` method and call the `BaseScript` constructor.

## Script input

Input definitions are frozen dataclasses that inherit from BaseInput.

Input classes may define:

| Method       | Description                                                                    |
|--------------|--------------------------------------------------------------------------------|
| `validate()` | Checks if the provided input is valid (i.e., not empty, right format, etc)     |
| `name`       | A dataset name (commonly basename without extension). Used for naming outputs. |
| `input_str`  | String representation for reports, logging, etc.                               |

Custom input types are allowed.

If a script needs a special input form, simply define a new dataclass that inherits from BaseInput and implement these 
methods where needed.

### Available Input classes

#### `FastaInput`

Represents a single FASTA input (with optional name, useful for Galaxy).
Provides default implementations of `validate()`, `name`, and `input_str`.

#### ScriptInput

Supports multiple input types in a single class.
Also implements `validate()`, `name`, and `input_str`.

Supported input types:

- `FASTA`
- `FASTA_WITH_VCF`
- `ONT`
- `ILLUMINA`
- `HYBRID`

-----


For example:

```python
@dataclasses.dataclass(frozen=True)
class Input(BaseInput):
    """
    Input data for the MEGA script.
    """
    fasta: Path | None = None
    vcf: list[tuple[Path, str]] = dataclasses.field(default_factory=list)

    def to_dict(self) -> dict[str, Any]:
        """
        Returns the input as a dictionary.
        :return: Dictionary
        """
        return dataclasses.asdict(self)
```

## Output classes


## Using BaseScript

You can define the types of input / output and optios for proper type verification in the class definition.
```python
class MyScript(BaseScript[FastaInput, ScriptOutput, CustomOptions]):
    pass
```

BaseScript defines input which can be one of the following types:

FASTA
FASTA_WITH_VCF
ONT
ILLUMINA
HYBRID

IF pipeline fits this model, use the BaseScript and corresponding ScriptInput and ScriptOutput classes.
Otherwise, define custom implementations for these parameters. 


Automatically parsed & sample name etc.

If special option handling is required, use the skip and manually add the option using `@click.option`. 
For example unsupported types or options with multiple values.
