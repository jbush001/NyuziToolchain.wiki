To do:

* Does not decrement pointer on entry into function (Check VectorProcFrameLowering::emitPrologue)
* Add intrinsics for vector operations to clang
  - Vector stores/load (predicated, scatter/gather, strided, block)
  - Vector compare and pack into bit
  - Broadcast
* Allow BUILD_VECTOR to use constant pool (see MachineConstantPool)
* INSERT_VECTOR_ELT (lower to a shift and masked transfer of scalar)
* SCALAR_TO_VECTOR is implemented incorrectly (should load only lowest lane and leave rest alone.  Currently loads all lanes)
* Figure out how to implement unordered vs. ordered fp comparisions.
* Floating point division (use lowering to break down into reciprocal estimate/refinement, or create a library function?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)
* Mix scalar/vector operands (detect splat as second parameter and lower)  _will clang do this?_
