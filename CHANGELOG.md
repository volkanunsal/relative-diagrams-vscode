# Changelog

## 0.3.0

- Bundles `reladraw` 0.37.0, up from 0.8.0.
- Highlights the target of a `default` or `guide` line as a keyword, as in `default edge` and `guide region`.

A diagram written for `reladraw` 0.8.0 syntax may now show an error card instead of rendering. The card's message names what to write instead. These are the changes the 0.8.0 examples needed:

- `level with` is now `even with`.
- The color `muted` is now `theme-muted`.
- A node's `gap:` moves into its placement's bracket: `right of a (gap: wide)`.
- `contents:` is replaced by `layout:`, with its settings in the bracket: `layout: column (widths: match)`.
- `deck:` is replaced by `layout: deck` and `cards:`: `node drive ""  layout: deck  cards: "Drive 1" "Drive 2"`.
- `at:` is gone from a node's title. Name the side instead: `(inside top, align: left)`.
- A place an edge keeps clear of, such as `below a` or `between a and b`, becomes a stop in `via:`: `via: a bottom`, `via: between a and b`.
- An edge from a node to itself is drawn as a loop round a side: `from: left  to: right  via: s top  line: (path: square)`.
- A container whose children have no placement needs a `layout:`, such as `layout: column`.
- The built-in icons are Lucide's. `disk` is now `hard-drive`, `cube` is `box`, `cubes` is `boxes`, and `desktop` is `monitor`.

## 0.2.0

- Highlights Reladraw syntax in a standalone `.reladraw` file, not just inside a Markdown fence. Comment toggling and bracket matching work too. There is still no preview for a standalone file.

## 0.1.0

- Renders `reladraw` code fences (backtick or tilde) as diagrams in the VS Code Markdown preview, using the bundled `reladraw` 0.8.0.
- Matches each diagram to the editor's Light, Dark, High Contrast, or High Contrast Light theme, and switches instantly when the editor theme changes.
- Keeps a diagram's own palette when its fence has a `diagram theme:` line.
- Shows an error card in the preview for a fence that fails to compile, with the failing line highlighted, while other fences on the page keep rendering.
- Marks the failing line in the editor with an error diagnostic, updated 300 ms after the last edit, including for fences inside lists and blockquotes and files with CRLF line endings.
- Highlights Reladraw syntax inside `reladraw` fences in the Markdown editor.
- Adds zoom buttons, `Ctrl`/`Cmd` + wheel zoom, and drag-to-pan to each diagram.
- Keeps scroll sync and double-click-to-source working for diagrams and error cards.

Known limitation: A relative `url:` link in a diagram does nothing when clicked in the preview. Absolute links open in the browser.
