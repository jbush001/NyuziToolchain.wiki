The following code will add two vectors:

<pre>
typedef int __vi16 __attribute__((__vector_size__(16 * sizeof(int))));

int main()
{
	__vi16 v0;
	__vi16 v1;

	v0 = v0 + v1;
}
</pre>

