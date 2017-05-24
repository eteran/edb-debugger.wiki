If compiling from a git clone, please be sure to clone correctly by following the instructions found on the [[Cloning-The-Repository]] page.

Compiling edb is generally quite simple. edb currently depends on the following packages:

#### Tested Compilers

Compiler                                   | Version Test
------------------------------------------- | ----------------
[GCC](http://gcc.gnu.org)                   | >= 4.8 
[Clang](http://clang.llvm.org/)             | >= 3.4 

#### Dependencies

Dependency                                  | Version Required
------------------------------------------- | ----------------
[Qt](http://www.qt.io/)                     | >= 4.6
[Boost](http://boost.org) (Headers Only)    | >= 1.35
[Capstone](http://www.capstone-engine.org/) | >= 3.0
[Graphviz](http://www.graphviz.org/)        | >= 2.38.0 (Optional)

Many distributions already have packages that satisfy these.

Once you have the necessary dependencies installed, it is as simple as this:

	$ mkdir build
	$ cd build
	$ cmake ..
	$ make

This will build the debugger along with all included plugins. 

If you are planning on doing a `make install`, you may want to control the installation prefix to use. In which case, you simply specify it to cmake.

	$ mkdir build
	$ cd build
	$ cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ ..
	$ make

For installation information, see [[Installing]]