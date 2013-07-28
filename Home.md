To do:
* Relax constraints on llvm builtins (IntrReadMem, IntrReadArgMem, IntrNoMem, etc) to allow more optimization.
* Unresolved PC relative fixup in an assembled module will assert instead of reporting 'unknown symbol'.
* Make global C function symbols start with _
* Fix mux intrinsics to allow predication with arithmetic instructions (BI__builtin_vp_vector_muxi).  Need to create a VSelect node from the builder (need to convert the mask into a vector v16i1).
* Make floating point constants not default to double type (perhaps disable double support entirely).
* Bug: when casting between floating and integer vectors, cfe does a bitconvert instead of an actual conversion:
<pre>
vecf16 f;
...
veci16 i = (veci16) f;

  %86 = bitcast <16 x float> %add7.us to <16 x i32>
</pre>
Appears to be AltiVec messiness: http://gcc.gnu.org/ml/gcc/2006-10/msg00242.html
http://lists.cs.uiuc.edu/pipermail/cfe-dev/2012-April/020902.html
http://lists.cs.uiuc.edu/pipermail/cfe-dev/2012-April/020890.html
Maybe able to use ext_vector to work around this.
Can fix by changing tools/clang/lib/Sema/SemaExpr.cpp.  Make CheckVectorCast be the same as CheckExtVectorCast.
* Get rid of vector comparison intrinsics vp_mask_cmpi_ugt. The Clang builtin functions should use native instructions and bitconvert them to appropriate types.
* Why does it say '; 2-byte Folded Spill' instead of 4-byte?
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*> (http://blog.llvm.org/2011/12/llvm-31-vector-changes.html)
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* sdiv/smod/fmod
* Use Builder.CreateVectorSplat in tools/clang/lib/CodeGen/CGBuiltin.cpp for _builtin_vp_makevector...
* SCALAR_TO_VECTOR
* Figure out how to implement unordered vs. ordered fp comparisions.
* Handle adde/sube
* Perhaps create a new vector type specific to this architecture that has more sane behavior around conversions.
* Get rid of __builtin_vp_makevectorX() (What is CK_VectorSplat?  Can this be used?  Otherwise modify compiler).

Failing test cases:
* CodeGen/Generic/2006-04-28-Sign-extend-bool.ll: Cannot select: 0x7fe72282cc10: i32 = sign_extend_inreg
* CodeGen/Generic/2006-06-28-SimplifySetCCCrash.l: Cannot select: 0x7f9f53038d10: ch = br_jt
* CodeGen/Generic/2007-01-15-LoadSelectCycle.ll: Cannot select: 0x7fcb1882f010: i32 = select
* CodeGen/Generic/2007-04-27-InlineAsm-X-Dest.ll: Cannot select: 0x7fa15082cb10: i32 = any_extend 0x7fa15082c610 [ID=11] 0x7fa15082c610: v16i1,ch,glue = CopyFromReg
* CodeGen/Generic/2008-02-04-Ctlz.ll: Cannot select: 0x7fa7c8831610: i32 = ctpo
* CodeGen/Generic/2011-01-06-BigNumberCrash.ll: Cannot select: 0x7fbaf303e410: i32 = select (i32, i32, i32)
* CodeGen/Generic/2012-06-08-APIntCrash.ll: Cannot select: 0x7fb0aa830010: v16i32 = scalar_to_vector 
* CodeGen/Generic/2002-04-16-StackFrameSizeAlignment.ll: Assertion failed: (StackSize < 4096), function emitPrologue (need to handle large stack frames properly)
* CodeGen/Generic/APIntLoadStore.ll: Cannot select: 0x7ff399036410: i32,ch = load 0x10e45d6e8
* CodeGen/Generic/2007-04-08-MultipleFrameIndices.ll: variable arguments not implemented yet
* CodeGen/Generic/addr-label.ll: Cannot select: 0x7fd20b02c410: i32 = BlockAddress<@test1b, %test_label>
* CodeGen/Generic/fneg-fabs.ll: Cannot select: 0x7fbdd202e810: f32 = fneg
* CodeGen/Generic/fp_to_int.ll: Cannot select: 0x7fae1982e310: i32 = fp_to_uint
* CodeGen/Generic/stacksave-restore.ll: Cannot select: 0x7f9fab02ce10: i32,ch = dynamic_stackalloc
* CodeGen/Generic/undef-phi.ll: *** Bad machine code: Explicit definition marked as use *** (MOVEREG)