## Additional R packages
* ncd4
* doParallel
* rts

To do the covariate ingestion， R needs these additional packages installed.
## Preparation 
1. Copy covariate files in branch **dev_jk** from the repo [cholera-covariates ](https://github.com/HopkinsIDD/cholera-covariates)o the the subfolder in the `Layers`, which should be in the pipeline folder. The folder name for the given covariate is same as the value defined in the `covariate_dictionary.yml`.
## Ingestion 
1. using `prepare_covariates_cmd.R` to start the covariate injection.
    * `-u` user name of database `cholera_covariates`
    * `-d` path of the covariate folder Layers
    * `-r` resolution of space, the default value 20. It means 20km * 20km. 
    * `-t` resolution of time, the default value is `1 years`
    * `-i` flag to do the ingestion. Candidate values are TRUE or FALSE.
    * `-x` flag to overwrite covariates metadata table in database. Candidate values are TRUE or FALSE.
    * `-m` flag to re-extract metadata information
    * `-c` List of covariates to use, specified as abbreviations separated by comma. The abbreviation for covariate is defined in `covariate_dictionary.yml`.
    * `-g` Name of full grid.
    * `-p` Flag to do the parallel processing.

For other command arguments, please check the file `prepare_covariates_cmd.R` for more details.

2. The script `idm_call_prepare_covar.sh` can be used to submit the slurm job for covariate ingestion. Set the environmental variable `COVARIATE_DATABASE_PASSWORD`. This is the user password of database cholera_covariates running on idmodeling2.

### Ingestion Order
1. In database，if table `master_grid` does not exist, it should be created first.

2. create table public.grid_1_1 with prepare_grid_cmd.R  
`Rscript Analysis/R/prepare_grid_cmd.R -d ./ -u database_user_name -r 1 -i TRUE `
3. Then, the next step is to ingest covariates at scale 1km * 1km  
`Rscript .../cholera-mapping-pipeline/Analysis/R/prepare_covariates_cmd.R -u database_user_name -d .../cholera-mapping-pipeline/Layers -r 1 -t 1 years -i TRUE -o TRUE -x TRUE -m TRUE -c p -g public.grid_1_1 -p FALSE`
4. create table public.grid_20_20 with prepare_grid_cmd.R<br>
`Rscript .../Analysis/R/prepare_grid_cmd.R -u pfang -d .../Layers -r 20 -i TRUE`
3. After finishing the previous step, the next step is to aggregate the covariate at scale 20km * 20km.<br>
`Rscript .../cholera-mapping-pipeline/Analysis/R/prepare_covariates_cmd.R -u database_user_name -d .../cholera-mapping-pipeline/Layers -r 1 -t 1 years -i TRUE -o TRUE -x TRUE -m TRUE -c p -g public.grid_1_1 -p FALSE`