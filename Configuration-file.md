Here is an example configuration file with the baseline model settings, as of August 2022.

```
name: KEN_2016_2020_20km
taxonomy: taxonomy-working/working-entry1
countries: ['405']
countries_name: ['KEN']
aoi: raw
res_space: 20
res_time: '1 years'
smoothing_period: 1
case_definition: 'suspected'
start_time: '2016-01-01'
end_time: '2020-12-31'
covariate_choices: ['dist_to_water', 'dist_to_coast', 'water_access', 'san_access']
covariate_transformations: 
 - name: 'pop_1_years_20_20'
   transform_name: 'log_pop'
   transform_function: !expr |
    .Primitive("log")
data_source: 'sql'
ovrt_metadata_table: no
ingest_covariates: no
ingest_new_covariates: no
covar_warmup: yes
warmup: yes
censoring: yes
censoring_thresh: 0.75
aggregate: yes
time_effect: yes
time_effect_autocor: no
tfrac_thresh: 0.25
use_pop_weight: yes
beta_sigma_scale: 1.0
sigma_eta_scale: 5
obs_model: 1
exp_prior: no
stan:
  ncores: 2
  model: 'update_yearly_dagar_timevary_speedup_flexible.stan'
  genquant: 'update_yearly_dagar_timevary_speedup_flexible_generate.stan'
  niter: 5
  recompile: yes
```

Argument dictionary

* name: custom name for model run
* countries: location ID in the middle distance database
* countries_name: custom location name
* OCs: list of OCs that should be used as model input data; if none are listed, all available OCs are used (default: )
* aoi: area of interest, change from the default value only for testing purposes (default: raw)
* res_space: spatial resolution of the model in km
* res_time: temporal resolution of the model (default: 1 years)
* case_definition: suspected means sCh will be used (default: suspected)
* covariate_choices: refer to https://github.com/HopkinsIDD/cholera-covariates/blob/main/covariate_dictionary.yml
* covariate_transformations: a list of covariates that need to be transformed (e.g., log scale). 'name' refers to the name of the covariate that need to be transformed and the name could be found in the covar_cube. 'transform_name': the name of the newly transformed covariate. 'transformation_function': to specify the transformation function for a specific covariate. the function format is: "!expr |" followed by the actual function. 
* data_source: (default: sql)
* ovrt_metadata_table: yes/no overwrite metadata table; should always be no except for integration tests (default: no)
* ingest_covariates: ingest covariates that are not previously ingested, including new aggregations of existing covariates; used only for covariate ingestion runs (default: no)
* ingest_new_covariates: creates metadata tables for covariates that have not been previously ingested in any form; used only for covariate ingestion runs (default: no)
* covar_warmup: yes/no should the GAM warmup should be run with covariates (default: yes)
* warmup: yes/no should the GAM warmup be run (default: yes)
* censoring: yes/no are observations censored in time in the model? (default: no)
* censoring_thresh: 
* aggregate: yes/no are observations aggregated to res_time? (default: yes)
* time_effect: yes/no is there a random effect for each time slice
* time_effect_autocor: yes/no is there a sum-to-zero constraint on time slice random effects, thus imposing autocorrelation? (default: no)
* beta_sigma_scale: precision for the prior on regression coefficients (default: 1)
* sigma_eta_scale: value for scaling the time slice random effects (default: 5) 11/2022: considering moving to 2 (narrower eta prior)
* tfrac_thresh: All observations with a tfrac below tfrac_thresh are dropped from the model. Do not include this argument unless you want to use it. (default: 0) 08/2022: We decided to use 0.25 at baseline in our models (i.e., drop observations with tfrac below 0.25), but the default value was not changed in the code.
* set_tfrac: All observations tfracs will be overwritten to the value specified by this argument. Do not include this argument unless you want to use it.
* use_weights: Apply alternate weights to observations contributing to the likelihood. 8/2022 This option is obsolete as we do not anticipate using this method. (default: no)
* use_pop_weight: Weight 20 x 20 km grid cells according to their 1 x 1 km subgridded population weight. A weight of 0.9 means that 90% of the population in the 20x20 km grid cell should be used as the denominator in the incidence rate calculation for that grid cell (i.e. 10% of the 1x1 km subgrid cells fall outside of the observation's location period border) (default: yes)
* obs_model: Designate which observation model should be used in the Stan model; 1: poisson, 2: quasipoisson, 3: negative binomial (default: 1)
* lambda: Overdispersion parameter that accompanies the obs_model selection. If Poisson, lambda is NULL (default: NULL)
* exp_prior: Should a double exponential prior be applied to covariate coefficients? Useful when considering many covariates at once and want a shrinkage prior (default: no)