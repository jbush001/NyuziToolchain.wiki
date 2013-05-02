To do:

### Transition constants to use literal pool
  Need to add custom lowering to Constant<> node, make it load from literal pool.
  Eliminate LOADIMM pattern

### Does not save link(r30) across a function call.

### Implement function call/params/params for this arch.

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.

### Implement VectorProcInstrInfo::AnalyzeBranch