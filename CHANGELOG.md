# Changelog

## 1.0.7 - 2026-12-10

### Changed

- The default translucent layer background follows the active Bootstrap color mode and retains the backdrop blur and shadow.
- The redesigned demo shows three automatically sized layers in the login, registration, and privacy policy flow. It also includes a separate custom-width example.

### Fixed

- Stacked layers use the same width calculation when opening, closing, resizing, and toggling full width. On desktop, each automatic width is based on the rendered width of the layer beneath it and the configured spacing.
- Explicit desktop widths accept both pixels and CSS lengths throughout the opening animation. Layers fill the viewport below the configured breakpoint.
- An open layer can be resized after its trigger element has been removed.
