llc --debug <file.ll>

* A vector with all the same element is a splat vector

### Mapping LLVM instruction to a pattern

1. include/llvm/ISDOpcodes.h has the enum for the node types
2. include/llvm/Target/TargetSelectionDAG.td has the mappings from node types into names used in patterns
3. SDNode::getOperationName prints the name that is in the debug output.

### Adding a new instrinsic

1. Add a new item to include/llvm/IR/IntrinsicsVectorProc.td
2. Match the intrinsic directly with a pattern (int_<intrinsic name>)
3. In tools/clang/lib/CodeGen/CGBuiltin.cpp, make a call to a function with the name of your intrinsic. LLVM will automatically massage this.
4. Add the builtin to tools/clang/include/clang/Basic/Builtins<Target>.def