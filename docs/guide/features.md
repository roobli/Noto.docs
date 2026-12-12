<!-- Written by scripts/make-site.mjs in the Noto repository, from the app's own sources. Edit those, not this. -->

# What Noto can do

The same list as the guide behind `?` in Noto's title bar, chapter by chapter. Keys are macOS's, with Windows and Linux after the slash where they differ; any of them can be moved in Settings, Shortcuts.

## Tables

Typora’s table keys, drawn live. Pick a row to watch it move, or press Try it here to drive the drawn table with your real keys.

### Enter in a table <Badge type="tip" text="after 0.1.2" />

Moves down the column and selects the cell’s words so typing replaces them. From the last row, leaves the table for the block below or makes a new line at the note’s end.

<kbd>↩</kbd>

### Tab and Shift+Tab

Steps to the next or previous cell with its words selected. Tab from the last cell appends an empty row and puts the caret in its first cell.

<kbd>⇥</kbd> · <kbd>⇧⇥</kbd> / <kbd>Shift+⇥</kbd>

### Up and Down by column

Moves straight to the cell above or below in the same column, never sideways to the next cell along.

<kbd>↑</kbd> · <kbd>↓</kbd>

### Insert Table

Opens the size picker and inserts a table where the caret sits.

<kbd>⌥⌘T</kbd> / <kbd>Ctrl+Alt+T</kbd> Insert Table

### Add Row Below <Badge type="tip" text="after 0.1.2" />

Inserts an empty row under the caret’s and lands in its first cell. Outside a table the same key is a line break.

<kbd>⌘↩</kbd> / <kbd>Ctrl+↩</kbd> Add Row Below

### Delete Row <Badge type="tip" text="after 0.1.2" />

Removes the row and lands at the start of the row that took its place, or the row above when it was the last. Deleting the header promotes the first body row.

<kbd>⇧⌘⌫</kbd> / <kbd>Ctrl+Shift+⌫</kbd> Delete Row

### Move Row <Badge type="tip" text="after 0.1.2" />

Swaps the row up or down past its neighbour while keeping the header on top. On Windows and Linux, Alt+Up and Alt+Down move rows too.

<kbd>⌃⌘↑</kbd> Move Row Up · <kbd>⌃⌘↓</kbd> Move Row Down

### Move Column <Badge type="tip" text="after 0.1.2" />

Moves the column left or right, carrying the header and every cell in it together.

<kbd>⌃⌘←</kbd> / <kbd>Alt+Shift+←</kbd> Move Column Left · <kbd>⌃⌘→</kbd> / <kbd>Alt+Shift+→</kbd> Move Column Right

### Add Row Above &amp; Add Column <Badge type="tip" text="after 0.1.2" />

Inserts a row above or a column before or after the caret. Give any of them a shortcut by clicking Add a key.

### Down / Up at the note’s edge <Badge type="tip" text="after 0.1.2" />

Down from the last row of a table that ends the note makes a plain line below it; Up from the header of one that starts the note makes one above. An empty last line is never saved.

<kbd>↓</kbd> · <kbd>↑</kbd>

### Backspace after a table <Badge type="tip" text="after 0.1.2" />

At the start of the line right after a table, joins its words into the table’s last cell instead of selecting the whole table.

<kbd>⌫</kbd>

### Table toolbar, Delete &amp; Prettify

A table shows its own tools while the caret is in it: column alignment, a row, a column, and away. Prettify lines up CJK and ASCII columns in source.

<kbd>Toolbar</kbd>

## Finding your way

Jump to any note, heading, tag, command or match without taking your hands off the keyboard.

### Quick Open

Quick open. Tab cycles names, folders and the words inside notes; pressing it again opens straight into names.

<kbd>⌘P</kbd> / <kbd>Ctrl+P</kbd> Quick Open

### Quick Open preview &amp; source

Quick open’s preview shows the note as the page shows it, or its source, every line numbered. Move the divider with the bracket keys or drag it; double-click resets it.

<kbd>⌥E</kbd> / <kbd>Alt+E</kbd> · <kbd>⌥[</kbd> / <kbd>Alt+[</kbd> · <kbd>⌥]</kbd> / <kbd>Alt+]</kbd>

