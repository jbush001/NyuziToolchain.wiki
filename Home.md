To do:

* Integrate tests into llvm/test/CodeGen/VectorProc
* Does not save link(r30) across a function call.
* Compiler seems to use zextload/sext_inreg instead of sextload (pjwhash.c)
* Mix scalar/vector operands (does not seem like this is a legal llvm asm construct now, probably need to do a BUILD_VECTOR with the same scalar register)
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Reciprocal
* Floating point division (use lowering to break down into estimate/refinement?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)