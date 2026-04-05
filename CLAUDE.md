# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Riley Quick Bids is a field estimating web app for iPad/mobile use. It is a **single self-contained HTML file** (`index.html`) with all CSS and JavaScript inline — no build tools, no dependencies, no backend.

## Development

- **No build process** — open `index.html` directly in a browser or serve via any HTTP server
- **No package.json or dependencies** — everything is vanilla HTML/CSS/JS
- **No test suite** — test manually in browser, especially on iPad/mobile viewports

## Architecture

The entire app lives in `index.html` (~430 lines):

- **CSS** (`<style>` block): CSS custom properties for theming (`--blue`, `--dark`, etc.), responsive grid layout with 520px mobile breakpoint, and `@media print` styles for clean PDF output
- **HTML** (body): Job info form, dynamic line-items table, totals section, notes/terms, and action buttons
- **JavaScript** (`<script>` block): DOM-driven state with these key functions:
  - `addLine(desc, qty, price)` — adds a line item row with auto-generated IDs
  - `removeLine(id)` — removes a line item and recalculates
  - `recalc()` — recomputes subtotal, tax, and total from all line items
  - `fmt(n)` — formats numbers as currency (2 decimal places)
  - `esc(s)` — HTML-escapes strings to prevent XSS
  - `confirmNew()` — resets the form with user confirmation

## Key Design Decisions

- **No persistence** — form data exists only in the DOM during the session
- **Print-to-PDF workflow** — `@media print` hides UI controls for clean output; users print from browser
- **Mobile-first responsive** — CSS Grid switches from 5-column to stacked layout at 520px
- **Zero external dependencies** — designed to work offline on any device
