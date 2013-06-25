To do:

* Add intrinsics for vector operations to clang
  - Vector stores/load (predicated, scatter/gather, strided, block)
  - Vector compare and pack into bit
  - Broadcast
* Allow BUILD_VECTOR to use constant pool for constants.
* INSERT_VECTOR_ELT (lower to a shift and masked transfer of scalar)
* SCALAR_TO_VECTOR is implemented incorrectly (should load only lowest lane and leave rest alone.  Currently loads all lanes)
* Add intrinsics for __builtin_ctz and __builtin_clz
* Integrate tests into llvm/test/CodeGen/VectorProc
* Does not save link(r30) across a function call.
* Implement function call/params/params for this arch.
* Figure out how to implement unordered vs. ordered fp comparisions.
* Reciprocal
* Floating point division (use lowering to break down into estimate/refinement?)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)

* Mix scalar/vector operands (does not seem like this is a legal llvm asm construct now, probably need to do a BUILD_VECTOR with the same scalar register)  _will clang do this?_

* Compiler seems to use zextload/sext_inreg instead of sextload (pjwhash.c)
* The usual technique for converting to SSA in LLVM is to make all variable references be memory accesses, then run a Mem2Reg pass to convert these values back to registers. The current recommendation from LLVM maintainers is to use intrinsics for predicated load/store, but these are not recognized by Mem2Reg.  Currently, there doesn't appear to be a way to handle predicated code generation.