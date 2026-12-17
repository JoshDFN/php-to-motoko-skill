# Platform Notes

Verify table names, prefixes, columns, plugins and versions on the installed site before querying. Examples use defaults.

Version checks below are historical. The revised exporters still need end-to-end tests on the target CMS and plugins.

## Contents

- [Scoped export helpers](#scoped-export-helpers)
- [WordPress](#wordpress)
- [Drupal 8 and later](#drupal-8-and-later)
- [Joomla 4 to 6](#joomla-4-to-6)
- [Magento 2](#magento-2)
- [Laravel](#laravel)
- [Symfony](#symfony)
- [CodeIgniter 4](#codeigniter-4)
- [Plain PHP](#plain-php)

## Scoped export helpers

Run the CMS CLI on an approved copy. Rendering executes plugin and module code. Review side effects first. Snapshots cover selected data only. Test permissions and live workflows separately.

Save `export-support.php` beside each exporter outside the web root. Set `MIGRATION_EXPORT_DIR` to a new absolute path under an existing private directory. List every published root, including upload aliases and a parent or root of the CMS, in `MIGRATION_WEB_ROOTS`, separated by `PATH_SEPARATOR` (`:` on Unix). The helper rejects listed roots and creates a 0700 directory and 0600 files. Verify unlisted aliases cannot serve it. Never deploy exports.

```php
<?php
function migration_inside(string $path, string $root): bool {
  return $path === $root || str_starts_with($path, rtrim($root, '/') . '/');
}
function migration_export_dir(string $cmsRoot): string {
  $cms = realpath($cmsRoot); $roots = [];
  foreach (explode(PATH_SEPARATOR, getenv('MIGRATION_WEB_ROOTS') ?: '') as $root) {
    $resolved = $root !== '' && $root[0] === '/' ? realpath($root) : false;
    if ($resolved === false || !is_dir($resolved)) throw new RuntimeException('Declare every public root.');
    $roots[] = $resolved;
  }
  if ($cms === false || !array_filter($roots, fn($root) => migration_inside($cms, $root))) {
    throw new RuntimeException('Declared public roots must include the CMS root.');
  }
  $requested = getenv('MIGRATION_EXPORT_DIR') ?: '';
  $parent = $requested !== '' && $requested[0] === '/' ? realpath(dirname($requested)) : false;
  $leaf = basename($requested);
  if ($parent === false || !is_dir($parent) || in_array($leaf, ['', '.', '..'], true)) {
    throw new RuntimeException('Choose a new absolute private output directory with an existing parent.');
  }
  $dir = rtrim($parent, '/') . '/' . $leaf;
  foreach ($roots as $root) if (migration_inside($dir, $root)) throw new RuntimeException('Output is public.');
  umask(0077);
  if (file_exists($dir) || is_link($dir) || !mkdir($dir, 0700)) throw new RuntimeException('Use a fresh private directory.');
  return $dir;
}
function migration_ids(string $name, bool $required = true): array {
  $raw = getenv($name) ?: '';
  if ($raw === '' && !$required) return [];
  if (!preg_match('/^[1-9][0-9]*(,[1-9][0-9]*)*$/D', $raw)) throw new RuntimeException("Set $name to approved numeric IDs.");
  return array_values(array_unique(array_map('intval', explode(',', $raw))));
}
function migration_route(string $url): string {
  $parts = parse_url($url);
  if (!is_array($parts) || empty($parts['host'])) throw new RuntimeException('Missing absolute source URL.');
  return ($parts['path'] ?? '/') . (isset($parts['query']) ? '?' . $parts['query'] : '');
}
function migration_jsonl(string $path, iterable $rows): void {
  $partial = $path . '.partial'; $handle = fopen($partial, 'xb');
  if ($handle === false) throw new RuntimeException('Cannot create private export.');
  try {
    foreach ($rows as $row) {
      $line = json_encode($row, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES) . "\n";
      for ($offset = 0; $offset < strlen($line); $offset += $written) {
        $written = fwrite($handle, substr($line, $offset));
        if ($written === false || $written === 0) throw new RuntimeException('Export write failed.');
      }
    }
    if (!fflush($handle) || !fclose($handle)) throw new RuntimeException('Export close failed.');
    if (!rename($partial, $path)) throw new RuntimeException('Export finalization failed.');
  } finally { if (is_resource($handle)) fclose($handle); }
}
```

Use PHP 8+. Stop on errors or `.partial` files. Reconcile every file, count and approved ID. Map all required metadata and arrays through the converter, import types, storage and frontend.

## WordPress

Historical checks used WordPress 7.1.

- **Prefix:** `$table_prefix` in `wp-config.php` (default `wp_`). Use the real prefix in every query.
- **Content.** Select published `post`, `page` and approved custom types in `wp_posts`. Exclude revisions, attachments and menu items. Use `post_name` for slugs and `post_date_gmt` / `post_modified_gmt` for UTC.
- **Rendered HTML.** Save `wp-export.php` beside the helper. Set the private paths, approved `MIGRATION_PUBLIC_POST_IDS` and optional `MIGRATION_USER_IDS`. Run `wp --path=/path/to/site eval-file /private/work/wp-export.php`. The script rejects protected and unpublished posts. Check membership and plugin rules separately.
- **Separate approvals.** Leave `MIGRATION_PUBLIC_ATTACHMENT_IDS` (featured images) and `MIGRATION_MENU_IDS` empty or supply reviewed site-specific IDs separated by commas. Allow only approved scalar ACF names per post in `$fieldsByPost`. Even with empty lists, plugins can expose private fields and media. Inspect HTML, menu links, translations and metadata.

  ```php
  <?php
  require __DIR__ . '/export-support.php';
  $ids = migration_ids('MIGRATION_PUBLIC_POST_IDS'); $userIds = migration_ids('MIGRATION_USER_IDS', false);
  $attachmentIds = migration_ids('MIGRATION_PUBLIC_ATTACHMENT_IDS', false);
  $menuIds = migration_ids('MIGRATION_MENU_IDS', false);
  $fieldsByPost = []; // Example after review: [12 => ['subtitle']]
  if (get_current_user_id() !== 0) throw new RuntimeException('Render public snapshots without a privileged --user.');
  $dir = migration_export_dir(ABSPATH);
  $content = function () use ($ids, $attachmentIds, $fieldsByPost) {
    foreach ($ids as $id) {
      $p = get_post($id);
      if (!$p || !in_array($p->post_type, ['page', 'post'], true) || $p->post_status !== 'publish' || $p->post_password !== '') {
        throw new RuntimeException("Post $id is not eligible for this public snapshot.");
      }
      $previous = $GLOBALS['post'] ?? null; $GLOBALS['post'] = $p;
      try {
        if (!setup_postdata($p)) throw new RuntimeException('Cannot establish post context.');
        $url = get_permalink($p);
        if (!is_string($url)) throw new RuntimeException('Cannot resolve source permalink.');
        $isBuilder = class_exists('\Elementor\Plugin') && get_post_meta($id, '_elementor_edit_mode', true) === 'builder';
        // The source post is current; the template-display wrapper would reject it as recursive.
        $html = $isBuilder
          ? \Elementor\Plugin::$instance->frontend->get_builder_content($id, true)
          : apply_filters('the_content', $p->post_content);
        if (!is_string($html) || ($isBuilder && trim($html) === '')) {
          throw new RuntimeException("Builder snapshot for post $id is empty; inspect it before export.");
        }
        $fields = [];
        foreach ($fieldsByPost[$id] ?? [] as $name) {
          $field = function_exists('get_field_object') ? get_field_object($name, $id) : false;
          if (!$field || !is_scalar($field['value'] ?? null)) {
            throw new RuntimeException("Review missing or structured field $name on post $id.");
          }
          $fields[$name] = $field['value'];
        }
        $image = null;
        if ($attachmentIds && in_array((int) get_post_thumbnail_id($id), $attachmentIds, true)) {
          $img = get_the_post_thumbnail_url($id, 'large');
          if (!$img) throw new RuntimeException("Missing approved image for post $id.");
          $image = migration_route($img);
        }
        yield ['legacyId' => $id, 'siteId' => get_current_blog_id(), 'siteUrl' => home_url('/'),
          'postType' => $p->post_type, 'url' => $url, 'route' => migration_route($url),
          'language' => function_exists('pll_get_post_language') ? pll_get_post_language($id) : null,
          'translations' => function_exists('pll_get_post_translations') ? pll_get_post_translations($id) : [],
          'title' => $p->post_title, 'bodyHtml' => $html, 'published' => true,
          'updatedAt' => strtotime($p->post_modified_gmt . ' UTC'), 'authorLegacyId' => (int) $p->post_author,
          'summary' => ($p->post_excerpt ?? '') !== '' ? $p->post_excerpt : null,
          'publishedAt' => strtotime(($p->post_date_gmt ?? $p->post_modified_gmt) . ' UTC'),
          'fields' => $fields ?: null,
          'seoRawTitle' => get_post_meta($id, '_yoast_wpseo_title', true),
          'seoRawDescription' => get_post_meta($id, '_yoast_wpseo_metadesc', true),
          'parentLegacyId' => (int) $p->post_parent ?: null, 'menuOrder' => (int) $p->menu_order,
          'image' => $image,
          'categories' => array_map(fn($t) => ['name' => html_entity_decode($t->name, ENT_QUOTES | ENT_HTML5, 'UTF-8'), 'slug' => $t->slug], get_the_category($id)),
          'tags' => array_map(fn($t) => html_entity_decode($t->name, ENT_QUOTES | ENT_HTML5, 'UTF-8'), wp_get_post_tags($id))];
      } finally { wp_reset_postdata(); $GLOBALS['post'] = $previous; }
    }
  };
  migration_jsonl($dir . '/content.jsonl', $content());
  $menus = function () use ($menuIds) { // titles arrive HTML-encoded (&#038;)
    $host = parse_url(home_url('/'), PHP_URL_HOST);
    foreach ($menuIds as $id) {
      $menu = wp_get_nav_menu_object($id);
      if (!$menu) throw new RuntimeException("Missing approved menu $id.");
      $items = wp_get_nav_menu_items($menu->term_id);
      if (!is_array($items)) throw new RuntimeException("Cannot read menu $id.");
      foreach ($items as $i) {
        $h = parse_url($i->url, PHP_URL_HOST);
        yield ['menu' => $menu->slug, 'itemId' => (int) $i->ID, 'parentItemId' => (int) $i->menu_item_parent ?: null,
          'order' => (int) $i->menu_order, 'title' => html_entity_decode($i->title, ENT_QUOTES | ENT_HTML5, 'UTF-8'),
          'route' => $h === null ? $i->url : ($h === $host ? migration_route($i->url) : null),
          'externalUrl' => $h !== null && $h !== $host ? $i->url : null,
          'targetLegacyId' => $i->type === 'post_type' ? (int) $i->object_id : null];
      }
    }
  };
  migration_jsonl($dir . '/menus.jsonl', $menus());
  $users = function () use ($userIds) {
    foreach ($userIds as $id) {
      $u = get_userdata($id);
      if (!$u) throw new RuntimeException("Missing approved user $id.");
      yield ['legacyId' => $id, 'siteId' => get_current_blog_id(), 'email' => strtolower(trim($u->user_email)),
        'displayName' => $u->display_name, 'sourceRoles' => array_values($u->roles)];
    }
  };
  migration_jsonl($dir . '/users.jsonl', $users()); // No passwords, tokens or inferred authorization.
  ```

  Rebuild navigation from reviewed `menus.jsonl`. Use Polylang language and translation IDs or a reviewed adapter for WPML or other providers. Never infer language from slugs. Key by site and post ID. Keep full URLs, queries and trailing slashes. Render raw Yoast templates. The converter discards unmapped fields.

  Compare anonymous and signed-in journeys. CLI rendering can miss request context, styles and scripts. Shortcode and endpoint searches cannot rule out PHP dependencies. Keep personalized and private snapshots off public hosts.
- **Metadata and options.** Preserve serialized bytes in `wp_postmeta` and `wp_options`. Isolate the approved copy, never `unserialize()` untrusted data and check types before JSON conversion.
- **Taxonomies:** `wp_terms`, `wp_term_taxonomy`, `wp_term_relationships`.
- **Form submissions (Flamingo).** Keep submissions private. List owner-approved site IDs in `MIGRATION_OPEN_SUBMISSION_IDS` and `MIGRATION_HANDLED_SUBMISSION_IDS` (comma-separated, omit empty lists). Resolve unknown statuses, adapt fields and verify multi-choice joins.

  Save `flamingo-export.php` beside the helper. Set fresh private paths as above. Run `wp --path=/path/to/site eval-file /private/work/flamingo-export.php`. Reconcile IDs and handled state before inbox import (`backend-example.md`). Use `id:nat kind:variant name:text email:text subject:text location:opt:text message:text createdAt:time handled:bool legacyId:opt:nat`.

  ```php
  <?php
  require __DIR__ . '/export-support.php';
  $open = migration_ids('MIGRATION_OPEN_SUBMISSION_IDS', false);
  $handled = migration_ids('MIGRATION_HANDLED_SUBMISSION_IDS', false);
  if ((!$open && !$handled) || array_intersect($open, $handled)) {
    throw new RuntimeException('Select submissions and assign each ID exactly one state.');
  }
  $dir = migration_export_dir(ABSPATH);
  $submissions = function () use ($open, $handled) {
    foreach (array_merge($open, $handled) as $id) {
      $p = get_post($id);
      if (!$p || $p->post_type !== 'flamingo_inbound' || !in_array($p->post_status, ['publish', 'private'], true)) {
        throw new RuntimeException("Review missing or ineligible submission $id.");
      }
      $f = function ($key) use ($id) {
        $value = get_post_meta($id, '_field_' . $key, true);
        if (is_string($value)) return $value;
        if (is_array($value) && count(array_filter($value, 'is_string')) === count($value)) return implode(', ', $value);
        throw new RuntimeException("Review unexpected field $key on submission $id.");
      };
      $report = $f('issue-type') !== '';
      $created = strtotime($p->post_date_gmt . ' UTC');
      if ($created === false) throw new RuntimeException("Invalid submission date for $id.");
      yield ['id' => $id, 'kind' => $report ? 'report' : 'contact', 'name' => $f('your-name'), 'email' => strtolower(trim($f('your-email'))),
        'subject' => $report ? $f('issue-type') : $f('your-subject'), 'location' => $report ? $f('location') : null, 'message' => $f('your-message'),
        'createdAt' => $created, 'handled' => in_array($id, $handled, true), 'legacyId' => $id];
    }
  };
  migration_jsonl($dir . '/submissions.jsonl', $submissions());
  ```
- **Users.** Take `user_email` and `display_name` from `wp_users`, never `user_pass`. Check all `wp_usermeta` roles and capabilities, multisite membership and super-admin status. Define permissions and verified linking independently.
- **URLs.** Check `permalink_structure` and each `get_permalink()`. Keep parent, date, category, language and slash behavior (`afval/index.html` for `/afval/`, `afval.html` for `/afval`). Map `/?p=123` too (`old-urls.md`).
- **Files.** Copy approved public media and required sizes to original paths. Authorize gated downloads. Check external hosts separately. Featured image paths and queries omit hosts.
- **Schedules:** WP-Cron (`wp cron event list`), triggered by page visits rather than the system cron.
- **Plugins.** Run `wp plugin list --status=active --skip-update-check --format=json` for each `--url=<site-url>`. Repeat for `active-network`, `must-use` and `dropin`. Inspect theme functions. Verify installed behavior. Record owner decisions to rebuild, replace, integrate or retire each feature, retained PHP and live tests.
  - *Contact Form 7:* forms are posts of type `wpcf7_contact_form` (fields in postmeta `_form`, recipients in `_mail`); the rendered `<form>` posts to `wp-json/contact-form-7`. Becomes a backend update method plus a page form; decide who receives the mail (`https-outcalls`).
  - *Yoast SEO:* raw per-page overrides in `_yoast_wpseo_title` and `_yoast_wpseo_metadesc` are exported above; canonical and social data may also use `wp_yoast_indexable`. Resolve templates/defaults and map required output into `<title>`, canonical, social and metadata tags; compare the original page head.
  - *Advanced Custom Fields.* Values live in postmeta under the field name, with a `_name` key reference beside each. For repeaters, relationships or files, write a reviewed mapping that selects only approved subfields and referenced records. The example stops on structured values.
  - *Elementor and other builders.* Pages may rely on metadata like `_elementor_data`. Use Elementor’s `get_builder_content` because the display wrapper can return empty for the current post. Stop on empty output. Compare actual pages, assets, styles, templates, conditions and controls.
  - *WooCommerce.* Check `product` posts, `_price`, `_sku`, `_stock_status`, `wc_product_meta_lookup`, `wc_orders*` or legacy `shop_order` posts, and customer accounts. Shop, cart, checkout and account snapshots may depend on JavaScript or be empty. Agree on tax, stock, checkout and payments as for Magento.
  - *Polylang and WPML:* one post per language, linked by the `post_translations` taxonomy (Polylang) or the `icl_translations` table (WPML). Export the language and the links (the script does this for Polylang) and build one page per language at its own path.
  - *Wordfence, Akismet, caching and backup plugins:* identify the protections and operating duties they supply. Spam prevention, authorization, abuse handling, recovery and freshness may still be required. Replace, retain or retire each capability explicitly; removing PHP does not remove those responsibilities.

## Drupal 8 and later

- **Layout:** Composer sites keep the web root in `web/` (or `docroot/`); the project root holds `composer.json`, `vendor/` and `config/`. The inventory script reports the web root. Run `drush` from the project root.
- **Content:** `node_field_data` (`nid`, `type`, `langcode`, `title`, `status`, `created`, `changed` as Unix seconds); bodies in `node__body` (`entity_id`, `body_value`, `body_summary`, `body_format`); other fields in `node__field_<name>` tables. Multilingual sites have one row per `langcode`.
- **Text formats and access.** Respect `body_format` filters. For each language check anonymous translation access and body access separately before reading processed content or summaries. Check every extra field, metadata and module rule.

  Save `drupal-export.php` beside the [helper](#scoped-export-helpers). Set private paths, approved `MIGRATION_PUBLIC_NODE_TRANSLATIONS` (e.g. `16:en,16:fr`) and optional `MIGRATION_USER_IDS`. Run `drush php:script /private/work/drupal-export.php` on the approved copy. Test both allowed and denied translations.

  ```php
  <?php
  require __DIR__ . '/export-support.php';
  $raw = getenv('MIGRATION_PUBLIC_NODE_TRANSLATIONS') ?: '';
  if (!preg_match('/^[1-9][0-9]*:[A-Za-z0-9_-]+(,[1-9][0-9]*:[A-Za-z0-9_-]+)*$/D', $raw)) {
    throw new RuntimeException('Specify approved node-id:langcode pairs.');
  }
  $approved = array_fill_keys(explode(',', $raw), true);
  $nodeIds = array_unique(array_map(fn($key) => (int) explode(':', $key, 2)[0], array_keys($approved)));
  $userIds = migration_ids('MIGRATION_USER_IDS', false); $dir = migration_export_dir(DRUPAL_ROOT);
  $content = function () use ($approved, $nodeIds) {
    $seen = []; $anonymous = new \Drupal\Core\Session\AnonymousUserSession();
    $switcher = \Drupal::service('account_switcher'); $switcher->switchTo($anonymous);
    try {
      $storage = \Drupal::entityTypeManager()->getStorage('node');
      $aliases = \Drupal::service('path_alias.manager');
      foreach ($storage->loadMultiple($nodeIds) as $node) {
        foreach ($node->getTranslationLanguages() as $langcode => $language) {
          $key = $node->id() . ':' . $langcode;
          if (!isset($approved[$key])) continue;
          $translation = $node->getTranslation($langcode);
          if (!in_array($translation->bundle(), ['page', 'article'], true) || !$translation->isPublished()
              || !$translation->access('view', $anonymous)) throw new RuntimeException("Translation $key is not public.");
          $url = $translation->toUrl('canonical', ['absolute' => true, 'language' => $language])->toString();
          $body = $translation->hasField('body') ? $translation->get('body') : null;
          if ($body !== null && !$body->access('view', $anonymous)) {
            throw new RuntimeException("Anonymous access denied to the body of translation $key.");
          }
          if ($body?->isEmpty()) $body = null;
          yield ['legacyId' => (int) $node->id(), 'sourceUuid' => $node->uuid(), 'language' => $langcode,
            'contentType' => $translation->bundle(), 'url' => $url, 'route' => migration_route($url),
            'alias' => $aliases->getAliasByPath('/node/' . $node->id(), $langcode),
            'title' => $translation->getTitle(), 'bodyHtml' => $body ? trim((string) $body->processed) : '',
            'summary' => $body ? $body->summary : null, 'published' => true,
            'updatedAt' => (int) $translation->getChangedTime(), 'publishedAt' => (int) $translation->getCreatedTime(),
            'authorLegacyId' => (int) $translation->getOwnerId()];
          $seen[$key] = true;
        }
      }
      if (array_diff_key($approved, $seen)) throw new RuntimeException('Some approved translations were not found.');
    } finally { $switcher->switchBack(); }
  };
  migration_jsonl($dir . '/content.jsonl', $content());
  $users = function () use ($userIds) {
    $storage = \Drupal::entityTypeManager()->getStorage('user');
    foreach ($userIds as $id) {
      $u = $storage->load($id);
      if (!$u) throw new RuntimeException("Missing approved user $id.");
      yield ['legacyId' => $id, 'sourceUuid' => $u->uuid(), 'email' => strtolower(trim((string) $u->getEmail())),
        'displayName' => $u->getDisplayName(), 'sourceRoles' => array_values($u->getRoles())];
    }
  };
  migration_jsonl($dir . '/users.jsonl', $users()); // Preserve source roles as data, not target authorization.
  ```

  Key translated records by node ID/UUID **and language**, or imports overwrite translations sharing a node ID. Preserve both aliases and language-aware canonical URLs; domain/prefix negotiation can make them differ. Adapt the converter, import schema and frontend to these rows, including custom fields where required. Anonymous rendering and entity access checks do not establish every module's output policy; test relevant contexts and exclude personalized output from public snapshots.

- **Modules and custom code:** list enabled modules with `drush pm:list --type=module --status=enabled --format=json`; inspect contributed and custom modules, themes, controllers, services, hooks and event subscribers. Per capability and its dependencies, choose a rebuild, replacement, retained integration or approved retirement.
- **Workflows.** Test allowed and denied journeys across users, routes, languages, Views filters and arguments. Cover forms, calculations, submission, permissions, revisions, translation, moderation and publishing with the owner.
- **Raw SQL.** Check Drush and client encoding. Where supported use `drush sql:query --extra="--default-character-set=utf8mb4 --batch --raw" "SELECT ..."`. Reconcile Unicode samples.
- **URLs.** Keep `path_alias` language, route and slash behavior. Redirect `/node/<nid>` per language. Keep distinct aliases.
- **Users.** Use `users_field_data` (`uid`, `name`, `mail`, never `pass`) and all `user__roles` (`entity_id`, `roles_target_id`). Review implicit roles, user 1, access modules, permissions and verified linking.
- **Files.** Copy only approved public `file_managed` entries (`public://` normally maps to `sites/default/files/`). Exclude private files, `config_<hash>/sync`, compiled PHP and generated CSS/JS.
- **Tools:** `drush php:script` for exports through Drupal, `drush sql:query` for raw SQL (with the flags above), `drush cron` for scheduled work.

## Joomla 4 to 6

Table and column names below were checked on Joomla 6.2.

- **Prefix.** Substitute `$dbprefix` from `configuration.php` for `#__`. Use `mysql --default-character-set=utf8mb4`. For double encoding such as `RÃ©sidents`, see `data-import.md`.
- **Content:** `#__content` (`id`, `title`, `alias`, `introtext`, `fulltext`, `state` where 1 is published, `catid`, `publish_up`, `modified`); categories in `#__categories` (`alias`, `path`).
- **URLs:** `$sef` and `$sef_rewrite` in `configuration.php`. SEF URLs come from `#__menu` (`path`, and `link` such as `index.php?option=com_content&view=article&id=5`) plus article aliases. With `$sef_rewrite` off (the default) every public URL starts with `/index.php/`: add exact `_redirects` rules from `/index.php/<path>` to the new path. Non-SEF URLs are query strings on `/index.php` (mapping page). Carry `#__redirect_links` (`old_url`, `new_url`, `header` status code) over as rules.
- **Users:** `#__users` (`name`, `username`, `email`; never `password`).
- **Files:** `images/` by default.

## Magento 2

Table and column names below were checked against Magento 2.4's schema definitions.

- **Products are EAV:** `catalog_product_entity` (`entity_id`, `sku`) with values spread over `catalog_product_entity_varchar`, `_int`, `_decimal`, `_text`, `_datetime`, keyed by `attribute_id` (names in `eav_attribute`) and `store_id`. Flatten per store view during export.
- **URLs:** `url_rewrite` (`request_path`, `target_path`, `redirect_type`, `entity_type`, `entity_id`, `store_id`) is the complete URL map: build pages at `request_path` and turn rows whose `redirect_type` is `301` or `302` into `_redirects` rules (`0` means a plain rewrite, a page to build).
- **Customers and orders:** `customer_entity` (never `password_hash`), `sales_order`, `sales_order_item`.
- **Commerce is the hard part:** checkout, payments, tax, stock reservations and card-data rules (PCI DSS) need a decision with the owner before any build. A common split is catalog and content on ICP with checkout through an external payment provider; record whichever is chosen in the feature map.
- **Files:** `pub/media/catalog/product/`.
- **Schedules:** `bin/magento cron:run`, with jobs declared in each module's `crontab.xml`.

## Laravel

Checked on Laravel 13.

- **Routes:** `routes/web.php`, `routes/api.php`; list them with `php artisan route:list --json`.
- **Schema:** `database/migrations/` is the most reliable description of the tables; models in `app/Models/`.
- **Views:** Blade templates in `resources/views/` become frontend components or pre-rendered pages.
- **Auth:** the `users` table holds bcrypt hashes (not imported); Sanctum or Passport tokens do not carry over.
- **Schedules and queues.** Run `php artisan schedule:list` in the app environment with required cache and database access. Check `app/Console/Kernel.php` through Laravel 10 and `routes/console.php` from 11. Map Redis or `jobs` queues to timers or calls.
- **Files:** `storage/app/public/` (served through the `public/storage` link).
- **Secrets:** `.env` names only.

## Symfony

Checked on Symfony 7.4.

- **Routes:** `php bin/console debug:router --format=json`; definitions in `config/routes*` and `#[Route]` attributes on controllers.
- **Schema.** Check `src/Entity/` and the Doctrine bundle’s `migrations_paths` (often `migrations/`). A fresh project may have no migration files yet.
- **Views:** Twig templates in `templates/`.
- **Background work:** Messenger handlers and the Scheduler component become timers or direct calls.

## CodeIgniter 4

Checked on CodeIgniter 4.7.

- **Routes:** `app/Config/Routes.php`; list them with `php spark routes`.
- **Schema:** `app/Database/Migrations/`; models in `app/Models/`; views in `app/Views/`; secrets in `.env` (the starter ships a template named `env`, without the dot; the site's real values are in `.env`).

## Plain PHP

- `.htaccess` (or the nginx `location` blocks) is the URL map; every rewrite rule is an old-URL test.
- Follow the `include`/`require` graph from each entry file: shared headers, database helpers and global state often hide there.
- SQL embedded in templates is common. Collect every query (`grep -rn -E "SELECT|INSERT|UPDATE|DELETE" --include=*.php`) and give each one a backend method or a reason to drop it.
