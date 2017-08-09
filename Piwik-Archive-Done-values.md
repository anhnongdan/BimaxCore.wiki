core/DataAccess/ArchiveWriter

    /**
     * Flag stored at the end of the archiving
     *
     * @var int
     */
    const DONE_OK = 1;
    /**
     * Flag stored at the start of the archiving
     * When requesting an Archive, we make sure that non-finished archive are not considered valid
     *
     * @var int
     */
    const DONE_ERROR = 2;
    /**
     * Flag indicates the archive is over a period that is not finished, eg. the current day, current week, etc.
     * Archives flagged will be regularly purged from the DB.
     *
     * @var int
     */
    const DONE_OK_TEMPORARY = 3;

    /**
     * Flag indicated that archive is done but was marked as invalid later and needs to be re-processed during next archiving process
     *
     * @var int
     */
    const DONE_INVALIDATED = 4;

    protected $fields = array('idarchive',
        'idsite',
        'date1',
        'date2',
        'period',
        'ts_archived',
        'name',
        'value');


When re-calculate archive of a period (usually day in Bimax), a new temporary_done (3) entry is added in to numeric table and the old record is not delete.

Below is standard Piwik:

``MariaDB [pw3]> select * from piwik_archive_numeric_2017_08 where date1='2017-08-09' and period=1 and name like "%done%" limit 200;``
``+-----------+------+--------+------------+------------+--------+---------------------+-------+``
``| idarchive | name | idsite | date1      | date2      | period | ts_archived         | value |``
``+-----------+------+--------+------------+------------+--------+---------------------+-------+``
``|     21333 | done |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |     3 |``
``|     21334 | done |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |     3 |``
``+-----------+------+--------+------------+------------+--------+---------------------+-------+``
``2 rows in set (0.01 sec)``

