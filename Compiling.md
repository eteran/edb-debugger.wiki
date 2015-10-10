If compiling from a git clone, please be sure to clone correctly by following the instructions found on the [[Cloning-The-Repository]] page.

Compiling edb is generally quite simple. edb currently depends on the following packages:

####Tested Compilers

Compiler                                   | Version Test
------------------------------------------- | ----------------
[GCC](http://gcc.gnu.org)                   | >= 4.8 
[Clang](http://clang.llvm.org/)             | >= 3.4 

####Dependencies

Dependency                                  | Version Required
------------------------------------------- | ----------------
[Qt](http://www.qt.io/)                     | >= 4.6
[Boost](http://boost.org)                   | >= 1.35
[Capstone](http://www.capstone-engine.org/) | >= 3.0

Many distributions already have packages that satisfy these.

Once you have Qt installed, it is as simple as

    $ qmake
    $ make

This will build the debugger along with all plugins I have written. On certain systems your qmake make be named slightly differently, I've noticed that the Fedora Core RPMs name it `qmake-qt4`.

If you are planning on doing a `make install`, you likely want to specify the default plugin path, here's how you would do that.


    $ qmake -makefile DEFAULT_PLUGIN_PATH="/usr/local/lib/edb/"
    $ make

For installation information, see [[Installing]]