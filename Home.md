# FiveTwoFive CW Wiki

FiveTwoFive CW is a custom WordPress codebase for Jabal Torres' portfolio site. It is built around a classic parent theme, an active child theme, Advanced Custom Fields Pro, and several small site-specific plugins for custom content types.

This wiki documents the current codebase structure and the main extension points maintainers are likely to touch.

## Local Repositories

- WordPress site: `/Users/jbltrrs/Local Sites/jabaltorres/app/public`
- Wiki clone: `/Users/jbltrrs/Sites/fivetwofive-cw.wiki`
- GitHub repo: `https://github.com/jaballer/fivetwofive-cw`
- Wiki repo: `https://github.com/jaballer/fivetwofive-cw.wiki.git`

## Architecture

The application is a WordPress install with custom code under `wp-content`.

- Parent theme: `wp-content/themes/fivetwofive-theme`
- Active child theme: `wp-content/themes/fivetwofive-theme-child`
- Site-specific plugins: `wp-content/plugins/fivetwofive-*`
- ACF field definitions: `wp-content/themes/fivetwofive-theme/acf-json`

The parent theme provides the core templates, module system, Customizer options, icons, REST helpers, and compiled assets. The child theme layers portfolio-specific styles and JavaScript on top, including GSAP and ScrollTrigger.

## Requirements

- WordPress
- Advanced Custom Fields Pro
- Node.js and npm for theme asset builds
- Gulp through the theme npm scripts

The parent theme checks for ACF Pro and shows an admin notice if it is missing. ACF JSON is saved to and loaded from the parent theme's `acf-json` directory.

## Themes

### Parent Theme

Path: `wp-content/themes/fivetwofive-theme`

Current theme constant: `FIVETWOFIVE_THEME_VERSION` is `0.9.2`.

The parent theme includes:

- WordPress theme setup, menus, title support, thumbnails, custom logo, HTML5 support, and widget support.
- Global layout helpers for contained/full-width pages and sidebar display.
- Customizer controls for colors and typography.
- A modular page template powered by ACF flexible content.
- Module templates under `template-parts/modules`.
- SVG icon helpers and the `[fivetwofive_icon]` shortcode.
- Share buttons through `[fivetwofive_share_buttons]`.
- REST API field helpers, including `ftf_formatted_date`.
- Main Sass and JavaScript build pipeline.

### Child Theme

Path: `wp-content/themes/fivetwofive-theme-child`

The child theme enqueues:

- Parent-dependent child `style.css`.
- Compiled child Sass from `assets/dist/css/style.css`.
- GSAP `3.12.7`.
- GSAP ScrollTrigger `3.12.7`.
- Child `assets/dist/js/main.js`, compiled from source scripts including animations and copy-code behavior.

The child theme also overrides the parent `module-content-and-media.php` template.

## Module System

The Modules Template is defined at:

`wp-content/themes/fivetwofive-theme/page-templates/template-module.php`

It is available for:

- Pages
- Landing pages: `fivetwofive-lp`
- Work items: `ftf_work`

The template loops through the ACF flexible content field named `modules`, converts each layout name from `module-{name}` to `{name}`, and loads:

`template-parts/modules/module-{name}.php`

See [[Modules]] for the current module list and implementation notes.

## Custom Post Types And Plugins

The codebase uses small plugins to register content types instead of putting all registrations in the theme.

- `fivetwofive-work-post-type`: Work items and work categories.
- `fivetwofive-resource-post-type`: Resources, creatives, resource categories, and resource tags.
- `fivetwofive-events-post-type`: Events.
- `fivetwofive-lp-post-type`: Landing pages.
- `fivetwofive-music-post-type`: Music, genres, and music types.
- `fivetwofive-daily-quotes`: Daily quotes and `[daily_quote]`.
- `fivetwofive-cta`: Configurable CTA shortcode.
- `fivetwofive-template-column-display`: Admin helper showing page templates in the Pages list.

See [[Custom Post Types and Plugins]] for details.

## ACF Field Groups

ACF field groups are tracked in `wp-content/themes/fivetwofive-theme/acf-json`.

Current groups include:

- Modules Template
- Event Fields
- Resource fields
- Landing Page Hero
- Creative fields
- Music Fields
- Quote Fields
- Company Options

The Company Options field group is tied to an ACF options page called `company-options`.

## Assets

Parent theme scripts and styles are registered in:

`wp-content/themes/fivetwofive-theme/inc/public/assets.php`

The parent theme conditionally loads:

- Main theme CSS and Google Fonts.
- Font Awesome.
- Navigation JavaScript.
- Archive view toggle JavaScript on home/archive pages.
- Single post, single event, single resource, and single music assets.
- Module template CSS/JS and module dependencies on module pages and event singles.
- Fancybox for gallery/video modal modules.
- Swiper for testimonial carousel.
- ScrollReveal for module animations.
- Resource and work module scripts.

The child theme adds GSAP/ScrollTrigger and its compiled child CSS/JS.

See [[Development Workflow]] for build commands.

## Extension Points

Common hooks and filters:

- `fivetwofive_theme_default_theme_mods`: override default Customizer values.
- `fivetwofive_theme_enable_sidebar`: enable or disable the sidebar for a request.
- `fivetwofive_theme_is_contained`: switch a request between contained and full-width layout.
- `fivetwofive_theme_svg_icons_ui`: add or replace UI SVG icons.
- `fivetwofive_theme_svg_icons_social`: add or replace social SVG icons.
- `fivetwofive_rest_api_formatted_date`: add post types to the `ftf_formatted_date` REST field.
- `fivetwofive_theme_after_post_meta`: append post meta for custom post cards/templates.

Useful shortcodes:

- `[fivetwofive_icon group="ui" icon="close" size="30"]`
- `[fivetwofive_share_buttons]`
- `[daily_quote]`
- `[fivetwofive_cta]`

## Related Pages

- [[Modules]]
- [[Gallery module]]
- [[Module Animation]]
- [[Custom Post Types and Plugins]]
- [[Development Workflow]]
