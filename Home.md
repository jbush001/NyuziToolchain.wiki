To do:
* Support dynamic stack allocation.  Currently fails test because stack is not saved and restored properly.
<pre>
  setOperationAction(ISD::DYNAMIC_STACKALLOC, MVT::i32, Expand);
  setOperationAction(ISD::STACKSAVE, MVT::Other, Expand);
  setOperationAction(ISD::STACKRESTORE, MVT::Other, Expand);
</pre>
* Set -ffreestanding ?
* llc -debug has been disabled (Needs to be debug or assert build)
* Support assembly of cache control instructions with offset
* Figure out why immediate getlane causes rendering problems with 3D engine.
* Doing a block load with a vector pointer register in assembly is silently ignored (treated as scalar): load_v v0, (v1).  Make this flag an error for the wrong type of register.
* .org 512 sets ip to invalid address in some cases (eg. blockLoad test).  Probably LLD bug.
* VectorProcDAGToDAGISel::SelectADDRri checks for add of int<13>.  This does not correspond to the size of the offset field in a memory instruction.  Need to adjust and possibly check for masked and unmasked versions (which have differently sized fields)
* Move runtime functions like __udivsi3 into a library built in the compiler tree and automatically pulled into linker (basically a lite version of compiler-rt)
* Should register names start with % or $ to avoid ambiguity with load from label instructions?
* Add __all intrinsics
* A setne instruction that has an immediate 0 can be eliminated (optimization)
* Add VectorProcTargetTransformInfo to enable loop vectorization (more work is needed)
* Support 'not' instruction
* BUG: LLD puts first segment at a non-zero address
* Explore using bitcode as object files and enabling link time optimizations (http://llvm.org/docs/LinkTimeOptimization.html)
* Fix special unary ops (ftoi, itof, reciprocal, sext.8, sext.16): support all instruction formats, add to standard test suite.
* Compute capacity of immediate field based on instruction--currently conservatively uses smallest size available.
* Unresolved PC relative fixup in an assembled module will assert.  Normally, it is up to the linker (not the assembler) to report unknown symbols.  These fixups do not get turned into relocations. 
* Make global C function symbols start with _ so they don't clash with internal functions (confirmed other versions of clang do this).
* Make floating point constants not default to double type in Clang (perhaps disable double support entirely).
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*> (http://blog.llvm.org/2011/12/llvm-31-vector-changes.html)
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* Unordered comparisions not supported
* fmod
* Handle adde/sube
* Perhaps create a new vector type specific to this architecture that has more sane behavior around conversions.
* should the build flag be CMAKE_BUILD_TYPE=Release?