To do:

### Assert when compiling code with a single basic block:

<pre>
int foo = 12;
int bar = 13;

void baz()
{
	bar = foo + 1;
}
</pre>

<pre>
# Machine code for function baz: Post SSA

0B	BB#0: derived from LLVM BB %entry
16B		%vreg0&lt;def&gt; = MOVEREG %vreg0; ScalarRegs:%vreg0
32B		%vreg1&lt;def&gt; = LWi %vreg0&lt;kill&gt;, 0; mem:LD4[@foo](tbaa=!"int") ScalarRegs:%vreg1,%vreg0
48B		%vreg2&lt;def&gt; = ADDIri %vreg1&lt;kill&gt;, 1; ScalarRegs:%vreg2,%vreg1
64B		%vreg3&lt;def&gt; = MOVEREG %vreg3; ScalarRegs:%vreg3
80B		SWi %vreg3&lt;kill>, 0, %vreg2&lt;kill&gt;; mem:ST4[@bar](tbaa=!"int") ScalarRegs:%vreg3,%vreg2
96B		RETL 8

# End machine code for function baz.

Use not jointly dominated by defs.
UNREACHABLE executed at /Users/jeffbush/src/llvm-vectorproc/llvm/lib/CodeGen/LiveRangeCalc.cpp:193!

</pre>

### Implement function call/params/params for this arch.

### Solution for loading large constants (tconstpool?)

### Implement global variables

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.

### Implement VectorProcInstrInfo::AnalyzeBranch