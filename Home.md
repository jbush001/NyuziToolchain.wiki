To do:

### Copy
<pre>
void copy(char *dest, const char *src, int length)
{
	int i;
	
	for (i = 0; i < length; i++)
		dest[i] = src[i];
}
</pre>

* Basic blocks are being removed erroneously, leaving dangling references:

<pre>
Removing MBB: BB#2: derived from LLVM BB %for.body

Merging into block: BB#0: derived from LLVM BB %entry
    Live Ins: %S0 %S1 %S2
	SWi %S29, -4, %S0&lt;kill&gt;; mem:ST4[%dest.addr]
	SWi %S29, -8, %S1&lt;kill&gt;; mem:ST4[%src.addr]
	SWi %S29, -12, %S2&lt;kill&gt;; mem:ST4[%length.addr]
	%S0&lt;def&gt; = LOADIMM 0
	SWi %S29, -16, %S0&lt;kill&gt;; mem:ST4[%i]
	%S0<def> = LWi %S29, -12; mem:LD4[%length.addr]
	%S1<def> = LWi %S29, -16; mem:LD4[%i]
	%S0<def> = SGEIrr %S1&lt;kill&gt;, %S0<kill>
	IFTRUE %S0&lt;kill&gt;, &lt;BB#4&gt;
	GOTO &lt;BB#-1&gt;  &lt;--- NOTE basic block is now bad
</pre>

### Sort

<pre>
void sort(char *array, int length)
{
	int i, j;
	
	for (i = 0; i < length - 1; i++)
	{
		for (j = i + 1; j < length; j++)
		{
			if (array[i] > array[j])
			{
				char tmp = array[i];
				array[i] = array[j];
				array[j] = tmp;
			}
		}
	}
}
</pre>

* Getting labels with the index -1:
<pre>
	if s0 goto ".LBB0_-1"
</pre>
* Also seeing registers with index -1:
<pre>
	s0 = s0 + s-1
</pre>
* When build with O1 or above, ends up being mostly optimized away:
<pre>
	s2 = s1 + s-1
	s3 = s2 < s1
	if s3 goto ".LBB0_-1"
	goto ".LBB0_-1"
	s3 = 0
	goto ".LBB0_-1"
</pre>

### Floating Point Comparision

<pre>
int max(float a, float b)
{
	return a > b;
}
</pre>

* Dies during final code gen: "Use not jointly dominated by defs" in llvm::LiveRangeCalc::findReachingDefs.

### Implement function call/params/params for this arch.

### Solution for loading large constants (tconstpool?)

### Implement global variables

### Implement both unsigned and signed comparisons.

### Figure out how to implement unordered vs. ordered comparisions.