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
```
MariaDB [pw3]> select * from piwik_archive_numeric_2017_08 where date1='2017-08-09' and period=1 and name like "%done%" limit 200;
+-----------+------+--------+------------+------------+--------+---------------------+-------+
| idarchive | name | idsite | date1      | date2      | period | ts_archived         | value |
+-----------+------+--------+------------+------------+--------+---------------------+-------+
|     21333 | done |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |     3 |
|     21334 | done |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |     3 |
+-----------+------+--------+------------+------------+--------+---------------------+-------+
2 rows in set (0.01 sec)
```

Everything is added as new entries - not update the existing: 
```
MariaDB [pw3]> select * from piwik_archive_numeric_2017_08 where date1='2017-08-09' and period=1 limit 200;
+-----------+--------------------------------------+--------+------------+------------+--------+---------------------+----------+
| idarchive | name                                 | idsite | date1      | date2      | period | ts_archived         | value    |
+-----------+--------------------------------------+--------+------------+------------+--------+---------------------+----------+
|     21333 | bounce_count                         |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:29 |      150 |
|     21333 | max_actions                          |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:29 |     2536 |
|     21333 | nb_actions                           |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:29 |    26241 |
|     21333 | nb_uniq_visitors                     |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:29 |     1476 |
|     21333 | nb_visits                            |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:29 |     1486 |
|     21333 | sum_visit_length                     |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:29 |  3516170 |
|     21333 | Actions_nb_hits_with_time_generation |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |    21776 |
|     21333 | Actions_nb_pageviews                 |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |    26241 |
|     21333 | Actions_nb_uniq_pageviews            |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |     3030 |
|     21333 | Actions_sum_time_generation          |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 | 13315.12 |
|     21333 | done                                 |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |        3 |
|     21333 | Referrers_distinctWebsites           |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |        4 |
|     21333 | Referrers_distinctWebsitesUrls       |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |        8 |
|     21333 | UserCountry_distinctCountries        |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 04:00:30 |        2 |
|     21334 | bounce_count                         |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:10 |      225 |
|     21334 | max_actions                          |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:10 |     2601 |
|     21334 | nb_actions                           |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:10 |    36784 |
|     21334 | nb_uniq_visitors                     |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:10 |     2495 |
|     21334 | nb_visits                            |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:10 |     2507 |
|     21334 | sum_visit_length                     |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:10 |  4665751 |
|     21334 | Actions_nb_hits_with_time_generation |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |    29505 |
|     21334 | Actions_nb_pageviews                 |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |    36784 |
|     21334 | Actions_nb_uniq_pageviews            |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |     5188 |
|     21334 | Actions_sum_time_generation          |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 | 17190.13 |
|     21334 | done                                 |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |        3 |
|     21334 | Referrers_distinctWebsites           |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |        5 |
|     21334 | Referrers_distinctWebsitesUrls       |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |       10 |
|     21334 | UserCountry_distinctCountries        |      3 | 2017-08-09 | 2017-08-09 |      1 | 2017-08-09 05:42:12 |        2 |
+-----------+--------------------------------------+--------+------------+------------+--------+---------------------+----------+
28 rows in set (0.01 sec)
```
