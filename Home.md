To do:
* Asserts on tail call with return value:
Assertion failed: ((!CLI.IsTailCall || InVals.empty()) && "LowerCall emitted a return value for a tail call!"), function LowerCallTo, file /Users/jeffbush/src/llvm-vectorproc/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp, line 6493
* Add reciprocal built-in
* Lower fp division to reciprocal/multiply
* Why does it say '; 2-byte Folded Spill' instead of 4-byte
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