# Localization and internationalization

English is the source locale for product structure and canonical content. The architecture supports multiple active locales without changing product functionality or page structure.

## Rules
1. Locale activation/deactivation is an operational setting; deployments must not delete existing locale data.
2. All active locales expose the same routes, product capabilities, checkout steps, account features, and page structure.
3. Translation changes text only. Locale-specific presentation may change direction, date, number, and currency formatting where appropriate.
4. Product translations live in a normalized product_translations table keyed by product and locale.
5. Static strings use Laravel translation resources or one consistent typed frontend translation layer.
6. Missing translations fall back to English; they never hide a product or feature.
7. Use locale-aware slugs with uniqueness constraints per locale.
8. Set language and direction attributes on the document root. Design RTL intentionally; do not mirror every icon.
9. Persist locale preference on authenticated user profile and in a secure guest cookie.
10. Automatic locale detection is advisory; explicit user choice always wins.

Start with English and Persian if these remain the selected launch languages. Keep a data-driven locale registry so more languages can be added without schema changes. The final launch language list remains a product decision.
