## Library attachment rule

Always attach Drupal libraries as `module_machine_name/library_machine_name`, matching the exact key from `.libraries.yml`. Skipping the suffix prevents Drupal from locating the CSS/JS file, so nothing is added to the `<head>`.

### Correct
```php
$form['#attached']['library'][] = 'bm_config_sync/bm_config_sync.admin_styles';
```

### Incorrect
```php
$form['#attached']['library'][] = 'bm_config_sync/admin_styles';
```

### Sample `.libraries.yml`
```yaml
bm_config_sync.admin_styles:
  version: 1.0
  css:
    theme:
      css/bm_config_sync_admin.css: {}
```
