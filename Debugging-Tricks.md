If the compiler generates invalid code that fails a test, try this, add the command line arguments to clang:

    -mllvm -opt-bisect-limit=n

Where n is a number, around 0-2000. Continue to run doing a binary search with the number. The compiler will print the name of all optimization passes to standard out. This can be used to isolate the optimization pass that is causing the issue (https://llvm.org/docs/OptBisect.html)

To see verbose debugging of optimization from clang:

    -mllvm -debug
