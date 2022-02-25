# Running maps
Checklist to run through when running a map on `cholera-mapping-pipeline`.
## Before launching a run
1. You and at least one other member of the team should review the config file that will be run.
1. Commit the reviewed config file to `cholera-configs`.
1. Check which branch you are on in `cholera-mapping-pipeline`.
1. Git pull in `cholera-configs` and `cholera-mapping-pipeline`.
1. Remove uncommitted changes in `cholera-mapping-pipeline`.
1. Review the `cholera-configs` Github Kanban board and issues for notes on the run you plan to launch.
1. Reinstall taxdat.
1. Check for and remove old data files in the data folder that might be related to your model run.
1. Review the shell (.sh) script that will be used to launch your model run.
## After launching a run
1. Record the branch name(s) for all repos, commit hash for `cholera-mapping-pipeline`, the config settings, and other model launch notes in the Github issue of the `cholera-configs` Kanban board.
1. Update the Kanban board status
## After the run is done
1. Review the model logs to see if the run finished successfully.
1. Commit the model logs to the appropriate `cholera-configs` folder.
1. Commit the Stan-generated model files to the appropriate `cholera-mapping-output` folder (Only perform this step for report/manuscript final runs).
1. Update the Kanban board status
## After the model diagnostic reports are run
As of 25 Feb 2022, model diagnostic reports include: data comparison report and country data report RMD files
1. Commit the html diagnostic files to the appropriate `cholera-configs` folder.
1. Commit intermediate model output files to the appropriate `cholera-mapping-output` folder (Only perform this step for report/manuscript final runs). There may not be intermediate model output files for the model diagnostic reports. However, there were intermediate model output files generated in the creation of the Dec 2021 Gavi report and these should be committed to `cholera-mapping-output`.
1. Update the Kanban board status
1. Post the diagnostic reports in `cholera-taxonomy` Slack channel.