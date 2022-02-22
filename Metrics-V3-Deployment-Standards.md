## PR Best Practices
* Branch Naming: 
    * Follow the following pattern to name the branch <author>/<branch-type>/<branch-name> for ex: rohit/feature/CERES-654-Create-controller-class. 
    * Branch type can be like feature, bugfix.
    * Avoid using long descriptive names.
* PRs should be less than 500 changed lines.
* A large PR should be made over series of small PRs.
* The title of PR should be descriptive of what changed.
* Every repo has a PR template added. Always follow that patter for creating PR.
* Make sure to test everything on local before creating a PR.
* Commit messages should be small and descriptive.
* Reply to all the comments received in the PR with a text or emoji.
* Follow a google style coding formatting. (https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml)

## Build Requirements
* Need to have a pipeline to deploy automatically the code merged in master to dev environment.
* Need to create tagged images as part of CI/CD.

## Requirements to promote build to PROD
* We are leaning towards using Github workflow instead of multiple branches with Git flow workflow for the git branching model.
* There will always be one main branch and that is master branch. Devs will create feature branch off master branch and merge their changes into master branch only when it's done.
* A PR build is required which will run unit test cases and e2e test cases. A PR will also required review from other devs and merge to master should be blocked until all the checks are green.
* Once PR is all green and ready to merge a build trigger is required to automatically deploy the new master changes to dev environment after creating a new tagged build image.
* Now the tagged build can be manually move to staging environment and we can run some tests like automation test suites, performance/load tests and system tests in staging.
* After this automatically deploy the build to production.

#### NOTES:
* Jira has support for creating branches with suggested naming.
* We can divide into multiple PR. First PR can be just a skeleton and then build up on that.
* Static code analysis? Do we need to have tool like SonarQube?
* Can we make formatting check as part of PR build pipeline?