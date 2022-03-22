# Upgrading Drupal via Composer
   See for more information: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer
  It is preferred for you to run this on your local system and to deploy the upgrade to the servers, but there are instructions for running it on a server also.

## On Your local System

1. Pull the production database (This assumes you have followed the configuration steps in the README.md
   ```
   lando drush @recap.prod sql-dump --structure-tables-list='watchdog,sessions,cas_data_login,history,captcha_sessions,cache,cache_*' --result-file=/tmp/dump.sql
   scp pulsys@recap-www-prod1:/tmp/dump.sql .
   lando db-import dump.sql
   lando drush cache:rebuild
   ```

1. Commit any changes utilizing the instructions from the [README](https://github.com/pulibrary/recap#configuration-syncing)


```
lando composer outdated "drupal/*"
lando composer update drupal/core-recommended --with-all-dependencies
git checkout README.md
```

As needed:
```
lando drush updatedb
lando drush cache:rebuild
git checkout README.md
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer