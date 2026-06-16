`CAMEL` is the underlying system used to run the bioinformatics workflows and stand-alone tools maintained by the 
bioinformatics platform at Sciensano.

**WARNING**: This is a complex codebase, so you might run into bugs or compatibility issues. You can open an [issue](../../issues) to resolve these.

## What is CAMEL?

- `CAMEL` is the system that powers the bioinformatics workflows developed by the Sciensano Bioinformatics Platform.
- `CAMEL` is **not a sandbox** for running arbitrary bioinformatics tools or for interactively creating custom workflows. 
While we strongly encourage the use of our framework, it is not intended to serve as a flexible, general-purpose 
bioinformatics platform. 
- If extensive customization is required, we recommend using alternative platforms such as [Bactopia](https://github.com/bactopia/bactopia).
- `CAMEL` workflows are designed with traceability and reproducibility as primary goals and therefore intentionally offer 
limited flexibility.
- An overview of the published workflows is provided [here](citations).

## Disclaimers 

- `CAMEL` requires substantial computational resources and storage
- Not all tools and pipelines in `CAMEL` are guaranteed to run on your system.

## Getting started

- [Installation](installation)
- [Running a tool](tools)
- [Running a pipeline](running_pipelines)
