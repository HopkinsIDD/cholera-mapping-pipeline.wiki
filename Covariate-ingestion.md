## System setup
Covariate ingestion requires the following additional R packages installed:
* ncd4
* doParallel
* rts

## Preparation 
1. Copy covariate files in branch **dev_jk** from the repo [cholera-covariates ](https://github.com/HopkinsIDD/cholera-covariates) to a new folder called `Layers`, which should be placed in the main pipeline folder. The subfolders in the copied `Layers` folder will match covariate names defined in the `covariate_dictionary.yml`. These files will serve as the source of the covariate ingestion.

## Ingestion 
1. Use `Analysis/R/prepare_covariates_cmd.R` to start the covariate ingestion.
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

For other command arguments, please check the file `Analysis/R/prepare_covariates_cmd.R` for more details.

2. Set the environmental variable `COVARIATE_DATABASE_PASSWORD` in slurm script. This is the user password of database cholera_covariates running on idmodeling2. Consult the server administrator if you do not yet have a password for the cholera_covariates database.

### Ingestion Order
1. Create the `master_grid` table in the cholera_covariates database if it does not already exist. 

2. Create table public.grid_1_1.<br> 
`Rscript Analysis/R/prepare_grid_cmd.R -d ./ -u database_user_name -r 1 -i TRUE `

3. Ingest the covariate at scale 1 km x 1 km for all years available in the `Layers` folder.<br> 
```Rscript .../cholera-mapping-pipeline/Analysis/R/prepare_covariates_cmd.R -u database_user_name -d .../cholera-mapping-pipeline/Layers -r 1 -t 1 years -i TRUE -o TRUE -x TRUE -m TRUE -c p -g public.grid_1_1 -p FALSE```

4. Create table public.grid_20_20.<br>
```Rscript .../Analysis/R/prepare_grid_cmd.R -u pfang -d .../Layers -r 20 -i TRUE```

3. Aggregate the 1 km x 1 km covariate to the 20 km x 20 km scale for all years in the `Layers` folder.<br>
```Rscript .../cholera-mapping-pipeline/Analysis/R/prepare_covariates_cmd.R -u database_user_name -d .../cholera-mapping-pipeline/Layers -r 1 -t 1 years -i TRUE -o TRUE -x TRUE -m TRUE -c p -g public.grid_1_1 -p FALSE```

3. When ingesting the population covariate, validate that the 20 km x 20 km population estimates equal to the sum of the corresponding 1 km x 1 km population covariates.<br>
Reference correct population_aggregation.R script