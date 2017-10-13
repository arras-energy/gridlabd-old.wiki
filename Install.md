The following is the basic procedure for installing GridLAB-D from this GitHub project.

# Mac OSX and Linux

1. Brew
~~~
% ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
% sudo brew doctor
~~~

2. Build tools:
~~~
% brew install autoconf
% brew install automake
% brew install libtool
~~~
On some system you will need to replace `sed` with the GNU version
~~~
% brew install gnu-sed
% sudo ln -s /usr/local/bin/gsed /usr/local/bin/sed
~~~
Verify that `PATH` finds `/usr/local/bin/sed` first:
~~~
% which sed
/usr/local/bin/sed
~~~
If not, change your `PATH` environment variable so it does.
~~~
% export PATH=/usr/local/bin:$PATH
~~~
3. Required libraries:
~~~
% brew install xerces-c
% brew install mysql-connector-c
% brew install armadillo
~~~

4. Customize:

~~~
% ./customize status
% ./customize configure status
% ./customize configure
~~~

5. Build, install, and validate:
~~~
% make install
% make validate
~~~