### Quick Open queries &amp; creation

Match words in any order, narrow with type:content or scope:folder, paste any full path from disk, or press Shift+Enter on an unmatched name to create a note or folder.

<kbd>type:</kbd> · <kbd>scope:</kbd> · <kbd>/ or ~/</kbd> · <kbd>⇧↩</kbd> / <kbd>Shift+↩</kbd>

### Command Palette

The command palette: every command in the menus, by name or by its menu, with its current key.

<kbd>⇧⌘P</kbd> / <kbd>Ctrl+Shift+P</kbd> Command Palette

### Show Files

Show the file tree, or hide the rail when Files is already in front.

<kbd>⌃1</kbd> / <kbd>Alt+1</kbd> Toggle Sidebar

### Show Outline

The outline in the rail. If you came from Files, pressing the key a second time steps back to Files.

<kbd>⌃2</kbd> / <kbd>Alt+2</kbd> Toggle Outline

### Show Changes <Badge type="tip" text="after 0.1.2" />

The rail’s Changes view, at four scopes: everything uncommitted, the staged part, the unstaged part, or what a commit did, stepping back through history with [ and ]. Rows show lines added and removed; pressing one opens it with its diff, whose bar switches scope too.

<kbd>⌃3</kbd> / <kbd>Alt+3</kbd> Toggle Changes · <kbd>1 2 3 4</kbd> · <kbd>[ ]</kbd>

*The folder is in git.*

### Note Info

Show or hide Note Info on the right (History, Properties, Related, Activity).

<kbd>⌃0</kbd> / <kbd>Alt+0</kbd> Note Info

### Go to Heading

Go to Heading over the page, or type # in Quick Open: lands on the current section and filters headings with ancestor context without changing the rail.

<kbd>⌃O</kbd> / <kbd>Ctrl+Shift+O</kbd> Go to Heading · <kbd>#</kbd>

### Find in Notes

Search the whole vault from the rail, and keep the results while you read.

<kbd>⇧⌘F</kbd> / <kbd>Ctrl+Shift+F</kbd> Find in Notes

### Find &amp; Replace in the note

Find brings each match into view as you type and as Enter, Next and Previous step through them, with Replace when needed.

<kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> Find · <kbd>⌘G</kbd> / <kbd>Ctrl+G</kbd> Find Next · <kbd>⇧⌘G</kbd> / <kbd>Ctrl+Shift+G</kbd> Find Previous · <kbd>⌥⌘F</kbd> / <kbd>Ctrl+Alt+F</kbd> Find and Replace

### Back &amp; Forward

Back and forward along the notes you have read, with status-bar trail marks. On a Mac trackpad, swipe with two fingers as in a browser.

<kbd>⌥⌘←</kbd> / <kbd>Ctrl+Alt+←</kbd> Back · <kbd>⌥⌘→</kbd> / <kbd>Ctrl+Alt+→</kbd> Forward · <kbd>Two fingers ← →</kbd>

### Browse Tags

Browse tags, most used first, with the notes of the tag under the cursor beside them. Right goes to the notes; Left comes back.

<kbd>⌥⇧⌘T</kbd> / <kbd>Ctrl+Alt+Shift+T</kbd> Browse Tags

### Wiki links

Typing two brackets asks which note you mean and writes the link where they are. Inside tables, [[target|label]] stays in one cell.

