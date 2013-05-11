To do:

* Integrate tests into llvm/test/CodeGen/VectorProc
* Does not save link(r30) across a function call.
* Need to support sext_inreg form (use new sext8 and sext16 instructions).  Binary operators and ones with functional syntax need to have a more general multiclass so we don't need to copy/paste the existing ones.
* Mix scalar/vector operands (does not seem like this is a legal llvm asm construct now, probably need to do a BUILD_VECTOR with the same scalar register)
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Reciprocal
* Floating point division (use lowering to break down into estimate/refinement?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)