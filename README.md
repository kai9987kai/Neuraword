# NeuraWord Next

NeuraWord is a browser-based word processor you can run from a single HTML file. Draft a report, navigate it by heading, review edits and export a Word document or PDF. The editor, fonts and core libraries are bundled in [`index.html`](./index.html), so you can keep writing offline without an account or build step.

[Download the repository ZIP](https://github.com/kai9987kai/Neuraword/archive/refs/heads/main.zip) · [Saving and exporting](#saving-and-exporting) · [Keyboard shortcuts](#keyboard-shortcuts) · [NeuraAI](#neuraai)

## Start writing

1. Download and extract the ZIP, then open **`index.html`** in a recent browser. Chrome or Edge is a good starting point.
2. Explore the illustrated sample, choose **Templates**, or click **+** beside **Workspace** for a blank document.
3. Click the document name at the top to rename it. Use **My documents** to switch between local drafts.
4. Apply a heading style to a paragraph. It appears in **Document outline**, where you can click it to jump back to that section.

> [!TIP]
> **Ctrl/Cmd + S downloads an HTML copy.** To continue editing on another device with your notes, ink and revision history, choose **Export → Project backup (.nword)**. Then use **Open file** on the other device.

## Saving and exporting

Autosave keeps drafts in the current browser profile using IndexedDB, with a local storage fallback. Moving the app to a different location, switching profiles or clearing site data can make drafts unavailable. Keep a separate backup of important work.

| Your goal | Choose | What to expect |
| --- | --- | --- |
| Continue editing elsewhere | Project backup (`.nword`) | Preserves document content, layout, notes, ink, saved versions and the tracked-edit baseline. |
| Exchange an editable document | Word document (`.docx`) | Creates an Office Open XML file with headings, common formatting, tables and embedded pictures. Check complex layouts after conversion. |
| Make a searchable PDF | Print / Save as PDF | Use the browser’s print dialogue for selectable text and manual page breaks. |
| Capture the appearance of a page | PDF download (`.pdf`) | Renders pages as images. Remote images may be missing if their host blocks capture. |
| Publish or reuse the text | Web page, Markdown or plain text | HTML retains rich content. Markdown and plain text simplify formatting. |

**Open file** reads HTML, plain text, Markdown, DOCX and NeuraWord project files. The separate **Legacy Word HTML (.doc)** option exports HTML for older workflows.

> [!IMPORTANT]
> Project backups can contain earlier drafts and deleted passages. Check what you share. Read-only mode helps prevent accidental edits but does not encrypt the document.

## Writing and review

- **Write without distractions.** Set a word goal, start the focus timer or enter Focus mode. Press **Esc** to return to the workspace.
- **Review a draft.** Select text to add a comment. Turn on **Review → Track Changes** before editing, then open the **Reviewing Pane** to compare the text. Accept and reject apply to the whole batch, including formatting and ink.
- **Keep a checkpoint.** Open **Version history** before a substantial rewrite. Compare or restore earlier snapshots. Each draft keeps up to 30 snapshots, subject to size limits.
- **Find a passage.** Search by case, whole word or regular expression. Matches are evaluated within individual text nodes, so a phrase split across formatting boundaries may need a shorter search.
- **Check readability.** The insights panel shows word count, reading time and estimated English Flesch reading ease. Click a suggestion to locate the passage.
- **Adjust the workspace.** In **Preferences**, choose a theme, increase interface text size, adjust letter and word spacing, reduce motion or enable high contrast.

## Insert tools

| Where | What you can do |
| --- | --- |
| **Insert** | Add images, editable tables, charts, checklists, citations, a bibliography and LaTeX equations. Double-click a picture to edit its description or width. |
| **Insert → 3D Models** | Rotate the sample cube or load a Wavefront OBJ mesh. Insert the chosen view as a static image. |
| **Insert → Excel Spreadsheet** | Try a two-cell sum. Double-click either input to replace its value and recalculate the result. |
| **Plugins** | Render Mermaid diagrams and QR codes, build a word cloud, or insert a Kanban board or timeline. |
| **Review** | Draw on the page, erase ink and record voice notes where microphone access is available. |
| **Tools** | Generate personalised letters, envelopes and label sheets. |

### Try a mail merge

Open **Tools → Mail Merge** and enter a template using field names in double braces.

```text
Dear {{Name}},

Your workshop on {{Topic}} starts at {{Time}}.
```

Paste CSV data with matching column names.

```csv
Name,Topic,Time
Alex,Level design,10:00
Sam,"Lighting, colour and mood",11:30
```

Choose **Generate merged pages** to insert one letter per row. Check the print preview before printing.

## NeuraAI

**Local tools** work without a model or API key. They rank sentences for summaries, find passages matching a question, flag common writing issues and extract likely action items. Smart Compose offers short completions that you can accept with **Tab**.

**Optional model connection** enables generative editing and translation. Open **AI Tools → Model settings**, enter an OpenAI-compatible chat completions URL and the model name served there, then choose **Connect for this tab**. For example, a local server might expose `http://localhost:1234/v1/chat/completions`.

The server must allow requests from the browser. Use HTTPS for remote endpoints. The app has no API-key field. When connected, model requests send your prompt and the selected text, or the document text if nothing is selected, to that endpoint. Choose **Use local rules** to disconnect.

## Offline use and tab sync

Editing, templates, local history, mail merge, diagrams, equations and core exports work from the downloaded file. Online media, URL imports and web lookups need network access. Dictation depends on browser support and may send audio to a browser speech service.

**Collaborate** uses `BroadcastChannel` to mirror snapshots between tabs in the same browser profile and origin. Start a session in one tab and enter its code through **Join Session** in another. Take turns editing because concurrent changes cannot be merged automatically.

If direct file access prevents tab sync, serve the repository locally and open the same address in both tabs.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). This address has its own browser storage. Export a project backup before switching from the downloaded file.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| **Ctrl/Cmd + K** | Search tools and commands |
| **Ctrl/Cmd + F** | Find and replace |
| **Ctrl/Cmd + S** | Download an HTML copy |
| **Ctrl/Cmd + Shift + S** | Download a visual PDF |
| **Ctrl/Cmd + Z** / **Ctrl/Cmd + Shift + Z** | Undo / redo |
| **/** | Open quick inserts while typing |
| **Tab** | Accept a Smart Compose suggestion or move to the next table cell |
| **Esc** | Dismiss a menu, stop drawing or exit Focus mode |

## Development

The application lives in [`index.html`](./index.html). Search for `function bindUI()` to find event handling, `function exportDocx()` for Word export, or `function sanitizeImportedHtml` for the import filter. New ribbon buttons use `data-action` to call a matching handler.

After an editing change, try formatting a selection, undoing it, reloading the draft and reopening a project backup. For export changes, check a document containing headings, a table and an image in the target reader.

## Licence

NeuraWord is distributed under the [GNU General Public License v3.0](./LICENSE). Bundled dependencies have their own licence notices under **Preferences → Licences**.
