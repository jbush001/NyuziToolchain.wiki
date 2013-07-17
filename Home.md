To do:
* Creating an inline function that uses a constant or global will assert because the function is emitted in its own section (thus the symbol cannot be resolved immediately and it tries to create a relocation).
<pre>
	.text
	.align	4
LCPI3_0:
	.word	4294901764
	.section	.text._ZN12DebugPrinter9writeCharEc,"axG",@progbits,_ZN12DebugPrinter9writeCharEc,comdat
</pre>

* Why does it say '; 2-byte Folded Spill' instead of 4-byte?
* Investigating creating vector of pointers type, represent in builtins/intrinsics <16 x i32*>
* Make clang builtins do a little more checking and return errors for invalid arguments instead of asserting in backend.
* Implement vector floating point conversion ops
* sdiv/smod/fmod
* Use Builder.CreateVectorSplat in tools/clang/lib/CodeGen/CGBuiltin.cpp for _builtin_vp_makevector...
* SCALAR_TO_VECTOR
* Always pushes r30 on the stack, even if it is not clobbered (should not)
* Figure out how to implement unordered vs. ordered fp comparisions.
* Floating point division (use lowering to break down into reciprocal estimate/refinement, or create a library function?)
* Switch away from using SP namespace (which is used by Sparc)
* Implement VectorProcInstrInfo::AnalyzeBranch (for optimizations)
* Handle adde/sube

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