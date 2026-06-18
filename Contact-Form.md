# Contact Form

`fivetwofive-contact-form` is a lightweight, dependency-light contact form plugin. It renders a form via shortcode, stores every submission as a private post, and emails a notification through `wp_mail()` with a swappable transport.

Plugin:

`wp-content/plugins/fivetwofive-contact-form/fivetwofive-contact-form.php`

- Version: `1.0.0` (constant `FTF_CONTACT_FORM_VERSION`)
- Requires at least: WordPress 5.2, PHP 7.4
- Text domain: `fivetwofive-contact-form`

Unlike the small content-type plugins, this plugin autoloads its classes from `src/` through Composer (PSR-4). If the autoloader is missing it degrades to an admin notice instead of a fatal error.

## Provides

- Shortcode: `[fivetwofive_contact_form]`
- Post type: `ftf_submission` (private; the stored record of every submission)
- REST route: `POST fivetwofive-contact-form/v1/submit` (AJAX path)
- admin-post action: `ftf_contact_form` (registered for both logged-in and `nopriv` requests; the no-JS fallback)
- Admin menu: "Contact Form" (submissions inbox)

## Shortcode

`[fivetwofive_contact_form]`

Attributes:

- `title` — optional heading rendered above the form.
- `subject` — optional default subject for the message.

Example:

`[fivetwofive_contact_form title="Get in touch" subject="Website inquiry"]`

Notes:

- The shortcode enqueues its stylesheet and script only on pages where it appears.
- Assets: `resources/assets/frontend/styles/fivetwofive-contact-form.css` and `resources/assets/frontend/scripts/fivetwofive-contact-form.js`.

### Placement in modules

Because the form is a shortcode, it can be dropped into any content area. Note that only the multi-column and code modules expand shortcodes; other modules run `wp_kses()` on their field without `do_shortcode()`. The theme's `fivetwofive_kses_extended_ruleset()` must allow `<form>` and `<input>` for the form to survive kses in those modules.

## How a submission flows

Both entry points — the REST/AJAX route and the no-JS `admin-post.php` fallback — feed the same pipeline in `src/Form/Handler.php`, so they cannot diverge on validation or security:

1. Verify the form nonce (CSRF).
2. Apply the spam gates (see below).
3. Sanitize and validate name, email, subject, and message.
4. Store the submission as an `ftf_submission` post — the source of truth, saved before mail is attempted.
5. Send the admin notification, then record the delivery outcome on the stored submission.

The shared field names, nonce action, and time-trap token live in `src/Form/Form.php` so the rendered form and the handler always agree.

## Spam protection

- **Honeypot** — a hidden field a real visitor never fills. When filled, the submission is silently dropped with a fake success, so bots get no signal to adapt.
- **Signed time-trap** — a signed render timestamp; a submission faster than a few seconds (or with a missing/tampered token) is rejected with a retryable error rather than silently discarded, so a genuine sender is never lost.
- The stored submission ID is never returned to the client, so a bot cannot distinguish a real save from a silent drop.

## Stored submissions (admin)

Submissions appear under the "Contact Form" menu as `ftf_submission` posts.

- Private post type: `public => false`, `show_ui => true`; never front-end queryable.
- All capabilities are gated to `manage_options` (administrators only), since submissions hold visitor PII. Submissions are created programmatically; there is no manual "Add New".
- List columns: Email, Subject, Notification (sent/failed). Unread rows are emphasized.
- A read-only details meta box shows name, email, subject, source page, and message; opening a submission marks it read.
- Meta keys: `_ftf_name`, `_ftf_email`, `_ftf_subject`, `_ftf_source`, `_ftf_status`, `_ftf_read`.

## Email notification

`src/Mailer/Mailer.php` builds and sends the notification with `wp_mail()`.

- Recipient: the site admin email by default, filterable via `fivetwofive_contact_form_recipient`.
- `Reply-To` is set to the visitor so replying from the inbox reaches them directly; the `From` header is left to the mail transport (a verified domain).
- Transport-agnostic: it only calls `wp_mail()`. Whether that goes out via PHP mail, Postmark, SMTP, etc. is a site-level configuration choice.

## Hooks and filters

- `fivetwofive_contact_form_recipient` — filter the notification recipient address.

## Roadmap and follow-ups

Phase 1 (form, storage, notification) is complete and merged. Further work is tracked in the issue tracker:

- Feature roadmap — [#57](https://github.com/jaballer/fivetwofive-cw/issues/57): Postmark transport, an admin settings page, auto-reply, a dedicated theme module, and CSV export.
- Hardening epic — [#102](https://github.com/jaballer/fivetwofive-cw/issues/102): load the text domain for i18n ([#98](https://github.com/jaballer/fivetwofive-cw/issues/98)), cache-safe nonce handling under full-page caching ([#99](https://github.com/jaballer/fivetwofive-cw/issues/99)), optional per-IP rate limiting ([#100](https://github.com/jaballer/fivetwofive-cw/issues/100)), and enqueuing the stylesheet in `<head>` to avoid FOUC ([#101](https://github.com/jaballer/fivetwofive-cw/issues/101)).

## Related Pages

- [[Custom Post Types and Plugins]]
- [[Modules]]
- [[Development Workflow]]
