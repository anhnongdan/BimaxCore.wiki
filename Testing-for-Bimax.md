+ The test for core and plugins are separated: core tests are in test/PHPUnit, and each plugin has it own test in plugin_folder/test   

https://developer.piwik.org/guides/tests

+ Test Runner defines console commands to run tests.  
This plugin needs to be activated before running test.

+ Remember to get config right for tests:
```
[database]
host = "127.0.0.1"
username = "tony"
password = "tatthang"
dbname = "piwik_dev"
tables_prefix = "piwik_"

[database_tests]
host = 127.0.0.1
username = "tony"
password = "tatthang"
dbname = piwik_test
tables_prefix = "piwiktests_"
port = 3306
adapter = PDO\MYSQL
type = InnoDB
schema = Mysql
charset = utf8

[tests]
request_uri = "localhost/cBIMAX/src"
port = 80
```

+ Test Commands:
```
$ ./console tests:run unit
$ ./console tests:run integration
$ ./console tests:run system
$ ./console tests:run plugins/Insights/tests/Unit/Widgets.php

$ ./console generate:test --testtype unit
$ ./console generate:test --testtype integration
```