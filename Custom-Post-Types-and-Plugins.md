# Custom Post Types And Plugins

The site keeps site-specific behavior in small plugins under `wp-content/plugins`, rather than baking it all into the theme. They fall into three groups: content-type registrations, feature plugins, and admin helpers.

## Content-type plugins

These register custom post types and taxonomies.

### Work

Plugin:

`wp-content/plugins/fivetwofive-work-post-type/fivetwofive-work.php`

Registers:

- Post type: `ftf_work`
- Rewrite slug: `work`
- Taxonomy: `ftf_work_category`
- Taxonomy rewrite slug: `work-category`
- Image size: `fivetwofive-work-thumbnail` at `600x450` cropped

Supports:

- title
- editor
- author
- thumbnail
- excerpt

Notes:

- Public and available in REST.
- Archive is configured as full width through the `fivetwofive_theme_enable_sidebar` filter.
- Enqueues block editor variations from `blocks/variations.js`.
- Enqueues work archive card styles from `css/style-work-archive-cards.css`.

### Resources And Creatives

Plugin:

`wp-content/plugins/fivetwofive-resource-post-type/fivetwofive-resource-cpt.php`

Registers:

- Post type: `ftf_resource`
- Resource REST base: `ftf-resources`
- Resource rewrite slug: `resources`
- Taxonomy: `ftf_resource_category`
- Taxonomy REST base: `ftf-resource-categories`
- Taxonomy rewrite slug: `resource-categories`
- Taxonomy: `ftf_resource_tag`
- Taxonomy REST base: `ftf-resource-tags`
- Taxonomy rewrite slug: `resource-tags`
- Post type: `ftf_creative`
- Creative REST base: `ftf-creatives`
- Creative rewrite slug: `creatives`
- Image size: `ftf-resource-thumb` at `415x245` cropped

Resource supports:

- title
- editor
- thumbnail
- excerpt

Creative supports:

- title
- thumbnail

Notes:

- `ftf_resource` is public and available in REST.
- `ftf_creative` is not public, but is shown in the admin UI and REST.
- Resource singles are made full width through `fivetwofive_theme_is_contained`.
- Resource REST responses get `ftf_resource_categories` and `ftf_resource_tags`.
- Resources are added to the theme's `ftf_formatted_date` REST helper.

### Events

Plugin:

`wp-content/plugins/fivetwofive-events-post-type/fivetwofive-events-cpt.php`

Registers:

- Post type: `ftf_event`
- Rewrite slug: `events`

Supports:

- title
- author
- thumbnail
- excerpt

Notes:

- Public and available in REST.
- Event archive sidebar is disabled.
- Event singles are made full width.
- Event post meta is appended through `fivetwofive_theme_after_post_meta`.
- Event ACF fields include type, start date, end date, and start time.

### Landing Pages

Plugin:

`wp-content/plugins/fivetwofive-lp-post-type/fivetwofive-lp-cpt.php`

Registers:

- Post type: `fivetwofive-lp`

Notes:

- Used by the Modules Template.
- `show_in_rest` is false.
- The classic editor is removed for landing page posts.
- ACF includes a Landing Page Hero field group.

### Music

Plugin:

`wp-content/plugins/fivetwofive-music-post-type/fivetwofive-music-post-type.php`

Registers:

- Post type: `music`
- Taxonomy: `music_genre`
- Taxonomy: `music_type`

Notes:

- Single music pages are made full width through `fivetwofive_theme_is_contained`.
- The parent theme has `single-music.php`, `archive-music.php`, and `assets/dist/css/single-music.css`.
- ACF includes a Music Fields group.

## Feature plugins

These add front-end features or shortcodes.

### Daily Quotes

Plugin:

`wp-content/plugins/fivetwofive-daily-quotes/fivetwofive-daily-quotes.php`

Registers:

- Post type: `daily_quote`
- Shortcode: `[daily_quote]`

Notes:

- Used for publishing and displaying daily quote content.
- ACF includes a Quote Fields group.

### CTA

Plugin:

`wp-content/plugins/fivetwofive-cta/fivetwofive-cta.php`

Provides:

- Admin settings page.
- Frontend styles.
- Shortcode: `[fivetwofive_cta]`

The plugin description is: "Add customizable call-to-action blocks with advanced styling options and analytics tracking."

### Contact Form

Plugin:

`wp-content/plugins/fivetwofive-contact-form/fivetwofive-contact-form.php`

Provides:

- Shortcode: `[fivetwofive_contact_form]`
- Post type: `ftf_submission` (private submissions inbox)
- REST route: `POST fivetwofive-contact-form/v1/submit`, plus an `admin-post.php` no-JS fallback
- Admin menu: "Contact Form"

Notes:

- Lightweight and dependency-light; autoloads `src/` classes through Composer (PSR-4).
- Stores every submission as a post before emailing, so a lead survives mail failure.
- Email notification via `wp_mail()`; recipient filterable through `fivetwofive_contact_form_recipient`.
- Spam defense: honeypot (silent drop) plus a signed time-trap (retryable).
- `ftf_submission` is private and gated to `manage_options`; created programmatically only.

See [[Contact Form]] for details.

## Admin helpers

### Template Column Display

Plugin:

`wp-content/plugins/fivetwofive-template-column-display/fivetwofive-template-column-display.php`

Provides:

- A sortable admin column in the Pages screen showing which template each page uses.

## See also

REST API fields such as `ftf_formatted_date` are registered in the **theme**, not a plugin (`wp-content/themes/fivetwofive-theme/inc/public/rest-api.php`); plugins opt a post type in via the `fivetwofive_rest_api_formatted_date` filter. See [[Home]] for theme-level extension points.
