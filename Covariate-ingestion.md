## Additional R packages
* ncd4
* doParallel
* rts

To do the covariate ingestion， R needs these additional packages installed.
## Preparation 
1. Copy covariate files to the created subfolder of `Layers` in the pipeline. The folder name for the given covariate is same as the value defined in the `covariate_dictionary.yml`.
## Ingestion
1. Set the environmental variable `COVARIATE_DATABASE_PASSWORD`. This is the user password of database cholera_covariates running on idmodeling2.
2. using `prepare_covariates_cmd.R` to start the covariate injection.
    * `-u` user name of database `cholera_covariates`
    * `-d` path of the covariate folder Layers
    * `-r` resolution of space, the default value 20. It means 20km * 20km. 
    * `-t` resolution of time, the default value is `1 year`
    * `-i` flag to do the ingestion. Candidate values are TRUE or FALSE.
    * `-x` flag to overwrite covariates metadata table in database. Candidate values are TRUE or FALSE.
    * `-m` flag to re-extract metadata information
    * `-c` List of covariates to use, specified as abbreviations separated by comma. The abbreviation for covariate is defined in `covariate_dictionary.yml`.
    * `-g` Name of full grid.
    * `-p` Flag to do the parallel processing.
For other command arguments, please check the file `prepare_covariates_cmd.R` for more details.


Pengcheng to describe how to 
* setting up the master grid (incl the config parameters)
* run prepare_covariates_cmd for covariate ingestion (1km)
* run prepare_covariates_cmd for covariate ingestion ad 20 km