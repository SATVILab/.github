# South African Tuberculosis Vaccine Initiative

SATVI is a clinical research centre in the Faculty of Health Sciences at the University of Cape Town. We study immunity to tuberculosis and develop and evaluate TB vaccines. Here we share research software, data and code that accompany our publications.

## Find a project

[Browse active repositories](https://github.com/orgs/SATVILab/repositories?q=archived%3Afalse) · [Browse R packages](https://satvilab.r-universe.dev/packages) · [Check package builds](https://satvilab.r-universe.dev/builds)

For a published study, start with the repository linked in the paper. Use its release, branch or commit to reproduce the analysis. A compendium may bring together several repositories.

| Repository prefix | What you’ll find |
| --- | --- |
| [Comp](https://github.com/orgs/SATVILab/repositories?q=Comp+in%3Aname) | Study setup, component repositories and instructions |
| [DataTidy](https://github.com/orgs/SATVILab/repositories?q=DataTidy+in%3Aname) | Data preparation scripts and documented datasets |
| [Analysis](https://github.com/orgs/SATVILab/repositories?q=Analysis+in%3Aname) and [Report](https://github.com/orgs/SATVILab/repositories?q=Report+in%3Aname) | Analysis code, figures and reports |
| [Pipeline](https://github.com/orgs/SATVILab/repositories?q=Pipeline+in%3Aname) and [Utils](https://github.com/orgs/SATVILab/repositories?q=Utils+in%3Aname) | Shared functions and workflows |

## Use our R packages

For a new project, install packages from [SATVI’s R-universe](https://satvilab.r-universe.dev) alongside CRAN. For example, [projr](https://github.com/SATVILab/projr) records and reproduces versioned project builds.

```r
install.packages("projr", repos = c(
  SATVI = "https://satvilab.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))
```

See the [package registry](https://github.com/SATVILab/SATVILab.r-universe.dev#readme) for Bioconductor dependencies and source versions. Check each project’s README and licence before reusing data.
