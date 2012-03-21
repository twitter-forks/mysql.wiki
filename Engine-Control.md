### ENGINE_CONTROL(storage-engine, command [, arg, [, arg ...]])

Internal characteristics of storage engines may be controlled with `ENGINE_CONTROL()` requests. The first argument is the name of the storage engine to be manipulated and the second argument is a storage engine-specific command. Each command may take a variable number of arguments.

<table class='confluenceTable'><tbody>
<tr>
<th> Storage Engine </th>
<th> Command </th>
<th> Arguments </th>
<th> Description </th>
</tr>
<tr>
<td> InnoDB </td>
<td> <tt>prefetch_pages</tt> </td>
<td> space, page [, page ...] </td>
<td> Reads index and data pages into the buffer pool. <br> Returns the number of pages read. </td>
</tr>
</tbody></table>