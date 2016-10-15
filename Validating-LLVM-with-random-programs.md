1. Add build directory to path
    
        export PATH=~/.../NyuziToolchain/build/bin:$PATH

2. Generate random stream

        llvm-stress -size 10000 > stress.ll
     
3. Run test

        llc -o - stress.ll

If this fails, isolate the failure with bugpoint:

    bugpoint -llc-safe ~/stress.ll

This will create a file: bugpoint-reduced-simplified.bc. Convert to a readable text file bugpoint-reduced-simplified.ll:

    llvm-dis bugpoint-reduced-simplified.bc 

To see debugging output:

    llc -debug bugpoint-reduced-simplified.ll