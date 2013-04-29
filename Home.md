To do:

### Transition globals/constants to use literal pool
* need .emitliteralpool after function epilogue)
* Add a new pattern to assign:  s<i>n</i> = &label or s<i>n</i> = <constant>

### Does not save link(r30) across a function call.

### Implement function call/params/params for this arch.

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.

### Implement VectorProcInstrInfo::AnalyzeBranch