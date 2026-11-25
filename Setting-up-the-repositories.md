# Baobab (UNIGE) Environment Setup
The data and grid pull components of the cholera mapping pipeline may only be run from the UNIGE HPC clusters. The below repositories should be set up on your baobab/yggdrasil/bamboo server account.

## 1. Clone repositories (one-time, at project root)

```bash
git clone https://github.com/HopkinsIDD/cholera-mapping-pipeline.git
cd cholera-mapping-pipeline
git clone git@github.com:HopkinsIDD/cholera-configs.git Analysis/configs
git clone git@github.com:HopkinsIDD/cholera-mapping-output-1.git Analysis/data
git clone git@github.com:HopkinsIDD/cholera-mapping-reports.git Analysis/output
```

Run these from the root directory `cholera-mapping-pipeline`.
The repos are private: SSH access to GitHub from Baobab must be configured first (`ssh -T git@github.com` should return `Hi <username>!`).

```bash
mkdir Layers
```
Download the covariate_dictionary.yml in the repo (https://github.com/HopkinsIDD/cholera-covariates.git) and move it to `cholera-mapping-pipeline/Layers`

## 2. Load the environment

Every new Baobab session, from the `cholera-mapping-pipeline` root:

```bash
source load_cholera_env.sh
```

Must be `source` and not `sbatch`, or the loaded modules will not persist in the shell.
