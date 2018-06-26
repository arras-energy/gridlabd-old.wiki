The following is the basic procedure for installing GridLAB-D from this GitHub project.

# Mac OSX and Linux

1. Brew
~~~
% ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
% brew doctor
~~~
(some older versions of MacOS may require you to use `sudo brew doctor`)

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

4. Download, autoreconf and customize:
~~~
% mkdir source
% cd source
% git clone https://github.com/dchassin/gridlabd .
% autoreconf -isf
% ./customize status
Enabled:
Disabled: rest comm control debug matlab network plc gismo transactive powernet blockchain
~~~
You can learn how to change which modules are enabled using `./customize help`. Then you can check the build configuration with the command:
~~~
% ./customize configure status
--enable-silent-rules
--prefix=/usr/local
--with-mysql=/usr/local
'CXXFLAGS=-w -O2'
'CFLAGS=-w -O2'
~~~
You can learn how to change the configuration using `./customize configure help`. Then you can configure using the customized configuration with the command
~~~
% ./customize configure
~~~

5. Build, install, and validate:
~~~
% make
% make install
% make validate
~~~