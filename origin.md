origin -- build origin command line option

# Synopsis
~~~
host% gridlabd --origin
~~~

# Remarks

The --[[origin]] command line option display information about the source code from which the currently install version of GridLAB-D is built.  The purpose of this option is to facilitate troubleshoot when a system has multiple installations with local changes. The information includes the following information collected at the time of the build
- Output from the command `git -remote -v`
- Output from the command `git log -n 1`
- Output from the command `git diff`

# Example

The following is the output for a clean build of master
~~~
host% gridlabd --origin
origin	https://github.com/dchassin/gridlabd (fetch)
origin	https://github.com/dchassin/gridlabd (push)
upstream	https://github.com/gridlab-d/gridlab-d.git (fetch)
upstream	https://github.com/gridlab-d/gridlab-d.git (push)
commit 0547d2befe3feaa52a82adce8ccb9bd194d778e4
Merge: a3942fdc a945619f
Author: aivanova5 <Ivanova.alyona5@gmail.com>
Date:   Wed Jan 23 10:10:37 2019 -0800

    Merge pull request #32 from dchassin/dchassin/docker
    
    [MERGE WITH ISSUES] Deploy docker support

~~~

The following example include diff output from local changes
~~~
host% gridlabd --origin
origin	https://github.com/dchassin/gridlabd (fetch)
origin	https://github.com/dchassin/gridlabd (push)
upstream	https://github.com/gridlab-d/gridlab-d.git (fetch)
upstream	https://github.com/gridlab-d/gridlab-d.git (push)
commit 550f83a916e22e191a3dc41fba7574d3da553e64
Author: David P. Chassin <dchassin@slac.stanford.edu>
Date:   Mon Dec 3 06:34:58 2018 -0800

    Update mysql-setup.sql
    
    Reset password policy for mysql setup
 M utilities/docker/centos/gridlabd.sh
?? utilities/docker/centos-mysql-apache-gridlabd/
diff --git a/utilities/docker/centos/gridlabd.sh b/utilities/docker/centos/gridlabd.sh
index dda98711..42023336 100644
--- a/utilities/docker/centos/gridlabd.sh
+++ b/utilities/docker/centos/gridlabd.sh
@@ -80,7 +80,7 @@ if [ -f customize -a ! -z "${ENABLE}" ]; then
 fi
 autoreconf -isf
 ./configure --enable-silent-rules --prefix=/usr/local --with-mysql=$MYSQLOPT 'CXXFLAGS=-w -O3' 'CFLAGS=-w -O3'
-make install
+make -j8 install
 
 # download weather data
 if [ -d /usr/local/share/gridlabd ]; 
then

~~~