# KMind Zen SiYuan Changelog

## 0.50.0 - 2026-12-26

### English

#### New

- Works with SiYuan's built-in MCP service: once an AI client that supports MCP is connected to SiYuan, it can list open maps, read outlines, search nodes and look up a node's context. It can also create Dock maps and append nodes to an open map. It cannot change, move or delete existing nodes, or read MOC maps.
- Mac trackpad support: “Wheel behavior” under “Canvas interaction” has a new “Automatic” option, the default for new users. Swiping on a trackpad or Magic Mouse pans the canvas, a pinch zooms, and a regular mouse wheel still zooms. If you are upgrading, your setting stays as it is; the first time you zoom by swiping on a Mac trackpad, a one-time notice offers to switch. The wheel works as before on Windows and Linux.
- Maps in the document tree can have SiYuan document tags: right-click a map in the document tree and choose “Document tags”, or open it from the “Project” panel inside the map. Once saved, the map can be found in SiYuan's tag panel. Document tags are separate from node tags and are not available for MOC documents.
- Other SiYuan plugins and siyuan:// links can open KMind's map search with a keyword. See the plugin README for how to call it.

#### Improvements

- Pinching on a trackpad now zooms the canvas in step with your fingers; it used to lag behind. Ctrl/Cmd + wheel zooms at the same speed as before.
- SiYuan Agent now checks for edit access before writing to a map, and does not write if the map is read-only or being edited elsewhere. If nodes were added but saving failed, it says so, so the same nodes are not added twice.

#### Other

- To use MCP, keep SiYuan open on a computer, either the desktop app or in a browser. It has been tested with SiYuan 3.9.1. Results can include the contents of your notes, so only authorize clients you trust. See the plugin README for how to connect and what each tool does.
- On a Mac, “Automatic” can take some mice with smooth scrolling for a trackpad, so their wheel pans. To keep zooming with the wheel, set “Wheel behavior” to “Zoom directly”.

### 中文

#### 新增

- 接入思源内置的 MCP 服务：支持 MCP 的 AI 客户端连接思源后，可以列出已打开的导图，读取大纲，搜索节点，查看节点上下文，也可以新建 Dock 导图，或往已打开的导图里追加节点。目前不能修改、移动或删除已有节点，也不能读取 MOC 导图。
- 适配 Mac 触摸板：「画布操作习惯」里的「滚轮行为」新增「自动」，新用户默认使用。触摸板和妙控鼠标滑动时平移画布，捏合缩放，普通鼠标的滚轮照旧缩放。升级的用户保持原来的设置，在 Mac 上第一次用触摸板滑动缩放时会提示一次，可以直接切换。Windows 和 Linux 上的滚轮用法不变。
- 文档树里的导图可以添加思源文档标签：在文档树右键导图，选择「文档标签」，或在导图的「项目」面板里打开。保存后可以在思源标签面板里检索。文档标签和节点标签分开管理，MOC 文档不支持。
- 其他思源插件和 siyuan:// 链接可以带关键词打开 KMind 的导图搜索，写法见插件说明文档。

#### 优化

- 触摸板捏合缩放时，画布跟着手指同步缩放，以前偏慢。Ctrl / ⌘ + 滚轮的缩放速度不变。
- 思源 Agent 写入导图前会先检查编辑权限，导图只读或正在别处编辑时不会写入。节点已写入但保存失败时会说明情况，避免重复添加。

#### 其它

- 使用 MCP 时，需要保持思源桌面端或电脑浏览器里的思源页面打开，已在思源 3.9.1 上验证。读取结果可能包含笔记内容，请只授权可信的客户端。连接方法和工具说明见插件说明文档。
- 少数带平滑滚动的鼠标在 Mac 上会被「自动」当成触摸板，滚轮变成平移。想继续用滚轮缩放，把「滚轮行为」改成「直接缩放」即可。

## 0.49.1 - 2026-12-16

### English

#### Fixes

- Fixed an issue where map and node mirror blocks appeared blank during SiYuan flashcard reviews.
- Fixed an issue on phones where tapping the text in Outline view failed to reopen the on-screen keyboard after you dismissed it.
- Fixed an issue where group and icon names in the icon picker did not follow the interface language.

#### Improvements

- When you edit whiteboard text or sticky notes on a phone, the canvas now shows what you type before you tap “Done”.
- On phones, the guide on an empty whiteboard disappears as soon as you tap a whiteboard tool or start using the canvas, keeping the canvas clear.
- Long English words now wrap more naturally in menus and the formatting panel on phones.

### 中文

#### 修复

- 修复思源闪卡复习时，导图镜像块和节点镜像块显示空白的问题。
- 修复手机端大纲模式下，收起软键盘后，再次点击正文无法唤起键盘的问题。
- 修复图标选择面板中的分组名称和图标名称未跟随界面语言的问题。

#### 优化

- 手机上编辑白板文字和便签时，画布会实时显示正在输入的内容，无需等到点击「完成」。
- 手机上打开空白板后，点击任意白板工具或开始操作画布，引导卡会自动收起，避免遮挡画布。
- 优化手机端菜单和格式面板中较长英文单词的换行显示。

## 0.49.0 - 2026-12-13

### English

#### New

- Phones get a bottom action bar: with nothing selected it offers undo, redo, search, whiteboard, fit to screen, minimap and “More”; with a node selected it switches to undo, redo, sibling, child, collapse, properties and “More”. Buttons are dimmed when the map is read-only. Tablets and computers keep their current layout.
- On phones, new nodes and renames are typed in a bottom composer: the input row sits right above the keyboard with a row of quick keys above it. Tap ⊕ to switch to the Structure, Format and Properties pages, where you can insert formulas, code blocks, images and links, and set tasks, fill color, icons, notes, tags, comments and width. Pressing Enter to send waits until your input method has committed the text.
- Node gestures on phones: drag with one finger to pan the canvas; long-press a node to pick it up (with a vibration) and drag it to a new place, with the canvas scrolling when you reach an edge; tap a selected node to rename it; double-tap empty space to fit the whole map, and double-tap again to return to the previous view.
- After you delete nodes on a phone, an undo notice above the bottom bar shows how many nodes were deleted. Tapping “Undo” reverts only that deletion, then selects and scrolls to the restored nodes.
- On phones, the menus opened by long-pressing a node, empty space or a summary, and the link, icon, tag, note, comment, style, theme and image panels, are now bottom sheets; sheets with an input field sit right above the keyboard. The menus offer the same commands as the context menus on a computer.
- On phones, KMind no longer draws its own top bar: switching between map and outline, save status, the map list and the project entry are in the view menu under “More” on the bottom bar. If saving fails, a notice stays above the bottom bar.
- On phones, the search field sits right above the keyboard with results listed upward, and closes after you tap a result. On Android, the system Back button first closes KMind's sheets and menus, then the composer, and only then goes to SiYuan.
- Phones work in landscape too: when the composer doesn't fit, it extends upward over SiYuan's top bar, and bottom sheets such as long-press menus can use the full height of the map area.
- The whiteboard can now be edited on phones, tablets and other touch devices (previously view-only): pinch to zoom and pan with two fingers, and long-press with one finger to open the menu. After you draw once with a stylus, pen mode turns on: the stylus draws and your finger pans, and the stylus eraser end erases. Whiteboard buttons have larger tap targets, the canvas moves out of the keyboard's way while you edit whiteboard text, and on phones whiteboard text and sticky notes are also edited in the bottom composer. Maps in mirror blocks still only display the whiteboard.

#### Fixes

- Dragging a SiYuan document or block onto empty space in a map did nothing (since 0.47.0).
- On SiYuan 3.8.10 and later, “Open notebook MOC” in the notebook context menu reported a missing docId.
- On SiYuan 3.8.10 and later, the document created by “Insert KMind below document” was placed last among its siblings instead of right below the current document.
- Document maps and outline maps lost line breaks within paragraphs, tabs and consecutive spaces; inline styles no longer show up in nodes as {: …} text.
- After choosing SVG in “Copy as image” for a whiteboard selection, pasting into a SiYuan document produced an empty image; it is now saved as an .svg image.
- Pasting rich text from a web page or another editor into nodes, notes or the outline dropped links, formatting and paragraphs, leaving only plain text.
- Exporting or copying a whiteboard selection as PNG showed images as broken-image icons and dropped the fill of selected colored frames.
- After inserting a parent node, summaries attached to the wrapped nodes disappeared from the canvas and were later deleted when a node was moved; summaries now move with those nodes.
- Release dates in the update notes showed one day early in time zones west of UTC, such as the Americas.

#### Improvements

- When you open SiYuan in a browser over plain HTTP (for example via a LAN IP address), the error page for a map that won't open now explains why: browsers don't provide Web Locks in this case. It suggests using the SiYuan app or HTTPS instead. Previously it showed a generic “Failed to open” message.
- The margin for “Copy as image” in the node context menu is reduced from 80 to 24; whole-map exports and whiteboard selections are unchanged.
- On phones: the update notes and the plugin guide don't open on first install; the plugin settings keep only “Double-click on blank canvas” and hide keyboard and mouse options such as drag mode and scroll wheel; entries that only make sense on a computer, such as keyboard shortcuts and canvas interaction, are hidden, and split view is not offered. The values of these settings on your computers are not affected.

