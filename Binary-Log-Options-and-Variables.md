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
<tr>
<td> <a href="#expire_logs_days">expire_logs_days</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#binlog_write_user_info">binlog_write_user_info</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
</tbody>
</tbody></table>

### <a name="binlog_rows_table_metadata_events"></a>binlog_rows_table_metadata_events

Write Table_metadata events to the binary log.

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

### <a name="expire_logs_days"></a>expire_logs_days

The number of days for automatic binary log file removal. The value can be specified to a fraction of one day. For example, 12 hours can be expressed as 0.5 day.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-expire_logs_days </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> expire_logs_days </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, expire_logs_days </td>
</tr>
<tr>
<th> Variable Name </th>
<td> expire_logs_days </td>
</tr>
<tr>
<th> Variable Scope </th>
<td> Global </td>
</tr>
<tr>
<th> Dynamic Variable </th>
<td> Yes </td>
</tr>
<tr>
<th> Type </th>
<td> Decimal </td>
</tr>
<tr>
<th> Default </th>
<td> 0 </td>
</tr>
<tr>
<th> Valid Values </th>
<td> [0, 99] </td>
</tr>
</tbody></table>

### <a name="binlog_write_user_info"></a>binlog_write_user_info

Emit user@host information when writing an event to binlog. This will be read by mysqlbinlog.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-binlog_write_user_info </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> binlog_write_user_info </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, binlog_write_user_info </td>
</tr>
<tr>
<th> Variable Name </th>
<td> binlog_write_user_info </td>
</tr>
<tr>
<th> Variable Scope </th>
<td> Global </td>
</tr>
<tr>
<th> Dynamic Variable </th>
<td> Yes </td>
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