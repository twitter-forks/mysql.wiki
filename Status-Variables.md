Status variables that provide information about the Twitter MySQL server operation.

<table><tbody>
<tr>
<th> Variable Name </th>
<th> Variable Type </th>
<th> Variable Scope </th>
</tr>
<tr>
<td> <a href="#Maxstatementtimeexceeded">Max_statement_time_exceeded</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
<tr>
<td> <a href="#Maxstatementtimeset">Max_statement_time_set</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
<tr>
<td> <a href="#Maxstatementtimesetfailed">Max_statement_time_set_failed</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
<tr>
<td> <a href="#com_insert_noop">Com_insert_noop</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
<tr>
<td> <a href="#rows_sent">Rows_sent</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
<tr>
<td> <a href="#rows_examined">Rows_examined</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
<tr>
<td> <a href="#Thread_running_max">Thread_running_max</a> </td>
<td> Numeric </td>
<td> Session, Global </td>
</tr>
</tbody></table>

* <a name="Maxstatementtimeexceeded"></a><tt>Max_statement_time_exceeded</tt>

    Number of statements that exceeded the maximum execution time.

* <a name="Maxstatementtimeset"></a><tt>Max_statement_time_set</tt>

    Number of statements that were time-limited.

* <a name="Maxstatementtimesetfailed"></a><tt>Max_statement_time_set_failed</tt>

    Number of failed attempts to set the maximum execution time.

* <a name="com_insert_noop"></a><tt>Com_insert_noop</tt>

    Number of insert/upsert statements that does not insert or update any row.

* <a name="rows_sent"></a><tt>Rows_sent</tt>

    Number of rows sent back to clients.

* <a name="rows_examined"></a><tt>Rows_examined</tt>

    Number of rows examined by MySQL before sent back to clients.

* <a name="Thread_running_max"></a><tt>Thread_running_max</tt>

    Max number of running threads since last execution of SHOW STATUS.