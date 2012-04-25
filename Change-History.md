* [Changes in Twitter MySQL 5.5.23.t6 (Not yet released)](#5.5.23.t6)
* [Changes in Twitter MySQL 5.5.22.t5 (24 April 2012)](#5.5.22.t5)
* [Changes in Twitter MySQL 5.5.21.t4 (06 March 2012)](#5.5.21.t4)
* [Changes in Twitter MySQL 5.5.20.t3 (06 February 2012)](#5.5.20.t3)
* [Changes in Twitter MySQL 5.5.19.t2 (06 January 2012)](#5.5.19.t2)
* [Changes in Twitter MySQL 5.5.19.t1 (06 December 2011)](#5.5.19.t1)
* [Changes in Twitter MySQL 5.5.19](#5.5.19)
* [Changes in Twitter MySQL 5.5.18](#5.5.18)

## <a name="5.5.23.t6"></a>Changes in Twitter MySQL 5.5.23.t6 (Not yet released)

## <a name="5.5.22.t5"></a>Changes in Twitter MySQL 5.5.22.t5 (24 April 2012)

See also [Changes in MySQL 5.5.22](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-22.html) for changes in the upstream release.

### Bugs Fixed

* [Bug#65030: Innodb_buffer_pool_pages_flushed reports incorrect number of flushed pages](http://bugs.mysql.com/bug.php?id=65030)

    The internal counter for the number of flushed pages (srv_buf_pool_flushed) was being incremented twice, once in buf_flush_batch() and again in buf_flush_common().

* [Bug#65061: LRU flush rate calculation is based on invalid values](http://bugs.mysql.com/bug.php?id=65061)

    The internal counter for the number of pages flushed as part of LRU flushing was being incremented twice, once in buf_flush_LRU_list_batch() and again in buf_flush_common(). This could lead to an incorrect calculation of the rate at which LRU flush is happening, which might later affect the statistics associated with adaptive flushing.

* Potential security issue with Oracle MySQL

    If, for whatever reason, the memcmp() call in check_scramble() returns a value with the 8 rightmost bits set to zero (e.g. 256), an invalid password could be accepted during authentication.

### Functionality Added or Changed

* MYSQL-62: Replication info not available from crash recovery?

    Restored code that stores the master binary log position of a slave in InnoDB's data file. Like in earlier MySQL versions, if a slave crashes, the name and position of the slave in relation to the master binary log file is printed after crash recovery.

* Backport innodb_flush_neighbors from MySQL 5.6

    Backported from MySQL 5.6 the `innodb_flush_neighbors` option that controls whether flushing a page from the InnoDB buffer pool also flushes other dirty pages in the same extent.

* Add ability to disable anticipatory flushing

    Introduced the `innodb_anticipatory_flushing` option that controls whether the master thread will flush dirty pages from the buffer pool if there is I/O bandwidth available for background tasks.

* Add InnoDB flush-related status variables

    Introduced status variables that provide counters for the various flushing-related tasks performed by InnoDB. For example, these counters provide information about the number of pages scanned and flushed from the flush and LRU lists. Also, there are counters for the number of pages flushed by the background thread.

## <a name="5.5.21.t4"></a>Changes in Twitter MySQL 5.5.21.t4 (06 March 2012)

See also [Changes in MySQL 5.5.21](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-21.html) for changes in the upstream release.

### Bugs Fixed

* MYSQL-35: Packages for Mac OS X should not set -arch flags in mysql_config --cflags

    When building OS X universal binaries, the size of certain types might vary across architectures. Use architecture-to-size mapping to properly detect the size of `time_t`. This should fix a failure of the timezone test case.

* MYSQL-30: Research safer buffer pool dump/restore method

    Fix tablespace bounds checking, the offset of the last page is the tablespace size minus one.

* [Bug#60682: deadlock from thd_security_context](http://bugs.mysql.com/bug.php?id=60682)

    In order to avoid a deadlock-prone lock order, the query of a session associated with an active transaction is no longer displayed in the output of `SHOW ENGINE INNODB STATUS`.

* [Bug#64556: Interrupting a query inside InnoDB causes an unrelated warning to be raised](http://bugs.mysql.com/bug.php?id=64556)

    Interrupting a statement (with `KILL QUERY`) that is executing inside InnoDB leads to an unrelated warning being raised in the context of the connection whose statement was interrupted.

### Functionality Added or Changed

* MYSQL-42: Allow pre-allocation of InnoDB file-per-table (ibd) tablespace files

    Added the ability to set the initial size and to extended the size, in pages, of per-table tablespaces. The option is only meaningful if `innodb_file_per_table` is enabled.

* MYSQL-45: InnoDB should allow flushing to be gated by age of pages

    In order to reduce and control the frequency of write requests to SSD-based storage systems, this change introduces a new variable named `innodb_flush_dirty_pages_age` which can be used to set the minimum age (in seconds) of dirty pages to be flushed from the buffer pool, if the number of dirty pages is below the maximum percentage.

* MYSQL-46: Make Replication filter settings dynamic

    Makes the slave options `--replicate-*` dynamic variables so that these options can be changed dynamically while the server is running, which enables users to modify replication filtering rules without having to stop and restart the server.

* MYSQL-15: Implement server-side statement timeout support

    Introduces a server-side time limit for the execution of statements. The feature works by interrupting the execution of statements that take over a specified amount of time (in milliseconds) to complete. After the specified time has passed, the server attempts to abort the statement without affecting the session (connection) itself.

## <a name="5.5.20.t3"></a>Changes in Twitter MySQL 5.5.20.t3 (06 February 2012)

See also [Changes in MySQL 5.5.20](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-20.html) for changes in the upstream release.

### Bugs Fixed

* MYSQL-40: RPM "Obsoletes:" lines make it impossible to "yum install" specific old versions

    The "obsoletes" property of newer MySQL-server packages was interfering with the Yum installation of older (obsoleted) MySQL packages from different repositories. In order to avoid any obsoletes processing logic in Yum, the obsoletes property was simply removed.

* MYSQL-39: Accessing innodb_buffer_page is very slow

    Temporary MyISAM tables, which are used to internally store the contents of large `INFORMATION_SCHEMA` tables, were being created using the static (fixed-length row) MyISAM storage format, which causes `CHAR` and `VARCHAR` columns to be padded to the column width.
Given that the `INNODB_BUFFER_PAGE` table has a few large `VARCHAR` columns, and depending on the size of the buffer pool, this behavior would lead to large (tens of gigabyte) temporary tables being written to disk. Such temporary tables are now stored using the dynamic format, which uses significantly less disk space.

* MYSQL-38: Counters in innodb_buffer_pool_stats seem broken

    The value of the `NUMBER_PAGES_CREATED` and `NUMBER_PAGES_WRITTEN` columns of the `INNODB_BUFFER_POOL_STATS` were being mistakenly set to the rate of pages created and written.

### Functionality Added or Changed

* MYSQL-37: Export InnoDB LSN information

    Added status variables that show the current log sequence number (`Innodb_lsn_current`), how far the log has been flushed to disk (`Innodb_lsn_flushed`), and the position at which InnoDB last took a checkpoint (`Innodb_lsn_checkpoint`).

* MYSQL-28: Produce installable dmg+pkg builds for Mac OS X

    Various changes related to building on Mac OS X and producing installable packages.

* MYSQL-27: Report test results to jenkins

    Artificial tests used for reporting unit-tests results, Valgrind warnings, etc., that have no associated suite name, are now added by default to the 'report' test suite for reporting purposes.

* [WL#5914: remove option "--all" and BDB errors from the "perror" program.](http://forge.mysql.com/worklog/task.php?id=5914)

    Back-ported removal of the `--all` option that relied on deprecated APIs (e.g. `sys_errlist`).

## <a name="5.5.19.t2"></a>Changes in Twitter MySQL 5.5.19.t2 (06 January 2012)

See also [Changes in MySQL 5.5.19](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-19.html) for changes in the upstream release.

### Bugs Fixed

* MYSQL-28: Produce installable dmg+pkg builds for Mac OS X

    Fixes for building on Mac OS X.

* [Bug#63618: Assertion in ha_innobase::records_in_range](http://bugs.mysql.com/bug.php?id=63623)

    Disabled assertion to enable extended testing. Assertion is used to detect questionable API usage.

* [Bug#63623: Test case partition_binlog_stmt creates a file in an improper location.](http://bugs.mysql.com/bug.php?id=63623)

    Test case `partition_binlog_stmt` could fail if the `mysql-test` directory is not writable.

### Functionality Added or Changed

* MYSQL-27: Report test results to jenkins

    Added JUnit reporting support to the MySQL test suite.

* MYSQL-30: Research safer buffer pool dump/restore method

    Added `information_schema` tables `INNODB_BUFFER_PAGE`, `INNODB_BUFFER_POOL_STATS` and `INNODB_BUFFER_PAGE_LRU`, which represents information about each page in the InnoDB buffer pool and their position in the LRU list. This change also introduces a `prefetch_pages` command to the InnoDB storage engine. This command may be use to prefetch (retrieve from disk) index and data pages into the buffer pool. The prefetch command syntax is: `ENGINE_CONTROL(InnoDB, prefetch_pages, space, page [, page ...])`

* MYSQL-31: Implement super_only mode to restrict all queries to SUPER-user only

    Introduced a `super_only` variable that restricts all statements, rather than just update statements as was already possible with `read_only`, to users holding the `SUPER` privilege.

* MYSQL-29: Remove stop/start logic from RPM install/upgrade process

    RPM install/upgrade now fails if a MySQL server instance is currently running. Any instance must be stopped before a package upgrade can continue.

* MYSQL-10: Modules for non-functional testing: sysbench, randgen, dbt2, etc.

    Added additional optimizer, replication and InnoDB RQG-based stress tests.

## <a name="5.5.19.t1"></a>Changes in Twitter MySQL 5.5.19.t1 (06 December 2011)

See also [Changes in MySQL 5.5.19](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-19.html) for changes in the upstream release.

### Bugs Fixed

* [Bug#61575: InnoDB: Error: io_setup() failed](http://bugs.mysql.com/bug.php?id=61575)

    InnoDB would crash if Linux's native AIO support could not be initialized via `io_setup()`.

### Functionality Added or Changed

* MYSQL-14: Twitter MySQL build configuration

    The RPM package now provides information about the organization that maintains and distributes the RPM package (Twitter, Inc.). Also, upgrades are now only allowed between packages of the same vendor (Twitter, Inc.).

* MYSQL-22: Make population of column source metadata in result sets optional

    This change introduces a new protocol mode that instructs MySQL to empty certain object names that are part
of the result set metadata. Only the absolutely minimal (or essential) set of names is preserved. If the minimal option is set, the database, table (both original and aliased) and column names in the result set metadata will be empty strings. Only the column alias name is preserved.

* MYSQL-23: Integrate (and port) patch for Innodb_deadlocks

    Introduce an `Innodb_lock_deadlocks` server status variable that provides the number of deadlocks that have occurred within InnoDB.

* MYSQL-24: Include git sha in version_comment

    The `version_comment` field now contains a reference to the last git commit object in the checked out branch that was used to build the source package.

* MYSQL-25: Add new InnoDB status variables Innodb\_files\_\{open,opened,closed\}

    Added status variables `Innodb_files_open`, `Innodb_files_opened`, `Innodb_files_closed`, `Innodb_tablespace_files_open`, `Innodb_tablespace_files_opened`, and `Innodb_tablespace_files_closed`, that show the number of open, opened and closed files within InnoDB and within InnoDB's tablespaces.

* Removed extraneous space in InnoDB log message "Waiting for the background threads to start".

## <a name="5.5.19"></a>Changes in Twitter MySQL 5.5.19

See also [Changes in MySQL 5.5.19](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-19.html) for changes in the upstream release.

### Bugs Fixed

* [Bug#63130: CMake-based check for the presence of a system readline library is not reliable.](http://bugs.mysql.com/bug.php?id=63130)

    A system-provided readline library was not being properly detected.

### Functionality Added or Changed

* MYSQL-10: Modules for non-functional testing: sysbench, randgen, dbt2, etc.

    Added optimizer, partitioning, runtime and InnoDB RQG-based tests.

* MYSQL-16: Augment mysqld_safe to flush caches and set NUMA policy

    Added `mysqld_safe` options to flush (sync and drop) caches before starting `mysqld` and to set the NUMA memory allocation policy to interleave.

* MYSQL-12: Improve MySQL memory allocation, especially under NUMA

    Added option `innodb-buffer-pool-populate` to force the operating system to pre-allocate in physical memory the page frames required for the buffer pool memory region.

* MYSQL-14: Twitter MySQL build configuration.

    Now there is a build configuration specific for Twitter MySQL builds.

## <a name="5.5.18"></a>Changes in Twitter MySQL 5.5.18

See also [Changes in MySQL 5.5.18](http://dev.mysql.com/doc/refman/5.5/en/news-5-5-18.html) for changes in the upstream release.

### Bugs Fixed

* [Bug#62907: mysql_plugin.test fails on a RPM-based install.](http://bugs.mysql.com/bug.php?id=62907)

    The `mysql_plugin` test case would fail when executed in the context of a RPM-based install.

* [Bug#62712: RPM-based install of the test suite is useless for non-root users.](http://bugs.mysql.com/bug.php?id=62712)

    Certain test cases would fail when executed in the context of a RPM-based install.

### Functionality Added or Changed

* Fixed various compiler warnings.