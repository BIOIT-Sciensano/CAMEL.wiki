# Installation

This guide covers installing CAMEL from the GitHub repository and running it through
the `CAMEL` command-line interface.

> CAMEL is a large framework that orchestrates external bioinformatics tools. These
> instructions install the **Python package and its CLI**; the underlying tools
> (samtools, AMRFinder+, etc.) are installed automatically at runtime using
> [Pixi](https://pixi.sh/). See [dependencies](Dependencies) for details.

Installation through (Bio)conda is not yet available.

## Requirements

- **Linux or macOS** (Windows is not supported, some dependencies such as `pysam` are Unix-only)
- **Python ≥ 3.12** (declared in `pyproject.toml`)
- `git`
- [Pixi](https://pixi.sh/latest/installation/), available on your `PATH` (used to install the bioinformatics tools)
- A C toolchain may be required to build native dependencies (`pysam`, `cyvcf2`) if prebuilt wheels are not available for your platform
- **Disk space**:
  - Dependencies: Tools are deployed in separate environments (~15 GB per pipeline), with many environments shared across pipelines.
  - Databases: Required databases are not bundled and must be downloaded separately, which can consume substantial storage space.

To install Pixi:

```bash
curl -fsSL https://pixi.sh/install.sh | sh
pixi --version
```

## 1. Clone the repository

```bash
git clone https://github.com/BIOIT-Sciensano/CAMEL.git
cd CAMEL
```

## 2. Create and activate a virtual environment

```bash
python3.12 -m venv venv
source venv/bin/activate
```

## 3. Install CAMEL

```bash
pip install --upgrade pip
pip install .
```

`pip` reads `pyproject.toml` and installs the package together with all its
dependencies, and creates the `CAMEL` command (the `camel.scripts.cli:cli` entry point).

For development, install in editable mode instead so code changes take effect without
reinstalling:

```bash
pip install -e .
```

**Tip:** installing the dependencies with `pip` can take a while. If you have [uv](https://docs.astral.sh/uv/)
installed, steps 2 and 3 can be replaced by the (much faster):

```bash
uv venv --python 3.12 venv
source venv/bin/activate
uv pip install .
```

## 4. Configure CAMEL

CAMEL needs a `main.yml` configuration file with paths specific to your system. At
startup it looks for the config in this order:

1. the `$CAMEL_CONFIG` environment variable (if set, points directly at the file),
2. `~/.config/camel/main.yml` (honoring `$XDG_CONFIG_HOME`),
3. `main.yml` shipped inside the package.

Create one from the provided sample and edit the paths:

```bash
mkdir -p ~/.config/camel
cp camel/config/main.yml.sample ~/.config/camel/main.yml
# then edit ~/.config/camel/main.yml: dir_temp, dir_envs_pixi, dir_db, dir_testdata, dir_error_logs
```

The sample contains all settings needed for an installation with Pixi; only the paths need to be changed:

```yaml
# Configuration
dir_temp: /path/to/temp
dependency_service: pixi

# Dependencies
dir_envs_pixi: /path/to/camel/envs
create_missing_envs: true

# Resource locations
dir_db: /path/to/camel/dbs
dir_testdata: /path/to/camel/testdata

# FTP server
ftp_server: https://bioit-ftp.sciensano.be/camel

# Logging
dir_error_logs: /path/to/camel/logs
```

| Setting               | Description                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------|
| `dir_temp`            | Temporary working directory (must exist)                                                      |
| `dependency_service`  | Dependency management system: `pixi` (recommended for external use) or `lmod` (HPC with LMOD) |
| `dir_envs_pixi`       | Directory where the Pixi environments are stored (~15 GB, see requirements)                   |
| `create_missing_envs` | If `true`, CAMEL creates missing Pixi environments automatically on first use                 |
| `dir_db`              | Directory where the databases are stored (filled by `CAMEL download_dbs`)                     |
| `dir_testdata`        | Directory containing test data                                                                |
| `ftp_server`          | Server from which `CAMEL download_dbs` downloads the databases (keep the default)             |
| `dir_error_logs`      | Directory for error logs                                                                      |

Create the directories referenced in the config:

```bash
mkdir -p /path/to/temp /path/to/camel/{envs,dbs,testdata,logs}
```

Alternatively, place the file anywhere and point `$CAMEL_CONFIG` at it.

```bash
export CAMEL_CONFIG=/path/to/main.yml
```

## 5. Verify the installation

```bash
CAMEL --version
```

## 6. Run CAMEL

List the available scripts and pipelines:

```bash
CAMEL list
```

Show the options for a specific script or pipeline:

```bash
CAMEL run amrfinder --help
```

List the databases used by a pipeline:

```bash
CAMEL download_dbs --name <pipeline_name> --list-only
```

See [Running a pipeline](Running-a-pipeline) for a complete walkthrough and
[Command line interface](Command-line-interface) for full CLI usage.
