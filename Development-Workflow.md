# Development Workflow

This page covers the local development workflow for the FiveTwoFive CW codebase.

## Main Paths

Paths below are relative to the WordPress root. The root itself is your local install's `app/public` (e.g. a Local by Flywheel site) and differs per machine — look yours up locally.

- Parent theme: `wp-content/themes/fivetwofive-theme`
- Child theme: `wp-content/themes/fivetwofive-theme-child`
- Plugins: `wp-content/plugins/fivetwofive-*`
- ACF JSON: `wp-content/themes/fivetwofive-theme/acf-json`
- Wiki: a separate clone of the `fivetwofive-cw.wiki.git` repository

## Parent Theme Commands

From:

`wp-content/themes/fivetwofive-theme`

Install dependencies:

```bash
npm install
```

Run the default Gulp watcher:

```bash
npm start
```

Build assets:

```bash
npm run build
```

Run the explicit watch task:

```bash
npm run watch
```

Available npm scripts:

- `start`: `gulp`
- `build`: `gulp build`
- `watch`: `gulp watch`
- `test`: placeholder script that exits with an error

The parent build compiles Sass, runs PostCSS with Autoprefixer and cssnano, lints/transpiles/minifies JavaScript, optimizes source images, and writes assets to `assets/dist`.

BrowserSync proxy configuration is read from:

`wp-content/themes/fivetwofive-theme/gulpfile-config.js`

There is a sample file:

`wp-content/themes/fivetwofive-theme/gulpfile-config-sample.js`

## Child Theme Commands

From:

`wp-content/themes/fivetwofive-theme-child`

Install dependencies:

```bash
npm install
```

Run the default Gulp watcher:

```bash
npm start
```

Build assets:

```bash
npm run build
```

Run the explicit watch task:

```bash
npm run watch
```

Available npm scripts:

- `start`: `gulp`
- `build`: `gulp build`
- `watch`: `gulp watch`

The child build compiles Sass, concatenates/minifies child JavaScript into `assets/dist/js/main.js`, copies GSAP vendor files, and writes child CSS to `assets/dist/css/style.css`.

BrowserSync uses `PROXY_URL` from `.env`, with a fallback of `localhost`.

## Asset Sources

Parent theme:

- Sass: `assets/src/sass/**/*.scss`
- JavaScript: `assets/src/js/**/*.js`
- Images: `assets/src/images/*`
- Compiled CSS: `assets/dist/css`
- Compiled JavaScript: `assets/dist/js`

Child theme:

- Sass: `assets/src/sass/**/*.scss`
- JavaScript: `assets/src/js/**/*.js`
- Vendor source files: `node_modules/gsap/dist/gsap.min.js` and `node_modules/gsap/dist/ScrollTrigger.min.js`
- Compiled CSS: `assets/dist/css`
- Compiled JavaScript: `assets/dist/js`
- Copied vendor files: `assets/dist/js/vendor`

## ACF JSON Workflow

ACF Pro is required. The parent theme forces ACF JSON to save and load from:

`wp-content/themes/fivetwofive-theme/acf-json`

When ACF field groups change in the WordPress admin, check that the matching JSON files are updated and commit them with the code changes.

## Documentation Workflow

The wiki is a separate Git repository, cloned from `fivetwofive-cw.wiki.git`.

Useful commands (run from your wiki clone):

```bash
git status --short --branch
git diff
git add .
git commit -m "Update wiki documentation"
git push origin master
```

GitHub wiki page names are derived from Markdown filenames. Use hyphenated filenames for new pages and standard wiki links such as `[[Modules]]`.

## Smoke Checks

Before pushing code changes, run the relevant build:

```bash
# from the WordPress root
cd wp-content/themes/fivetwofive-theme
npm run build
```

```bash
# from the WordPress root
cd wp-content/themes/fivetwofive-theme-child
npm run build
```

For documentation-only wiki edits, review the Markdown diff and verify internal links point at existing wiki pages.
