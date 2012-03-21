`mysqld_safe` is the recommended way to start a `mysqld` server. It adds some safety features such as restarting the server when an error occurs and logging runtime information to an error log file. Many of the options to `mysqld_safe` are the same as the options to `mysqld`. Options unknown to `mysqld_safe` are passed to `mysqld` if they are specified on the command line, but ignored if they are specified in the `[mysqld_safe]` group of an option file.

Twitter's mysqld_safe supports the following options.

<table><tbody>
<tr>
<th> Format </th>
<th> Option File </th>
<th> Description </th>
</tr>
<tr>
<td> <tt>&#45;-flush-caches</tt> </td>
<td> <tt>flush-caches</tt> </td>
<td> Flush and purge buffers/caches (<tt>vm.drop_caches=3</tt>) </td>
</tr>
<tr>
<td> <tt>&#45;-numa-interleave</tt> </td>
<td> <tt>numa-interleave</tt> </td>
<td> Run <tt>mysqld</tt> with its memory interleaved on all CPUs </td>
</tr>
</tbody></table>