## `cs_run()` warns that the verification did not run

The independent check recomputes the outputs in Python (pandas). It uses `uv run --with pandas python` when
[uv](https://docs.astral.sh/uv/) is installed, otherwise `python`, or the command in the configuration's
`verify: python:`. Without Python it warns and the results are written unverified. Install uv, or run
`cs_run(..., verify = FALSE)` to skip the check on purpose.

## Installing fails because decontam is not found

decontam is a Bioconductor package. Set the repositories before installing:
`options(repos = BiocManager::repositories())`, or install it first with `BiocManager::install("decontam")`.

## The SCRuB step says SCRuB is not installed

SCRuB is optional and not on CRAN: `remotes::install_github("Shenhav-and-Korem-labs/SCRuB")`. It only runs when
`filter: decontam: scrub: enabled: true`.

## Why are summaries per patient rather than per library?

Since 0.2.0 the patient is the unit of analysis: each patient is collapsed to one column before averaging, so
patients who gave more libraries do not weigh more. `filter: decontam: unit` chooses whether the decontam removal
follows the library-level or the patient-level result; both are written. See [NEWS](https://julio92-c.github.io/contamscope/news/).

## My MetaPhlAn input skips the rarefaction figure

A merged MetaPhlAn table, or profiles without the estimated-reads column, gives relative abundances rather than reads.
contamscope scales them to parts per million and notes it; rarefaction needs reads, so that figure is skipped. Profiles
with the estimated-reads column give reads. See [Shotgun inputs](https://julio92-c.github.io/contamscope/articles/shotgun-inputs.html).

## Where do I report a problem?

[Open an issue](https://github.com/Julio92-C/contamscope/issues) with the error, your `contamscope.yml` (without private paths) and `sessionInfo()`.