### 中文

#### 新增

- 手机上改用底部操作栏：没选中时是撤销、重做、搜索、白板、适配画布、缩略图和「更多」；选中节点后换成撤销、重做、同级、子级、折叠、属性和「更多」。只读时按钮置灰。平板和电脑上的布局不变。
- 手机上新建和改名在底部输入台里完成：输入行贴着键盘，上方是快捷键行；点 ⊕ 换成结构、格式、属性三页面板，可以插入公式、代码块、图片和链接，也能设置任务、填充色、图标、备注、标签、批注和宽度。回车发送时会等输入法的候选字上屏。
- 手机上的节点手势：单指拖动平移画布；长按拿起节点（有振动）后拖到新位置，拖到边缘时画布自动滚动；点已选中的节点直接改名；双击空白处适配整张导图，再双击回到原来的视角。
- 手机上删除节点后，底栏上方显示撤销提示，写明删了几个节点；点「撤销」只恢复这一次删除，并选中、定位到恢复的节点。
- 手机上长按节点、空白处或概要打开的菜单，以及链接、图标、标签、备注、批注、样式、主题、图片面板，都改成底部面板；有输入框的面板贴着键盘。菜单里的命令和电脑上的右键菜单一致。
- 手机上 KMind 不再画自己的顶部栏：导图和大纲切换、保存状态、导图列表和项目入口都放进底栏「更多」打开的视图菜单；保存失败时底栏上方会一直提示。
- 手机上的搜索框贴着键盘，结果向上排列，点结果定位后自动收起。安卓系统返回键先关闭 KMind 打开的面板和菜单，再关闭输入台，最后才交给思源。
- 手机横屏也能用：输入台放不下时向上越过思源顶栏展开，长按菜单等底部面板也能用上整个导图区的高度。
- 手机、平板等触屏设备上可以编辑白板（以前只能看）：双指缩放和平移，单指长按打开菜单；用手写笔画过一次后进入笔模式，笔负责画、手指负责平移，笔尾可以当橡皮。白板按钮的点按区域加大，编辑白板文字时画布会避开键盘；手机上白板文字和便签也在底部输入台里编辑。镜像块里的导图仍然只显示白板。

#### 修复

- 拖入思源文档或块到导图空白处没有反应（0.47.0 起）。
- 思源 3.8.10 起，在笔记本右键菜单里「打开笔记本 MOC」提示 docId 缺失。
- 思源 3.8.10 起，「文档下方插入 KMind」新建的文档排到同级最后，而不是当前文档下方。
- 文档导图和大纲导图丢失段内换行、制表符和连续空格；行内样式不再以 {: …} 文字出现在节点里。
- 白板选区「复制为图片」选 SVG 后，粘到思源文档里是空的；现在会存成 .svg 图片。
- 从网页或其它编辑器粘贴富文本到节点、备注和大纲时，链接、格式和分段被去掉，只剩纯文本。
- 白板选区导出或复制为 PNG 时，图片显示成破图图标，选中有色画框时丢了填色。
- 插入父节点后，挂在被包进去的节点上的概要会从画布上消失，之后移动节点时被删掉；现在概要跟着这些节点走。
- 更新提示里的版本发布日期，在美洲等西半球时区早一天。

#### 优化

- 用浏览器通过普通 HTTP（例如局域网 IP）访问思源时，导图打不开的失败页会说明原因：这种情况下浏览器不提供 Web Locks，建议改用思源客户端或 HTTPS。以前显示的是笼统的「打开失败」。
- 节点右键「复制为图片」的边距从 80 缩小到 24；整图导出和白板选区不变。
- 手机上：第一次安装不弹更新提示和插件引导；插件设置只保留「空白处双击」，隐藏拖动模式、滚轮等键盘鼠标选项；隐藏快捷键、画布交互等只对电脑有意义的入口，也不提供分屏视图。这些设置在电脑上的值不受影响。

## 0.48.0 - 2026-12-02

### English

#### New

- Update notes: after updating across several versions, the dialog shows “N updates since X” and lists every version you haven't seen, with major releases first and marked “Major”. A “Latest major update” card stays pinned at the top, so later minor releases no longer push it out of view. If you choose “Remind later”, the unread notes are still there next time.
- The first-run guide now has 8 steps: Welcome, Create a map (document tree, dock, block maps), Drag in documents and blocks, Outline maps, View modes, Whiteboard, Zen mode, and Learn more. Demo animations come in Chinese and English and follow the interface language. It does not open automatically for existing users; click the KMind Zen icon in the top bar and choose “Quick start” to view it.

#### Fixes

- In Zen mode, the collapsed whiteboard entry is now hidden too.
- You can now copy map and node mirror blocks while the map is read-only or being edited elsewhere. Inserting a mirror block still requires an editable map.

#### Improvements

- When a map won't open, the error page and diagnostics now state the real reason, such as a damaged main file, a root that doesn't match, or a file created by a newer version. Previously these cases were often reported as the same generic error.
- Sending diagnostics: diagnostics include the original error messages, file paths and folder listings. The entire project and the resources it references are attached by default; you can uncheck this. With an activated license, license details are included so we can contact you; without one, a contact email is required and is remembered only on this device.

### 中文

#### 新增

- 更新提示：一次跨过多个版本升级时，弹框显示“自 X 以来的 N 个更新”，把没看过的版本都列出来，重大更新排在前面并带“重大更新”标记。顶部固定一张“最近一次重大更新”卡片，不会再被之后的小版本挤掉。点“稍后提醒”后，这些内容下次还在。
- 首次安装引导改为 8 步：欢迎、新建导图（文档树、Dock、块导图）、拖拽文档和块、大纲导图、视图模式、白板、禅模式、继续了解。演示动图分中英两套，跟随界面语言。已经装过插件的用户不会自动弹出，可以点顶栏的 KMind Zen 图标，选「快速开始」查看。

#### 修复

- 禅模式下，收起状态的白板入口也会隐藏。
- 导图只读或正在别处编辑时，仍然可以复制导图镜像块和节点镜像块；插入镜像块仍需要导图可编辑。

#### 优化

- 导图打不开时，失败页和诊断写明真实原因，例如主文件损坏、根节点对不上、由更新的版本创建；以前这些情况常被笼统地归为同一种错误。
- 发送诊断时：诊断里包含原始报错、文件路径和目录列表；默认附带整个项目和它引用的资源，可以取消勾选；已激活授权时自动附带授权信息，方便我们联系你，没有授权时需要填写联系邮箱，邮箱只记在本机。

## 0.47.0 - 2026-11-26

### English

#### New

- Whiteboard: on the same canvas as your mind map, handwrite notes (pen and highlighter, pressure-sensitive with a pen tablet or stylus), add sticky notes, draw rectangles, ellipses and diamonds, write text boxes, place images, and draw arrows.
- Whiteboard arrows can connect to mind map nodes and follow them when the nodes move; double-click an arrow to add a text label.
- Whiteboard shortcuts for flow: switch tools with a single key, lock a tool to keep drawing, press Tab to create the next sticky note, erase whole strokes, and have the style panel remember your last style.
- Copy a whiteboard selection as an image; exported images include whiteboard content.
- Project search finds text on the whiteboard, in sticky notes, shapes, text boxes and arrow labels.
- Copy a mind map branch and paste it onto the whiteboard as text.
- The whiteboard follows the light or dark mode of your theme, and highlighter strokes stay legible in dark mode.
- Outline map: choose “KMind outline map” in the document tree or document menu to open a list-based SiYuan document as a mind map, with the map on the left and the document on the right. Editing, adding, dragging, indenting and collapsing in the map write straight back to the document, and undo restores the map and the document together. Supports editing inside nodes, layout direction, built-in themes, node colors, summaries and relationship lines, and also works on phones. Requires SiYuan 3.7.0 or later.
- When a map fails to open, you can choose to send diagnostic information, or export a diagnostic package as a ZIP and pass it to us yourself.

#### Fixes

- After starting a relationship line, the first click on the target node now connects it (previously the first click only selected the node, and the next click added an extra line).
- Arrow keys combined with Alt, Shift, Ctrl or Cmd on the canvas now go to keyboard shortcuts instead of moving the selection: Alt+↑/↓ moves nodes and Alt+←/→ collapses or expands them.
- Fix some valid older map files (with legacy collaboration data, exported packages without an asset list, or large maps) being wrongly rejected when opening or importing them.
- Fix the map context menu extending beyond the canvas or being covered by the canvas toolbar; submenus no longer stay where they were when the menu is reopened.
- Fix MOC maps not collapsing or expanding.
- Fix the dock being unable to open or create maps on phones running SiYuan earlier than 3.8.2.
- Fix SiYuan editors inside block cards, document cards and outline maps not being fully destroyed after closing on SiYuan 3.8.6 phones and tablets.
- Fix block map previews in documents possibly showing unsaved edits or outdated content; previews are now generated from the saved version, including the last save before the tab closes.
- Plugin dialogs and messages now follow the SiYuan interface language instead of the system language.

