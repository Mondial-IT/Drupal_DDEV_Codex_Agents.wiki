# bm_tooltip Refactoring

Use this checklist to migrate existing tooltips to the shared bm_tooltip helper.

* [x] feature 1
  file: web/modules/custom/bm_data_modules/bm_config_sync/src/Form/BMConfigSyncERDBuilderForm.php
  Replace tippy-based title/description markup in bm_panels handles with `{{ tooltip(...) }}` or the helper equivalent so the panel controls use one tooltip system.

* [x] feature 2
  file: web/modules/custom/bm_data_modules/bm_config_sync/src/Form/BMConfigSyncImportForm.php
  Inline styles using `data-tip` must be replaced with the helper and the form must attach `bm_tooltip/tooltip` exactly once.
