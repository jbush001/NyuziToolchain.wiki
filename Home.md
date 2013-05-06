To do:

* Create a pattern to do a predicated vector stores (match on select pattern):

http://blog.llvm.org/2011/12/llvm-31-vector-changes.html  
http://lists.cs.uiuc.edu/pipermail/llvmdev/2013-May/061797.html

* Does not save link(r30) across a function call.
* Mix scalar/vector operands (does not seem like this is a legal llvm construct now)
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)