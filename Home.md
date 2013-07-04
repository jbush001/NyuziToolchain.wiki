To do:
* Frame pointer not restored at end of function
* Not reserving a large enough stack frame.
<pre>
	s29 = s29 - 1024
...
	mem_l[s29 + 2048] = v16
</pre>
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*>
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* Implement vector floating point conversion ops
* Use Builder.CreateVectorSplat in tools/clang/lib/CodeGen/CGBuiltin.cpp for _builtin_vp_makevector...
* SCALAR_TO_VECTOR
* Always pushes r30 on the stack, even if it is not clobbered (should not)
* Figure out how to implement unordered vs. ordered fp comparisions.
* Floating point division (use lowering to break down into reciprocal estimate/refinement, or create a library function?)
* Switch away from using SP namespace (which is used by Sparc)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)