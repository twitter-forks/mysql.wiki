InnoDB-related command options and system variables. System variables that are true or false can be enabled at server startup by naming them, or disabled by using a &#45;-skip&#45; prefix.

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
<td> <a href="#innodbbufferpoolpopulate">innodb_buffer_pool_populate</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> No </td>
</tr>
<tr>
<td> <a href="#innodb_flush_dirty_pages_age">innodb_flush_dirty_pages_age</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_flush_neighbors">innodb_flush_neighbors</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_anticipatory_flushing"> innodb_anticipatory_flushing</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
</tbody>
</tbody></table>

### <a name="innodbbufferpoolpopulate"></a><a name="innodbbufferpoolpopulate"></a>innodb_buffer_pool_populate</h3>

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_buffer_pool_populate </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_buffer_pool_populate </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_buffer_pool_populate </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_buffer_pool_populate </td>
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

Preallocate (pre-fault) the page frames required for the mapping established by the buffer pool memory region.

### <a name="innodb_flush_dirty_pages_age"></a><a name="innodb_flush_dirty_pages_age"></a>innodb_flush_dirty_pages_age</h3>

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_flush_dirty_pages_age </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_flush_dirty_pages_age </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_flush_dirty_pages_age </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_flush_dirty_pages_age </td>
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
<td> 0 (OFF) </td>
</tr>
<tr>
<th> Valid Values </th>
<td> 0 .. 2^32 </td>
</tr>
</tbody></table>

Minimum age (since the last flush) of pages to be flushed from the buffer pool if the number of dirty pages is below the maximum percentage.

### <a name="innodb_flush_neighbors"></a><a name="innodb_flush_neighbors"></a> innodb_flush_neighbors </h3>

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_flush_neighbors </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_flush_neighbors </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_flush_neighbors </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_flush_neighbors </td>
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
<td> ON </td>
</tr>
<tr>
<th> Valid Values </th>
<td> ON, OFF </td>
</tr>
</tbody></table>

Specifies whether flushing a page from the InnoDB buffer pool also flushes other dirty pages in the same extent.

### <a name="innodb_anticipatory_flushing"></a><a name="innodb_anticipatory_flushing"></a> innodb_anticipatory_flushing </h3>

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_anticipatory_flushing </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_anticipatory_flushing </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_anticipatory_flushing </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_anticipatory_flushing </td>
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
<td> ON </td>
</tr>
<tr>
<th> Valid Values </th>
<td> ON, OFF </td>
</tr>
</tbody></table>

Specifies whether the master thread will flush dirty pages from the buffer pool if there is I/O bandwidth available for background tasks.