# Website development instructions

## Styling

- Use plain CSS. Do not install or use Tailwind CSS, its plugins, or Tailwind utility classes.
- Reuse the color, type, and spacing tokens in `src/styles.css`. Add component-specific styles only when the shared styles do not cover the use case.
- Keep the site readable as a technical reference. Use clear section headings, text links, and the existing robotics diagrams. Reserve panels and accents for content that benefits from extra emphasis.
- Keep the interface static. Use visible hover, focus, and selected states without adding motion.

## Accessibility and verification

- Preserve keyboard navigation, visible focus, and the meanings of existing labels. Check long snippets, tables, and filters on a narrow viewport.
- Preserve guide URLs and section anchors so existing links still work.
- Run `npm test`, `npm run build`, and `npm run check:pages` before publishing.
