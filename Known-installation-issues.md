1. If you are having issues with GSL versions linking, please try the following during the configuration step:
````sh
./configure CFLAGS="-I/usr/local/include" LDFLAGS="-L/usr/local/lib"
````
2. If you move or delete the source directory after installing CCL, some functions may fail. The source directory contains files needed by CLASS (which is contained within CCL) at run-time.
3. If you are planning to compile your own file that calls CCL, then you should add the following to your .bashrc:
````sh
export LD_LIBRARY_PATH=/path/to/where/ccl/is/installed/lib:$LD_LIBRARY_PATH
````