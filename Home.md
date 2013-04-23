To do:

### Copy test gets negative register index in -O1:

<pre>
void copy(char *dest, const char *src, int length)
{
	int i;
	
	for (i = 0; i &lt; length; i++)
		dest[i] = src[i];
}
</pre>

<pre>
copy:
	s3 = s2 &lt; s1
	if s3 goto .LBB0_2
	goto .LBB0_1
.LBB0_1:
	u3 = mem_b[s1]
	mem_b[s0] = s3
	s0 = s0 + s1
	s1 = s1 + s1
	s2 = s2 + s-1
	s3 = s2 != s0
	if s3 goto .LBB0_1
	goto .LBB0_2
</pre>

### Implement function call/params/params for this arch.

### Solution for loading large constants (tconstpool?)

### Implement global variables

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.

### Implement VectorProcInstrInfo::AnalyzeBranch