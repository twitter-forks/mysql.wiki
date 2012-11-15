The `INNODB_BUFFER_PAGE_BASIC` table provides a simple and fast way to retrieve the set of index pages in the InnoDB buffer pool. It is basically a more lightweight variation of [`INNODB_BUFFER_PAGE`](http://dev.mysql.com/doc/refman/5.5/en/innodb-buffer-page-table.html) that minimizes the amount of data that needs to be processed and materialized.

<table><tbody>
<tr>
<th> Column name </th>
<th> Description </th>
</tr>
<tr>
<td> SPACE </td>
<td> Tablespace ID. </td>
</tr>
<tr>
<td> PAGE_NUMBER </td>
<td> Page number. </td>
</tr>
</tbody></table>