To do:

* Add intrinsics for vector operations to clang
  - Vector stores/load (predicated, scatter/gather, strided, block)
  - Vector compare and pack into bit
  - Broadcast
* Allow BUILD_VECTOR to use constant pool (see MachineConstantPool)
* INSERT_VECTOR_ELT (lower to a shift and masked transfer of scalar)
* SCALAR_TO_VECTOR is implemented incorrectly (should load only lowest lane and leave rest alone.  Currently loads all lanes)
* Add intrinsics for __builtin_ctz and __builtin_clz
* Integrate tests into llvm/test/CodeGen/VectorProc
* Does not save link(r30) across a function call.
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Floating point division (use lowering to break down into reciprocal estimate/refinement, or create a library function?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)
* Mix scalar/vector operands (detect splat as second parameter and lower)  _will clang do this?_
