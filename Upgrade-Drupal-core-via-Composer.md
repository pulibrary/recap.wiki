Prefix with `lando ` if running locally:

```
composer outdated "drupal/*"
composer update drupal/core-recommended --with-all-dependencies
```
As needed:
```
drush updatedb
drush cache:rebuild
git checkout README.md
```

See: https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer