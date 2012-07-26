System variables for controlling binary logging.

<table><tbody>
<tr>
<th> Name </th>
<th> Cmd-Line </th>
<th> Option file </th>
<th> System Var </th>
<th> Status Var </th>
<th> Var Scope </th>
<th> Dynamic </th>
</tr>
<tr>
<td> <a href="#binlog_rows_table_metadata_events">binlog_rows_table_metadata_events</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global, Session </td>
<td> Yes </td>
</tr>
</tbody>
</tbody></table>

### <a name="binlog_rows_table_metadata_events"></a><a name="binlog_rows_table_metadata_events"></a>binlog_rows_table_metadata_events</h3>

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-binlog_rows_table_metadata_events </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> binlog_rows_table_metadata_events </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, binlog_rows_table_metadata_events </td>
</tr>
<tr>
<th> Variable Name </th>
<td> binlog_rows_table_metadata_events </td>
</tr>
<tr>
<th> Variable Scope </th>
<td> Global, Session </td>
</tr>
<tr>
<th> Dynamic Variable </th>
<td> No </td>
</tr>
<tr>
<th> Type </th>
<td> boolean </td>
</tr>
<tr>
<th> Default </th>
<td> OFF </td>
</tr>
<tr>
<th> Valid Values </th>
<td> ON </td>
</tr>
</tbody></table>

Write Table_metadata events to the binary log.
