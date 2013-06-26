<html>
<body>
<table border="1px">
 <tr><th>Instruction<th>Status<th>Description
 <tr><td>ret<td><td>Does not support vector or floating point types
 <tr><td>br<td>Done<td>
 <tr><td>add<td>Done<td>
 <tr><td>fadd<td>Done<td>
 <tr><td>sub<td>Done<td>
 <tr><td>fsub<td>Done<td>
 <tr><td>mul<td>Done<td>
 <tr><td>fmul<td>Done<td>
 <tr><td>shl<td>Done<td>
 <tr><td>ashr<td>Done<td>
 <tr><td>and<td>Done<td>
 <tr><td>or<td>Done<td>
 <tr><td>xor<td>Done<td>
 <tr><td>extractelement<td>Done<td>
 <tr><td>alloca<td>Done<td>
 <tr><td>load<td>Done<td>
 <tr><td>store<td>Done<td>
 <tr><td>zext ... to<td><td>Works for scalar, not for vector
 <tr><td>sext ... to<td><td>Works for scalar, not for vector
 <tr><td>sitofp ... to<td>Done<td>
 <tr><td>bitcast ... to<td>Done<td>
 <tr><td>icmp<td>Done<td>
 <tr><td>fcmp<td>Done<td>
 <tr><td>fptosi ... to<td>Done<td>
 <tr><td>switch<td><td>
 <tr><td>indirectbr<td><td>
 <tr><td>invoke<td><td>No exception support
 <tr><td>resume<td><td>
 <tr><td>unreachable<td><td>
 <tr><td>udiv<td><td>Not yet supported in hardware.
 <tr><td>sdiv<td><td>Not yet supported in hardware.
 <tr><td>urem<td><td>Not yet supported in hardware.
 <tr><td>srem<td><td>Not yet supported in hardware.
 <tr><td>frem<td><td>Not yet supported in hardware.
 <tr><td>lshr<td><td>Need to use unsigned register prefix
 <tr><td>insertelement<td><td>Will need custom lowering code/masked transfer
 <tr><td>shufflevector<td><td>
 <tr><td>extractvector<td><td>
 <tr><td>insertvale<td><td>
 <tr><td>fence<td><td>
 <tr><td>cmpxchg<td><td>
 <tr><td>atomicrmw<td><td>
 <tr><td>getelementptr<td><td>
 <tr><td>trunc ... to<td><td>
 <tr><td>fptrunc ... to<td><td>
 <tr><td>fpext ... to<td><td>
 <tr><td>fptoui ... to<td><td>Not supported in hardware
 <tr><td>uitofp ... to<td><td>Not supported in hardware
 <tr><td>ptrtoint ... to<td><td>
 <tr><td>inttoptr ... to<td><td>
 <tr><td>phi<td>n/a<td>
 <tr><td>select<td><td>
 <tr><td>call<td><td>Partial.  Does not save R30.  Some parameter types do not work.
 <tr><td>va_arg<td><td>
 <tr><td>landingpad<td><td>
</table>
</body>
</html>
</table>