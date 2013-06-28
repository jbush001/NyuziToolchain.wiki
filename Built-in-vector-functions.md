<pre>
int __builtin_vp_get_current_strand();
veci16 __builtin_vp_vector_mux(veci16 source1, veci16 source2, int mask);
veci16 __builtin_vp_gather_load(voidv16 *source);
veci16 __builtin_vp_gather_load_masked(vecv16 *source, int mask);
void __builtin_vp_scatter_store(vecv16 *dest, veci16 value);
void __builtin_vp_scatter_store_masked(vecv16 *dest, veci16 value, int mask);
veci16 __builtin_vp_gather_load_masked(void *ptr, int mask);
void __builtin_vp_block_store_masked(vecv16 *dest, veci16 value, int mask);
</pre>
