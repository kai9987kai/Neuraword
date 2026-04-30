# NeuraWord Next

**NeuraWord Next** is a single-file, browser-based word processor designed to feel like a modern desktop writing suite while staying portable, editable, and easy to run. It combines rich document editing, AI-style writing tools, templates, review workflows, layout controls, export tools, inking, mail merge, accessibility options, and local collaboration features inside one HTML file.

No installation is required. Open the HTML file in a modern browser and start writing.

---

## Key Features

### Rich Word Processing

* Word-style ribbon interface with tabs for File, Home, Insert, Layout, Review, View, AI Tools, Collaborate, Tools, and Plugins
* Editable page canvas with document-style paper layout
* Headings, paragraphs, quotes, lists, tables, links, images, symbols, code blocks, charts, QR codes, equations, and diagrams
* Font controls, size controls, color controls, highlighting, alignment, indentation, spacing, and formatting commands
* Context menu and slash command menu for faster editing
* Command palette for quick access to tools

### Document Layout

* Page size and orientation tools
* Margins, columns, breaks, and spacing controls
* Line numbering
* Hyphenation toggle
* Focus mode, reading mode, print layout, and outline view
* Zoom controls
* Selection pane for locating document objects
* Object positioning, wrapping, rotating, grouping, alignment, and layer controls

### Review and Editing Tools

* Spell check and grammar-style suggestions
* Find and replace
* Comments
* Track changes style marking
* Version history
* Document statistics
* Readability and insight panel
* Accessibility checker

### AI-Style Writing Tools

NeuraWord includes browser-side AI-style helpers that operate locally on the current document or selected text.

* Rewrite
* Summarize
* Expand
* Shorten
* Change tone
* Brainstorm
* Create outline
* Generate meeting notes
* Smart compose
* Auto title suggestions
* Extract action items
* Convert text into tables or structured content

These tools are designed to work without an external AI account. True model-powered AI can be connected later through an API/backend.

### Inking and Annotation

* Draw directly over the page
* Toggle inking mode
* Use eraser mode
* Keep annotations visually layered over the document

### Mail Merge, Labels, and Envelopes

* Mail merge using `{{FieldName}}` placeholders
* Paste CSV data and generate personalized pages
* Create printable labels
* Create envelope layouts with return and recipient addresses

### Export and Import

* Open local HTML/text documents
* Save as HTML
* Export as PDF
* Export Word-compatible document format
* Export Markdown/plain text where supported
* Print documents
* Copy document content

### Collaboration and Sync

* Local cross-tab sync using the browser `BroadcastChannel` API
* Realtime local collaboration simulation between tabs/windows of the same browser
* Useful for testing collaboration workflows without a server

True internet-based collaboration would require a backend service.

### Plugins and Add-ins

* Built-in add-in gallery
* Kanban board insert
* Timeline insert
* Citation insert
* Word cloud/plugin-style tools
* Wikipedia summary importer
* Extensible plugin structure for future tools

### Accessibility and Customization

* Light, dark, sepia, and high-contrast themes
* Larger interface text option
* Dyslexia-friendly font spacing option
* Reduce motion option
* Customizable ribbon visibility
* Keyboard shortcuts viewer
* Autosave controls

---

## Getting Started

1. Save the NeuraWord HTML file to your computer.
2. Open it in a modern browser such as Chrome, Edge, Firefox, or Safari.
3. Start typing in the document page.
4. Use the ribbon tabs at the top to access editing, layout, insert, review, AI, and export tools.
5. Save or export your document when finished.

Because NeuraWord is a single-file app, you can move it between computers, keep it on a USB drive, or host it on a static website.

---

## Recommended Browser Support

NeuraWord works best in recent versions of:

* Google Chrome
* Microsoft Edge
* Firefox
* Safari

Some features depend on browser APIs and may vary by browser.

| Feature             | Browser/API Requirement              |
| ------------------- | ------------------------------------ |
| PDF export          | `html2canvas` and `jsPDF` libraries  |
| Speech/dictation    | Browser speech recognition support   |
| Read aloud          | Speech synthesis support             |
| Local collaboration | `BroadcastChannel` support           |
| Clipboard tools     | Clipboard permissions                |
| Wikipedia lookup    | Internet connection and fetch access |
| Inking              | Canvas and pointer events            |

---

## How to Use Important Features

### Formatting Text

Select text and use the Home tab to apply bold, italic, underline, alignment, headings, color, highlighting, lists, indentation, and other formatting.

### Using the Command Palette

Open the command palette to quickly search for and run tools without navigating the ribbon.

### Using Slash Commands

Type `/` in the editor to open quick insert options such as headings, tables, quotes, callouts, and other document blocks.

### Mail Merge

1. Add placeholders to your template using double braces, for example:

   ```text
   Dear {{Name}},

   Thank you for your interest in {{Topic}}.
   ```

