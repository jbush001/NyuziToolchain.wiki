To do:

### Create a pattern to do a predicated vector write

http://blog.llvm.org/2011/12/llvm-31-vector-changes.html

<pre>
%newval = add v16i32 %x, %y
%z = select i16 %mask, v16i32 %x, v16i32 %newval

...

vi0{si0} = vi0 + vi1
</pre>

### Need a way of loading floating point literals (perhaps need to extend assembler with a new pseudo op type reg = literalpool(xxx))

### Does not save link(r30) across a function call.

### Implement function call/params/params for this arch.

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.

### Implement VectorProcInstrInfo::AnalyzeBranch