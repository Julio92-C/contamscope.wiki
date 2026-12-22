**contamscope** explores taxonomy and assesses contaminants in low-biomass microbiome data (16S amplicon or shotgun)
with negative controls. One configuration file drives the analysis, an independent check recomputes the results, and
figures and a report draft follow from the same outputs.

## Install

```r
options(repos = BiocManager::repositories())   # decontam comes from Bioconductor
remotes::install_github("Julio92-C/contamscope@v0.2.1")
```

## Guides

The guides live on the website, so they are rebuilt with the code and stay in step with it.

- [Get started](https://julio92-c.github.io/contamscope/articles/getting-started.html): a first run on the example project
- [Setting up a project](https://julio92-c.github.io/contamscope/articles/setting-up-a-project.html)
- [Choosing decontam settings](https://julio92-c.github.io/contamscope/articles/decontam-settings.html)
- [Shotgun inputs](https://julio92-c.github.io/contamscope/articles/shotgun-inputs.html)
- [From results to report](https://julio92-c.github.io/contamscope/articles/from-results-to-report.html)

## Reference

- [Function reference](https://julio92-c.github.io/contamscope/reference/)
- [Configuration template, every option with comments](https://github.com/Julio92-C/contamscope/blob/main/inst/config/contamscope.yml)
- [Changes between versions](https://julio92-c.github.io/contamscope/news/)
- [FAQ](FAQ)

Problems or questions: [open an issue](https://github.com/Julio92-C/contamscope/issues).
