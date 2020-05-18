To create an EC2 instance using a public `gridlabd` AMI, go to the new EC2 console and click on `Launch instance`.

In the `search` field, enter `gridlabd`.  Click on the results in the "Community AMIs" and select the GridLAB-D AMI you prefer.  The naming scheme is as follows:

# Production Images

~~~
gridlabd/<major>.<minor>.<patch>-<build>-<branch>/<base-instance>/<image-name>-<version>
~~~

For a list of the latest image names, see [[Docker Images]]

# Development Images

~~~
gridlabd/<major>.<minor>.<patch>-<build>-<branch>/<base-instance>/<version>
~~~

Choose the instance type you want, and click `Review and Launch`.