#### Improvements

- Raise the size limit for opening, restoring and migrating a single map file to 250 MiB.
- Maps are now saved as plain map data (JSON) with atomic writes, so large maps save faster and files are smaller; nothing is written while a sync is in progress.
- When the same map is open in several windows, split panes or floating windows, only one place can edit it; the others are read-only and refresh after each save.
- When a save finds the map changed elsewhere, both versions are stored in history first, and then you can choose Reload, Overwrite, Save as copy or Later.
- Open maps are checked right after a SiYuan sync finishes: maps without unsaved edits load the new version, and maps with unsaved edits show the conflict dialog immediately.
- Read-only, legacy data and similar notices now appear in a capsule at the top right of the editor.

#### Other

- Phones, tablets and other touch devices show whiteboard content but do not offer whiteboard editing.
- A whiteboard created by a newer version that this version cannot read opens read-only, and the other maps in the same project stay editable.
- The minimum SiYuan version is raised from 3.0.0 to 3.1.0.
- Important: update every device that syncs the same workspace at the same time. A map is migrated to the new format the first time it is saved, and its original file is backed up to history and pinned beforehand. After migration, older plugin versions stop when they open the map and do not write to it: 0.41.0 to 0.46.0 show that the map needs a safety check, and 0.40.0 and earlier show an initialization error. Do not delete map files when an older version suggests it.

### 中文

