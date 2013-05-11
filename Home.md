To do:

* Does not save link(r30) across a function call.
* Mix scalar/vector operands (does not seem like this is a legal llvm asm construct now)
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Reciprocal
* Floating point division (use lowering to break down into estimate/refinement?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)
