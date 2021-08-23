This page gives a short description of how to run the pipeline. Currently it is only possible to run the pipeline on our local cluster `idmodeling`, or using the docker image as described [the section on writing tests](https://github.com/HopkinsIDD/cholera-mapping-pipeline/wiki/Writing-tests-for-the-testing-framework).

The pipeline is contained in two repositories, `HopkinsIDD/cholera-mapping-pipeline` (public) which contains scripts and the `taxdat` package, and `HoplinsIDD/cholera-covariates` (private) which contains the raw raster covariates used in the pipeline. This page assumes you have access to the latter. 

A general workflow for running the pipeline consists in:
- writing configuration files (see the Configuration file section)
- running the pipeline calling the main script `Analysis/scripts/set_parameters.R`
- producing run reports with scripts in `Analysis/output`

# Running on idmodeling
