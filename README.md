# @actovision/kaptha-creative-suite

[![npm version](https://badge.fury.io/js/%40actovision%2Fkaptha-creative-suite.svg)](https://www.npmjs.com/package/@actovision/kaptha-creative-suite)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> React wrapper for Kaptha Creative Suite — A powerful canvas design editor with drag-and-drop, shapes, text, images, animations, and more.

A lightweight React component that loads the Kaptha Creative Suite from CDN. Build stunning graphics, social media posts, presentations, and more — **no React version conflicts**.

**[Live Demo](https://creative-suite.kaptha.dev)**

## Features

- **No API Key, No Signup** — Install and render. No account, no key, no backend
- **Templates Included** — Loaded as static JSON from the CDN, or from your own catalog
- **Zero Dependencies** — CDN-based bundle (~278KB gzipped) with React bundled internally
- **Universal Compatibility** — Works with React 18, 19, and vanilla JS via CDN
- **Canvas Editor** — Full-featured design editor with Konva rendering engine
- **Drag-and-Drop** — Intuitive visual editor with shapes, text, images, icons, and more
- **Animations** — Timeline-based animations with multiple presets and easing options
- **Dark/Light Theme** — Built-in theme support
- **Touch Support** — Responsive layout with pinch-to-zoom, two-finger pan, mobile-friendly UI
- **TypeScript** — Full type safety with comprehensive interfaces

## Requirements

- React ^18.0.0 || ^19.0.0
- React DOM ^18.0.0 || ^19.0.0

## Installation

```bash
npm install @actovision/kaptha-creative-suite
```

**Note:** React and React DOM are peer dependencies and should already be in your project.

## Quick Start

```tsx
import { KapthaCreativeSuite } from '@actovision/kaptha-creative-suite';

function App() {
  return (
    <KapthaCreativeSuite
      style={{ width: '100vw', height: '100vh' }}
      onSave={async (data) => {
        console.log('Design saved:', data);
      }}
    />
  );
}
```

> **Note:** The editor renders as soon as the CDN bundle loads. There is nothing to validate; `onReady` fires when it mounts.

## API Reference

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `theme` | `'light' \| 'dark'` | No | `'light'` | Editor theme |
| `showTopNavbar` | `boolean` | No | `true` | Show/hide built-in top navbar. Set to `false` to build your own. |
| `defaultWidth` | `number` | No | — | Initial canvas width |
| `defaultHeight` | `number` | No | — | Initial canvas height |
| `className` | `string` | No | — | CSS class for container |
| `style` | `CSSProperties` | No | — | Inline styles for container |
| `templates` | `Template[]` | No | — | Template list passed inline. Takes precedence over `templatesUrl`. |
| `templatesUrl` | `string` | No | CDN catalog | Template list URL: a static `.json` catalog or a REST endpoint. See [Templates](#templates). |
| `templateAssetsBaseUrl` | `string` | No | catalog folder | Base URL for relative preview and image paths in templates |
| `googleFontsList` | `string[]` | No | — | Custom Google Fonts list |
| `presetSizes` | `PresetSize[]` | No | — | Custom canvas size presets |
| `documents` | `DocumentMeta[]` | No | — | Saved documents list |
| `initialData` | `ExportData` | No | — | Design data to load into canvas on mount |
| `initialTemplateId` | `string` | No | — | Template ID to auto-load on mount |
| `showCredit` | `boolean` | No | `true` | Show "Powered by Kaptha" credit link |
| `apiKey` | `string` | No | — | **Deprecated, ignored.** Accepted so 1.x code keeps compiling. |

### Callbacks

| Prop | Type | Description |
|------|------|-------------|
| `onReady` | `() => void` | Called when the editor has mounted |
| `onError` | `(error: Error) => void` | Called when the template list fails to load |
| `onLoadError` | `(error: Error) => void` | Called if CDN bundle fails to load |
| `onEditorReady` | `(actions: EditorActions) => void` | Called on mount with programmatic editor controls |
| `onSave` | `(data, preview?) => Promise<void>` | Save handler with optional preview blob |
| `onExport` | `(data) => void` | Export handler |
| `onImageUpload` | `(file) => Promise<{ url }>` | Image upload handler |
| `onDocumentDelete` | `(docId) => Promise<void>` | Document delete handler |
| `onDocumentDuplicate` | `(docId) => Promise<DocumentMeta>` | Document duplicate handler |
| `onDocumentLoad` | `(docId) => Promise<ExportData>` | Document load handler |
| `onAIText` | `(action, text) => Promise<string \| null>` | AI text action handler |
| `onAIImage` | `(action, imageUrl) => Promise<string \| null>` | AI image action handler |

### Templates

Templates are static JSON. With no configuration the editor loads the catalog published beside the CDN bundle (`https://code.kaptha.dev/creative/embed/templates/index.json`).

To use your own, host a folder like this and pass its index as `templatesUrl`:

```
templates/
├── index.json           # Array<Template>: id, name, category, width, height, preview
├── data/<id>.json       # one template's design data, fetched when it is clicked
├── previews/<id>.webp   # thumbnails
└── images/              # images the templates reference by relative path
```

```tsx
<KapthaCreativeSuite templatesUrl="/templates/index.json" />
```

Or pass the list inline with `templates`. Pass `templatesUrl=""` to show no templates.

### Optional Services

Icon search, stock photos and AI need a server that holds a provider credential, so they are hidden until you point them at an endpoint you run. Everything else works with no configuration.

| Prop | Type | Description |
|------|------|-------------|
| `iconsApiUrl` | `string` | Your icon search endpoint. Enables the icon search tab. |
| `unsplashApiUrl` | `string` | Your Unsplash proxy endpoint. Enables the Unsplash tabs. |
| `requestHeaders` | `Record<string, string>` | Headers sent to `templatesUrl`, `iconsApiUrl`, `unsplashApiUrl` (and AI endpoints unless `aiHeaders` is set). None by default. |

### AI Backend (Optional)

Connect AI features to your own AI backend. Nothing is sent to it except the headers you pass.

| Prop | Type | Description |
|------|------|-------------|
| `aiApiUrl` | `string` | Base URL of your AI backend |
| `aiEndpoints` | `object` | Per-endpoint URL overrides — `generate`, `text`, `image`, `models`, `images` |
| `aiHeaders` | `Record<string, string>` | Request headers for AI calls. Falls back to `requestHeaders`. |
| `aiCredentials` | `RequestCredentials` | Fetch credentials mode. Defaults to `'same-origin'` |

## Custom Top Bar

Hide the built-in navbar and build your own UI on top:

```tsx
<KapthaCreativeSuite
  showTopNavbar={false}
  style={{ width: '100vw', height: '100vh' }}
/>
```

When `showTopNavbar={false}`, the editor renders without the top navigation bar (undo/redo, theme toggle, export buttons). Zoom controls remain visible in a floating panel at the bottom-right. Keyboard shortcuts (Ctrl+Z/Y, etc.) continue to work.

> **Note:** The `useEditorActions()` hook for building custom top bar UI is available in the core package. The CDN wrapper does not expose Zustand stores or hooks directly — use the CDN bundle's `createEditor` API for programmatic control.

## Container Sizing

The editor fills its container using `height: 100%`. Make sure the parent element has an explicit height:

```tsx
// Good — explicit height
<KapthaCreativeSuite style={{ width: '100vw', height: '100vh' }} />

// Good — parent with height
<div style={{ height: 600 }}>
  <KapthaCreativeSuite />
</div>
```

If no explicit height is provided, the editor falls back to `100dvh` (full viewport height).

## Architecture

**Framework-agnostic core + lightweight wrapper** for maximum compatibility:

| Component | Size | Description |
|-----------|------|-------------|
| **CDN Bundle** | ~278KB (gzipped) | Self-contained editor with React, Konva, all components |
| **React Wrapper** | ~2KB | This npm package — loads CDN and provides React API |
| **Total Download** | ~280KB | First load only, cached by browser |

### Why This Approach?

- **Zero Conflicts** — CDN bundle uses isolated React instance
- **Smaller Builds** — Editor not bundled with your app
- **Framework Agnostic** — CDN bundle works with any framework or vanilla JS
- **No Backend** — The bundle and its template catalog are static files

## Direct CDN Usage

For non-React projects or script-tag usage:

```html
<link rel="stylesheet" href="https://code.kaptha.dev/creative/embed/editor.css" />
<script src="https://code.kaptha.dev/creative/embed/editor.js"></script>

<div id="editor" style="width: 100vw; height: 100vh;"></div>

<script>
  const editor = KapthaCreativeSuite.createEditor({
    container: '#editor',
    onSave: async (data) => console.log(data),
  });

  // Update props
  editor.update({ theme: 'dark' });

  // Destroy when done
  editor.destroy();
</script>
```

## Preloading

To preload the CDN bundle before rendering (e.g., on route prefetch):

```tsx
import { loadBundle } from '@actovision/kaptha-creative-suite';

loadBundle();
```

## TypeScript

All types are exported:

```tsx
import type {
  KapthaCreativeSuiteProps,
  ExportData,
  Template,
  DocumentMeta,
  PresetSize,
  ThemeMode,
  ShapeType,
  NodeData,
  ToolType,
} from '@actovision/kaptha-creative-suite';
```

## Examples

See complete working examples in the [`/examples`](./examples) folder:

- **[CDN](./examples/cdn)** — Single HTML file, zero build step
- **[NPM](./examples/npm)** — Vite + React with TypeScript

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **Editor not rendering** | Check console for errors, verify CDN access |
| **No templates listed** | Check the request for `templates/index.json` in the network tab, or pass your own `templatesUrl` |
| **Icon search, Unsplash or AI missing** | They are hidden until you pass `iconsApiUrl`, `unsplashApiUrl` or `aiApiUrl` |
| **React conflicts** | Not possible — CDN bundle uses isolated React instance |
| **TypeScript errors** | Install `@types/react` and `@types/react-dom` |

## License

MIT © [Actovision](https://github.com/Actovision-ORG)

## Support

- **Email**: hello@kaptha.com
- **Issues**: [GitHub Issues](https://github.com/Actovision-ORG/kaptha-creative-suite-wrapper/issues)
- **Demo**: [creative-suite.kaptha.dev](https://creative-suite.kaptha.dev)

## Related Packages

- [kaptha-email-editor](https://github.com/Actovision-ORG/kaptha-email-editor) — Drag-and-drop email builder with MJML export
