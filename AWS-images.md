To create an EC2 instance using a public `gridlabd` AMI, go to the new EC2 console and click on `Launch instance`.

In the `search` field, enter `gridlabd`.  Click on the results in the "Community AMIs" and select the GridLAB-D AMI you prefer.  The naming scheme is as follows:

# Production Images

~~~
gridlabd/<major>.<minor>.<patch>-<build>-<branch>/<base-instance>/<image-name>-<version>
~~~

| Image name | Release date | AMI id | Remarks |
| ---- | ---- | ---- | ---- |
| gridlabd/4.2.1-200508-master/ec2/beauharnois-03 |  2020-05-08 | ami-00a8193bfb5597fe0 | Other linux, 64-bit, EBS |

# Development Images

~~~
gridlabd/<major>.<minor>.<patch>-<build>-<branch>/<base-instance>/<version>
~~~

Choose the instance type you want, and click `Review and Launch`.