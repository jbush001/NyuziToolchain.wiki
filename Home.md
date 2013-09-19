To do:
* _GLOBAL__I_a doesn't not seem to obey rules for saving registers.  Research and potentially fix start.s to handle this properly.
* -fuse-init-array doesn't work correctly: clang complains the argument is unused, but then does not set it.  Should default to true for this architecture (currently hacked to force to true in backend, see lib/Target/VectorProc/VectorProcTargetObjectFile.cpp).
* Add load effective address form for arbitrary labels, accessible from assembly (currently jump table and frame address only).
* Fix unary ops: support all instruction formats, add to standard test suite.
* Compute capacity of immediate field based on instruction (currently conservatively uses smallest size available)
* Unresolved PC relative fixup in an assembled module will assert.  Normally, it is up to the linker (not the assembler) to report unknown symbols.  These fixups do not get turned into relocations. 
* Make global C function symbols start with _ so they don't clash with internal functions.
* Implement atomic_cmp_swap
* Fix mux intrinsics to allow predication with arithmetic instructions (BI__builtin_vp_vector_muxi).  Need to create a VSelect node from the builder (need to convert the mask into a vector v16i1).
* Make floating point constants not default to double type (perhaps disable double support entirely).
* Get rid of vector comparison intrinsics vp_mask_cmpi_ugt. The Clang builtin functions should use native instructions and bitconvert them to appropriate types.
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*> (http://blog.llvm.org/2011/12/llvm-31-vector-changes.html)
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* Use Builder.CreateVectorSplat in tools/clang/lib/CodeGen/CGBuiltin.cpp for _builtin_vp_makevector...
* Figure out how to implement unordered vs. ordered fp comparisions.
* sdiv/smod/fmod
* Handle adde/sube
* Perhaps create a new vector type specific to this architecture that has more sane behavior around conversions.

Failing test cases:
* CodeGen/Generic/2007-01-15-LoadSelectCycle.ll: Cannot select: 0x7fcb1882f010: i32 = select
* CodeGen/Generic/2007-04-27-InlineAsm-X-Dest.ll: Cannot select: 0x7fa15082cb10: i32 = any_extend 0x7fa15082c610 [ID=11] 0x7fa15082c610: v16i1,ch,glue = CopyFromReg
* CodeGen/Generic/2011-01-06-BigNumberCrash.ll: Cannot select: 0x7fbaf303e410: i32 = select (i32, i32, i32)
* CodeGen/Generic/2002-04-16-StackFrameSizeAlignment.ll: Assertion failed: (StackSize < 4096), function emitPrologue (need to handle large stack frames properly)
* CodeGen/Generic/APIntLoadStore.ll: Cannot select: 0x7ff399036410: i32,ch = load 0x10e45d6e8
* CodeGen/Generic/2007-04-08-MultipleFrameIndices.ll: variable arguments not implemented yet
* CodeGen/Generic/addr-label.ll: Cannot select: 0x7fd20b02c410: i32 = BlockAddress<@test1b, %test_label>
* CodeGen/Generic/fneg-fabs.ll: Cannot select: 0x7fbdd202e810: f32 = fneg
* CodeGen/Generic/fp_to_int.ll: Cannot select: 0x7fae1982e310: i32 = fp_to_uint
* CodeGen/Generic/stacksave-restore.ll: Cannot select: 0x7f9fab02ce10: i32,ch = dynamic_stackalloc