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

## Off-canvas dialog links

To open links in Drupal’s off-canvas sidebar:
- Add `use-ajax` plus dialog attributes: `data-dialog-type="dialog"`, `data-dialog-renderer="off_canvas"`, and optional `data-dialog-options` (e.g., `{"position":"end","width":"40%"}`).
- Ensure the attached library depends on `core/drupal.ajax`, `core/drupal.dialog.ajax`, and `core/drupal.dialog.off_canvas`.
- Generate links with render arrays (`#type: link`, `#url`, `#title`) and avoid client-side injection of actions when server-side output can include the attributes.
```
