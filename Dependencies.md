`CAMEL` supports multiple systems for managing tool dependencies.
The active system is controlled via the `dependency_service` entry in the global `config`.

`CAMEL` itself runs inside a Python environment with its own dependencies.
**Tool-specific dependencies are not installed inside this environment** and must be provided externally (via modules, 
Pixi, or other systems).

**Note:** When implementing a tool, it is essential to define both the LMOD and Conda (Pixi) dependencies in the tool YAML file.

----

## Modules (lmod)

CAMEL supports dependency resolution through [LMOD](https://github.com/TACC/Lmod).

`Tool` classes can declare the modules they require directly in their tool YAML:

```yaml
dependencies:
  - amrfinder/4.0.19
  - blast/2.16.0
  - hmmer/3.4
```

When a tool instance calls the `_execute_command` method, CAMEL automatically prefixes the command with the necessary 
`module load` statement. 

Note: this mode is used internally within our HPC infrastructure but can be used for other HPC deployments.

----

## Pixi (pixi)

To support external users (e.g., those without access to LMOD), CAMEL can also create isolated environments using
[Pixi](https://pixi.sh/), which manages Conda packages.

The required packages can be specified in the `conda` section of the tool YAML files.

```yaml
conda:
  name: ncbi_amrfinder
  packages:
    - ncbi-amrfinderplus=4.0.23-0
```

### Automatic installation

If `create_missing_envs` is set in the CAMEL config, tool environments are created automatically the first time they are
needed.

**Important:** It is recommended to run CAMEL in single-threaded mode during environment creation. Concurrent 
environment creation can lead to race conditions, file locking issues, or corrupted environment directories.

`Pixi` environments are written to the directory defined by `dir_envs_pixi` in the CAMEL config.

To ensure reproducibility and correctness, each environment directory contains:
- the name from the YAML configuration (`name`)
- a short hash derived from the package specification.

This hash ensures that any change in the package list or versions automatically invalidates and regenerates the 
environment.

### Manual installation

You may also install a `Pixi` environment manually:

```
CAMEL install camel/app/tools/amrfinder.yml
```

This is useful when pre-building environments on shared systems or when preparing environments ahead of time for pipelines.
