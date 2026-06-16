## 1. Module structure: `.smk` + `.py` pair

Every workflow module consists of two files that always live together:

| File           | Purpose                                                          |                                                                 
|----------------|------------------------------------------------------------------|
| `workflow.py`  | Header: path constants, helper functions, `SNAKEFILE` reference  |
| `workflow.smk` | Rules only                                                       |

The `.py` header always starts with:

```python
SNAKEFILE = Path(__file__).parent / f'{Path(__file__).stem}.smk'
```

This lets the pipeline to retrieve the `.smk` file dynamically.

---

## 2. Imports — keep the top-level minimal

Top-level imports (parsed every time Snakemake loads the DAG) are restricted to lightweight essentials only:

```python
from pathlib import Path

from camel.app.core.snakemake.step import Step
from camel.app.core.snakemake import snakemakeutils
from camel.snakefiles import trimming_ont   # other workflow header modules
```

Heavy imports (tool classes, pandas, etc.) go inside the `run:` block:

```python
run:
    from camel.app.tools.nanoplot.nanoplot import NanoPlot  # ← here, not at the top
    ...
```

> **Why:** Snakemake parses the entire `.smk` at startup to build the DAG. Top-level imports of heavy packages slow down 
> every run, even when those rules aren't executed.

---

## 3. Path constants in the `.py` header

All input/output paths live as module-level string constants in the `.py` file — never hardcoded inline in the `.smk`.
Group them logically with a comment:

```python
# Report and summary
OUTPUT_REPORT  = 'trimming_ont/report/html.iob'
OUTPUT_SUMMARY = 'trimming_ont/summary/summary_out.{ext}'

# Trimming
OUTPUT_READS   = 'trimming_ont/seqkit/fastq.io'
OUTPUT_INFORMS = 'trimming_ont/seqkit/informs.io'

# NanoPlot
OUTPUT_NANOPLOT_HTML_PRE    = 'trimming_ont/nanoplot-pre/html.io'
OUTPUT_NANOPLOT_INFORMS_PRE = 'trimming_ont/nanoplot-pre/informs.io'
```

In the `.smk`, output paths that are exported to other modules get a trailing comment cross-referencing the constant:

```python
output:
    HTML = 'trimming_ont/report/html.iob'  # trimming_ont.OUTPUT_REPORT
```

---

## 4. Rule naming — `<workflow>_<step>`

All rules are prefixed with the workflow name so the DAG is immediately readable:

```
bacmet_prodigal
bacmet_blastp
bacmet_filter_blastp
bacmet_report
trimming_ont_seqkit
trimming_ont_nanoplot_pre
```

---

## 5. Output paths — always prefixed with the workflow name

Both output paths and `params.dir_` use the workflow name as root directory:

```python
output:
    FASTA = 'bacmet/prodigal/tool/fasta.io'
params:
    dir_ = 'bacmet/prodigal/tool'
```

> `params.dir_` always exactly matches the directory of the output files.
 
To avoid having to specify this parameter, you can use the helper function `snakemakeutils.get_rule_dir(output)`.

---

## 6. Docstrings — one concise sentence per rule

```python
rule bacmet_blastp:
    """
    Runs blastp to identify protein matches.
    """
```

Plain English, imperative form, always present — no exceptions.

---

## 7. Input/output key naming and spacing

- **SCREAMING_SNAKE_CASE** for all keys
- **Spaces around `=`** in all blocks
- `INFORMS` inputs from another rule are qualified as `INFORMS_<tool>` so their origin is clear in the DAG

```python
input:
    FASTA            = rules.bacmet_prodigal.output.FASTA,
    INFORMS_prodigal = rules.bacmet_prodigal.output.INFORMS,
    INFORMS_nanoplot = rules.trimming_ont_nanoplot_pre.output.INFORMS
output:
    HTML    = 'bacmet/report/html.iob'
    INFORMS = 'bacmet/blastp/informs.io'
```

---

## 8. Cross-referencing inputs between modules

| Source                  | How to reference                                                           |
|-------------------------|----------------------------------------------------------------------------|
| Same `.smk`             | `rules.rule_name.output.KEY`                                               |
| Another workflow module | Constant from that module's `.py` header, e.g. `trimming_ont.OUTPUT_READS` |

---

## 9. `run:` block structure

Follow a consistent order:

1. Import tools inside the block
2. Instantiate and configure the tool
3. Add inputs
4. Create `Step` and run
5. Dump outputs

Use short inline comments when the block has distinct phases:

```python
run:
    from camel.app.tools.blast.blastp import Blastp

    # Create & run tool
    blastp = Blastp()
    blastp.update_parameters(...)
    snakemakeutils.add_io_inputs(blastp, input)
    step = Step(rule_name=str(rule), tool=blastp, dir_=Path(params.dir_))
    step.run()

    # Dump output
    snakemakeutils.dump_io_outputs(blastp, output)
```

---

## 10. Empty / disabled rules

For every rule that produces a report or summary that could be disabled, provide a matching `_empty` variant that can 
be used when the assay is disabled:

```python
rule bacmet_report_empty:
    """
    Creates an empty report when this analysis is disabled.
    """
    output:
        HTML = 'bacmet/report/html-empty.iob'  # bacmet.OUTPUT_REPORT_EMPTY
    run:
        from camel.app.core.snakemake import snakepipelineutils
        snakepipelineutils.create_empty_report_section('BacMet', Path(output.HTML))
```

---

## 11. Blank lines between rules

Exactly **one** blank line between rule definitions — no double blank lines.

---

## Summary checklist

- [ ] `.smk` has a matching `.py` header with `SNAKEFILE`, `INPUT_*`, `OUTPUT_*` constants
- [ ] Path constants grouped by category with comments in `.py`
- [ ] Heavy imports inside `run:` blocks only
- [ ] Rule names prefixed: `<workflow>_<step>`
- [ ] All paths prefixed: `<workflow>/...`
- [ ] `params.dir_` always matches the output directory
- [ ] Spaces around `=` in all blocks
- [ ] `INFORMS` keys qualified: `INFORMS_<tool>`
- [ ] Output paths exported to other modules annotated: `# module.CONSTANT`
- [ ] Every rule has a docstring
- [ ] Empty rule provided for every optional report/summary
- [ ] Exactly one blank line between rules
