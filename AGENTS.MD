# Repository Agent Guidelines

## Project Overview

This repository contains a static portfolio website for Sundas Ayaz. The site is delivered as a single HTML file with embedded CSS and JavaScript plus local media assets.

## Repository Structure

- `index.html` - Main page, styles, markup, and client-side behavior
- `assets/` - Images, videos, poster images, and other local media

## Development

- Make changes directly in `index.html` unless a feature clearly requires separate files.
- Use relative paths for local assets.
- Preserve responsive behavior across desktop, tablet, and mobile layouts.
- Preserve the existing light and dark theme variables and the current visual style.
- Keep JavaScript browser-compatible and avoid adding dependencies unless necessary.

## Editing Guidelines

- Prefer small, focused changes that preserve existing behavior.
- Reuse existing classes, variables, and section patterns before introducing new ones.
- Use semantic HTML and accessible labels for controls and forms.
- Ensure new interactive elements support keyboard navigation and visible focus states.
- Provide meaningful alt text for content images and keep decorative images out of assistive technology where appropriate.
- Do not commit secrets or environment-specific configuration.
- Keep asset names and paths clear and consistent.

## Validation

There is no build system or test suite configured.

Before completing changes:

1. Review the rendered layout at desktop and mobile widths.
2. Verify links, buttons, dialogs, filters, navigation, and theme switching.
3. Confirm local image and video paths load correctly.
4. Check browser console output for JavaScript errors.
