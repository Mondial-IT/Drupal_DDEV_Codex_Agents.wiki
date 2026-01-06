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

## Form weight handling

- Drupal respects element `#weight` only; relative insertion order is not guaranteed once other alters/processors run. Always set an explicit `#weight` (or insert before a known sibling) rather than relying on array order.
- When placing elements near existing items (e.g., before a table built from a fieldset like `links`), read the target element’s weight and set your element’s weight slightly lower (e.g., `links` at `0.04` → set to `0.035`) to ensure placement.
```

## Off-canvas dialog links

To open links in Drupal’s off-canvas sidebar:
- Add `use-ajax` plus dialog attributes: `data-dialog-type="dialog"`, `data-dialog-renderer="off_canvas"`, and optional `data-dialog-options` (e.g., `{"position":"end","width":"40%"}`).
- Ensure the attached library depends on `core/drupal.ajax`, `core/drupal.dialog.ajax`, and `core/drupal.dialog.off_canvas`.
- Generate links with render arrays (`#type: link`, `#url`, `#title`) and avoid client-side injection of actions when server-side output can include the attributes.
```

## AJAX rebuilds and drupalSettings

- Drupal does not re-send `drupalSettings` on partial AJAX responses. If a behavior depends on fresh settings (e.g., AG Grid rows/page totals), include the data in the AJAX-replaced markup (hidden field/container) and read it client-side instead of relying on `drupalSettings` updates.
- When using AJAX wrappers that replace only part of the form, ensure required hidden inputs (state) are inside the wrapper so they are included in the response.

## AJAX forms standard

- Unless explicitly stated otherwise, build forms as AJAX forms and extend `\Drupal\bm_core\Form\AjaxMessageFormBase`.
- This base disables Drupal’s auto message injection and provides a single controlled message container plus helpers (`renderMessagesAjax()`, `replaceWrapperAjax()`).
- Do not render `status_messages` yourself or target `[data-drupal-messages]`; use the base helpers instead.
- For toast-style notifications, use `bm_notify` (bm_drupal_enhancements): attach the library `bm_notify/notify`, queue messages via the `bm_notify` service (`addStatus/addWarning/addError/addInfo/addNotification`), and append them with `addToResponse($response)`. `AjaxMessageFormBase` already does this when rendering messages.
