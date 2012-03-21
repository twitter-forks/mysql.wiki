Status variables that provide information about the Twitter MySQL server operation.

<table><tbody>
<tr>
<th> Variable Name </th>
<th> Variable Type </th>
<th> Variable Scope </th>
</tr>
<tr>
<td> <a href="#Innodbfilesopen">Innodb_files_open</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodbfilesopened">Innodb_files_opened</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodbfilesclosed">Innodb_files_closed</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodbfilesflushed">Innodb_files_flushed</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodblockdeadlocks">Innodb_lock_deadlocks</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodblsncurrent">Innodb_lsn_current</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodblsnflushed">Innodb_lsn_flushed</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodblsncheckpoint">Innodb_lsn_checkpoint</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodbtablespacefilesopen">Innodb_tablespace_files_open</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodbtablespacefilesopened">Innodb_tablespace_files_opened</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodbtablespacefilesclosed">Innodb_tablespace_files_closed</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Maxstatementtimeexceeded">Max_statement_time_exceeded</a> </td>
<td> Numeric </td>
<td> Session </td>
</tr>
<tr>
<td> <a href="#Maxstatementtimeset">Max_statement_time_set</a> </td>
<td> Numeric </td>
<td> Session </td>
</tr>
<tr>
<td> <a href="#Maxstatementtimesetfailed">Max_statement_time_set_failed</a> </td>
<td> Numeric </td>
<td> Session </td>
</tr>
</tbody></table>

* <a name="Innodbfilesopen"></a> <tt>Innodb_files_open</tt>

    Number of currently open files by InnoDB.

* <a name="Innodbfilesopened"></a> <tt>Innodb_files_opened</tt>

    Number of files opened by InnoDB.

* <a name="Innodbfilesclosed"></a><tt>Innodb_files_closed</tt>

    Number of files closed by InnoDB.

* <a name="Innodbfilesflushed"></a><tt>Innodb_files_flushed</tt>

    Number of files flushed (e.g. fsync) by InnoDB.

* <a name="Innodblockdeadlocks"></a><tt>Innodb_lock_deadlocks</tt>

    Number of deadlocks that have occurred within InnoDB.

* <a name="Innodblsncurrent"></a><tt>Innodb_lsn_current</tt>

    Current log sequence number.

* <a name="Innodblsnflushed"></a><tt>Innodb_lsn_flushed</tt>

    How far the log has been flushed to disk.

* <a name="Innodblsncheckpoint"></a><tt>Innodb_lsn_checkpoint</tt>

    Position at which InnoDB last took a checkpoint.

* <a name="Innodbtablespacefilesopen"></a><tt>Innodb_tablespace_files_open</tt>

    Number of <tt>.ibd</tt> files currently open. Only relevant for multiple tablespaces.

* <a name="Innodbtablespacefilesopened"></a><tt>Innodb_tablespace_files_opened</tt>

    Number of <tt>.ibd</tt> files opened by InnoDB. Only relevant for multiple tablespaces.

* <a name="Innodbtablespacefilesclosed"></a><tt>Innodb_tablespace_files_closed</tt>

    Number of <tt>.ibd</tt> files closed by InnoDB. Only relevant for multiple tablespaces.

* <a name="Maxstatementtimeexceeded"></a><tt>Max_statement_time_exceeded</tt>

    Number of statements that exceeded the maximum execution time.

* <a name="Maxstatementtimeset"></a><tt>Max_statement_time_set</tt>

    Number of statements that were time-limited.

* <a name="Maxstatementtimesetfailed"></a><tt>Max_statement_time_set_failed</tt>

    Number of failed attempts to set the maximum execution time.
