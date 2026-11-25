# Baobab (UNIGE) Environment Setup
The data and grid pull components of the cholera mapping pipeline may only be run from the UNIGE HPC clusters. The below repositories should be set up on your baobab/yggdrasil/bamboo server account.

Currently the pipeline is under active development and branches could present significant differences. At this stage it is recommended to run from branch `dev_baobab`. If modifying the pipeline, it is recommended to create a new dev branch `dev_baobab_<user initials>_<feature>` and only do pull requests to `dev_baobab`.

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

Instead of directly cloning the cholera-covariates repo, we recommend to create a new folder called `Layers` under `cholera-mapping-pipeline` folder by using the following code:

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

---

## Dealing with large repositories

If you have trouble checking out branches in a repo with large file storage (`cholera-covariates`, `cholera-mapping-output-1`, `cholera-mapping-reports`), follow the next steps to resolve this issue.

```
export GIT_LFS_SKIP_SMUDGE=true
git checkout <branch>
unset GIT_LFS_SKIP_SMUDGE
git lfs pull
```

# Code Style
We have an automated code styler for our repository in a pre-commit file. All code contributors should set up the pre-commit file in their repository.

1. Find the pinned note in the Slack channel `cholera-taxonomy` that discusses a "pre-commit" file. 
1. Download the pre-commit file and move it to `cholera-mapping-pipeline/.git/hooks`.
1. Make sure that the pre-commit file is executable. In the terminal, type:
```
chmod 755 cholera-mapping-pipeline/.git/hooks/pre-commit
```
1. You may need to add a .gitconfig option for the pre-commit file to work. In the terminal, type:
```
git config --global hooks.R.Rscript Rscript
```
1. You may also need to install the R package `formatR`. 

Congratulations, now any time you make a commit, your code will be automatically styled according to the settings in the pre-commit file.

# Installing `taxdat`
The pipeline relies on the package `taxdat`. Before installing it be sure to copy the Rscript containing your Cholera Taxonomy and postgres credentials to the package folder:

