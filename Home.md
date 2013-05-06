To do:

* Enabling immediate arithmetic forms gives an error:
<pre>
SLLSI: 	(set i32:i32:$dst, (shl:i32 i32:i32:$b, (imm:{i32:v16i32})&lt;&lt;P:Predicate_simm13&gt;&gt;:$c))
Included from /Users/jeffbush/src/llvm-vectorproc/llvm/lib/Target/VectorProc/VectorProc.td:30:
/Users/jeffbush/src/llvm-vectorproc/llvm/lib/Target/VectorProc/VectorProcInstrInfo.td:70:1: error: In SLLSI: Could not infer all types in pattern!
defm SLL    : VPTernaryIntArith<"&lt;&lt;", shl&gt;;
</pre>

* Create a pattern to do a predicated vector stores (match on select pattern):

http://blog.llvm.org/2011/12/llvm-31-vector-changes.html  
http://lists.cs.uiuc.edu/pipermail/llvmdev/2013-May/061797.html

* Does not save link(r30) across a function call.
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered comparisions.
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)