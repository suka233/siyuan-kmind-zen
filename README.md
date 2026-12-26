# KMind Zen for SiYuan (Public Beta)

[中文说明](https://github.com/suka233/siyuan-kmind-zen/blob/master/README_zh_CN.md)

KMind Zen is a next-generation professional mind mapping tool that started in SiYuan and is now expanding into a broader ecosystem. Website: https://kmind.app

Unlike KMind2, KMind Zen was rebuilt from the ground up, with a redesigned core, interface, and interaction model for greater flexibility and room to grow. Today, KMind Zen is available as a SiYuan plugin, an Obsidian plugin, a web app, a standalone Mac app, and an OpenClaw Skill.

![A KMind Zen map growing to-dos, notes, comments, icons, tags, links, cloze deletions, a formula, a relationship line, and nested summaries](assets/showcase-content.en-US.webp)

**Version:** `0.50.0` · [Changelog](https://github.com/suka233/siyuan-kmind-zen/blob/master/CHANGELOG.md) · [Release notes on kmind.app](https://kmind.app/en/changelog/siyuan)

## What's New

AI clients that support MCP can read, create and extend maps through SiYuan. On a Mac trackpad, swipe to pan the canvas and pinch to zoom. Maps in the document tree can now have SiYuan document tags.

## See It in Action

### Built for SiYuan

Turn a SiYuan document into a map view: preview the full block tree or organize it by headings, then create an editable child mind map from the result.

![Converting a SiYuan document into a mind map view and switching back from the top-right capsule](assets/siyuan-doc-to-map.en-US.webp)

Drag a SiYuan block onto the canvas to create a block card. Text typed in the card or in the original block shows up on the other side.

![Dragging a SiYuan block onto the canvas to create a block card that stays in sync with the block](assets/siyuan-drag-block-card.en-US.webp)

Insert a block map from the slash menu. It renders as a native image preview inside the document and reopens for editing from the image action button or the context menu.

![Inserting a block map from the slash menu and reopening it for editing](assets/siyuan-block-map.en-US.webp)

### One node, many kinds of content

To-dos, notes, comments, icons, tags, external and internal links, cloze deletions, LaTeX formulas, relationship lines, and summaries of summaries all live on the same map, and each of them is edited in place.

![Close-up of a map as to-dos, notes, comments, icons, tags, links, cloze, a formula, a relationship line, and nested summaries are added](assets/showcase-content-focus.en-US.webp)

### Edit the same map as a canvas or an outline

Switch between Map, Split, and Outline views from the top bar. In Split view the canvas and the outline sit side by side and stay in sync.

![Switching the same map from Map view to Split view and then to Outline view](assets/appearance-outline-split.en-US.webp)

Drag a canvas node onto an outline row to move it there, or drag an outline row back onto a canvas node to make it a child. Structure changes show up on both sides immediately.

![In Split view, dragging a canvas node into the outline and an outline row back onto a canvas node](assets/appearance-outline-drag.en-US.webp)

### Themes that follow light and dark mode

Every official theme ships with a light and a dark variant, so the map follows SiYuan's appearance without a manual toggle. A local theme designer and `.kmind-theme.json` import/export take it further.

![The same map cycling through the official themes, each in light and dark mode](assets/showcase-themes.en-US.webp)

### Layouts for different kinds of thinking

Logic chart, two-sided mind map, timeline, and fishbone. Switch the layout of an existing map without rebuilding it.

![The same map switching between logic chart, mind map, timeline, and fishbone layouts](assets/showcase-layouts.en-US.webp)

Step-by-step tutorials with more clips: [SiYuan plugin tutorials](https://kmind.app/en/tutorials/siyuan-plugin-features) and the full [tutorial index](https://kmind.app/en/tutorials).

## Features

- Every KMind Zen host runs on the same core. A single KMind Zen source file can move smoothly between SiYuan, Obsidian, the web app, and the standalone desktop app. You can also use the KMind Zen Skill with AI tools to turn source material into editable mind maps offline. One practical workflow is converting lecture or meeting recordings into KMind Zen documents that you can refine and archive later.
- A purpose-built `.kmindz.svg` source format. An exported `.kmindz.svg` contains the full editable source document while still being a valid SVG image, so you can preview the map without opening it first.
- Portable node copy and cut across maps and supported KMind Zen hosts, including referenced images and other node assets.
- Smart themes with both light and dark variants across the official theme set, switching automatically with no manual theme toggle required.
- A local theme designer and theme library, with import/export support for `.kmind-theme.json` sharing packages.
- Polished and more reliable import/export, including `.md` / `.opml` import and export, `.txt` import, `.mm` import/export, `.xmind` export, SVG / PNG export, and copy-as-image styles.
- Direct node width resizing from the canvas.
- True in-place node editing that keeps the editor inside the node body.
- Outline and Split modes for editing the same mind map as both a spatial map and a continuous outline.
- Split mode can move nodes in both directions between the map and outline.
- Advanced relationship line editing, including straight, orthogonal, rounded orthogonal, and brace styles, smarter editor avoidance, dashed and dotted styles, color settings, project-level defaults, and summary relationship lines.
- Unlimited summary nesting, so summaries can contain their own summaries at any depth.
- Flexible cloze support for both nodes and notes, designed for memorization and review.
- An improved formula editor that can be opened quickly from the slash menu.
- Enhanced global search that goes beyond node text and also covers notes, comments, and more.
- Bidirectional links between nodes.
- Node comments that are distinct from notes and can be reviewed in chronological order, making it easier to revisit the thinking process behind a map.
- Refined drag-and-drop interactions, including bulk dragging for selected node groups.
- Right-click expansion and collapse controls for quickly focusing large maps.
- Configurable canvas drag and wheel behavior for users who prefer blank-space panning, blank-space marquee selection, or `Ctrl/Cmd` wheel zoom.
- Improved hyperlink support, including multiple links per node and custom icons for each link.
- A more polished Zen mode and read-only experience, with the current state clearly visible and easy to exit from the top-right corner.
- A touch interface designed for phones: the bottom action bar follows your selection, new nodes and renames are typed in a bottom composer right above the keyboard, and long-press menus and node properties open as bottom sheets; the whiteboard is editable on phones and tablets too. Feedback is welcome.
- Configurable KMind Zen shortcuts that stay scoped to the active mind map experience.
- Core editing capabilities such as rich text nodes, rich text notes, multi-root maps, node images with quick resizing and positioning, TODOs, icons, notes, tags, format painter, and relationship lines.

## Built for SiYuan

- Create KMind Zen mind maps directly from the SiYuan document tree, with native support for SiYuan tags, links, and related concepts.
- Turn ordinary SiYuan documents into map views, either as a read-only full block tree preview or as a heading outline organizer, then create an editable child mind map from the result.
- Split a long SiYuan document into a hierarchy of subdocuments directly from Heading Outline, then continue organizing the result in MOC mode automatically.
- Use MOC document-tree maps to view a SiYuan document tree as a mind map and write organizing actions such as create, rename, move, reorder, and delete back to SiYuan.
- Embed read-only mirror blocks in normal SiYuan documents by copying a whole map or a selected node from KMind Zen and pasting it into the editor.
- Insert block maps into normal SiYuan documents from the slash menu. The note shows a native image preview, the image action button opens the map for editing, and the preview clarity can be adjusted in global settings.
- Copy PDF annotations from SiYuan's PDF reader and paste them into a map as clickable PDF links.
- Drag documents from the SiYuan document tree onto blank canvas to create document cards, or onto existing nodes to quickly add SiYuan document links. Hold `Alt/Option` while dropping onto a node to create a document-card child node. Document cards are special nodes that still support child nodes, relationship lines, and other map operations. They default to preview mode, where preview content refreshes at a lower frequency for performance. You can switch to live mode at any time.
- Drag KMind mindmap documents from the SiYuan document tree into a map as links: blank canvas creates a regular link node, while regular nodes receive SiYuan document links.
- Drag SiYuan blocks onto blank canvas to create block cards, or onto existing nodes to quickly add SiYuan block links. Hold `Alt/Option` while dropping onto a node to create a block-card child node. Block cards are also special nodes that can have child nodes, relationship lines, and more.
- Paste copied `siyuan://blocks/<id>` URLs or Markdown SiYuan block links into a map. Blank-canvas paste creates readable link nodes, and pasting onto an empty node fills its text from the referenced SiYuan block while preserving existing text on non-empty nodes.
- SiYuan Agent can create dock maps and operate open document-tree maps and dock maps.
- Create mind maps from the SiYuan dock.
- Thanks to SiYuan's block-based architecture, both entire mind maps and individual map nodes can be copied as permanent links. You can paste those links into external apps, and clicking them will open SiYuan, load the target map, and jump straight to the specific node.

### Document tags

Right-click a map document in the document tree and choose **Document tags**, or use the **Project** panel inside the map. Select a suggestion or press Enter to add a tag. Click × to remove it. Save to index the document in SiYuan’s tag panel. Node tags are managed separately.

### Opening search from another SiYuan plugin

Call `openSearch` from your plugin with a nonempty, single-line query. It searches the visible project by default. On desktop, supply a project root ID to open a specific map. On mobile, open the target first. In this example, `docId` is the SiYuan document ID of a document-tree map.

```js
const kmind = this.app.plugins.find(plugin => plugin.name === "siyuan-kmind-zen");
await kmind.openSearch({ query: "Project plan" });
await kmind.openSearch({ query: "Project plan", rootDocId: "doctree:" + docId });
```

You can also build a SiYuan link. Include the optional `rootDocId` in the same object and encode it once.

```js
const data = { schemaVersion: 1, action: "openSearch", query: "Project plan" };
const url = "siyuan://plugins/siyuan-kmind-zen?data=" + encodeURIComponent(JSON.stringify(data));
```

The search panel displays literal text matches. The method returns `Promise<void>` and rejects invalid input, an unavailable target, or an edit that cannot be committed.

### SiYuan Agent and MCP

SiYuan Agent can list open maps, read outlines, search nodes, inspect node context, create Dock maps, add independent roots and extend subtrees. Editing an existing map requires the current window to hold its edit lock.

The first MCP integration was tested with SiYuan 3.9.1. Keep SiYuan desktop or its desktop browser page open. Connect your MCP client to SiYuan’s built-in `/mcp` service using SiYuan’s authentication and tool exposure settings. Only authorize trusted clients, as results can include note excerpts. Discover the following tools with `tools/list` and use the full names returned by SiYuan.

- `kmind_read` accepts `{"action":"list"}` for windows and open projects (a window that does not answer has `error` instead of `data`), `{"action":"outline"}` for the current map, `{"action":"search","query":"plan"}` for node search and `{"action":"context","id":"node ID"}` for node context. Supply `rootDocId` to read the active map in an open project. Omit the node ID to use the selected node. MOC maps are excluded.
- `kmind_create` accepts a Markdown heading outline such as `{"query":"# Project plan\n## Milestones\n## Review"}` to create a new Dock map. The limits are 12,000 characters and 80 nodes. Check the Dock before retrying after a timeout or disconnection.
- `kmind_append` adds nodes to an open map. `{"rootDocId":"project root ID","id":"node ID","expectedText":"Milestones","query":"# Beta\n## Checklist"}` extends that node, and `{"rootDocId":"project root ID","query":"# Risks\n## Schedule"}` adds an independent root. Take `rootDocId` from `list`. The optional `expectedText` stops the write if the node title no longer matches. The limits are those of `kmind_create`. The nodes go to the map currently shown in that project, whose window must hold the edit lock, and your selection stays unchanged. While you are editing whiteboard text in that map the write is refused; retry shortly. A result with `saved: false` means the nodes are already in the map but saving failed, so do not append them again. After a timeout or disconnection, read the outline and retry only if the nodes are missing. Existing nodes cannot be changed, moved or deleted via MCP.

With multiple windows, call `list` first and pass the chosen `windows[].windowId` as `windowId` on each subsequent read, creation or append. List windows again after reconnecting.

## Roadmap

- [ ] AI features
- [ ] Submaps
- [ ] Flowcharts
- [x] Handwriting
- [ ] Collaboration

## Limitations

- KMind Zen does not yet include every KMind2 feature. The remaining gaps are a few advanced legacy workflows. These capabilities will be redesigned in the KMind Zen style and released gradually.
- Document-tree mind maps, SiYuan doc-to-map, MOC, and new mirror-block creation require Pro. Existing mirror blocks remain readable and refreshable. Dock maps remain free.
- Full block tree document maps are read-only previews. When complex blocks are created as an editable KMind Zen map, entering edit mode converts them into the editable forms currently supported by KMind Zen, so preview formatting may not be preserved exactly.
- If you use SiYuan sync, do not edit the same mind map on multiple devices at the same time.
- From 0.47.0, a map is migrated to a new save format the first time it is saved, after its original file is backed up to history and pinned. Older plugin versions stop when they open a migrated map and do not write to it. Update every device that syncs the same workspace together, and do not delete map files when an older version suggests it.

## QA

Q: What's the difference between KMind Zen and KMind2?

A: KMind Zen is built on a brand-new core, with a more polished look, a cleaner design, and a smoother, more intuitive experience. The magic is in the details, so dive in and try it out.

Q: Do I need to pay again?

A: No. During the campaign period, which ends on 2026-05-20, users who previously purchased a KMind2 lifetime or annual subscription can upgrade to KMind Zen for free. For the SiYuan edition, follow the `KMind 思维导图` WeChat official account and send your old activation code, such as `kmind-xxxx`, to receive a KMind Zen lifetime or annual activation code. Global users can contact `kmind_app@outlook.com` by email for upgrade support.

Q: If I only want KMind Zen, is there an early-bird discount?

A: Yes. Enter the early-bird promo code `HELLO-KMIND-ZEN` at checkout to pay 67% of the price. This code expires after 2026-05-20.

Q: Will KMind2 stop getting updates completely?

A: KMind2's feature set is already quite mature. It is also built on the external [mind-map](https://github.com/wanglin2/mind-map) library. Although that library is MIT-licensed, extending KMind2 to more hosts such as an Obsidian plugin or a standalone desktop client would inevitably create conflicts with the original author's product direction. Because of that, all new features will be developed on KMind Zen's self-developed core. KMind2 is entering maintenance mode and will remain stable and usable. If future SiYuan updates make KMind2 unavailable, fixes will be provided promptly.

Q: Does KMind Zen still offer an education discount?

A: Yes. The policy is the same as KMind2. Send a non-failing transcript from your school's academic email account to `kmind_app@outlook.com`, and you can follow the instructions to receive a free annual KMind Zen membership.
