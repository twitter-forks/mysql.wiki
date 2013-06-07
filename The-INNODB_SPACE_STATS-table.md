The `INNODB_SPACE_STATS` tables provides statistics counters for InnoDB tablespaces. These statistics represent low-level counters for the number of read, write or flush operations. The counters are incremented whenever a request is made to read, write or flush data to an InnoDB tablespace.

InnoDB spaces are represented in this table if they have been opened since the server was started, and not aged out of the tablespace memory cache. In the unlikely case a tablespace is removed from the cache, the counters values are lost.

<table><tbody>
<tr>
<th>Column name</th>
<th>Description</th>
</tr>
<tr>
<td>SPACE</td>
<td>Tablespace ID.</td>
</tr>
<tr>
<td>SPACE_NAME</td>
<td>File path of the ibd file.</td>
</tr>
<tr>
<td>READ_REQS</td>
<td>The number of requests to read data from the tablespace.</td>
</tr>
<tr>
<td>READ_BYTES</td>
<td>The number of bytes read from the tablespace.</td>
</tr>
<tr>
<td>WRITE_REQS</td>
<td>The number of requests to write data to the tablespace.</td>
</tr>
<tr>
<td>WRITE_BYTES</td>
<td>The number of bytes written to the tablespace.</td>
</tr>
<tr>
<td>FLUSH_REQS</td>
<td>The number of requests to flush tablespace data to the storage layer.</td>
</tr>
<tr>
<td>EXTEND_REQS</td>
<td>The number of requests to extend tablespace file.</td>
</tr>
<tr>
<td>EXTEND_BYTES</td>
<td>The number of bytes that a tablespace file had been extended.</td>
</tr>
</tbody></table>
