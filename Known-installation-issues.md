1. You need to link to GSL in your local version of the Makefile. The default Makefile links to the library path, but it might be the case that your version of GSL is not there. 
2. Sometimes, "make test" can fail. In that case, go to "*tests/ccl_test.c*" and comment out "**define CTEST_SEGFAULT**"
3. Some versions of GCC will need to change a flag in the Makefile from "**-Wpedantic**" to "**-pedantic.**"
4. If you are planning to compile your own file that calls CCL, then you should add the following to your .bashrc:
````sh
export LD_LIBRARY_PATH=/path/to/where/ccl/is/installed/lib:$LD_LIBRARY_PATH
````
5. If you are having issues with GSL versions linking, please try the following:
````./configure CFLAGS="-I/usr/local/include" LDFLAGS="-L/usr/local/lib"
````