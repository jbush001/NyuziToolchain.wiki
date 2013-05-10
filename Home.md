To do:

* Fails to do vselect:
<pre>
Assertion failed: (!VT.isVector() && "No default SetCC type for vectors!"), function getSetCCResultType, file /Users/jeffbush/src/llvm-vectorproc/llvm/lib/CodeGen/TargetLoweringBase.cpp, line 1038.
</pre>
* Does not save link(r30) across a function call.
* Mix scalar/vector operands (does not seem like this is a legal llvm asm construct now)
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)