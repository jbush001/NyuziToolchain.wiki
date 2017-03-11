1. Add build directory to path
    
        export PATH=.../NyuziToolchain/build/bin:$PATH

2. Generate random stream

        llvm-stress -size 10000 -o stress.ll
     
3. Run test

        llc -o - stress.ll

If this fails, isolate the failure using instructions in [[Debugging Backend Crashes with bugpoint]]
