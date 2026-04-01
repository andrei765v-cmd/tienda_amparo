# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Shopify Horizon theme** (v3.3.1, by Shopify) customized for "Tienda Amparo," a store selling Mawwal Arabia products. It is a standard Shopify Online Store 2.0 theme — there is no build step, bundler, or package manager.

## Development

There are no build, lint, or test commands. The theme is developed by editing Liquid, JSON, CSS, and JS files directly.

- **Local development**: Use [Shopify CLI](https://shopify.dev/docs/themes/tools/cli) — `shopify theme dev` to serve a local preview, `shopify theme push` to deploy.
- **Theme Check**: Run `shopify theme check` for linting Liquid files against Shopify best practices.

## Architecture

### Shopify Theme Structure (Online Store 2.0)

- **`layout/`** — Base HTML wrappers. `theme.liquid` is the main layout; `password.liquid` is for the store password page.
- **`templates/`** — JSON templates that define which sections appear on each page type (product, collection, cart, etc.). `gift_card.liquid` is the only Liquid template.
- **`sections/`** — 41 Liquid section files. Each section is a self-contained UI module with its own schema (settings). Section groups (`header-group.json`, `footer-group.json`) define persistent header/footer across pages.
- **`blocks/`** — 94 reusable block files (Liquid partials used inside sections via `{% content_for_block %}`).
- **`snippets/`** — 94 Liquid partials rendered via `{% render 'snippet-name' %}`. Naming convention: files prefixed with `_` (e.g., `_card.liquid`) are internal/private snippets.
- **`assets/`** — 76 JS files (vanilla JS, no framework, ES2020 target), 3 CSS files (`base.css`, `overflow-list.css`, `template-giftcard.css`), and SVG icons. JS uses `@theme/*` path alias (see `jsconfig.json`).
- **`config/`** — `settings_schema.json` defines theme-level settings; `settings_data.json` holds current values.
- **`locales/`** — 51 locale JSON files (translations + schema translations). Default locale is `en.default.json`.

### Key Patterns

- **CSS**: Most styling is done via CSS custom properties defined in snippets (`theme-styles-variables`, `color-schemes`) and applied in `base.css`. Sections use inline `<style>` tags for section-specific styles.
- **JavaScript**: All JS is vanilla Web Components / custom elements (no build, no imports between files). Global objects `Shopify` and `Theme` (typed in `global.d.ts`) provide routes, translations, and utilities. Type checking is enabled via `jsconfig.json` with strict settings.
- **Translations**: Use `{{ 'key' | t }}` in Liquid or `Theme.translations` in JS. Schema translations use `t:` prefix in section/block schemas.
- **Color Schemes**: Defined in theme settings and rendered as CSS custom properties. Referenced by `color_scheme` settings in sections/blocks.
