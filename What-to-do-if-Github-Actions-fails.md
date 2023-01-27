This page discusses how to resolve failures in the Github Actions of a Pull Request (PR). 

Situation: You've made a Pull Request to one of the protected branches (eg, master, dev, new_pipeline) and after waiting a bit, you see that something has failed in the Github Actions checks, as indicated by the red X.
<img width="494" alt="image" src="https://user-images.githubusercontent.com/5208766/215204018-b1c90255-f54b-4f36-886b-370e261882e2.png">

1. Click on the PR and navigate to the area that says that there are failing checks. Select "details."
<img width="918" alt="image" src="https://user-images.githubusercontent.com/5208766/215204296-5efc2d5e-495e-468c-85cd-ecd2571d5816.png">

2. You will now see a screen similar to below. You should review the blocks that failed. If there isn't enough context provided in the window, you can click on the gear in the top right to "View raw logs" for a full text file of the log. This will help you identify where the error is.
<img width="550" alt="image" src="https://user-images.githubusercontent.com/5208766/215206280-4d873c0b-27fc-4daf-8a6d-268b7d4d69b9.png">


3. If the error appears to be a failing `taxdat` unit test, you may see something like below under the "Run taxdat tests" section of the Github Actions. You should then identify which test(s) failed and review the code in `packages/taxdat/tests/testthat` to revise the unit test or identify which part of the pipeline code is not working as expected. You may see a similar image under the "Run integration tests" section if there is a failure in the integration test, which is a full pipeline model run for Kenya. To revise the integration test or identify which part of the pipeline code is not working as expected, you may desire to review the code in `test/`. 
<img width="389" alt="image" src="https://user-images.githubusercontent.com/5208766/215205054-13939c4e-ea1e-4368-803c-771517bfdedd.png">

4. If the error appears to be in the Docker image, we will need to make updates to the repository on the `update_docker` branch. When changes are pushed to this branch, Github Actions will deploy a new Docker image to hopkinsidd/choleramappingpipeline Dockerhub. The latest dev image on our Dockerhub will then be used in future Github Action checks to this repository.
<img width="550" alt="image" src="https://user-images.githubusercontent.com/5208766/215206266-f89967fa-03b9-4a37-9a0f-2e5e9fc67df9.png">
