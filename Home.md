To do:

1. Sort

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

a. Getting labels with the index -1:

	if s0 goto ".LBB0_-1"

b. Why do labels have quotes around them?
c. Also seeing registers with index -1:

	s0 = s0 + s-1

2. Floating Point Comparision

<pre>
int max(float a, float b)
{
	return a > b;
}
</pre>

a. SELECT_CC node gets morphed into LOADCONST:

<pre>
ISEL: Starting pattern match on root node: 0x7fcf6982ab10: i32 = select_cc 0x7fcf69829410, 0x7fcf69828d10, 0x7fcf69828f10, 0x7fcf6982aa10, 0x7fcf69829610 [ID=17]
...
  Morphed node: 0x7fcf6982ab10: i32 = LOADCONST 0x7fcf6982ab10
</pre>

It should not, because the operand are not constant:
<pre>
      0x7fcf69829410: f32,ch = load 0x7fcf69829510, 0x7fcf69828e10, 0x7fcf69829010<LD4[%a.addr]> [ORD=3] [ID=15]

        0x7fcf69829210: i32 = FrameIndex<1> [ORD=2] [ID=5]      
      0x7fcf69828d10: f32 = bitcast 0x7fcf69828c10 [ORD=2] [ID=13]
      0x7fcf69828f10: i32 = Constant<1> [ID=9]
      0x7fcf6982aa10: i32 = Constant<0>
      0x7fcf69829610: ch = setogt [ORD=5] [ID=6]
    0x7fcf6982ab10: i32 = select_cc 0x7fcf69829410, 0x7fcf69828d10, 0x7fcf69828f10, 0x7fcf6982aa10, 0x7fcf69829610
</pre>

b. Dies during final code gen: "Use not jointly dominated by defs" in llvm::LiveRangeCalc::findReachingDefs.

3. Implement function call/params/params for this arch.
