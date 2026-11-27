# Changelog

## 4.3.1
- Fixed "cannot access local variable 't'" on Image Processing, Digitization, Mathematical and Statistical pages (local variables shadowed the translation function)
- Analysis pages tolerate deleted/split/added series; analysis is refreshed after edits
- Every page and every button exercised in fa/en/zh, light/dark, menu open/collapsed (`tests/test_dashboard_pages.py`)

## 4.3.0
- Persian: menu, buttons, toggles, selects, alerts and columns fully right-aligned (RTL)
- Dark mode: info/warning/error/success boxes, tables, progress text readable

## 4.2.0
- Dashboard shell rewritten: custom dark-navy navigation panel (collapsible ☰), gradient hero, workflow chips, KPI cards — matches the v1.2 reference design
- Navigation sits on the right in Persian and on the left in English/Chinese
- Native Streamlit header/sidebar hidden; icon-font bug ("keyboard_double…" text) fixed

## 4.1.0
- Ecme-style admin layout: clean white/dark sidebar with icon menu and soft active state
- Sidebar and whole layout switch side with language (RTL fa → right, LTR en/zh → left)
- Robust translation lookup (invisible characters ignored); every menu item translated
- Readable dark mode for all widgets; charts blend with theme

## 4.0.0 — final
- Trilingual UI (fa/en/zh) with automatic RTL/LTR
- New professional design, logo, fixed dark mode
- Author GitHub/LinkedIn links
- Chinese report section

## 1.2.0
- Five axis-number reading methods; multiple analysis methods

## 1.1.0
- Built-in OCR, per-series analysis, Excel chart fix

## 1.0.0
- Initial release
