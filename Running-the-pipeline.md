This page gives a short description of how to run the pipeline. Currently it is only possible to run the pipeline on our local cluster `idmodeling`, or using the docker image as described [the section on writing tests](https://github.com/HopkinsIDD/cholera-mapping-pipeline/wiki/Writing-tests-for-the-testing-framework). Before starting work on the pipeline, you will also want to review the [Best Practices](https://github.com/HopkinsIDD/cholera-mapping-pipeline/wiki/Best-Practices) page for information about the project workflows.

The pipeline is contained in two repositories, `HopkinsIDD/cholera-mapping-pipeline` (public) which contains scripts and the `taxdat` package, and `HoplinsIDD/cholera-covariates` (private) which contains the raw raster covariates used in the pipeline. This page assumes you have access to the latter. 

A general workflow for running the pipeline consists in:
- writing configuration files (see the [section on config files](https://github.com/HopkinsIDD/cholera-mapping-pipeline/wiki/Configuration-file))
- running the pipeline calling the main script `Analysis/R/set_parameters.R`
- producing run reports with scripts in `Analysis/output`

# Setting up the repos
Start by pulling `cholera-mapping-pipeline`:

```git clone https://github.com/HopkinsIDD/cholera-mapping-pipeline.git```

Currently the pipeline is under active development and branches could present significant differences. At this stage it is recommended to run from branch `dev`. If modifying the pipeline, it is recommended to create a new dev branch `dev_<user initials>` and only do pull requests to `dev`.

Once downloaded, clone the repo `cholera-covariates` into a folder called `Layers` and lfs pull its content (this may take a while):

```
cd cholera-mapping-pipeline
git clone https://github.com/HopkinsIDD/cholera-covariates.git Layers
```

The file `Layers/covariate_dictionary.yml` contains the covariate metadata which is used when creating the input to the mapping pipeline. In most cases this repo is only used to read covariates and users should not commit changes to the files in the repo.

If you need to ingest new covariates to the database lfs pull the content of the covariates

```
cd Layers
git lfs pull
```

Then clone the repo `cholera-configs` into a folder called `configs`:

```
https://github.com/HopkinsIDD/cholera-configs.git configs
```

Clone the repo `cholera-mapping-output` into a folder called `Analysis/data`: 

```
git clone git@github.com:HopkinsIDD/cholera-mapping-output.git
```

Clone the repo cholera-mapping-reports to a folder that will store logs and diagnostic reports from production runs:

```
git clone git@github.com:HopkinsIDD/cholera-mapping-reports.git
```

## Dealing with large repositories

If you have trouble checking out branches in a repo with large file storage (`cholera-covariates`, `cholera-mapping-output`, `cholera-mapping-reports`), follow the next steps to resolve this issue.

```
export GIT_LFS_SKIP_SMUDGE=true
git checkout <branch>
unset GIT_LFS_SKIP_SMUDGE
git lfs pull
```

# Style
Find the pinned note in the Slack channel `cholera-taxonomy` that discusses a "pre-commit" file. Download the pre-commit file and move it to `cholera-taxonomy/.git/hooks`.

# Installing `taxdat`
The pipeline relies on the package `taxdat`. Before installing it be sure to copy the Rscript containing your Cholera Taxonomy and postgres credentials to the package folder:

```
cp Analysis/R/database_api_key.R packages/taxdat/R
R -e "roxygen2::roxygenize('packages/taxdat')"
R CMD INSTALL packages/taxdat
```

# Writing a config
The pipeline works with a configuration file to specify the parameters of the run. A description of the fileds is given in the [section on config files](https://github.com/HopkinsIDD/cholera-mapping-pipeline/wiki/Configuration-file). We will use the example in `Analysis/configs/example_config.yml` (todo).

# Running the pipeline
The pipeline is run calling:

```Rscript Analysis/R/set_parameters.R -c Analysis/example_config.yml```

Data and output are written to `Analysis/data`.

An example of SLURM script to run the model on idmodeling is:

```
#!/bin/bash
#SBATCH --job-name=run_setup_%j.job
#SBATCH --output=logs/run_setup_%A_%a.log
#SBATCH --time=7-00:00
#SBATCH --mem=15G
#SBATCH -c 4

echo "Beginning of script"
date
TAXDIR=<path_to_cholera-mapping-pipeline>
CONFIG=$1
RSCRIPT=/opt/R/4.0.3/bin/Rscript

cd $TAXDIR

$RSCRIPT $TAXDIR/Analysis/R/set_parameters.R -c $TAXDIR/$CONFIG  || exit 1
echo "End of script"
date
```
and can be run:

```
sbatch run_map.slurm Analysis/example_config.yml
```
# Build run report
Reports can be built with `Analysis/output/country_data.Rmd`. This report is currently set up for single country runs.


# Segmented Job

You may want to submit jobs so that the data preparation is done in one job and the stan submission is done in another job (these sections have different space/core requirements).  You could use two scripts stan_not_included.sh (first) and stan_included.sh (second): 

```
#!/bin/bash
#SBATCH --job-name=run_setup_%j.job
#SBATCH --nodelist=idmodeling2
#SBATCH --output=logs/run_setup_%A_%a_preparation.log
#SBATCH --time=1-00:00
#SBATCH --mem=15G

echo "Beginning of script"
date
TAXDIR=<path_to_cholera-mapping-pipeline>
CONFIG=$1
RSCRIPT=/opt/R/4.0.3/bin/Rscript

cd $TAXDIR
export CHOLERA_SKIP_STAN=TRUE
$RSCRIPT $TAXDIR/Analysis/R/set_parameters.R -c $TAXDIR/$CONFIG  || exit 1
sbatch stan_included.sh
echo "End of script"
date
```

and

```
#!/bin/bash
#SBATCH --job-name=run_setup_%j.job
#SBATCH --output=logs/run_setup_%A_%a_stan.log
#SBATCH --time=7-00:00
#SBATCH --mem=15G
#SBATCH -c 4

echo "Beginning of script"
date
TAXDIR=<path_to_cholera-mapping-pipeline>
CONFIG=$1
RSCRIPT=/opt/R/4.0.3/bin/Rscript

cd $TAXDIR
export CHOLERA_SKIP_STAN=FALSE
$RSCRIPT $TAXDIR/Analysis/R/set_parameters.R -c $TAXDIR/$CONFIG  || exit 1
echo "End of script"
date
```