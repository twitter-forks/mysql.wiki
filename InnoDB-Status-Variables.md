Status variables that provide information about the InnoDB storage engine.

<table><tbody>
<tr>
<th> Variable Name </th>
<th> Variable Type </th>
<th> Variable Scope </th>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_LRU_search_scanned">Innodb_buffer_pool_LRU_search_scanned</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_LRU_unzip_search_scanned">Innodb_buffer_pool_LRU_unzip_search_scanned</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_LRU_get_free_search">Innodb_buffer_pool_LRU_get_free_search</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_LRU_batch_scanned">Innodb_buffer_pool_flush_LRU_batch_scanned</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_LRU_page_count">Innodb_buffer_pool_flush_LRU_page_count</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_adaptive_pages">Innodb_buffer_pool_flush_adaptive_pages</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_anticipatory_pages">Innodb_buffer_pool_flush_anticipatory_pages</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_background_pages">Innodb_buffer_pool_flush_background_pages</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_batch_scanned">Innodb_buffer_pool_flush_batch_scanned</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_max_dirty_pages">Innodb_buffer_pool_flush_max_dirty_pages</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_neighbor_pages">Innodb_buffer_pool_flush_neighbor_pages</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_buffer_pool_flush_sync_page">Innodb_buffer_pool_flush_sync_page</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_corrupted_page_reads">Innodb_corrupted_page_reads</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_corrupted_table_opens">Innodb_corrupted_table_opens</a> </td>
<td> Numeric </td>
<td> Global </td>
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
<td> <a href="#Innodb_mysql_master_log_file">Innodb_mysql_master_log_file</a> </td>
<td> String </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_mysql_master_log_pos">Innodb_mysql_master_log_pos</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_page_merges">Innodb_page_merges</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_page_reorganizes">Innodb_page_reorganizes</a> </td>
<td> Numeric </td>
<td> Global </td>
</tr>
<tr>
<td> <a href="#Innodb_page_splits">Innodb_page_splits</a> </td>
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
</tbody></table>

* <a name="Innodb_buffer_pool_LRU_search_scanned"></a> <tt>Innodb_buffer_pool_LRU_search_scanned</tt>

    Number of pages scanned as part of LRU search.

* <a name="Innodb_buffer_pool_LRU_unzip_search_scanned"></a> <tt>Innodb_buffer_pool_LRU_unzip_search_scanned</tt>

    Number of pages scanned as part of LRU unzip search.

* <a name="Innodb_buffer_pool_LRU_get_free_search"></a> <tt>Innodb_buffer_pool_LRU_get_free_search</tt>

    Number of searches performed for a clean page.

* <a name="Innodb_buffer_pool_flush_LRU_batch_scanned"></a> <tt>Innodb_buffer_pool_flush_LRU_batch_scanned</tt>

    Number of pages scanned as part of LRU batches.

* <a name="Innodb_buffer_pool_flush_LRU_page_count"></a> <tt>Innodb_buffer_pool_flush_LRU_page_count</tt>

    Number of pages flushed as part of LRU batches.

* <a name="Innodb_buffer_pool_flush_adaptive_pages"></a> <tt>Innodb_buffer_pool_flush_adaptive_pages</tt>

    Number of pages flushed as part of adaptive batches.

* <a name="Innodb_buffer_pool_flush_anticipatory_pages"></a> <tt>Innodb_buffer_pool_flush_anticipatory_pages</tt>

    Number of pages flushed as part of anticipatory batches.

* <a name="Innodb_buffer_pool_flush_background_pages"></a> <tt>Innodb_buffer_pool_flush_background_pages</tt>

    Number of pages flushed as part of background (async) batches.

* <a name="Innodb_buffer_pool_flush_batch_scanned"></a> <tt>Innodb_buffer_pool_flush_batch_scanned</tt>

    Number of pages scanned as part of a flush batch.

* <a name="Innodb_buffer_pool_flush_max_dirty_pages"></a> <tt>Innodb_buffer_pool_flush_max_dirty_pages</tt>

    Number of pages flushed as part of max_dirty batches.

* <a name="Innodb_buffer_pool_flush_neighbor_pages"></a> <tt>Innodb_buffer_pool_flush_neighbor_pages</tt>

    Number of pages flushed as part of neighbor flush.

* <a name="Innodb_buffer_pool_flush_sync_page"></a> <tt>Innodb_buffer_pool_flush_sync_page</tt>

    Number of pages flushed as part of sync batches.

* <a name="Innodb_corrupted_page_reads"></a> <tt>Innodb_corrupted_page_reads</tt>

    Number of corrupted pages read.

* <a name="Innodb_corrupted_table_opens"></a> <tt>Innodb_corrupted_table_opens</tt>

    Number of attempts to open a table that is marked as corrupted.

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

* <a name="Innodb_mysql_master_log_file"></a><tt>Innodb_mysql_master_log_file</tt>

    The name of the master binary log file containing the event of the most recent InnoDB transaction executed by the SQL thread. If the system tablespace does not contain the replication information, the value defaults to zero.

* <a name="Innodb_mysql_master_log_pos"></a><tt>Innodb_mysql_master_log_pos</tt>

    The position in the master binary log file to which the SQL thread has read and executed an InnoDB transaction, marking the start of the next transaction or event to be processed. If the system tablespace does not contain the replication information, the value defaults to an empty string.

* <a name="Innodb_page_merges"></a><tt>Innodb_page_merges</tt>

    Number of page merge operations. Also represents the number of pages merged.

* <a name="Innodb_page_reorganizes"></a><tt>Innodb_page_reorganizes</tt>

    Number of page reorganization operations. Also represents the number of pages reorganized.

* <a name="Innodb_page_splits"></a><tt>Innodb_page_splits</tt>

    Number of page split operations. Also represents the number of pages split.

* <a name="Innodbtablespacefilesopen"></a><tt>Innodb_tablespace_files_open</tt>

    Number of <tt>.ibd</tt> files currently open. Only relevant for multiple tablespaces.

* <a name="Innodbtablespacefilesopened"></a><tt>Innodb_tablespace_files_opened</tt>

    Number of <tt>.ibd</tt> files opened by InnoDB. Only relevant for multiple tablespaces.

* <a name="Innodbtablespacefilesclosed"></a><tt>Innodb_tablespace_files_closed</tt>

    Number of <tt>.ibd</tt> files closed by InnoDB. Only relevant for multiple tablespaces.
