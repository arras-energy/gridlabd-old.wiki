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

If using OS High Sierra (10.13) 

use 'develop' branch of: 

https://github.com/gridlab-d/gridlab-d.git

configure as: 

~~~
%./configure --prefix=/usr/local 'CXXFLAGS=-w -O2' --with-xerces=/usr/local --with-mysql=/usr/local --enable-silent-rules 'CFLAGS=-w -O2'
~~~

5. Build:
~~~
% make
~~~

Some possible issues you may encounter:

* If you used `brew` to install `xerces-c` and you find the `configure` doesn't find it, then you can use the `third_party/install_xerces` script to install `xerces-c` correctly.  Enter the command `(cd third_party ; . install_xerces)` when in your source folder.

* If you encounter an issue with the `fmin` definition in `platform.h` when used in `connection.cpp` you can replace `min(comma,semic)` with `(comma<semic?comma:semic)`.

* Some more recent MacOS users have encountered a problem with `powerflow/emissions`.  If you don't need the emissions, you can disable it by removing references to it in `powerflow/Makefile.mk` and `powerflow/init.cpp`.

6. Install and validate
~~~
% make install
% make validate
~~~