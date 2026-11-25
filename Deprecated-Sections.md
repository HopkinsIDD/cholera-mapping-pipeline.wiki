# This page contains sections from pages that are deprecated. 
---

## [Editing Setting up the repositories](https://github.com/HopkinsIDD/cholera-mapping-pipeline/wiki/Setting-up-the-repositories)
**Jan 2023: Cloning cholera-covariates should no longer be necessary for installing the pipeline. This step may be skipped.**

Once downloaded, clone the repo `cholera-covariates` into a folder called `Layers` and lfs pull its content (this may take a while):

```
git clone https://github.com/HopkinsIDD/cholera-covariates.git Layers/
```

The file `Layers/covariate_dictionary.yml` contains the covariate metadata which is used when creating the input to the mapping pipeline. In most cases this repo is only used to read covariates and users should not commit changes to the files in the repo.

If you need to ingest new covariates to the database lfs pull the content of the covariates

```
cd Layers
git lfs pull
```
**Jan 2023: End Skip**