

llc --debug <file.ll>

### Mapping LLVM instruction to a pattern

1. include/llvm/ISDOpcodes.h has the enum for the node types
2. include/llvm/Target/TargetSelectionDAG.h has the mappings from node types into names used in patterns
3. SDNode::getOperationName prints the name that is in the debug output.