<kbd>[[</kbd>

### Page &amp; sheet width

Narrow or widen the page column while writing, or step Quick Open, this guide, Browse Tags and the command palette through four widths.

<kbd>⌘[</kbd> / <kbd>Ctrl+[</kbd> Narrower · <kbd>⌘]</kbd> / <kbd>Ctrl+]</kbd> Wider

## Writing &amp; formatting

Headings, blocks, marks, selection and moving lines without reaching for the mouse.

### Headings &amp; Paragraph

Turn the current block into Heading 1 through 6, or back into a plain paragraph.

<kbd>⌘1</kbd> / <kbd>Ctrl+1</kbd> Heading 1 · <kbd>⌘2</kbd> / <kbd>Ctrl+2</kbd> Heading 2 · <kbd>⌘3</kbd> / <kbd>Ctrl+3</kbd> Heading 3 · <kbd>⌘4</kbd> / <kbd>Ctrl+4</kbd> Heading 4 · <kbd>⌘5</kbd> / <kbd>Ctrl+5</kbd> Heading 5 · <kbd>⌘6</kbd> / <kbd>Ctrl+6</kbd> Heading 6 · <kbd>⌥⌘0</kbd> / <kbd>Ctrl+Shift+0</kbd> Paragraph

### Raise or lower heading

Raise or lower the heading level one step at a time.

<kbd>⌥⌘↑</kbd> / <kbd>Ctrl+Shift+]</kbd> Increase Heading Level · <kbd>⌥⌘↓</kbd> / <kbd>Ctrl+Shift+[</kbd> Decrease Heading Level

### Move Up &amp; Move Down

Move the block, the list item, the line inside a code fence, or the table row past its neighbour.

<kbd>⌥↑</kbd> / <kbd>Alt+↑</kbd> Move Up · <kbd>⌥↓</kbd> / <kbd>Alt+↓</kbd> Move Down

### Code, Math, Quote &amp; Rule

Insert or turn the block into Code Fences, a Math Block, a Quote, or a Horizontal Line.

<kbd>⌥⌘C</kbd> / <kbd>Ctrl+Alt+C</kbd> Code Fences · <kbd>⌥⌘B</kbd> / <kbd>Ctrl+Alt+B</kbd> Math Block · <kbd>⌥⌘Q</kbd> / <kbd>Ctrl+Alt+Q</kbd> Quote · <kbd>⌥⌘-</kbd> / <kbd>Ctrl+Alt+-</kbd> Horizontal Line

### Lists &amp; Tasks

Start an ordered, unordered or task list, and toggle a task’s checkbox from anywhere on the line.

<kbd>⌥⌘O</kbd> / <kbd>Ctrl+Alt+O</kbd> Ordered List · <kbd>⌥⌘U</kbd> / <kbd>Ctrl+Alt+U</kbd> Unordered List · <kbd>⌥⌘X</kbd> / <kbd>Ctrl+Alt+X</kbd> Task List · <kbd>⌃X</kbd> / <kbd>Alt+Shift+X</kbd> Toggle Task Status

### Inline marks &amp; links

Strong, Emphasis, Underline, Code, Strike, Highlight, Inline Math, Hyperlink and Clear Format, on Typora’s keys.

<kbd>⌘B</kbd> / <kbd>Ctrl+B</kbd> Strong · <kbd>⌘I</kbd> / <kbd>Ctrl+I</kbd> Emphasis · <kbd>⌘U</kbd> / <kbd>Ctrl+U</kbd> Underline · <kbd>⌃&#96;</kbd> / <kbd>Ctrl+&#96;</kbd> Code · <kbd>⇧⌘X</kbd> / <kbd>Ctrl+Shift+X</kbd> Strike · <kbd>⇧⌘H</kbd> / <kbd>Ctrl+Shift+H</kbd> Highlight · <kbd>⌃M</kbd> / <kbd>Alt+Shift+M</kbd> Inline Math · <kbd>⌘K</kbd> / <kbd>Ctrl+K</kbd> Hyperlink · <kbd>⌘&#92;</kbd> / <kbd>Ctrl+&#92;</kbd> Clear Format

### Select Word, Line, Scope &amp; All

Select the word, the line, the styled run (like the whole bold phrase), or the whole note, and jump back to the caret after scrolling away.

<kbd>⌘D</kbd> / <kbd>Ctrl+D</kbd> Select Word · <kbd>⌘L</kbd> / <kbd>Ctrl+L</kbd> Select Line · <kbd>⌘E</kbd> / <kbd>Ctrl+E</kbd> Select Styled Scope · <kbd>⌘A</kbd> / <kbd>Ctrl+A</kbd> Select All · <kbd>⌘J</kbd> / <kbd>Ctrl+J</kbd> Jump to Selection

### Undo, Redo, Copy &amp; Paste Plain

Undo and Redo, copy a selection as raw Markdown, or paste plain text read as Markdown.

<kbd>⌘Z</kbd> / <kbd>Ctrl+Z</kbd> Undo · <kbd>⇧⌘Z</kbd> / <kbd>Ctrl+Y</kbd> Redo · <kbd>⇧⌘C</kbd> / <kbd>Ctrl+Shift+C</kbd> Copy as Markdown · <kbd>⇧⌘V</kbd> / <kbd>Ctrl+Shift+V</kbd> Paste as Plain Text

### Tab in code &amp; lists

Indent or outdent selected lines in a code block (keeping the block’s own 2-space, 4-space or tab step) or indent and outdent a list item.

<kbd>⇥</kbd> · <kbd>⇧⇥</kbd> / <kbd>Shift+⇥</kbd>

### Undo smart punctuation

Straight after a smart quote, dash or ellipsis is put in, Backspace gives back what you typed. Settings → Markdown turns each one off.

<kbd>⌫</kbd>

### Prices vs inline maths

Prices stay text and $x$ is maths: one dollar opens maths only before a non-space and closes it only after one, as in Pandoc. Tildes across Chinese punctuation stay ranges.

<kbd>$8,000 - $50,000</kbd> · <kbd>$x$</kbd>

### Blank lines &amp; exact source

Empty lines between two blocks are blank lines in the file, one each. Untouched blocks save byte for byte.

<kbd>↩ ↩</kbd>

### Right-click &amp; code wrap

Right-click offers Format, Paragraph, Insert and Copy as Markdown. Long lines in a code block wrap under their one line number; Wrap in the corner toggles it.

<kbd>Right-click</kbd> · <kbd>Wrap</kbd>

### Collapsible sections, GitHub’s way <Badge type="tip" text="after 0.1.2" />

A &lt;details&gt; written around Markdown folds on the page, closed unless the file says open; its summary opens it, a search opens it, and right-click writes open into the file. A centred &lt;div&gt; centres what it holds, a &#96;&#96;&#96;math fence is typeset, and a &lt;picture&gt; shows its dark source in the dark theme.

<kbd>&lt;details&gt;</kbd> · <kbd>⌥click edits</kbd> / <kbd>Alt+click edits</kbd> · <kbd>&#96;&#96;&#96;math</kbd>

## Views &amp; reading modes

Inspect raw Markdown, quiet the page, or scale the typography.

### Source Code Mode <Badge type="tip" text="after 0.1.2" />

Show the whole note as the exact Markdown text it is saved as. The caret stays on the same character, at the same height on the page, going in and coming back.

<kbd>⌘/</kbd> / <kbd>Ctrl+/</kbd> Source Code Mode

### Toggle Block Source

Show just the block under the caret as its Markdown in a ruled band, and press again to render it back.

<kbd>⌥⌘/</kbd> / <kbd>Ctrl+Alt+/</kbd> Toggle Block Source

### Focus &amp; Typewriter Mode

Focus Mode dims everything except the current paragraph; Typewriter Mode keeps the line you are writing centred.

<kbd>F8</kbd> Focus Mode · <kbd>F9</kbd> Typewriter Mode

### Zoom In, Out &amp; Actual Size

Zoom the note in or out as a browser does, and return to the text size set in Settings.

<kbd>⌘=</kbd> / <kbd>Ctrl+=</kbd> Zoom In · <kbd>⌘-</kbd> / <kbd>Ctrl+-</kbd> Zoom Out · <kbd>⌘0</kbd> / <kbd>Ctrl+0</kbd> Actual Size

### Developer Console

Inspect diagram errors, Mermaid diagnostics and logs when a chart or plugin misbehaves.

<kbd>⌥⌘I</kbd> / <kbd>Ctrl+Alt+I</kbd> Developer Console

## Files, tabs &amp; settings

Create, open, save, reopen and configure.

### A note deleted on disk <Badge type="tip" text="after 0.1.2" />

When another program deletes an open note, its name is struck through and you choose: Restore writes it back, Save a copy puts it elsewhere, Discard lets it go with Undo, and Reopen Closed File brings it back later in the session.

<kbd>Restore</kbd> · <kbd>Discard</kbd> · <kbd>⇧⌘T</kbd> / <kbd>Shift+Ctrl+T</kbd>

### New Note &amp; New Folder

Create a new note or a new folder beside the note in front, named directly on its tree row.

<kbd>⌘N</kbd> / <kbd>Ctrl+N</kbd> New Note · <kbd>⇧⌘N</kbd> / <kbd>Ctrl+Shift+N</kbd> New Folder

### Open, Save &amp; Save a Copy

Open a single note or a whole folder, save explicitly with a subtle confirmation toast, or save a copy elsewhere.

<kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd> Open · <kbd>⌥⇧⌘O</kbd> / <kbd>Ctrl+Alt+Shift+O</kbd> Open Folder · <kbd>⌘S</kbd> / <kbd>Ctrl+S</kbd> Save · <kbd>⇧⌘S</kbd> / <kbd>Ctrl+Shift+S</kbd> Save a Copy

### Close Tab &amp; Reopen Closed File

Close the active note tab, or reopen the note closed most recently, back at the paragraph you were reading.

<kbd>⌘W</kbd> / <kbd>Ctrl+W</kbd> Close Tab · <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd> Reopen Closed File

### Reload, Refresh, Reveal &amp; Print

Reload the note from disk, refresh the folder tree, reveal the file in Finder or Explorer, or print.

<kbd>⌘R</kbd> / <kbd>Ctrl+R</kbd> Reload from Disk · <kbd>⌥⌘R</kbd> / <kbd>Ctrl+Alt+R</kbd> Refresh Folder · <kbd>⇧⌘R</kbd> / <kbd>Ctrl+Shift+R</kbd> Reveal in Finder · <kbd>⌥⌘P</kbd> / <kbd>Ctrl+Alt+P</kbd> Print

### Settings &amp; What Noto Can Do

Open Settings (including Shortcuts, where every key can be moved or switched off) or open this guide.

<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd> Settings · <kbd>⇧⌘/</kbd> / <kbd>Ctrl+Shift+/</kbd> What Noto Can Do

## Note Info, beside the page

Commit history, passage blame, frontmatter and reading activity beside the note.

### Get Info &amp; Timeline

Right-click a note, or View → Note Info: its timeline of commits and reads, and tabs for History, Properties, Related and Activity. Press the left end of the axis for commits older than a year.

<kbd>Get Info</kbd> · <kbd>Earlier · date</kbd>

### History &amp; Restore

Every commit that touched the note, through renames. Press one for the diff; [ and ] step through, Restore This Version takes it back as one edit Undo reverses.

<kbd>History</kbd> · <kbd>[</kbd> · <kbd>]</kbd>

*The folder is in git.*

### History of This Passage

History of This Passage, on a paragraph: only the commits that changed those lines, followed where they moved.

<kbd>Right-click</kbd>

*The folder is in git.*

### Properties

The note’s frontmatter, its words, links and code, its first and last commit, and what the folder’s memory says it is.

<kbd>Properties</kbd>

## The folder's memory

Local note graph, unlinked mentions, agent access and human-reviewed proposals.

### Related

The notes worth having in mind while writing this one, each with why: what links here, what it names without linking, what is read with it, what is about the same.

<kbd>Related</kbd>

*The folder keeps memory (it has a .noto folder).*

### Ask the vault

A question in words, at the top of Related, answered with the notes that matter and a few lines of each. Copy as Context gives the Markdown an agent gets.

<kbd>Ask the vault</kbd>

*The folder keeps memory.*

### Unlinked mentions

A name of another note you did not link. Rest on it, or press the keys with the caret in it: Link writes the link, Not This says no for good.

<kbd>Dotted underline</kbd> · <kbd>⌥↩</kbd> / <kbd>Alt+↩</kbd>

*The folder keeps memory.*

### Review queue

The rail’s queue: agents’ proposals in the diff view, links to moved notes to fix at once, names to link one by one with Y, N and S.

<kbd>Review</kbd> · <kbd>Y / N / S</kbd>

*The folder keeps memory.*

### Get Info on a folder

Right-click a folder: how many notes and broken links, the warmest, the newest commits, what is read most and what nothing links to.

<kbd>Get Info on a folder</kbd>

### Folder privacy &amp; agent keys

Right-click a folder to mark it open, private or sealed. Settings → Memory manages agent keys, Claude Code / Codex setups, and the Copy Hook so external agent reads and edits show up in Activity.

<kbd>Privacy</kbd> · <kbd>Settings → Memory</kbd> · <kbd>Agent hook</kbd>

*The folder keeps memory.*

## Moving notes &amp; tree

Organize deep vaults without breaking a single link.

### Collapse Other Folders

Collapse every other folder in the tree at once, keeping only the branch that holds the current note open and scrolled into view.

<kbd>⌃-</kbd> / <kbd>Alt+-</kbd> Collapse Other Folders

### Keyboard file tree

Walk the file tree from the keyboard: Right opens a folder, Left closes it or goes up, Home and End, F2 renames, and typing a name jumps to it.

<kbd>↑ ↓ ← →</kbd> · <kbd>F2</kbd>

### Drag, multi-select &amp; Links follow

Drag one or several selected rows onto a folder or note. Rename or move anything and every link to it is rewritten automatically, with Undo.

<kbd>Drag</kbd> · <kbd>⌘click</kbd> / <kbd>Ctrl+click</kbd> · <kbd>⇧click</kbd> / <kbd>Shift+click</kbd>

### Focus on a folder

Focus the tree on a folder so it becomes the rail’s root with a bar above it to climb back up. Changes, Quick Open and Collapse Other Folders then work inside it; one key widens the view in front to the whole vault and back. Escape in the tree shows everything again.

<kbd>⌥⌘A</kbd> / <kbd>Alt+Shift+A</kbd> Focused Folder or Whole Vault · <kbd>⌥click</kbd> / <kbd>Alt+click</kbd>

### Deep folders in a narrow rail

A long name truncates from the middle and shows whole on hover. Settings → Appearance switches between stacked folders and a folded trail row.

<kbd>Rest on a name</kbd> · <kbd>File tree</kbd>

## Pictures, diagrams &amp; the vault

Images, Mermaid 12 diagrams, themes, customizable shortcuts and local automation.

### Insert &amp; paste pictures (PicGo)

Insert an image or paste one straight from the clipboard: filed beside the note, or uploaded through PicGo when the Images pane says so.

<kbd>⇧⌘I</kbd> / <kbd>Ctrl+Shift+I</kbd> Image · <kbd>Paste</kbd>

### Resize pictures

A picture’s corner resizes it, and the note keeps the zoom as Typora writes it.

<kbd>Drag corner</kbd>

### Mermaid, ELK, timeline &amp; SVG

Mermaid 12 with ELK layout and semantic role classes, native timeline blocks, and SVG rendering. Diagram controls sit at the bottom right and auto-hide.

<kbd>&#96;&#96;&#96;mermaid</kbd> · <kbd>&#96;&#96;&#96;timeline</kbd>

### Move or disable any shortcut <Badge type="tip" text="after 0.1.2" />

Click any rebindable key chip here or in Settings → Shortcuts to record a new key, swap it with another command, turn it off, or put it back to default.

<kbd>Shortcuts</kbd>

### About, updates and what is new <Badge type="tip" text="after 0.1.2" />

About says which build this is, whether a newer one is out, and its licence and components. Noto checks once a day and answers in the window when you ask; What’s New lists each release from this guide, and Copy Version Info is ready for a problem report.

<kbd>Help menu</kbd>

### Choose the app icon <Badge type="tip" text="after 0.1.2" />

The ribbon in ink and ember, indigo and coral, deep teal and sun, or a living gradient, on a light or dark tile or one that follows the theme. The Dock and the window take it at once.

<kbd>Settings → Appearance</kbd>

### Themes, index blocks &amp; remote control

Sort the tree from View, drop custom CSS into your themes folder, render generated index and Related Notes blocks cleanly, or enable local script remote control.

<kbd>View menu</kbd> · <kbd>Themes</kbd> · <kbd>Remote</kbd>

