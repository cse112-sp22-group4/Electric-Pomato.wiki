All resources on the CI/CD pipeline can be found in the `cse112-sp22-group4/Electric-Pomato/admin/ci_cd/` directory.  
We have made new changes to the pipeline which can be viewed [here](https://github.com/cse112-sp22-group4/Electric-Pomato/blob/main/admin/ci_cd/phase1.md)  

Changes to pipeline:
 - Added step for running minification on the source code before deployment
 - Added step for deploying a staging version of the website when a pull request is opened
 - Added step for Cypress end-to-end testing after deployment to staging
   - Note: The service worker for the end-to-end tests has a chance to register late, which causes the tests to fail. You may need to rerun the end-to-end testing workflow multiple times for the code to pass 
 - Changed workflows to only run when specific files/folders are changed

The previous status document can be found [here](https://github.com/cse112-sp22-group4/Electric-Pomato/blob/main/admin/ci_cd/cse_110/Team%2029%20-%20CI_CD%20Pipeline%20Phase%202.pdf).