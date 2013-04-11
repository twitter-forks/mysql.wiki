The Twitter MySQL server maintains system variables that indicate how it is configured. System variables can be set at server startup using options on the command line or in an option file.

<table><tbody>
<tr>
<th> Name </th>
<th> Cmd-Line </th>
<th> Option file </th>
<th> System Var </th>
<th> Var Scope </th>
<th> Dynamic </th>
</tr>
<tr>
<td> <a href="#maxstatementtime">max_statement_time</a> </td>
<td> No </td>
<td> No </td>
<td> Yes </td>
<td> Session </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#minidump_dir">minidump_dir</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> No </td>
</tr>
<tr>
<td> <a href="#protocolmode">protocol_mode</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Both </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#superonly">super_only</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#log_superonly">general_log_super_only</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#log_query_error">general_log_query_error</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
</tbody></table>

### <a name="maxstatementtime"></a>&#45;-max_statement_time=value

The number of milliseconds to wait for a statement to execute, after which it is interrupted. This timeout applies only to top-level statements.

<table><tbody>
<tr>
<th> Variable Name </th>
<td> max_statement_time </td>
</tr>
<tr>
<th> Variable Scope </th>
<td> Session </td>
</tr>
<tr>
<th> Dynamic Variable </th>
<td> Yes </td>
</tr>
<tr>
<th> Type </th>
<td> Numeric </td>
</tr>
<tr>
<th> Default </th>
<td> 0 </td>
</tr>
<tr>
<th> Valid Values </th>
<td> [0, (2^64)-1] </td>
</tr>
</tbody></table>

### <a name="minidump_dir"></a>&#45;-minidump_dir=value

The name of the directory where minidumps are created. The default value is initialized `tmpdir`.

<table><tbody>
<tr>
<th> Variable Name </th>
<td> minidump_dir </td>
</tr>
<tr>
<th> Variable Scope </th>
<td> Global </td>
</tr>
<tr>
<th> Dynamic Variable </th>
<td> No </td>
</tr>
<tr>
<th> Type </th>
<td> String </td>
</tr>
<tr>
<th> Default </th>
<td> @@tmpdir </td>
</tr>
</tbody></table>

### <a name="protocolmode"></a>&#45;-protocol-mode=value[,value[,value...]]

The current server protocol mode, which can be set dynamically.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-protocol-mode=name </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> protocol-mode </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, protocol_mode </td>
</tr>
<tr>
<th> Variable Name </th>
<td> protocol_mode </td>
</tr>
<tr>
<th> Variable Scope </th>
<td> Global, Session </td>
</tr>
<tr>
<th> Dynamic Variable </th>
<td> Yes </td>
</tr>
<tr>
<th> Type </th>
<td> Set </td>
</tr>
<tr>
<th> Default </th>
<td> "" </td>
</tr>
<tr>
<th> Valid Values </th>
<td>

<ul>
<li><tt>MINIMAL_OBJECT_NAMES_IN_RESULT_SET_METADATA</tt>
<p>Minimal metadata includes only the column name in the Result Set Metadata.</li>
</ul>
</td>
</tr>
</tbody></table>

### </a><a name="superonly"></a>&#45;-super-only

Whether the server permits non-superusers to execute statements.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-super-only </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> super_only </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, super_only </td>
</tr>
<tr>
<th> Variable Name </th>
<td> super_only </td>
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
<td> Numeric </td>
</tr>
<tr>
<th> Default </th>
<td> 0 </td>
</tr>
<tr>
<th> Valid Values </th>
<td>
<ul>
	<li><b>0</b> Any user can execute statements.</li>
	<li><b>1</b> Only superusers can execute statements.</li>
</ul>
</td>
</tr>
</tbody></table>

### </a><a name="log_superonly"></a>&#45;-general_log_super_only

Whether the server logs non-superusers operations in general query log.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-general_log_super_only </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> general_log_super_only </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, general_log_super_only </td>
</tr>
<tr>
<th> Variable Name </th>
<td> general_log_super_only </td>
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
<td> Numeric </td>
</tr>
<tr>
<th> Default </th>
<td> 0 </td>
</tr>
<tr>
<th> Valid Values </th>
<td>
<ul>
	<li><b>0</b> Log all users operations in general query log.</li>
	<li><b>1</b> Log only superusers operations in general query log.</li>
</ul>
</td>
</tr>
</tbody></table>

### </a><a name="log_query_error"></a>&#45;-general_log_query_error

Whether the server logs query execution status in general query log.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-general_log_query_error </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> general_log_query_error </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, general_log_query_error </td>
</tr>
<tr>
<th> Variable Name </th>
<td> general_log_query_error </td>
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
<td> Numeric </td>
</tr>
<tr>
<th> Default </th>
<td> 0 </td>
</tr>
<tr>
<th> Valid Values </th>
<td>
<ul>
	<li><b>0</b> Do not log query errors in general query log.</li>
	<li><b>1</b> Log query errors in general query log.</li>
</ul>
</td>
</tr>
</tbody></table>