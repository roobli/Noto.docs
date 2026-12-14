<!-- Written by scripts/make-site.mjs in the Noto repository, from the app's own sources. Edit those, not this. -->

# What's new

Each release's new features, as the guide in Noto lists them, and the rest of what changed. The [changelog](https://github.com/roobli/Noto/blob/main/CHANGELOG.md) has every line in full.

## Noto 0.2.1

### Fixed

- A picture with no alt no longer stops a note from saving, or blanks the window
- The link round a picture stays
- Quitting always ends

## Noto 0.2.0

- **Enter in a table.** Moves down the column and selects the cell’s words so typing replaces them. From the last row, leaves the table for the block below or makes a new line at the note’s end.
- **Add Row Below.** Inserts an empty row under the caret’s and lands in its first cell. Outside a table the same key is a line break.
- **Delete Row.** Removes the row and lands at the start of the row that took its place, or the row above when it was the last. Deleting the header promotes the first body row.
- **Move Row.** Swaps the row up or down past its neighbour while keeping the header on top. On Windows and Linux, Alt+Up and Alt+Down move rows too.
- **Move Column.** Moves the column left or right, carrying the header and every cell in it together.
- **Add Row Above &amp; Add Column.** Inserts a row above or a column before or after the caret. Give any of them a shortcut by clicking Add a key.
- **Down / Up at the note’s edge.** Down from the last row of a table that ends the note makes a plain line below it; Up from the header of one that starts the note makes one above. An empty last line is never saved.
- **Backspace after a table.** At the start of the line right after a table, joins its words into the table’s last cell instead of selecting the whole table.
- **Show Changes.** The rail’s Changes view, at four scopes: everything uncommitted, the staged part, the unstaged part, or what a commit did, stepping back through history with [ and ]. Rows show lines added and removed; pressing one opens it with its diff, whose bar switches scope too.
- **Collapsible sections, GitHub’s way.** A &lt;details&gt; written around Markdown folds on the page, closed unless the file says open; its summary opens it, a search opens it, and right-click writes open into the file. A centred &lt;div&gt; centres what it holds, a &#96;&#96;&#96;math fence is typeset, and a &lt;picture&gt; shows its dark source in the dark theme.
- **Source Code Mode.** Show the whole note as the exact Markdown text it is saved as. The caret stays on the same character, at the same height on the page, going in and coming back.
- **A note deleted on disk.** When another program deletes an open note, its name is struck through and you choose: Restore writes it back, Save a copy puts it elsewhere, Discard lets it go with Undo, and Reopen Closed File brings it back later in the session.
- **Move or disable any shortcut.** Click any rebindable key chip here or in Settings → Shortcuts to record a new key, swap it with another command, turn it off, or put it back to default.
- **About, updates and what is new.** About says which build this is, whether a newer one is out, and its licence and components. Noto checks once a day and answers in the window when you ask; What’s New lists each release from this guide, and Copy Version Info is ready for a problem report.
- **Choose the app icon.** The ribbon in ink and ember, indigo and coral, deep teal and sun, or a living gradient, on a light or dark tile or one that follows the theme. The Dock and the window take it at once.

### Changed

- Changes and the diff view choose like the rest of Noto
- Updates are checked, and the check answers
- Search in Notes follows the tree's focus
- One weight for every line icon
- Tables take Typora's keys
- Changes and the tree mark every file the tree shows
- Source Code Mode keeps the caret on the same character, and the page at the same height, going in and coming back; a caret scrolled out of sight keeps the page instead
- Pressing a deleted note in Changes shows its diff instead of nothing

### Fixed

- Reading git status no longer runs a program a folder's own config names
- Changing a setting no longer forgets a build an update check found
- A wiki link with a label stays in its table cell
- Ranges written with tildes stay ranges
- Shift-Command-Backspace in a table cell no longer empties it
- Escape closes Quick Open wherever the keys are
- A wiki link written inside inline code or a code block is shown as the code it is, not muted down to its label

## Noto 0.1.2

