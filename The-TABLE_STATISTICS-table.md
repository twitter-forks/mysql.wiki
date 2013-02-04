The `TABLE_STATISTICS` table holds accrued counters of handler operations for each table in the table definition cache. The counters are incremented for each specific operation on a handler instance and once the handler instance is closed, the counters are accrued in the table definition stored in the definition cache. If the table definition is altered or flushed, the counters are lost.

<table><tbody>
<tr>
<th>Column name</th>
<th>Description</th>
</tr>
<tr>
<td>TABLE_SCHEMA</td>
<td>The database containing the table.</td>
</tr>
<tr>
<td>TABLE_NAME</td>
<td>The table name.</td>
</tr>
<tr>
<td>HANDLER_READ_FIRST</td>
<td>The number of times the first entry in an index was read.</td>
</tr>
<tr>
<td>HANDLER_READ_LAST</td>
<td>The number of requests to read the last key in an index.</td>
</tr>
<tr>
<td>HANDLER_READ_KEY</td>
<td>The number of requests to read a row based on a key.</td>
</tr>
<tr>
<td>HANDLER_READ_NEXT</td>
<td>The number of requests to read the next row in key order.</td>
</tr>
<tr>
<td>HANDLER_READ_PREV</td>
<td>The number of requests to read the previous row in key order.</td>
</tr>
<tr>
<td>HANDLER_READ_RND</td>
<td>The number of requests to read a row based on a fixed position.</td>
</tr>
<tr>
<td>HANDLER_READ_RND_NEXT</td>
<td>The number of requests to read the next row in a table.</td>
</tr>
<tr>
<td>HANDLER_DELETE</td>
<td>>The number of requests to delete a row in a table.</td>
</tr>
<tr>
<td>HANDLER_UPDATE</td>
<td>The number of requests to update a row in a table.</td>
</tr>
<tr>
<td>HANDLER_WRITE</td>
<td>The number of requests to insert a row in a table.</td>
</tr>
</tbody></table>