白板宣传视频：[到 B 站观看](https://www.bilibili.com/video/BV1wp17znEpY/)

#### 新增

- 白板：在导图的同一张画布上手写批注（钢笔、荧光笔，用数位板或触控笔时有压感）、贴便签、画矩形 / 椭圆 / 菱形、写文字框、放图片、画箭头。
- 白板箭头可以连到导图节点，拖动节点时箭头跟着走；双击箭头可以加文字标签。
- 白板效率操作：单键切换工具、锁定工具连续画、Tab 连续新建便签、整笔橡皮、样式面板记住上次的样式。
- 白板选区可以复制为图片，导出图片时包含白板内容。
- 项目搜索可以搜到白板里的文字（便签、形状、文字框、箭头标签）。
- 复制导图分支，粘贴到白板上变成一段文字。
- 白板跟随主题明暗，深色模式下荧光笔依然清晰。
- 大纲导图：在文档树或文档菜单里选“KMind 大纲导图”，把以列表为主的思源文档打开为导图，左边是导图，右边是文档。在导图里编辑、新增、拖动、缩进、折叠，会直接写回文档；撤销时导图和文档一起恢复。支持节点内直接编辑、布局方向、内置主题、节点颜色、概要与关联线，手机上也能用。需要思源 3.7.0 及以上。
- 导图打不开时，可以自愿发送诊断信息，或把诊断包导出为 ZIP 再自己转交给我们。

#### 修复

- 开始画关联线后，第一次点目标节点就能连上（以前第一次只会选中，下一次点击会多连一条）。
- 画布上 Alt / Shift / Ctrl / Cmd + 方向键交给快捷键处理：Alt+↑/↓ 移动节点，Alt+←/→ 折叠或展开，不再被当成移动选中。
- 修复部分合法的旧导图文件（旧协作数据、缺资源清单的导出包、体积较大的导图）打开或导入时被误拦的问题。
- 修复导图右键菜单超出画布或被画布工具栏挡住的问题；关闭后再打开时，子菜单不再停在上次的位置。
- 修复 MOC 导图不能折叠和展开的问题。
- 修复思源 3.8.2 以前的手机上，侧栏无法打开或新建导图的问题。
- 修复思源 3.8.6 的手机和平板上，块卡、文档卡、大纲导图里的思源编辑器关闭后没有完整销毁的问题。
- 修复文档里的块导图预览可能带上未保存的修改或旧内容的问题；现在按已保存的版本生成，关闭标签页前的最后一次保存也会进入预览。
- 插件的对话框和提示现在跟随思源界面语言，不再跟随系统语言。

#### 优化

- 打开、恢复和迁移的单个导图文件上限提高到 250 MiB。
- 导图改为只保存正文 JSON 并原子写入，大导图保存更快、文件更小；同步进行中不写入。
- 同一张图在多个窗口、分屏或浮窗中打开时只有一处可编辑，其余只读并在每次保存后自动刷新。
- 保存时发现导图已在别处被修改，先把两边的版本存入历史，再让你选择重载、覆盖、另存副本或稍后。
- 思源同步完成后立即检查打开中的导图：没有未保存修改的直接载入新版本，有未保存修改的马上弹出冲突框。
- 只读、旧数据等提示移到编辑器右上角的胶囊里。

#### 其它

- 手机、平板等触屏设备只显示白板内容，不提供白板编辑。
- 由更新版本创建、当前版本读不懂的白板会以只读方式打开，同一项目里的其它导图照常编辑。
- 最低思源版本从 3.0.0 提高到 3.1.0。
- 重要：请同时更新所有同步同一工作空间的设备。导图第一次保存时会迁移成新格式，迁移前原文件会置顶备份到历史。迁移后，旧版插件打开这张图只会停住、不会写入：0.41.0 到 0.46.0 显示“需要先做安全检查”，0.40.0 及更早显示初始化失败。请不要按旧版的提示删除导图文件。

## 0.46.0 - 2026-09-27

### English

#### Fixes

- Fix possible crashes when continuing to edit and save some large mind maps after reopening them.
- Fix autosave completion potentially overwriting nodes added, text edited, or content being typed while the save was in progress.
- Fix subsequent saves potentially failing after repeated edits to some mind maps with embedded images.

#### Improvements

- Reduce redundant file reads and asset checks during saving to lower save overhead.
- Improve preview refresh during consecutive saves to reduce redundant processing of outdated preview tasks.

### 中文

#### 修复

- 修复部分大导图在重新打开后继续编辑、保存时可能闪退的问题。
- 修复自动保存完成时，可能覆盖保存期间新增的节点、已修改的正文或正在输入内容的问题。
- 修复部分含内嵌图片的导图在连续编辑后，后续保存可能失败的问题。

#### 优化

- 减少保存过程中重复的文件读取与资源检查，降低保存开销。
- 优化连续保存时的预览刷新，减少过期预览任务的重复处理。

## 0.45.0 - 2026-09-27

### English

#### Fixes

- Fix delayed outline updates after expanding by level, undoing, or redoing, and inconsistent collapsed states across map, outline, and split views.
- Fix some node styles not refreshing promptly after switching between light and dark themes.
- Fix the context menu opening unexpectedly while panning the canvas with the right mouse button, and incorrect context menu behavior after dragging.
- Fix incorrect export dimensions, text wrapping, and clipping that could occur when a mind map tab is hidden or during consecutive exports.
- Fix shortcuts such as delete, undo, and zoom sometimes becoming unresponsive after selecting a node or summary in a document tree mind map.
- Fix document content being overwritten during asynchronous block mind map creation, and prevent accidental deletion of the source project when the document update result is uncertain.
- Fix incorrect update times shown in document cards and document search results.
- Fix official theme names and source labels not being properly localized when creating mind maps in the English interface.
- Fix default titles for new child documents in MOC document trees not following the plugin language.

#### Improvements

- Improve feedback for Copy as Image with image generation progress, copy success messages, and clipboard restriction notices.
- Show only the current platform's keyboard shortcuts in context menus to leave more room for menu labels.
- Adjust the size of the map, outline, and split view buttons to better fit the toolbar.
- Generate an actual mind map preview when creating a block mind map, replacing the fixed placeholder image.

#### Other

- Add animated feature demos to the plugin README pages.

### 中文

#### 修复

- 修复大纲模式按层级展开、撤销和重做后显示未及时更新，以及导图、大纲、分屏之间折叠状态不一致的问题。
- 修复切换明暗主题后，部分节点样式未及时刷新的问题。
- 修复右键拖动画布时意外弹出菜单，以及拖动后右键菜单响应异常的问题。
- 修复导图标签页隐藏或连续导出时，可能出现的导出尺寸异常、文字换行和裁剪问题。
- 修复文档树导图选中节点或概要后，删除、撤销、缩放等快捷键可能失效的问题。
- 修复块导图异步创建期间的正文覆盖问题，并避免在正文提交结果不明确时误删源项目。
- 修复文档卡和文档搜索结果中的更新时间显示异常。
- 修复英文界面中新建导图的官方主题名称、来源标签未正确本地化的问题。
- 修复 MOC 文档树新建子文档的默认标题未跟随插件语言的问题。

#### 优化

- 完善“复制为图片”的状态反馈，显示图片生成进度、复制成功及剪贴板受限提示。
- 右键菜单仅显示当前平台的快捷键提示，减少对菜单标题的挤占。
- 调整导图、大纲和分屏切换按钮的尺寸，使其与工具栏更协调。
- 新建块导图直接生成真实导图预览，替换原先的固定占位图片。

#### 其它

- 插件说明页补充功能演示动图。

## 0.44.0 - 2026-09-17

### English

#### New

- Add outline mode on mobile, accessible from the top-left corner of the mind map.
- Add SiYuan interface entry options to global settings: show the document tree KMind menu directly, place it in the Plugins submenu, or hide it.
- Allow hiding the document-to-mind-map shortcut button while keeping the command available through the document's More → Plugins menu.
- Allow temporarily hiding SiYuan's bottom navigation bar in mobile document tree mind maps to make more room for editing, with an entry to restore it.

#### Fixes

- Fix a possible blank screen when saving an edited note or clicking outside to close it, on both desktop and mobile.
- Fix scrolling issues in the mobile tools and project settings panels that could leave some options clipped.

#### Improvements

- Simplify the mobile header and bottom toolbar, and display save status separately at the top right to reduce canvas obstruction.
- Show common actions according to browsing, node selection, and editing states, with less frequent actions organized in a grouped tools panel.
- Reduce header space and improve keyboard editing actions in mobile outline mode, including continuous insertion of sibling and child nodes.
- Improve edit commit checks when switching between map and outline views, preserving the current editing state if input is unfinished or a commit fails.
- Prefer SiYuan's official API for the document-to-mind-map shortcut button while retaining compatibility with older versions.

### 中文

#### 新增

- 移动端新增大纲模式，可在导图左上角切换。
- 全局设置新增“思源界面入口”选项，支持将文档树 KMind 菜单直接显示、收起到“插件”菜单或隐藏。
- 支持隐藏文档转导图快捷按钮，隐藏后仍可通过文档“更多 → 插件”菜单使用。
- 移动端文档树导图支持临时隐藏思源底部导航栏，为编辑留出更多空间，并提供恢复入口。

#### 修复

- 修复编辑备注后，保存或点击外部关闭时可能导致界面白屏的问题，覆盖桌面端和移动端。
- 修复移动端工具面板、项目设置面板无法正常滚动，部分选项被裁剪的问题。

#### 优化

- 精简移动端顶部信息和底部工具栏，将保存状态独立显示在右上角，减少画布遮挡。
- 根据浏览、节点选择和编辑状态展示常用操作，低频功能集中到分组工具面板。
- 优化移动端大纲的顶部占位和键盘编辑操作，支持连续添加同级、子级节点。
- 完善导图与大纲切换时的编辑提交检查，输入尚未完成或提交失败时保留当前编辑状态。
- 文档转导图快捷按钮优先使用思源官方接口，同时保留旧版本适配。

## 0.43.0 - 2026-09-16

### English

#### New

- Add horizontal and vertical timeline layouts.
- Add left- and right-facing fishbone layouts with support for multi-level nodes and summaries.
- Add environment capability notices that explain the reason and suggest access methods when required validation capabilities are unavailable, such as when accessing via plain HTTP.

#### Fixes

- Fix layout settings such as compact density and node spacing not being restored correctly when reopening some mind maps.
- Fix layout density changes sometimes having no effect unless another option was selected first.
- Fix the keyboard editing accessory bar sometimes remaining visible after finishing note editing on mobile.
- Fix node mirrors sometimes failing to display due to a cloning error during initialization or refresh.
- Fix some node and note editing entry points failing to bring up the soft keyboard on native HarmonyOS.
- Fix some older mind maps failing to open correctly because of legacy file and image validation metadata.

#### Improvements

- Improve on-demand loading of image display resources to reduce unnecessary requests for off-screen nodes.
- Improve viewport adjustment during mobile editing to reduce obstruction of the content being edited by the soft keyboard and editing accessory bar.
- Improve import compatibility for some older mind map files to reduce incorrect blocking caused by legacy validation metadata.
- Improve the performance of reading the Dock mind map list.
- Reduce duplicate resource reads when opening mind maps containing images.
- Improve upgrade protection for older mind maps: opening does not automatically rewrite the original file, and an original project backup is retained before the first migration save.

### 中文

#### 新增

- 新增横向、纵向时间轴布局。
- 新增左右两种鱼骨图布局，支持多级节点和概要。
- 增加运行环境能力提示：通过普通 HTTP 等环境访问、缺少必要校验能力时，明确说明原因及建议的访问方式。

#### 修复

- 修复部分导图重新打开后，紧凑密度、节点间距等布局设置未正确恢复的问题。
- 修复部分情况下切换布局密度没有反应，需要先切换其他选项的问题。
- 修复移动端备注结束编辑后，键盘编辑附件栏可能残留的问题。
- 修复节点镜像初始化或刷新时，可能出现克隆错误而无法显示的问题。
- 修复原生鸿蒙端编辑节点、备注时，部分入口无法唤起软键盘的问题。
- 修复部分旧版导图因历史文件及图片校验信息而无法正常打开的问题。

#### 优化

- 优化图片显示资源的按需加载，减少屏外节点不必要的资源请求。
- 优化移动端编辑时的视口避让，减少软键盘和编辑附件栏遮挡正在编辑内容的情况。
- 改善部分旧版导图文件的导入兼容性，减少历史校验信息导致的误拦截。
- 优化 Dock 导图列表读取性能。
- 减少打开含图片导图时的重复资源读取。
- 完善旧版导图升级保护：打开时不自动改写原文件，首次迁移保存前保留原始项目备份。

## 0.42.0 - 2026-09-14

### English

#### New

- Add a “WebView compatibility rendering” toggle to improve misaligned images, cloze content, and other node content on some mobile devices. Disabled by default. Access it from the toolbar below the mind map in mobile mode → WebView compatibility rendering.

#### Fixes

- Fix an issue that could cause “Save as template” to fail.
- Fix document cards potentially becoming blank after switching display modes due to preview generation during saving.

### 中文

#### 新增

- 新增“WebView 兼容渲染”开关，用于改善部分移动设备中图片、挖空等节点内容的显示错位。默认关闭，入口：移动端模式下导图下方工具栏 → WebView 兼容渲染

#### 修复

- 修复“保存模板”可能失败的问题
- 修复文档卡切换显示模式后，可能因保存预览而出现内容空白的问题。


## 0.41.1 - 2026-09-11

### English

#### Improvements

- Improve compatibility between the KMind Zen toolbar and the new mobile toolbar introduced in SiYuan 3.8.2+.

### 中文

#### 优化

- 优化kmind zen 工具栏与思源 3.8.2+ 新增的移动工具栏的兼容问题

## 0.41.0 - 2026-09-11

### English

#### New

- Add formula shortcuts: type or paste $...$ in node content and notes to create inline formulas, or use $$...$$ in a standalone paragraph to create block formulas.
- Provide a Backup & Recovery Toolkit at the bottom of the history panel to help export backup mind maps where possible when disk issues, sync issues, or other problems occur. Reminder: your data is invaluable—please back up your local knowledge base regularly.

#### Fixes

- Fix relationship lines not updating their preview in real time when adjusted by dragging.
- Fix selection loss and interaction issues that could occur when cancelling, switching, or closing the rich-text color picker.

#### Improvements

- Improve text and background color selection with a compact preset palette, options to clear colors, and access to more colors.
- Improve Chinese and English labels and hints for rich-text toolbars, node content, and note editing.

### 中文

#### 新增

- 支持公式快捷输入：在节点正文和备注中输入或粘贴 $...$ 转换为行内公式，独占段落的 $$...$$ 转换为块公式
- 历史版本面板底部提供“备份与恢复工具包”，在遇到磁盘、同步或其他问题时，帮助尽可能地导出导图备份。提示：数据无价，请定期备份本地知识库。

#### 修复

- 修复拖拽调整关联线时，线条未实时更新预览的问题。
- 修复富文本颜色选择器在取消、切换或关闭时可能出现的选区丢失与交互异常。

#### 优化

- 优化文字颜色和背景色选择，提供紧凑预设色板，支持清除颜色和选择更多颜色。
- 完善富文本工具栏、节点正文和备注编辑相关的中英文提示。


## 0.40.0 - 2026-08-31

### English

- Add one-click subdocument splitting. Open the KMind icon in the top-right corner of a document, choose Heading Outline, then Split into Subdocuments. KMind Zen will split the main document into a hierarchy of SiYuan subdocuments based on its headings and automatically open MOC mode. Give it a try!
- Fix canvas zoom or pan failing when the wheel is over a regular node, summary, or relationship line.
- Fix the previous node remaining active after creating a node with Tab or Enter.
- Fix drag gestures sometimes creating a new root node accidentally and improve the feel of dragging.
- Fix the wheel intermittently stopping over blank canvas areas on SiYuan 3.8.x.
- Fix clicking a blank canvas area sometimes failing to clear the active node selection on SiYuan 3.8.x.
- Improve shortcut detection in SiYuan to address intermittent shortcut failures. If you still encounter an issue, please keep the feedback coming.
- Improve interaction isolation between KMind Zen and the SiYuan host page to reduce wheel, selection, and shortcut issues caused by host DOM changes.
- Improve wheel and keyboard event routing between the canvas, node editors, and embedded documents.

### 中文

- 新增一键拆分子文档功能。入口：文档右上角 KMind 图标 → 标题大纲 → 拆分为子文档。点击后可按照标题层级将主文档拆分为带有层级结构的思源子文档，并自动进入 MOC 模式。快去试试吧！
- 修复滚轮位于普通节点、概要或关系线上时无法缩放或平移画布的问题。
- 修复使用 Tab 或 Enter 创建节点后，旧节点仍保持激活的问题。
- 修复拖拽操作可能误触发新根节点创建的问题，并优化拖拽手感。
- 修复思源 3.8.x 中导图画布空白区域滚轮偶尔失效的问题。
- 修复思源 3.8.x 中点击画布空白处有时无法取消节点选中状态的问题。
- 优化思源中的快捷键判定逻辑，尝试修复偶发的快捷键失效问题；如果仍有问题，请继续反馈。
- 改进 KMind Zen 与思源宿主页面的交互隔离，降低宿主 DOM 变化造成滚轮、选区和快捷键异常的概率。
- 改进画布、节点编辑器和内嵌文档之间的滚轮与键盘事件分流。

## 0.39.0 - 2026-08-28

### English

- Improve the visual presentation of save status and related interface feedback.
- Fix an issue where the canvas could become blank after expanding or collapsing nodes in a read-only map.
- Upgrade the core and continue performance improvements.
- Compatibility notice: This release upgrades the core in preparation for upcoming features. The file version of an existing map will be upgraded automatically when it is first edited and saved. After a map has been saved by this version, do not continue editing or saving it with an older plugin, as this may cause map save failures or other compatibility issues.

### 中文

- 优化保存状态等界面的视觉效果。
- 修复只读导图中展开或收缩节点后，画布可能变成空白的问题。
- 升级内核，继续优化性能。
- 兼容性提醒：由于本版本进行了内核升级以适配即将到来的新功能，本版本会在旧导图首次实际编辑并保存时自动升级文件版本。同一导图在新版本保存后，请不要再使用老版本插件继续编辑或保存，否则可能会出现导图保存失败等兼容性问题。

## 0.38.0 - 2026-08-12

### English

- Add cross-map and cross-host node copy and paste for single nodes, multi-selections, and complete node trees.
- Transfer node images, images in content and notes, embedded assets, and image icons into the target map's asset storage.
- Add failure-safe node cut with precise Undo; source nodes are removed only after a complete clipboard write.
- Provide readable rich text and plain text when copying to regular web pages and text editors.
- Validate and atomically import copied resources without leaving partial nodes or orphaned images after failure.
- Move desktop copy, cut, and save feedback into the top-right Zen/read-only mode capsule.
- Fix images disappearing after copying nodes to another SiYuan map and the resulting target-map save failures.

### 中文

- 新增跨导图、跨端节点复制粘贴，支持单节点、多选节点及完整节点树。
- 节点图片、正文图片、备注图片、嵌入资源和图片图标会随节点写入目标导图资源存储。
- 新增失败安全且可精确撤销的节点剪切；只有完整写入剪贴板后才会删除源节点。
- 复制到普通网页和文本编辑器时提供可读的富文本或纯文本内容。
- 粘贴前完整校验并原子导入资源，失败后不留下不完整节点或孤立图片。
- 将桌面复制、剪切和保存反馈整合到右上角禅模式/只读模式胶囊。
- 修复带图片的节点复制到另一张思源导图后图片丢失，并可能导致目标导图保存失败的问题。

## 0.37.0 - 2026-08-11

### English

- Add `[[` shortcuts for SiYuan document references in node and outline content.
- Improve SiYuan document search ranking so exact and title matches appear before path-only matches.
- Improve keyboard, mouse, empty-state, and rapid-input behavior for `/` and `[[` document search.
- Fix parent documents sometimes missing from slash-menu search results when they contain many child documents.

### 中文

- 新增思源文档 `[[` 快捷引用，支持在节点正文与大纲正文中搜索并插入文档链接。
- 优化思源文档搜索排序，精确标题和标题匹配优先于文档路径匹配。
- 完善 `/` 与 `[[` 文档搜索的键盘、鼠标、空结果和快速输入交互。
- 修复母文档拥有大量子文档时，可能无法在斜杠菜单搜索结果中出现的问题。

## 0.36.0 - 2026-08-11

### English

- Upgrade KaTeX to version 0.18.4.
- Add comprehensive formula autocomplete with around 1,022 completion candidates.
- Add case-sensitive formula completion and recognition for `\Gamma`, `\gamma`, and other commands and environments.
- Improve Tab navigation for multi-argument formulas, including Shift+Tab to return to the previous argument.
- Disable browser spell checking in formula inputs to prevent irrelevant spelling underlines on LaTeX commands.
- Improve visual feedback when dragging outline rows onto mind map nodes.

### 中文

- 升级 KaTeX 版本至 0.18.4。
- 新增更完善的公式自动补全，提供约 1022 个补全候选。
- 完善大小写敏感的公式补全与识别，例如 `\Gamma`、`\gamma`，以及其它命令和环境。
- 优化多参数公式的 Tab 导航，并支持使用 Shift+Tab 返回上一个参数。
- 关闭公式输入框的浏览器拼写检查，避免 LaTeX 命令出现无关的拼写波浪线。
- 优化大纲行拖拽到导图节点时的视觉交互效果。

## 0.35.0 - 2026-08-11

### English

- Add syntax hints and common syntax options to the formula editor.
- Add smart avoidance to the formula editor.
- Improve the responsiveness and feel of formula editing. If it still feels off, please keep the feedback coming—thank you!
- Improve formula syntax validation.
- Improve outline performance.
- Fix incorrect rendering of the not-equal sign in formulas.
- Update and upgrade the core as whiteboard feature development nears completion.
- Refactor the core for code quality and better performance.
- The standalone KMind Zen desktop app is now available on the Mac App Store. Search for "KMind Zen" to download it; signing in with a Founders Pass automatically unlocks the lifetime edition.

### 中文

- 公式编辑器新增语法提示与常用语法选项。
- 公式编辑器新增智能避让。
- 优化公式编辑器手感；如果仍有手感问题，请继续反馈，多谢～～
- 优化公式编辑语法检测。
- 优化大纲性能。
- 修复公式不等号渲染错误的问题。
- 更新并升级内核版本，白板功能开发已接近尾声。
- 内核质量性重构，优化性能。
- KMind Zen 独立客户端现已上架 Mac App Store，欢迎搜索 "KMind Zen" 下载体验；使用创始者通行证登录后可自动解锁永久版。

## 0.34.0 - 2026-07-16

### English

- Add image paste support to node content and outline rows, with drag-to-resize controls.
- Add image paste support to notes.
- Add drag-to-resize support for the notes popover.
- Add a global default density setting for newly created mind maps, with Compact, Default, and Spacious options under Settings → General → New mind map defaults.
- Add a global opening-position setting for newly created SiYuan child documents and document-tree maps, with Current tab, Right split, and Bottom split options under Settings → General → New mind map defaults → General defaults.
- Improve outline editing so pressing Enter on a root row creates a child node instead of another root node.
- Keep the notes action buttons anchored to the bottom of the popover.
- Fix the notes Save button having no effect when clicked.

### 中文

- 新增节点正文与大纲行图片粘贴功能，支持拖拽调整图片大小。
- 新增备注区图片粘贴功能。
- 新增拖拽调节备注框大小。
- 新增新建导图默认密度全局配置，可选择紧凑、默认、舒展；入口：设置 → 常规 → 新建导图默认值。
- 新增创建文档后打开位置全局配置，用于控制创建思源子文档或文档树导图后的默认打开位置，可选择当前页、右侧、下方；入口：设置 → 常规 → 新建导图默认值 → 通用默认值。
- 优化大纲输入体验，在根节点按下 Enter 后默认创建子节点，而非新根节点。
- 优化备注悬浮窗布局，底部操作按钮始终贴底显示。
- 修复点击备注保存按钮没有响应的问题。

## 0.33.0 - 2026-07-13

### English

- Improve import handling with stricter filtering of invalid rich-text content.
- Improve import speed for large projects and preview refresh performance.
- Fix invalid node content preventing the outline from initializing.
- Fix the outline becoming unresponsive after expanding nodes.

### 中文

- 优化导入，更严格地过滤非法富文本内容。
- 优化大项目导入速度与预览图刷新性能。
- 修复非法节点内容导致大纲初始化失败的问题。
- 修复展开节点后大纲卡住的问题。

## 0.32.0 - 2026-07-08

### English

- Add the brace edge style for all current layouts.
- Add `.md`, `.opml`, `.txt`, and `.mm` (FreeMind) file import support.
- Add `.md`, `.opml`, `.mm`, and `.xmind` file export support.
- Remove the not-yet-adapted lecture export options.
- Fix partial feature failures in the new plugin (0.31.0+) on older SiYuan versions (3.6.5 and below).
- Update the core version to prepare for upcoming whiteboard elements.
- Improve core performance.

### 中文

- 新增大括号连线风格，当前的布局方式均可用。
- 新增 `.md`、`.opml`、`.txt`、`.mm` (FreeMind) 文件格式导入支持。
- 新增 `.md`、`.opml`、`.mm`、`.xmind` 文件格式导出支持。
- 移除暂未完全适配的知识讲义系列导出支持项。
- 修复新插件 (0.31.0+) 在老思源版本（3.6.5 及以下）部分功能失效的问题。
- 升级内核版本，为即将到来的白板元素做准备。
- 优化内核性能。

## 0.31.0 - 2026-07-03

### English

- Add node drag alignment guides.
- Integrate with SiYuan Agent. SiYuan Agent can now create dock maps and operate open document-tree maps and dock maps, including continuing nodes, appending nodes, and inserting new node trees. Agent node deletion is not open yet and will be enabled after more testing. Please back up your maps before using Agent operations.
- Update the core version to prepare for upcoming whiteboard elements.

### 中文

- 新增节点拖拽对齐辅助线。
- 对接思源 Agent，现在思源 Agent 能够直接创建 Dock 栏导图，直接操作打开的文档树导图和 Dock 栏导图啦，支持续写节点、追加节点、插入新的节点树等操作。当前还未开放 Agent 删除节点功能，会在之后测试完善后开放；Agent 操作导图请注意备份哦。
- 升级内核版本，为即将到来的白板元素做准备。

## 0.30.0 - 2026-06-29

### English

- Add a Wheel behavior setting under Canvas interaction.
- Support direct wheel zoom, wheel panning with `Ctrl/Cmd` wheel zoom, and disabled wheel zoom.
- In wheel panning mode, vertical wheel pans up/down, horizontal wheel or `Shift + vertical wheel` pans left/right, and `Ctrl/Cmd + wheel` zooms.
- Keep the default wheel behavior as direct zoom.

### 中文

- 在画布操作习惯中新增“滚轮行为”设置。
- 支持直接缩放、滚轮平移并按 `Ctrl/Cmd` 缩放、关闭滚轮缩放三种模式。
- 在滚轮平移模式下，纵向滚轮上下平移，横向滚轮或 `Shift + 纵向滚轮` 左右平移，`Ctrl/Cmd + 滚轮` 缩放。
- 默认滚轮行为仍保持直接缩放。

## 0.29.0 - 2026-06-28

### English

- Add Tree Up and Tree Down layouts.
- Add the minimal Ink Branch theme.
- Add the Branch Line edge style, now also available in Theme Designer.
- Update the core layout engine.

### 中文

- 新增布局：向上树状图 & 向下树状图。
- 新增简洁主题：墨线枝干。
- 新增连线风格：枝干线，该风格在主题设计器中也能用啦～
- 更新内核布局引擎。

## 0.28.0 - 2026-06-27

### English

- Add Add Parent to the node context menu and shortcut settings.
- Add Move Node Up and Move Node Down with `Alt/Option+Up` and `Alt/Option+Down`.
- Add Collapse and Expand shortcuts: `Alt/Option+Left` and `Alt/Option+Right`.
- Update the core version.

### 中文

- 新增节点右键菜单「添加父节点」与对应快捷键配置。
- 新增上移节点、下移节点功能，快捷键为 `Alt/Option+Up`、`Alt/Option+Down`。
- 新增收缩、展开节点快捷键：`Alt/Option+Left`、`Alt/Option+Right`。
- 更新内核版本。

## 0.27.0 - 2026-06-26

### English

- Allow KMind mindmap documents to be dragged into a map as SiYuan document links: blank canvas creates a regular link node, while regular nodes receive external links.
- Add SiYuan notifications after successful KMind mindmap document drops.
- Improve SiYuan block-link paste so blank-canvas link nodes and empty target nodes use readable SiYuan block text while existing node text is preserved.

### 中文

- 允许把 KMind 导图文档拖入导图并作为思源文档外链引用：空白画布创建普通链接节点，普通节点追加外链。
- KMind 导图文档拖入成功后新增思源通知交互。
- 优化思源块链接粘贴，空白画布创建的链接节点和空白正文节点会使用可读的思源块文本，同时保留已有节点正文。

## 0.26.0 - 2026-06-25

### English

- Refine SiYuan drag-and-drop semantics: blank canvas creates document or block cards, existing nodes receive SiYuan links, and `Alt/Option` keeps the card-child path available.
- Add smart paste for `siyuan://blocks/<id>` links so copied SiYuan block links can be appended directly to selected map nodes.
- Add right-button canvas panning in Select-first mode while keeping middle-button panning available.
- Improve MOC document-tree refresh behavior so rename, move, delete, and external refreshes keep the current view and selected node when possible.

### 中文

- 优化思源拖拽语义：拖到空白创建文档卡或块卡，拖到已有节点添加思源链接，`Alt/Option` 仍保留创建卡片子节点的能力。
- 新增 `siyuan://blocks/<id>` 智能粘贴，复制思源块链接后可直接粘贴到选中节点追加外链。
- 选择优先模式下新增右键拖动画布，并保持中键拖动画布可用。
- 优化 MOC 文档树刷新体验，重命名、移动、删除和外部刷新后尽量保留当前视角和选中节点。

## 0.25.0 - 2026-06-25

### English

- Add the update dialog and official changelog so users can view the current release and past updates.
- Remove the plugin-side `Ctrl/Cmd+N` default shortcut to avoid overriding SiYuan or system new-item behavior.

### 中文

- 新增更新日志弹框与官网更新日志，支持查看本次更新内容和以往更新。
- 移除插件端 `Ctrl/Cmd+N` 默认快捷键，避免覆盖思源或系统的新建行为。

## 0.24.0 - 2026-06-23

### English

- Rework node editing into true in-place editing, keeping the editing area inside the node body for a smoother and more stable experience.
- Improve editing interaction and performance, especially around first-line input, multi-line growth, zoom, and mixed text sizes.
- Fix edge cases where exported PNG or SVG files could clip node body text.
- Disable spell checking in node body editing, notes, and Outline mode to reduce browser or host writing-assistant interference.

### 中文

- 重构节点编辑体验，支持真正的原地编辑，编辑区保持在节点正文内部，交互更稳定顺滑。
- 优化首行输入、多行增长、缩放和混合字号等场景下的编辑交互与性能。
- 修复极端情况下导出 PNG 或 SVG 时节点正文被截断的问题。
- 关闭节点正文、备注和大纲编辑中的拼写检查，减少浏览器或宿主写作辅助对导图编辑的干扰。

## 0.23.0 - 2026-06-22

### English

- Add node width resize handles so node content width can be adjusted directly on the canvas.
- Improve edge-case node width measurement to prevent node content from being clipped in dense text, formula, inline code, and export scenarios.

### 中文

- 新增节点宽度拖拽手柄，可在画布中直接调整节点内容宽度。
- 优化极端内容下的节点宽度测量，减少密集文本、公式、inline code 和导出场景中的节点内容裁剪问题。

## 0.22.0 - 2026-06-20

### English

- Add Outline and Split modes alongside the map view.
- Edit the same mind map as a continuous outline while keeping selection, rich text, summaries, icons, and shortcuts synchronized with the map.
- Drag nodes between the map and outline in Split mode, including outline-to-map and map-to-outline moves.

### 中文

- 新增大纲与分屏模式，可在导图、大纲、分屏之间切换。
- 同一份导图可在连续大纲中编辑，选中、富文本、概要、图标和快捷键与导图保持同步。
- 分屏模式支持导图节点与大纲双向拖拽，可从大纲拖到导图，也可从导图拖回大纲。

## 0.21.0 - 2026-06-14

### English

- Improve the node relationship line editor and smart avoidance behavior.
- Add three relationship line types: straight, orthogonal, and rounded orthogonal.

### 中文

- 优化 节点关联线 编辑器，优化智能避让功能。
- 新增三种关联线类型：直线，正交连线，圆角正交连线。

## 0.20.0 - 2026-06-12

### English

- Add node sub-documents for document-tree maps. Use the node context menu or `Ctrl/Cmd+Alt+Shift+D` to create a SiYuan child document and open it on the right.
- Fix the Todo context-menu shortcut hint.

### 中文

- 文档树导图新增节点子文档，可通过节点右键或 `Ctrl/Cmd+Alt+Shift+D` 创建思源子文档，并自动在右侧打开。
- 修复待办右键菜单快捷键提示。

## 0.19.0 - 2026-06-12

### English

- Add right-click actions to expand a node or the current map to 1-6 levels.
- Add quick expand/collapse actions for node subtrees and the current map.
- Keep the current-map menu switching between collapse and expand after the map is collapsed.

### 中文

- 新增右键按层级展开，可将节点或当前导图展开到 1-6 层。
- 新增节点子树和当前导图的快速展开 / 收起入口。
- 当前导图收起后，右键菜单会自动切换为展开当前导图。

## 0.18.0 - 2026-06-11

### English

- Add a global block map preview clarity setting for the PNG preview shown inside SiYuan documents.
- Keep the default at Small (1x), with optional Clear (2x), HD (3x), and Ultra (4x) preview generation for users who want sharper block map previews.
- Warn when choosing higher clarity that browser canvas limits may cause preview generation to fail on large maps; this only affects the preview image and does not affect saving the editable mind map source.

### 中文

- 新增块导图 PNG 预览图清晰度全局设置，可调整思源正文中块导图图片预览的清晰度。
- 默认仍保持小图 (1x)，也可按需选择清晰 (2x)、高清 (3x) 或超清 (4x)。
- 选择更高清晰度时会提示浏览器画布限制风险；如果大导图生成预览图失败，只影响预览图生成，不影响可编辑导图源数据保存。

## 0.17.1 - 2026-06-11

### English

- Fix an issue where editing a block map did not refresh the document preview after external image organizers moved the block map preview image into an `assets` subfolder.

### 中文

- 修复使用外部图片整理工具将块导图预览图移动到 `assets` 子目录后，编辑块导图但正文预览不刷新的问题。

## 0.17.0 - 2026-06-03

### English

- Improve the Dock maps panel so it feels closer to a native SiYuan dock, including a real panel minimize button.
- Replace Dock text actions with accessible SiYuan icon buttons for new, refresh, copy link, rename, and delete.
- Keep row actions compact on desktop with hover and keyboard-focus reveal, while keeping them always visible on mobile and coarse-pointer devices.
- Let the Dock panel inherit SiYuan's own background for better theme compatibility.

### 中文

- 优化 Dock 导图面板，使其更接近思源原生 Dock 体验，并补齐真正收起面板的缩小按钮。
- 将 Dock 顶部和行内文字操作改为可访问的思源 icon button，覆盖新建、刷新、复制链接、重命名和删除。
- 桌面端行内操作在 hover / 键盘 focus 时显示，移动端和粗指针设备常显。
- Dock 面板背景继承思源宿主背景，适配各种主题。

## 0.16.0 - 2026-06-03

### English

- Add map template support for faster repeatable mind map creation.
- Add theme and template preselection when creating document-tree mind maps.
- Add global defaults for map creation and one-click conversion workflows, so they can start from your preferred default map/template.
- Add in-map interactive guidance from the bottom-right help button: `?` -> `Interactive guide`.
- Save reusable templates from the first button in the left floating toolbar: `Save template`.

### 中文

- 新增导图模板功能，便于复用固定结构快速创建导图。
- 新增创建文档树导图的时候预选主题 & 模板的功能。
- 新增全局配置，可配置创建导图、一键转换导图等流程使用的默认导图 / 模板。
- 新增导图内引导交互，入口：导图内部右下角悬浮工具栏的问号按钮 -> 交互式引导。
- 模板保存入口：导图内部左侧悬浮工具栏第一个按钮 -> 保存模板。

## 0.15.0 - 2026-05-21

### English

- Add a canvas drag habit setting with Pan-first and Select-first modes.
- In Select-first mode, drag blank map space to marquee-select and hold Space while dragging to pan.
- Keep Space reserved for canvas navigation so custom shortcuts do not interfere with panning.

### 中文

- 新增画布拖拽习惯设置，可在平移优先和选择优先之间切换。
- 选择优先模式下，导图空白处左键拖拽框选，按 Space + 左键拖拽平移画布。
- Space 会保留给画布导航使用，避免自定义快捷键影响平移操作。

## 0.14.0 - 2026-05-21

### English

- Add automatic image compression for inserted images in the plugin, enabled by default.
- Add direct node-image resizing.
- Add drag-and-drop node-image positioning across top, bottom, left, and right slots.

### 中文

- 插件端新增插入图片自动压缩配置，默认开启。
- 节点图片新增直接拖动调整大小。
- 节点图片支持拖拽到上、下、左、右方位。

## 0.13.1 - 2026-05-20

### English

- Improve dark-mode editing for nodes and rich-text notes.
- Improve dark-mode adaptation for rich-text toolbar dropdowns, link/cloze/slash/formula popovers, and context-menu scrollbars.
- Improve dark-mode adaptation for relationship-line creation and format-painter cursor-following hints.

### 中文

- 优化 dark 模式下的节点编辑和富文本备注编辑体验。
- 优化富文本工具栏下拉、链接 / 挖空 / 斜杠 / 公式浮层和右键菜单滚动条的 dark 适配。
- 优化关联线添加和格式刷的鼠标跟随提示的 dark 适配

## 0.13.0 - 2026-05-18

### English

- Improve summary node localization and interaction details.
- Add bulk node dragging: after multi-selecting nodes, drag any selected node to move them together.
- Add automatic node centering when a map is first created.

### 中文

- 优化概要节点 i18n 和交互细节。
- 新增批量节点拖拽：多选节点后，按住任意已选中节点即可整体移动。
- 新增初次创建导图时，节点自动居中的功能。

## 0.12.0 - 2026-05-18

### English

- Improve relationship line editing and interactions, with new dashed and dotted line styles.
- Add relationship line color configuration for clearer cross-branch structure.
- Add project-level relationship line settings so maps can keep a consistent relationship style.
- Add relationship line support for summaries.

### 中文

- 优化关联线功能与交互，新增虚线 / 点线样式选择。
- 新增关联线颜色配置，让跨分支关系表达更清晰。
- 新增项目级别关联线配置，便于整张导图保持统一的关联线风格。
- 为概要新增关联线支持。

## 0.11.0 - 2026-05-17

### English

- Add polished PNG export with the currently available clean window frame style.
- Add PNG clarity options in the export dialog so exported images can balance size and sharpness.
- Improve the canvas and node "Copy as image" context menu with visual style previews for original and window-framed images.
- Improve context-menu submenu hover tolerance.

### 中文

- 普通 PNG 导出新增图片美化能力，当前开放简洁窗口外框风格。
- 导出弹窗新增 PNG 清晰度选择，可在文件体积和图片清晰度之间按需取舍。
- 画布和节点右键“复制为图片”升级为带预览的样式选择，支持原图和窗口外框图片。
- 优化右键菜单二级菜单的悬停宽限。

## 0.10.0 - 2026-05-15

### English

- Design and save local KMind Zen themes directly inside the SiYuan plugin.
- Import and export `.kmind-theme.json` packages for offline theme sharing.
- Apply local themes from the map theme popover after saving or importing them.
- Use compact, default, and relaxed project density presets to adjust map spacing quickly.
- Upgrade the shared KMind core to 0.5.0, improve performance, fix theme spacing isolation, and improve core-layout vertical spacing stability.

### 中文

- 可以直接在思源插件中设计并保存本地 KMind Zen 主题。
- 支持导入 / 导出 `.kmind-theme.json` 离线主题分享包。
- 保存或导入本地主题后，可以从导图内主题 Popover 应用到当前项目。
- 项目设置新增紧凑、默认、舒展三档密度预设，用于快速调整导图间距。
- 更新内核至 0.5.0，优化性能，修复主题间距隔离问题，并优化内核布局的纵向间距稳定性。

## 0.9.0 - 2026-05-09

### English

- Add shortcut customization in the SiYuan plugin settings, with changes applying across KMind Zen tabs.
- Rework the SiYuan settings dialog into clearer sections so general options and shortcuts are easier to browse.
- Add a rich-text shortcut reference for node text, notes, and comments.
- Show the current shortcut next to supported context-menu actions, including custom bindings.
- Add more default shortcuts for notes, comments, zoom reset, submaps, and common copy/paste actions.

### 中文

- 新增思源插件全局快捷键配置，修改后会对 KMind Zen 导图标签页统一生效。
- 重构思源设置弹窗，将常规设置和快捷键设置分区展示，浏览更轻松。
- 快捷键面板新增富文本快捷键提示，覆盖节点正文、备注和批注编辑。
- 右键菜单会在对应操作旁显示当前真实快捷键，包括用户自定义后的快捷键。
- 补齐备注、批注、重置缩放、子导图和常用复制粘贴操作的默认快捷键。

## 0.8.0 - 2026-05-08

### English

- Add SiYuan PDF annotation links: copy a PDF annotation in SiYuan, paste it onto a KMind Zen node, and click the PDF icon to jump back to that annotation.
- Support both text annotations and rectangle annotations copied from SiYuan's PDF reader.
- When no node is selected, pasting a PDF annotation now creates a new node with the PDF link.
- Keep legacy KMind PDF annotation links openable in KMind Zen.
- PDF annotation links are not treated as SiYuan block previews, avoiding incorrect hover previews.

### 中文

- 新增思源 PDF 标注链接：在思源 PDF 阅读器复制标注后，可直接粘贴到 KMind Zen 节点，并通过 PDF 图标跳回对应标注。
- 支持思源 PDF 的文字标注和矩形标注复制格式。
- 未选中节点时，粘贴 PDF 标注会自动创建一个带 PDF 链接的新节点。
- 兼容旧 KMind 的 PDF 标注链接，迁移后的导图仍可打开对应标注。
- PDF 标注链接不会被当作思源块预览处理，避免悬浮时出现错误预览。

## 0.7.0 - 2026-05-08

### English

- Add SiYuan mirror blocks: copy a whole map or a selected node from KMind Zen, paste it into normal SiYuan content, and render a read-only live map preview.
- Add SiYuan block maps: insert a KMind Zen map from the slash menu, show it as a native image in the note, and open it from the image action button for editing.
- Block maps export as normal images while still carrying a recoverable KMind Zen map package.
- Refresh mirror blocks after the source map is saved, including documents that contain multiple mirror blocks from the same map.
- Upgrade the shared KMind core to 0.4.0 with a smoother experience for large maps, outline mode, and split mode.

### 中文

- 新增思源镜像块：可以从 KMind Zen 源导图复制整图或选中节点，粘贴到普通思源正文后以只读导图预览呈现。
- 新增思源块导图：可以从斜杠菜单在正文插入 KMind Zen 导图，正文中表现为思源原生图片块，点击图片右上角编辑按钮即可快速编辑。
- 块导图导出思源文档时仍是普通图片，同时图片自身也携带可恢复的 KMind Zen 导图包。
- 源导图保存后镜像块自动刷新；同一文档内放置多个镜像块时，也会同步显示最新内容。
- 将共享 KMind 内核升级到 0.4.0，大图、导图、大纲和分屏体验更顺滑。

## 0.6.0 - 2026-05-03

### English

- Add SiYuan MOC document-tree maps, including document-level MOC mode and notebook-level MOC tabs.
- Support organizing MOC nodes as SiYuan documents: create child documents, rename titles, reorder or move documents, and delete documents after confirmation.
- Show MOC nodes with SiYuan document-tree style icons and document preview links, and keep the SiYuan file tree refreshed after MOC writebacks.
- Add MOC capsule actions for refresh and copying the current MOC map as PNG, with clearer messages for client bitmap limits.
- Make SiYuan doc-to-map and MOC part of the Pro feature set, while keeping Dock maps free.
- Fix MOC menu icon rendering and alignment in SiYuan document and notebook context menus.

### 中文

- 新增思源 MOC 文档树导图，支持文档级 MOC 模式和笔记本级 MOC 标签页。
- 支持在 MOC 中以导图方式整理思源文档：新建子文档、重命名标题、调整顺序或层级，以及二次确认后删除文档。
- MOC 节点改为展示接近思源文档树的图标和文档预览链接，并在写回后刷新思源文件树。
- MOC 胶囊支持刷新和复制当前 MOC 导图为 PNG，并对客户端位图限制给出更准确提示。
- 将思源文档一键转导图和 MOC 纳入 Pro 功能范围，Dock 导图仍保持免费。
- 修复思源文档和笔记本右键菜单中的 MOC 图标渲染与对齐问题。

## 0.5.0 - 2026-05-03

### English

- Redesign the Project Popover with visual layout cards, light/dark theme previews, rainbow edge settings, and background color presets plus custom color input.
- Redesign the root-node theme switching popover with visual layout, theme, and edge route previews, making layout and line style changes easier to compare before applying.
- Localize layout, theme, and edge route display names across the SiYuan plugin UI.
- Upgrade the shared KMind core to 0.3.0 so preview cards and real maps stay aligned on official edge routing behavior.

### 中文

- 重构 Project Popover，改为可视化布局卡片、明暗主题预览、彩虹连线设置、背景色预设和自定义颜色输入。
- 重构根节点“切换主题”Popover，用可视化卡片展示布局、主题和连线路由，方便用户在应用前比较效果。
- 为思源插件界面补齐布局、主题和连线路由的本地化展示名。
- 将共享 KMind 内核升级到 0.3.0，让预览卡片与真实导图在官方连线路由表现上保持一致。

## 0.4.1 - 2026-05-02

### English

- Fix node context menu behavior after multi-selecting nodes: right-clicking an already selected node now keeps the full multi-selection highlighted.
- Make node context menu actions use the node that was right-clicked as their explicit target, including copy, todo, submap, expand, collapse, and SiYuan protocol link actions.
- Keep delete behavior aligned with multi-selection, so deleting from the node context menu still deletes the selected node group.

### 中文

- 修复多选节点后的右键菜单行为：右键某个已选节点时，其它已选节点会继续保持选中态。
- 节点右键菜单现在会以被右键的节点作为明确目标，覆盖复制、待办、子导图、展开、折叠和思源协议链接等操作。
- 保持删除行为与多选语义一致，从节点右键菜单删除时仍会删除当前选中的节点组。

## 0.4.0 - 2026-05-02

### English

- Add one-click SiYuan document map view with full block tree preview and heading outline modes.
- Support creating an editable KMind Zen child document from the current document map view.
- Add the document map capsule controls for mode switching, refresh, return to editor, create map, copy as PNG, and long-running progress feedback.
- Improve full block tree conversion fidelity for rich inline content, lists, images, formulas, tables, blockquotes, callouts, super blocks, and safe fallback cards for complex blocks.
- Allow heading outline nodes to open editable SiYuan Protyle popovers and reorder headings through SiYuan's outline move API.
- Clarify read-only preview boundaries and report oversized PNG copy failures as client bitmap limits instead of clipboard permission errors.

### 中文

- 新增思源文档一键导图视图，支持完整块树预览和标题大纲两种模式。
- 支持将当前文档导图视图创建为可编辑的 KMind Zen 子文档导图。
- 新增文档导图右上角胶囊操作区，支持模式切换、刷新、返回编辑、创建导图、复制 PNG 和耗时进度提示。
- 提升完整块树转换保真度，覆盖行级富文本、列表、图片、公式、表格、引述块、提示块、超级块，以及复杂块的安全回退卡片。
- 标题大纲模式支持打开可编辑的思源 Protyle 浮窗，并通过思源大纲移动 API 写回标题顺序或层级。
- 明确模式一只读预览边界；复制 PNG 过大时提示客户端位图限制，而不是泛化为剪贴板权限问题。

## 0.3.3 - 2026-04-30

### English

- Fix the notes rich text toolbar layering and click behavior in SiYuan.

### 中文

- 修复思源端备注富文本工具栏被遮挡、点击后动作不生效的问题。

## 0.3.2 - 2026-04-30

### English

- Improve SiYuan entry stability after long-running sessions, plugin data sync, and development reloads.
- Fix cases where the KMind Zen dock entry may not appear after the 0.3.1 stability update.

### 中文

- 提升思源长时间运行、同步插件数据或开发重载后的入口稳定性。
- 修复 0.3.1 稳定性更新后，部分情况下 KMind Zen Dock 入口可能不显示的问题。

## 0.3.1 - 2026-04-30

### English

- Fix duplicated KMind Zen topbar and dock icons after SiYuan stays open for a long time, syncs plugin data, or reloads the plugin during development.

### 中文

- 修复思源长时间运行、同步插件数据或开发重载后，顶部栏和 Dock 栏重复出现 KMind Zen 图标的问题。

## 0.3.0 - 2026-04-29

### English

- Add XMind file import support through the shared KMind import flow.
- Support modern `.xmind` files with `content.json`, including topic trees, free topics, multi-sheet projects, notes, labels, hyperlinks, images, relationships, and summaries.
- Report unsupported XMind features before import, and fail clearly for legacy XML, encrypted files, or unsupported zip compression.

### 中文

- 通过共享 KMind 导入流程新增 XMind 文件导入支持。
- 支持现代 `.xmind` 文件中的 `content.json`，包括主题树、自由主题、多画布项目、备注、标签、超链接、图片、关联线和概要。
- 导入前提示暂不支持的 XMind 特性；旧版 XML、加密文件或不支持的 zip 压缩方式会明确失败。

## 0.2.0 - 2026-04-29

### English

- Upgrade the shared KMind core to 0.2.0.
- Fix chemical equation rendering in extreme cases, including mhchem labels that contain CJK text.
- Refresh the SiYuan dock icon with a cleaner host-colored `currentColor` glyph, so it fits better with SiYuan light and dark themes.

### 中文

- 将共享 KMind 内核升级到 0.2.0。
- 修复极端情况下的化学方程式渲染问题，包括 mhchem 条件标签中包含中文时的显示异常。
- 更新思源 Dock 栏图标视觉效果，改为更清爽的 `currentColor` 单色字形，以更好适配思源浅色和深色主题。

## 0.1.0 - 2026-04-04

- Initial public release of KMind Zen for SiYuan.
- Rebuilt the KMind experience from the ground up with a new core, new UI, and a more extensible interaction model.
- Added direct SiYuan integration, including creating mind maps from the document tree, opening maps from the dock, and dragging SiYuan documents or blocks into maps as special cards.
- Introduced the KMind Zen source format with portable `.kmindz.svg` files that remain editable while still being previewable as SVG images.
- Added advanced mapping features such as unlimited summary nesting, cloze nodes and notes, bidirectional links, node comments, multiple hyperlinks per node, rich text editing, multi-root maps, tags, notes, images, TODOs, and relationship lines.
- Improved editing ergonomics with smarter drag-and-drop, a faster formula workflow from the slash menu, enhanced global search, automatic light and dark theme support, and a more polished Zen/read-only mode.
- Enabled permanent SiYuan deep links for both whole maps and individual nodes, making it easier to reference and reopen specific ideas from outside SiYuan.
