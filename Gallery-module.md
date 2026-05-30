# Gallery Module

The gallery module is rendered by:

`wp-content/themes/fivetwofive-theme/template-parts/modules/module-gallery.php`

It is available through the ACF Modules Template flexible content field.

## Fields Used By The Template

The template reads these ACF sub fields:

- `title`
- `subtitle`
- `description`
- `images`
- `background_toggle`
- `background_color`
- `background_image`
- `text_color`
- `text_alignment`
- `column_count`
- `module_id`
- `module_classes`
- animation fields documented in [[Module Animation]]

## Lightbox

The gallery uses Fancybox for the image lightbox.

When the module renders, it enqueues:

- `fivetwofive-theme-fancybox` script
- `fivetwofive-theme-fancybox` stylesheet

The Fancybox files live in:

`wp-content/themes/fivetwofive-theme/assets/dist/js/plugins/fancybox`

Captions come from the image caption stored in the WordPress media library.

## Markup And Styling

The gallery section gets:

- `ftf-module`
- `ftf-module-gallery`
- Any custom classes from `module_classes`

The module supports background color or background image styles, text color, text alignment, and configurable column count.

## Related Files

- Template: `template-parts/modules/module-gallery.php`
- Sass source: `assets/src/sass/modules/_module-gallery.scss`
- Compiled module stylesheet: `assets/dist/css/template-modules.css`
- Shared module JavaScript: `assets/dist/js/template-modules.min.js`
