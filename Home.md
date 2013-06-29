To do:
* Implement ways of initializing vectors
  - BUILD_VECTOR (constants, splat)
  - INSERT_VECTOR_ELT
  - SCALAR_TO_VECTOR

* Figure out how to implement unordered vs. ordered fp comparisions.
* Floating point division (use lowering to break down into reciprocal estimate/refinement, or create a library function?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)
