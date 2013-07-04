To do:
* Use frame pointer register.
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*>
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* Implement vector floating point conversion ops
* Use Builder.CreateVectorSplat in tools/clang/lib/CodeGen/CGBuiltin.cpp for _builtin_vp_makevector...
* Add a clang builtin to create splat vectors
* Implement ways of initializing vectors
  - BUILD_VECTOR (constants)
  - SCALAR_TO_VECTOR
* Always pushes r30 on the stack, even if it is not clobbered.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Floating point division (use lowering to break down into reciprocal estimate/refinement, or create a library function?)
* Switch away from using SP namespace (which is used by Sparc)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)