If the compiler crashes, it will print the path to a standalone, pre-processed source file in its debug output. Generate intermediate code:

    clang -S -emit-llvm -o fail.ll -O3 <program>

Run bugpoint to reduce the failure to a minimal test case (-llc-safe avoids trying to execute the program on the host as a native executable)

    bugpoint -llc-safe fail.ll

This will create a file: bugpoint-reduced-simplified.bc. Convert to a readable text file bugpoint-reduced-simplified.ll:

    llvm-dis bugpoint-reduced-simplified.bc 

To see debugging output:

    llc -debug bugpoint-reduced-simplified.ll
