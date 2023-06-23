# Upgrading Drupal via Composer
   See for more information: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer
  It is preferred for you to run this on your local system and to deploy the upgrade to the servers, but there are instructions for running it on a server also.

## On Your local System

1. Pull the production database (This assumes you have followed the configuration steps in the README.md
   ```
   bundle exec cap production database_dump
   scp pulsys@recap-www-prod1:/tmp/dump.sql .
   lando db-import backup-YYYY-MM-DD-production.sql.gz
   lando drush cache:rebuild
   ```

1. Commit any changes utilizing the instructions from the [README](https://github.com/pulibrary/recap#configuration-syncing)


```
lando composer outdated "drupal/*"
lando composer update drupal/core-recommended --with-all-dependencies # if drupal versions are not pinned 
lando composer require drupal/core-recommended:9.5.9 drupal/core-composer-scaffold:9.5.9 drupal/core-project-message:9.5.9 --update-with-all-dependencies # if drupal versions are pinned to a previous version, edit the desired version
git checkout README.md
```

As needed:
```
lando drush updatedb
lando drush cache:rebuild
git checkout README.md
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer