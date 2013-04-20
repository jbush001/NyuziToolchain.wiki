To do:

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
* Why do labels have quotes around them?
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