2. Paste CSV data with matching column names:

   ```csv
   Name,Topic
   Alice,NeuraWord
   Sam,AI writing
   ```

3. Run Mail Merge to generate personalized document pages.

### Inking

Use the inking tool to enable drawing mode. Draw directly over the page. Toggle the eraser to remove ink strokes.

### Local Collaboration

Turn on cloud sync or realtime collaboration, then open the same HTML file in another tab. Changes can be mirrored locally between tabs using browser messaging.

This is local-only. It does not sync between different computers without a backend.

---

## What Is Fully Local?

NeuraWord is designed to work as a browser-only app. Many advanced features run fully inside the browser:

* Editing
* Formatting
* Templates
* Autosave
* Version history
* Inking
* Mail merge
* Labels and envelopes
* Local export
* Local collaboration simulation
* Accessibility settings
* Command palette
* Plugin-style inserts

---

## What Needs a Backend for Production Use?

Some features are implemented as local simulations or browser-side prototypes because a true production version would need a server, cloud storage, authentication, or external APIs.

These include:

* Real cloud sync across devices
* Real multi-user collaboration over the internet
* User accounts
* Team permissions
* Real AI model calls
* App marketplace purchases/downloads
* Secure document sharing links
* Persistent server-side document storage

The current version is ideal as a powerful prototype, offline editor, static web app, or foundation for a full production system.

---

## Project Structure

NeuraWord is intentionally contained in one HTML file.

Typical sections include:

```text
index.html
├── <head>
│   ├── External library links
│   ├── App metadata
│   └── CSS styles
├── <body>
│   ├── Ribbon interface
│   ├── Workspace panels
│   ├── Editable document canvas
│   ├── AI drawer
│   ├── Modals and menus
│   └── Hidden file inputs
└── <script>
    ├── App state
    ├── UI binding
    ├── Formatting commands
    ├── Insert tools
    ├── Layout tools
    ├── Review tools
    ├── AI-style tools
    ├── Export/import tools
    ├── Collaboration tools
    ├── Plugin tools
    └── Utility functions
```

---

## External Libraries Used

NeuraWord may use CDN-loaded libraries for enhanced functionality:

* Font Awesome for icons
* KaTeX for math rendering
* html2canvas for page capture
* jsPDF for PDF export
* Chart.js for charts
* QRCode for QR generation
* Mermaid for diagrams
* Diff.js for document comparison/versioning

If the app is used offline, features depending on CDN libraries may require locally bundled versions of those libraries.

---

## Development Notes

### Design Goals

* Keep the app portable
* Preserve all existing features
* Replace empty placeholders with useful browser-side functionality
* Provide graceful fallbacks where browser or backend support is unavailable
* Make the UI feel like a full desktop writing suite
* Keep the code easy to extend

### Extending the App

To add a new ribbon command:

1. Add a button with a `data-action` value.
2. Create a matching `window.functionName` handler in the script.
3. Use existing helpers such as `insertHTML`, `openModal`, `toast`, `page`, and `updateEverything`.

Example:

```html
<button data-action="myNewTool">My Tool</button>
```

```js
window.myNewTool = function () {
  insertHTML('<p>New content</p>');
  toast('My Tool inserted content.');
};
```

---

## Known Limitations

* Some browser APIs require user permission.
* Some features may behave differently across browsers.
* PDF export accuracy depends on browser rendering and document complexity.
* Word-compatible export is HTML-based, not a native `.docx` package.
* True cloud sync and internet collaboration require a backend.
* Real AI generation requires connecting an AI API.
* CDN-loaded libraries require internet access unless bundled locally.

---

## Suggested Future Improvements

* Native `.docx` import/export using a dedicated document library
* Real backend collaboration using WebSockets or CRDTs
* Cloud document storage
* User accounts and sharing permissions
* Real AI provider integration
* Offline service worker support
* Plugin marketplace system
* Better mobile editing interface
* More advanced table editing
* Multi-page document pagination
* Footnotes/endnotes manager
* Citation bibliography generator
* Template marketplace
* Document encryption

---

## Troubleshooting

### PDF export does not work

Make sure the browser has internet access to load `html2canvas` and `jsPDF`, or bundle those libraries locally.

### Dictation does not work

Speech recognition is browser-dependent. Try Chrome or Edge and allow microphone permissions.

### Local collaboration does not sync

Use a browser that supports `BroadcastChannel`, and open the same app in another tab of the same browser profile.

### Wikipedia import fails

Check internet access. Some local file/browser security settings may block external fetch requests.

### Formatting behaves inconsistently

Some rich text editing relies on browser editing behavior. Try a modern Chromium-based browser for the most consistent result.

---

## License

Add your preferred license here.

Example:

```text
MIT License
```

---

## Credits

NeuraWord Next was designed as an advanced single-file web word processor prototype with a focus on portability, rich editing, browser-native productivity tools, and extensibility.

---

## Status

**Current status:** Advanced browser-based prototype / sin
