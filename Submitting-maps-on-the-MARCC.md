Here are step-by-step directions for submitting maps on the MARCC. Currently the data must be pulled on idmodeling and copied over to the MARCC, where the only the Stan model will be run.

If you don't have an account yet, you should start by requesting one [here](https://www.marcc.jhu.edu/request-an-account/).

## Module setup
The file system on MARCC has a `scratch/` and `data/` directories which are user-specific, and a `work` directory that is accessible by all users in the group (more on the file system [here](https://www.marcc.jhu.edu/getting-started/file-systems-and-storage-allocations/)). For now all mapping-related runs have been done from the `work/cholera-taxonomy` directory.

MARCC uses modules to allow users to load software packages that can be individually loaded with the command `ml` (as described [here](https://www.marcc.jhu.edu/getting-started/software/)). R packages will be installed in user-specific folders. A module setup that enables running `run_stan_model.R` is the following:
```
ml gcc/5.5.0
ml R/3.6.1
ml geos
ml gdal/2.2.3
ml netcdf
```
## Installing `sf` and `V8`
For now `run_stan_model.R` requires a number of packages beyond `rstan` (this may change when we separate the GAM initialization into another script), in particular `sf`, as well as `V8`.

Installing `sf` requires specifying the location of `gdal`, and `V8` requires an extra flag export prior to running the installation command.

This can be done as follows:

```
# request interactive job session
interact -p debug -c 4 -t 1:0:0

# load modules
ml gcc/5.5.0
ml R/3.6.1
ml geos
ml gdal/2.2.3
ml netcdf

# This is for the install of the V8 package, which is a dependency of rstan
export DOWNLOAD_STATIC_LIBV8=1

# run R
R

# Install package
install.packages("sf", configure.args = "--with-proj-share=/software/centos7/usr/share/proj/")
install.packages("V8")
```

## Submitting jobs
MARCC uses the SLURM queuing system. The bash script below takes in a directory argument and runs each config file as a separate job array element. One needs only to replace `<userid>` by the MARCC user id, and possibly the array specification depending on the number of configuration files in the directory (note that indexing starts at 0).

```
#!/bin/bash
#SBATCH --job-name=run_stan_%j.job
#SBATCH --output=logs/run_stan_%A_%a.log
#SBATCH --time=7-00:00
#SBATCH --mem=10G
#SBATCH -c 4
#SBATCH --array=0-45
#SBATCH -p unlimited

ml gcc/5.5.0
ml R/3.6.1
ml geos
ml gdal/2.2.3
ml netcdf

echo "Beginning of script"
date
TAXDIR='/home-2/<userid>/work/cholera-taxonomy'
CONFIGDIR=$1
export LTO=-pg

cd $TAXDIR
# CONFIGNAMES=$(ls $TAXDIR/$CONFIGDIR)
CONFIGNAMES=($(ls $TAXDIR/$CONFIGDIR | tr ' ' '\n'))

echo Rscript $TAXDIR/Analysis/R/set_parameters.R -c $TAXDIR/$CONFIGDIR/${CONFIGNAMES[$SLURM_ARRAY_TASK_ID]}
Rscript $TAXDIR/Analysis/R/set_parameters.R -c $TAXDIR/$CONFIGDIR/${CONFIGNAMES[$SLURM_ARRAY_TASK_ID]} -d $TAXDIR -l $TAXDIR/Layers-m TRUE || exit 1
echo "End of script"
date
```