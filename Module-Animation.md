# Module Animation

Module animation is powered by ScrollReveal in the parent theme.

## Where It Loads

ScrollReveal is registered and enqueued in:

`wp-content/themes/fivetwofive-theme/inc/public/assets.php`

It loads on:

- Pages using `page-templates/template-module.php`
- Single `ftf_event` pages

The shared module script is:

`wp-content/themes/fivetwofive-theme/assets/dist/js/template-modules.min.js`

## How Modules Store Animation Settings

Most module templates read the same ACF animation sub fields:

- `animation_desktop`
- `animation_mobile`
- `animation_reset`
- `animation_delay`
- `animation_distance`
- `animation_duration`
- `animation_opacity`
- `animation_origin`
- `animation_scale`

Those values are assembled into a PHP array, encoded with `wp_json_encode()`, escaped, and written to the module section as a `data-animation` attribute.

Example pattern:

```php
data-animation="<?php echo esc_attr( wp_json_encode( $module_animation_options ) ); ?>"
```

The frontend module script reads each module's `data-animation` value and initializes ScrollReveal with the configured options.

## Animation Options

Desktop:

Enables or disables reveal animation on desktop browsers.

Mobile:

Enables or disables reveal animation on mobile browsers.

Reset:

Controls whether elements reset when they leave the viewport. When enabled, elements reveal again each time they enter the viewport.

Delay:

Time before the reveal animation begins. ScrollReveal does not apply delay to reset-triggered reveals.

Distance:

How far elements move while being revealed.

Duration:

How long the reveal animation takes.

Opacity:

The starting opacity before the element is revealed. Final opacity comes from the element's computed CSS.

Origin:

The direction the element reveals from.

Scale:

The starting scale before the element is revealed.

## Child Theme Animation

The active child theme also loads GSAP and ScrollTrigger:

`wp-content/themes/fivetwofive-theme-child/functions.php`

Child animation sources:

- `assets/src/js/animations.js`
- `assets/dist/js/main.js`
- `assets/dist/js/vendor/gsap.min.js`
- `assets/dist/js/vendor/ScrollTrigger.min.js`

Use ScrollReveal-backed module animation for the existing module animation fields. Use child-theme GSAP/ScrollTrigger when a portfolio-specific interaction needs custom behavior beyond the shared module settings.