- **Show Files.** Show the file tree, or hide the rail when Files is already in front.
- **Show Outline.** The outline in the rail. If you came from Files, pressing the key a second time steps back to Files.
- **Note Info.** Show or hide Note Info on the right (History, Properties, Related, Activity).
- **Go to Heading.** Go to Heading over the page, or type # in Quick Open: lands on the current section and filters headings with ancestor context without changing the rail.
- **Back &amp; Forward.** Back and forward along the notes you have read, with status-bar trail marks. On a Mac trackpad, swipe with two fingers as in a browser.
- **Page &amp; sheet width.** Narrow or widen the page column while writing, or step Quick Open, this guide, Browse Tags and the command palette through four widths.
- **Tab in code &amp; lists.** Indent or outdent selected lines in a code block (keeping the block’s own 2-space, 4-space or tab step) or indent and outdent a list item.
- **Developer Console.** Inspect diagram errors, Mermaid diagnostics and logs when a chart or plugin misbehaves.
- **Collapse Other Folders.** Collapse every other folder in the tree at once, keeping only the branch that holds the current note open and scrolled into view.
- **Mermaid, ELK, timeline &amp; SVG.** Mermaid 12 with ELK layout and semantic role classes, native timeline blocks, and SVG rendering. Diagram controls sit at the bottom right and auto-hide.

### Changed

- The status bar's note row is now the trail, drawn as marks
- Command-[ and Command-] are the page width everywhere,
- A horizontal rule is a fine line that fades at both ends,

### Fixed

- Escape right after Y in the Review queue goes back to the list and stays there
- A key pressed as the command palette, Search, or a save dialog appears goes to it
- The outline follows a scroll that comes right after typing
- Selecting with the mouse inside bold, code and other marked text selects what you drag over
- A diagram opened behind another note is drawn when it comes forward
- A long code block whose lines wrap ends at its last line
- A sidenote in a table cell sits in the page's margin, beside its row
- On Windows and Linux, the words Find opens with are selected,
- Quick presses of Zoom Out land where they should
- Ask the Vault takes the keys when it is opened from the guide, the palette or a command,

## Noto 0.1.1

- **Quick Open preview &amp; source.** Quick open’s preview shows the note as the page shows it, or its source, every line numbered. Move the divider with the bracket keys or drag it; double-click resets it.

### Changed

- A note is saved before it is left
- Mermaid charts use the theme's colours,

### Fixed

- An edited paragraph no longer fills with backslashes
- A zoomed picture on its own line stays a picture
- With smart dashes on, --- makes a rule
- An input method finishes at the end of a note,
- The caret can stand either side of a revealed delimiter,
- Quick changes to settings all stand,

## Noto 0.1.0

The first release. Everything it could do is on [What Noto can do](/guide/features).

### Changed

- Settings has room to breathe
- Quick Open fits a laptop's window
- Note Info's ground runs to the top of the window,
- Note Info's Related tab reads in plain words
- Settings → Memory uses the same cards as every other pane
- A long note's timeline draws its last year
- What an agent does is recorded under its name
- The read record is shorter
- A change on disk reads again only the folders it touched
- Tables ask for less attention
- A caret you can find
- A click in the page around the text puts the caret in the note
- Rich text pasted from ChatGPT, GitHub, a documentation site or Google Docs is tidied into what a note holds
- Copying inside one block copies what was selected, and nothing around it
- A code block's language is chosen from a list
- Select All inside a code block selects its code first
- A sidenote is edited where it is drawn
- The four sheets share one frame
- Browse Tags is a two-pane sheet
- Show one block as its markdown wears a ruled band
- Prices read as prices, and formulas still read as formulas

### Fixed

- The filename is centred over the page with Note Info open
- Save pressed while a save is landing is no longer ignored
- The timeline's marks sit on its line
- No speck under the rail's tabs with a page in front
- The rail no longer lies over the page while a window grows
- A quote written on a list item's own line is a quote
- Changes lists the notes of a folder opened through a link
- A selection made right after clicking into a note keeps its last letter
- A key pressed straight after a click or a caret move acts where the caret is now
- Moving a row or column by its handle works more than once
- Undo works in Source Code Mode, and leaving it shows what it says
- Undo in the find bar and other text boxes undoes what was typed there
- The page follows the rail's edge while you drag it
- Input methods have a caret while they compose
- Paste as text acts only on the note it was offered for
- A press in the page around the text can drag to select
- Undo in a field inside a note undoes what was typed there
- The up and down arrows in a table go to the cell directly above or below
- Find brings each match into view
- The keyboard goes back where it was
- Quick Open matches several words in any order
- The rail over a narrow window gets out of the way
- Every control a screen reader meets has a name

