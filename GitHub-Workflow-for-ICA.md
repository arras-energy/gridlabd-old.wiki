1. Create branches for features from the ICA branch. This only needs to be done once.

|Command|Result|
|------|-----|
|`git checkout use_case/integration_capacity`|Switches to ICA branch|
|`git pull origin use_case/integration_capacity`|Updates ICA branch|
|`git checkout -b use_case/integration_capacity_feature_name use_case/integration_capacity`|Creates a feature branch off of the ICA branch|


2. Before beginning work, make sure that your branch and your files are up to date. This should be done every time you work on the script.

|Command|Result|
|------|-----|
|`git pull origin use_case/integration_capacity`|Updates ICA branch|
|`git pull origin use_case/integration_capacity_feature_name`|Updates feature branch|
|`git checkout use_case/integration_capacity_feature_name`|Switches to feature branch|
|`git merge use_case/integration_capacity use_case/integration_capacity_feature_name`| Updates changes from ICA branch into feature branch|	


3. Commit changes and push. This should be done every time you make changes to the script.

|Command|Result|
|------|-----|
|`git commit -m “message”`|Commits changes with a note|
|`git push origin use_case/integration_capacity_feature_name`|Pushes changed file to the feature branch|


4. Stage a draft pull request on GitHub. Make sure it’s staged for use_case/integration_capacity, _**not for master or develop**_. This should be done every time you make changes to the script.

5. Mark pull request as “Ready for review” and tag reviewers. This should be done _**only**_ when a feature is completed and functional.

6. Reviewers will review GitHub PR UI for code differences and commits that were made. 

7. Reviewers will run tests in feature branch to verify that feature is working.

8. Once compatibility and functionality of new feature is confirmed, reviewer will use GitHub UI to “Squash and Merge.”

