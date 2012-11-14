The [INNODB_BUFFER_PAGE](http://dev.mysql.com/doc/refman/5.5/en/innodb-buffer-page-table.html) table holds information about each page in the InnoDB buffer pool. Twitter MySQL supports the following additional columns.

<table><tbody>
<tr>
<th> Column name </th>
<th> Description </th>
</tr>
<tr>
<td> LEVEL </td>
<td> The level of an index page in the B-tree. </td>
</tr>
<tr>
<td> DIRECTION </td>
<td> Direction of inserts into an index page (e.g. "LEFT", "RIGHT", "NO_DIRECTION" or NULL). </td>
</tr>
<tr>
<td> N_DIRECTION </td>
<td> Number of consecutive inserts in the same direction. </td>
</tr>
</tbody></table>