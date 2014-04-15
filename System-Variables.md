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
<td> <a href="#superuser_connections">superuser_connections</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#twitter_auditlog">twitter_audit_logging</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#twitter_query_stats">twitter_query_stats</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_deadlock_check">innodb_deadlock_check</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#twitter_query_throttling_limit">twitter_query_throttling_limit</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#twitter_write_throttling_limit">twitter_write_throttling_limit</a> </td>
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

### </a><a name="superuser_connections"></a>&#45;-superuser_connections

Configurable number of reserved connections for superusers.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-superuser_connections </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> superuser_connections </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, superuser_connections </td>
</tr>
<tr>
<th> Variable Name </th>
<td> superuser_connections </td>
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
<td> 1 </td>
</tr>
<tr>
<th> Valid Values </th>
<td>
<ul>
	<li><b>1</b> The minimal number of reserved connections.</li>
	<li><b>10</b> The maximum number of reserved connections.</li>
</ul>
</td>
</tr>
</tbody></table>

### </a><a name="twitter_auditlog"></a>&#45;-twitter_audit_logging

Twitter DBA audit logging.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-twitter_audit_logging </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> twitter_audit_logging </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, twitter_audit_logging </td>
</tr>
<tr>
<th> Variable Name </th>
<td> twitter_audit_logging </td>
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
	<li><b>0</b> Do not log users operations in Twitter DBA audit log.</li>
	<li><b>1</b> Log non-exempt users operations in error log.</li>
	<li><b>2</b> Log non-exempt users operations incl. SELECT and SHOW commands in error log.</li>
</ul>
</td>
</tr>
</tbody></table>

### </a><a name="twitter_query_stats"></a>&#45;-twitter_query_stats

Twitter Query Type Statistics.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-twitter_query_stats </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> twitter_query_stats </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, twitter_query_stats </td>
</tr>
<tr>
<th> Variable Name </th>
<td> twitter_query_stats </td>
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
	<li><b>0</b> Do not track any query type stats.</li>
	<li><b>1</b> Track execution stats per query type.</li>
	<li><b>2</b> Track execution stats per query type and client ID.</li>
</ul>
</td>
</tr>
</tbody></table>

### <a name="innodb_deadlock_check"></a>&#45;-innodb_deadlock_check=value

When set to OFF, disables deadlock detection to improve performance in heavily concurrent workloads.

<table><tbody>
<tr>
<th> Variable Name </th>
<td> innodb_deadlock_check </td>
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
<td> Boolean </td>
</tr>
<tr>
<th> Default </th>
<td> 1 </td>
</tr>
<tr>
<th> Valid Values </th>
<td>
    <li><b>0</b> Don't check for deadlocks</li>
    <li><b>1</b> Check for deadlocks</li>
</td>
</tr>
</tbody></table>

### <a name="twitter_query_throttling_limit"></a>&#45;-twitter_query_throttling_limit=value

The maximum of query threads to allow simultaneously. Any attempt to create more will return the error *ER_QUERY_THROTTLED*.

<table><tbody>
<tr>
<th> Variable Name </th>
<td> twitter_query_throttling_limit </td>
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
<td> [0, 10000] </td>
</tr>
</tbody></table>

### <a name="twitter_write_throttling_limit"></a>&#45;-twitter_write_throttling_limit=value

The maximum of write threads to allow simultaneously. Any attempt to create more will return the error *ER_QUERY_THROTTLED*.

<table><tbody>
<tr>
<th> Variable Name </th>
<td> twitter_write_throttling_limit </td>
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
<td> [0, 5000] </td>
</tr>
</tbody></table>