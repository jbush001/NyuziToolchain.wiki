llc --debug <file.ll>

* A vector with all the same element is a splat vector

### Mapping LLVM instruction to a pattern

1. include/llvm/ISDOpcodes.h has the enum for the node types
2. include/llvm/Target/TargetSelectionDAG.td has the mappings from node types into names used in patterns
3. SDNode::getOperationName prints the name that is in the debug output.

### Adding a new instrinsic

1. Add a new item to include/llvm/IR/IntrinsicsVectorProc.td
2. Match the intrinsic directly with a pattern (int_<i>intrinsic name</i>)
3. In tools/clang/lib/CodeGen/CGBuiltin.cpp, make a call to a function with the name of your intrinsic. LLVM will automatically massage this.
4. Add the builtin to tools/clang/include/clang/Basic/BuiltinsVectorProc.def

## Debugging with clang

Pass the following on the compile line to get the equivalent of llc -debug  with the intermediate code:

<pre>
 -mllvm -debug
</pre>

## To view DAGs graphically

* Make sure GraphViz is in PATH.  Run configure and build.
* Generate LLVM IR code for source file:

<pre>
build/bin/clang -target vectorproc branch.c -emit-llvm  -o branch.llvm -S
</pre>

* Run llc on the code to view the output:

<pre>
build/bin/llc -view-dag-combine1-dags branch.llvm 
</pre>

(can probably also use -mllvm to directly invoke from compiler)

The following options are legal:

* -view-dag-combine1-dags displays the DAG after being built, before the first optimization pass.
* -view-legalize-dags displays the DAG before Legalization.
* -view-dag-combine2-dags displays the DAG before the second optimization pass.
* -view-isel-dags displays the DAG before the Select phase.
* -view-sched-dags displays the DAG before Scheduling.
