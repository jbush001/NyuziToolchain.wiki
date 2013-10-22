To do:
* BUG: test/CodeGen/VectorProc/uconv-bug.ll fails.  Looks like a DAGToDAG issue (having a PC relative load with a register offset is not legal).
* BUG: LLD puts first segment at a non-zero address
* 'install' target copies a ton of junk that is not needed
* Explore using bitcode as object files and enabling link time optimizations (http://llvm.org/docs/LinkTimeOptimization.html)
* Add load effective address form for arbitrary labels, accessible from assembly (currently jump table and frame address only).
* Fix special unary ops (ftoi, itof, reciprocal, sext.8, sext.16): support all instruction formats, add to standard test suite.
* Compute capacity of immediate field based on instruction--currently conservatively uses smallest size available.  Need to implement getImmediateFieldSize in VectorProcISelLowering.cpp (see VectorProcTargetLowering::LowerConstant)
* Unresolved PC relative fixup in an assembled module will assert.  Normally, it is up to the linker (not the assembler) to report unknown symbols.  These fixups do not get turned into relocations. 
* Make global C function symbols start with _ so they don't clash with internal functions (confirmed other versions of clang do this).
* Fix mux intrinsics to allow predication with arithmetic instructions (BI__builtin_vp_vector_muxi).  Need to create a VSelect node from the builder (need to convert the mask into a vector v16i1).
* Make floating point constants not default to double type in Clang (perhaps disable double support entirely).
* Get rid of vector comparison intrinsics vp_mask_cmpi_ugt. The Clang builtin functions should use native instructions and bitconvert them to appropriate types.
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*> (http://blog.llvm.org/2011/12/llvm-31-vector-changes.html)
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* Use Builder.CreateVectorSplat in tools/clang/lib/CodeGen/CGBuiltin.cpp for _builtin_vp_makevector...
* Unordered comparisions not supported
* fmod
* Handle adde/sube
* Perhaps create a new vector type specific to this architecture that has more sane behavior around conversions.
* should the build flag be CMAKE_BUILD_TYPE=Release?