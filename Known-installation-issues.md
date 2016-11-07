1. You need to link to GSL in your local version of the Makefile.
2. Sometimes, "make test" can fail. In that case, go to "ccl_test.c" and comment out "define CTEST_SEGFAULT"