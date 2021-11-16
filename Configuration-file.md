Here is an example configuration file.

```
name: KEN_2015_2019_20km
taxonomy: taxonomy-working/working-entry1
countries: KEN
countries_name: KEN
aoi: raw
res_space: 20
res_time: 1 years
smoothing_period: 1
case_definition: suspected
start_time: '2015-01-01'
end_time: '2015-01-31'
covariate_choices:
- dist_to_water
- water_access
data_source: sql
ovrt_metadata_table: no
ingest_covariates: no
ingest_new_covariates: no
covar_warmup: yes
warmup: yes
censoring: no
aggregate: yes
time_effect: yes
time_effect_autocor: no
beta_sigma_scale: 1.0
sigma_eta_scale: 5
stan:
  ncores: 2
  model: update_yearly_dagar_timevary_speedup_flexible.stan
  niter: 5
  recompile: yes
```

Argument dictionary

* name: custom name for model run
* OCs: list of OCs that should be used as model input data; if none are listed, all available OCs are used (default: )
* aoi: area of interest, change from the default value only for testing purposes (default: raw)
* res_space: spatial resolution of the model in km
* res_time: temporal resolution of the model (default: 1 years)
* case_definition: suspected means sCh will be used (default: suspected)
* covariate_choices: refer to https://github.com/HopkinsIDD/cholera-covariates/blob/main/covariate_dictionary.yml
* data_source: (default: sql)
* ovrt_metadata_table: yes/no overwrite metadata table; should always be no except for integration tests (default: no)
* ingest_covariates: ingest covariates that are not previously ingested, including new aggregations of existing covariates; used only for covariate ingestion runs (default: no)
* ingest_new_covariates: creates metadata tables for covariates that have not been previously ingested in any form; used only for covariate ingestion runs (default: no)
* covar_warmup: yes/no should the GAM warmup should be run with covariates (default: yes)
* warmup: yes/no should the GAM warmup be run (default: yes)
* censoring: yes/no are observations censored in time in the model? (default: no)
* aggregate: yes/no are observations aggregated to res_time? (default: yes)
* time_effect: yes/no is there a random effect for each time slice
* time_effect_autocor: yes/no is there a sum-to-zero constraint on time slice random effects, thus imposing autocorrelation? (default: no)
* beta_sigma_scale: precision for the prior on regression coefficients (default: 1)
* sigma_eta_scale: value for scaling the time slice random effects (default: 5)
* tfrac_thresh: All observations with a tfrac below tfrac_thresh are dropped from the model. "0" should be the default value. Do not include this argument unless you want to use it.
* set_tfrac: All observations tfracs will be overwritten to the value specified by this argument. Do not include this argument unless you want to use it.