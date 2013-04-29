To do:

### Evaluate how constants/pointers to global data are handled:
 * Assembler literal pool (use =label operator, similar to ARM)
 * LLVM emitted literal pool (is this possible?)
 * Global offset register/table

### Does not save link(r30) across a function call.

### Implement function call/params/params for this arch.

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.

### Implement VectorProcInstrInfo::AnalyzeBranch