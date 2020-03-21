## 1. Configure 'phpunit.xml'
 - Navigate to **{project root}/web/core**
 - Copy or rename **phpunit.xml.dist** to **phpunit.xml** to core folder
 - Edit lines **19**, **21**, **23**, example:
``` xml
    <!-- Example SIMPLETEST_BASE_URL value: http://localhost -->
    <env name="SIMPLETEST_BASE_URL" value="http://nginx"/>
    <!-- Example SIMPLETEST_DB value: mysql://username:password@localhost/databasename#table_prefix -->
    <env name="SIMPLETEST_DB" value="mysql://drupal:drupal@mariadb/drupal"/>
    <!-- Example BROWSERTEST_OUTPUT_DIRECTORY value: /path/to/webroot/sites/simpletest/browser_output -->
    <env name="BROWSERTEST_OUTPUT_DIRECTORY" value="/var/www/html/web/sites/default/files/simpletest"/>
```

## 2. Running tests
 - SSH to php container via command  
```bash
docker-compose exec php bash
```
 - Start tests (from **/var/www/html**):
``` bash
vendor/bin/phpunit -c web/core web/modules/custom/task_system/tests/
```