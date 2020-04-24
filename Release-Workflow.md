The new release procedure of HiPAS GridLAB-D is as follows: 

1. Stage `develop` branch to merge into `master`.
- Update `develop` with `master` branch first
- List code changes (ie all PRs that are part of this release)
- List current unresolved issues, if any. 
2. Validate the `develop` branch on local system, CircleCI and DockerHub. If all tests pass move to the next step, otherwise resolve all issues.
3. Merge `develop` into `master`
4. Ensure that DockerHub was able to build the image based on latest commit: `slacgismo/gridlabd:latest`
5. Pull the aforementioned image and tag it with the next release name and number. 
6. Push the image to DockerHub and update [Wiki](https://github.com/slacgismo/gridlabd/wiki/Docker-images).