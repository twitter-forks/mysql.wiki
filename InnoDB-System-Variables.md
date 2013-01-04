InnoDB-related command options and system variables. Boolean system variables can be enabled at server startup by naming them, or disabled by using a &#45;-skip&#45; prefix.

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
<td> <a href="#innodb_anticipatory_flushing"> innodb_anticipatory_flushing</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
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
<td> <a href="#innodb_free_extents_reservation_factor">innodb_free_extents_reservation_factor</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_index_fill_factor">innodb_index_fill_factor</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_index_page_split_mode">innodb_index_page_split_mode</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Both </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_reserve_free_extents">innodb_reserve_free_extents</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
<tr>
<td> <a href="#innodb_segment_fill_factor">innodb_segment_fill_factor</a> </td>
<td> Yes </td>
<td> Yes </td>
<td> Yes </td>
<td> No </td>
<td> Global </td>
<td> Yes </td>
</tr>
</tbody>
</tbody></table>

### <a name="innodb_anticipatory_flushing"></a><a name="innodb_anticipatory_flushing"></a> innodb_anticipatory_flushing </h3>

Specifies whether the master thread will flush dirty pages from the buffer pool if there is I/O bandwidth available for background tasks.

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

### <a name="innodb_flush_dirty_pages_age"></a><a name="innodb_flush_dirty_pages_age"></a>innodb_flush_dirty_pages_age</h3>

Minimum age (since the last flush) of pages to be flushed from the buffer pool if the number of dirty pages is below the maximum percentage.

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
<td> [0, 2^32] </td>
</tr>
</tbody></table>

### <a name="innodb_flush_neighbors"></a><a name="innodb_flush_neighbors"></a> innodb_flush_neighbors </h3>

Specifies whether flushing a page from the InnoDB buffer pool also flushes other dirty pages in the same extent.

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

### <a name="innodb_free_extents_reservation_factor"></a><a name="innodb_free_extents_reservation_factor"></a> innodb_free_extents_reservation_factor </h3>

Percentage of a space size to reserve for operations that may cause more space to be used. If the resulting amount of free space (in extents) is not available, the operation is not allowed to proceed.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_free_extents_reservation_factor </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_free_extents_reservation_factor </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_free_extents_reservation_factor </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_free_extents_reservation_factor </td>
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
<td> Floating-point </td>
</tr>
<tr>
<th> Default </th>
<td> 1.0 </td>
</tr>
<tr>
<th> Valid Values </th>
<td> [0.0, 100.0] </td>
</tr>
</tbody></table>

### <a name="innodb_index_fill_factor"></a><a name="innodb_index_fill_factor"></a> innodb_index_fill_factor </h3>

Specifies the percentage of how much to fill a leaf page when inserting data, the remaining space being reserved to accommodate row expansion.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_index_fill_factor </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_index_fill_factor </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_index_fill_factor </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_index_fill_factor </td>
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
<td> Floating-point </td>
</tr>
<tr>
<th> Default </th>
<td> 93.75 </td>
</tr>
<tr>
<th> Valid Values </th>
<td> [0.0, 100.0] </td>
</tr>
</tbody></table>

### <a name="innodb_index_page_split_mode"></a><a name="innodb_index_page_split_mode"></a> innodb_index_page_split_mode </h3>

Specifies the index page split behavior. Currently, `symmetric` is always required and will be added if not stated.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_index_page_split_mode </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_index_page_split_mode </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_index_page_split_mode </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_index_page_split_mode </td>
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
<li><tt>symmetric</tt>
<p>Pages are always split roughly in the middle.</li><br><br/>
<li><tt>upper</tt>
<p>Split point is possibly at or near the insertion point if a pattern of sequential inserts is detected in the right-most page of the index tree.</li><br><br/>
<li><tt>lower</tt>
<p>Split point is possibly at or near the insertion point if a pattern of sequential inserts is detected in the left-most page of the index tree.</li>
</ul>
</td>
</tr>
</tbody></table>

### <a name="innodb_reserve_free_extents"></a><a name="innodb_reserve_free_extents"></a> innodb_reserve_free_extents </h3>

Whether to reserve a certain percentage of a space size as free space for operations that might allocate several pages.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_reserve_free_extents </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_reserve_free_extents </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_reserve_free_extents </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_reserve_free_extents </td>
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

#
### <a name="innodb_segment_fill_factor"></a><a name="innodb_segment_fill_factor"></a> innodb_segment_fill_factor </h3>

Specifies the percentage of space on a segment to be used, reserving the remainder as free space for future data growth.

<table><tbody>
<tr>
<th> Command-Line Format </th>
<td> &#45;-innodb_segment_fill_factor </td>
</tr>
<tr>
<th> Option-File Format </th>
<td> innodb_segment_fill_factor </td>
</tr>
<tr>
<th> Option Sets Variable </th>
<td> Yes, innodb_segment_fill_factor </td>
</tr>
<tr>
<th> Variable Name </th>
<td> innodb_segment_fill_factor </td>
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
<td> Floating-point </td>
</tr>
<tr>
<th> Default </th>
<td> 87.50 </td>
</tr>
<tr>
<th> Valid Values </th>
<td> [0.0, 100.00] </td>
</tr>
</tbody></table>
