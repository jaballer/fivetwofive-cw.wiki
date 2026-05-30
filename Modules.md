# Modules

The module system is the primary page-building layer in the parent theme. It is powered by an ACF flexible content field named `modules` and rendered by the Modules Template.

## Template

Path:

`wp-content/themes/fivetwofive-theme/page-templates/template-module.php`

Template metadata:

```php
Template Name: Modules Template
Template Post Type: page, fivetwofive-lp, ftf_work
```

Rendering flow:

1. Loop through the current post.
2. Loop through `have_rows( 'modules' )`.
3. Read the flexible content layout with `get_row_layout()`.
4. Strip the `module-` prefix.
5. Load `template-parts/modules/module-{layout}.php`.

## Current Modules

The parent theme currently includes these module templates:

- Accordion: `module-accordion.php`
- Announcement: `module-announcement.php`
- Code: `module-code.php`
- Content and Media: `module-content-and-media.php`
- CTA: `module-cta.php`
- Events: `module-events.php`
- Gallery: `module-gallery.php`
- Hero: `module-hero.php`
- Multi-column: `module-multi-column.php`
- Resources: `module-resources.php`
- Testimonials Carousel: `module-testimonials-carousel.php`
- Works: `module-works.php`

The child theme overrides Content and Media at:

`wp-content/themes/fivetwofive-theme-child/template-parts/modules/module-content-and-media.php`

## Common Module Fields

Most modules support some shared ACF sub fields:

- `title`
- `subtitle`
- `description` or `content`
- `button`
- `background_toggle`
- `background_color`
- `background_image`
- `text_color`
- `text_alignment`
- `module_id`
- `module_classes`
- animation fields documented in [[Module Animation]]

`module_classes` is entered as comma-separated text and converted to space-separated classes in the templates.

`module_id` is optional. If it is empty, most modules generate a unique ID with `uniqid()`.

## Module Assets

The parent theme registers shared module assets in:

`wp-content/themes/fivetwofive-theme/inc/public/assets.php`

Module assets are loaded only for the Modules Template and event singles:

- Template module stylesheet: `assets/dist/css/template-modules.css`
- Template module JavaScript: `assets/dist/js/template-modules.min.js`
- ScrollReveal: `assets/dist/js/plugins/scrollreveal/scrollreveal.min.js`
- Fancybox CSS/JS for gallery, hero video, and content/media modals.
- Swiper CSS/JS for testimonials carousel.
- Module scripts for announcement, accordion, resources, works, and testimonials carousel.

## Module Notes

### Accordion

Uses `panels` repeater data and enqueues `fivetwofive-theme-module-accordion`, which depends on jQuery UI Accordion.

### Announcement

Supports sticky behavior, background styles, border color, title, content, and button fields. Enqueues `fivetwofive-theme-module-announcement`.

### Code

Renders the `code` sub field through `do_shortcode()` and `wp_kses()` using the extended FiveTwoFive KSES ruleset. The extended ruleset allows selected SVG, iframe, source, style, script, link, and time tags.

### Content And Media

Supports eyebrow, heading tag, subtitle, description, button, vertical alignment, image/video media, optional video placeholder, media alignment, and modal behavior. Fancybox is loaded when this module is used.

The active child theme has its own override for this module.

### CTA

Supports optional logo display, background image/color, title, subtitle, content, button, and text color.

### Events

Supports static or dynamic event selection and can display events in module layouts. Dynamic event queries use `ftf_event` and event date fields such as `ftf_event_start_date` and `ftf_event_end_date`.

### Gallery

Uses Fancybox for image lightboxes. See [[Gallery module]].

### Hero

Supports title, subtitle, content, button, background image/color, video, video thumbnail, video caption, and button color controls. Fancybox is loaded when the video field is present.

### Multi-column

Supports section-level title/subtitle/description/button fields and a repeated `columns` field. Column fields include image, image dimension, title, heading tag, text, button, width, and custom column classes.

### Resources

Displays `ftf_resource` posts. It supports explicit resources, category filtering through `ftf_resource_category`, and item-per-page settings. The module script receives the REST base URL for `wp/v2/ftf-resources`.

### Testimonials Carousel

Uses Swiper. Testimonial items include author, author job, author avatar, and message.

### Works

Displays `ftf_work` posts. It supports selected works, display mode, search/filter controls, and filtering by `ftf_work_category`.
