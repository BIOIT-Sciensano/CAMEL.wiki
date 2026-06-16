Tools are implemented as **Python wrappers** that construct and execute the corresponding **command-line call**.

**Disclaimer:** Not all possible parameters or parameter combinations supported by the underlying tool may be available 
through the wrapper.

A tool implementation consists of:

- A **Python wrapper**
- A **YAML data file**

----

## Tool YAML file

The YAML file defines the tool configuration, including:

- The **base command** used to construct the command-line call (e.g., `bowtie2`, `seqkit seq`)
- The **tool dependencies** for both **LMOD** and **Conda** (see [Dependencies](dependencies))
- The **tool parameters**

Note that parameter names in the YAML file may differ from the exact command-line options.

### Example
```yaml
conda:
  name: ncbi_amrfinder
  packages:
    - ncbi-amrfinderplus=4.0.23-0
dependencies:
  - amrfinder/4.0.19
  - blast/2.16.0
  - hmmer/3.4
parameters:
  min_cov:
    default: false
    mandatory: false
    option: '--coverage_min'
    value: 0.5
  min_ident:
    default: false
    mandatory: false
    option: '--ident_min'
    value: -1
  organism:
    default: false
    mandatory: false
    option: '--organism'
    value: Escherichia
  output_path:
    default: true
    mandatory: true
    option: '--output'
    value: amrfinder_out.tsv
  threads:
    default: false
    mandatory: false
    option: '--threads'
    value: '1'
tool_command: amrfinder
```

----

## The `Tool` class

Tool implementations should inherit from the base `Tool` class.

The following methods can be overridden.

----

### `__execute_tool()` (required)

This method performs the actual tool execution.

Typically, it should:

- Verify that the provided input files and parameters are OK
- Construct the command-line call
- Execute the command (via self._execute_command)
- Collect and register the tool outputs

---

### `get_version()`

This method can be implemented to **dynamically retrieve the tool version**.

If this method is not implemented, the version must be **provided explicitly during initialization**.

**Note:** Multiple versions of the same tool are generally **not supported**.

----

### `_check_input`

Validates whether the provided inputs are sufficient to run the tool.

If validation fails, an `InvalidToolInputError` should be raised.

----

### `_check_command_output`

This method verifies that the tool executed successfully, for example by checking the **exit code** or expected output 
files. 

----

### Informs

Tools can record additional metadata about their execution.

By default, the following information is stored:

- `_name`: tool name
- `_version`: tool version
- `_full_name`: tool name and version
- `_command`: executed command-line call

----

## Usage 

A tool instance can be created as follows:

```python
from camel.app.tools.amrfinder.amrfinder import AMRFinder

amrfinder = AMRFinder()

print(f'Tool name: {amrfinder.name}')
print(f'Tool version: {amrfinder.version}')
```

Output:

```
Tool name: AMRFinder
Tool verison: 4.0.19
```

----

### Adding input files

Input files can be added using `add_input_files`.

```python
amrfinder.add_input_files({
    'FASTA': [ToolIOFile(Path('salmonella.fasta'))],
    'DIR': [ToolIODirectory(Path(config.dir_db, 'amrfinder', 'v4', 'latest'))]
})
```

----


#### Updating parameters

Parameters can be updated using `update_parameters`.
The argument names correspond to the entries defined in the **tool YAML file**.

```python
amrfinder.update_parameters(
    organism='Salmonella', 
    min_cov='0.5'
)
```

----

#### Running the tool

Tools can be executed using the `run` method, which takes the **working directory** as an argument.

It is recommended to **create a new tool instance for each execution**. Running the same instance multiple times may 
lead to unexpected behavior.

```python
amrfinder.run(Path.cwd())
```

----

#### Accessing outputs and informs

After successful execution, tool outputs and execution metadata are available through `tool_outputs` and `informs`.

```python
print(amrfinder.tool_outputs)
print(amrfinder.informs)
```

Example output:

```
{'TSV': [ToolIOFile("/scratch/temp/bebog/cml/amrfinder_out.tsv", 294 Bytes)]}
{'_command': 'module load amrfinder/4.0.19 blast/2.16.0 hmmer/3.4; amrfinder '
             '--nucleotide /scratch/temp/bebog/cml/salmonella.fasta --database '
             '/db/amrfinder/v4/latest --output '
             '/scratch/temp/bebog/cml/amrfinder_out.tsv --organism Salmonella '
             '--coverage_min 0.5',
 '_name': 'AMRFinder',
 '_name_full': 'AMRFinder 4.0.19',
 '_version': '4.0.19',
 'db_version': '2025-07-16.1'}
```
