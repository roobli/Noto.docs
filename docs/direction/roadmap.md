---
title: Roadmap
description: Three horizons for Noto, the gate between each, how releases work, and what Noto will not build.
---

# Roadmap

::: info Adopted 2026-09-29
The owner adopted this roadmap on 2026-09-29; each decision behind it is in
the [decision log](./decisions#decided). The first release outside alpha was
`0.0.3`, on 2026-10-17, shipped unsigned under D2 as amended that day.
`0.0.4` followed on 2026-11-03, `0.1.0` on 2026-11-10, `0.1.1` on
2026-11-19, `0.1.2` on 2026-12-05, `0.2.0` on 2026-12-12 and `0.2.1` on
2026-12-14, all unsigned.
:::

Three horizons, each ending in a gate rather than a date. Work moves to the
next horizon when the gate is met, not when the calendar says so.

## Now: make it trustworthy {#now}

**Gate:** the first release outside alpha. [D2](./decisions#decided) named it
`0.1.0` and required `@roobli/md` on by default (done in `v0.0.2-alpha.112`)
and the items marked **gate** below. As amended on 2026-10-17, it became
`0.0.3`, shipped that day without signing; the signing items now gate the
first signed release instead. The unmarked items may follow in any release.

1. **Stable means stable.** Gate. Done in
   [roobli/Noto#289](https://github.com/roobli/Noto/pull/289): the release
   flags were corrected on GitHub the day it merged, and the updater's own
   check ships with the next build.
   - Correct the prerelease flag on every `v*-alpha.*` release on GitHub.
   - Make the updater refuse any version with a semver prerelease component on
     the Stable channel, whatever GitHub says. This covers both the in-app
     check and the `electron-updater` path, which reads GitHub's "latest
     release" and is misled the same way.
   - Create the GitHub release in the release workflow, with the prerelease
     flag derived from the tag, so a hand-made release cannot drift again.
2. **Signed and notarized on macOS.** Gate for the first signed release,
   deferred from `0.0.3`. The release workflow signs,
   notarizes and verifies as soon as the credentials exist
   ([roobli/Noto#291](https://github.com/roobli/Noto/pull/291), with the list
   in `RELEASING.md`); what remains is the account and the certificate.
   - Apple Developer Program membership and a Developer ID Application
     certificate, held by the organization rather than a personal account if
     possible.
   - Notarize with `notarytool` using an App Store Connect API key, which is
     revocable and not tied to one person's Apple ID and two-factor prompts.
     Staple the ticket. Verify with `spctl --assess` and a launch from
     quarantine on a clean machine.
   - Entitlements: remove `disable-library-validation`, then
     `allow-unsigned-executable-memory`, one per build, each verified by a
     notarized launch from quarantine, as the
     [signing review](https://github.com/roobli/Noto/blob/main/docs/architecture/signing-review.md)
     already prescribes.
   - Retire the first-open instructions only after a notarized build passes
     that check.
   - From the first release after 0.0.3, the app installs no update itself on
     any platform; a found update opens its download. 0.0.3 itself can install
     one after the reader presses Download
     ([roobli/Noto#329](https://github.com/roobli/Noto/pull/329)).
3. **Signed on Windows.** SmartScreen is the same first-minute problem on the
   other platform. Signing through the SignPath Foundation's open-source
   programme ([D15](./decisions#decided)); the application comes first.
4. **Every Mac.** Gate, met in the release workflow
   ([D8](./decisions#decided)): each release builds an Intel zip beside the
   Apple silicon one, and the update feed lists both.
5. **Numbers that are current.** Gate, met. Re-measure open, keystroke and save on
   packaged builds with `@roobli/md` as the default, against the same Typora
   and corpus, and replace the README table. Keep the old table in the
   measurement record with its date.
   - Noto's half is done: a
     [benchmark workflow](https://github.com/roobli/Noto/blob/main/.github/workflows/bench.yml)
     measures a packaged build on every tag, and the README shows its numbers
     for `main` on 29 September 2026
     ([roobli/Noto#296](https://github.com/roobli/Noto/pull/296)).
   - Getting there found two problems in long notes, both fixed: a save that
     grew with the square of the number of blocks
     ([roobli/Noto#294](https://github.com/roobli/Noto/pull/294)), and a spell
     checker that froze the window for over a minute each time typing paused
     in the 8 MB test document
     ([roobli/Noto#295](https://github.com/roobli/Noto/pull/295)).
   - October's work on long notes followed from those numbers: fences,
     tables and display math far from the caret drawn as they scroll into
     view, runs of off-screen blocks kept as single placeholders, a save
     that writes out only the blocks that changed, and the document crossing
     between processes once instead of twice. In the packaged benchmark for
     `v0.0.2-alpha.114`, the 8 MB document opens in about a second and a
     quarter instead of ten, a keystroke takes about 21 ms instead of 86, and
     a save under half a second instead of about three
     ([measurements](https://github.com/roobli/Noto/blob/main/docs/performance/measurements.md)).
   - Still open, and deferred to the first signed release: the comparison
     with Typora, repeated with the current engine on a Mac that has Typora
     installed.
6. **An honest front door.** Done: download links and version
   facts on this site are generated from the Releases API at build time;
   screenshots are retaken on the current chrome against a synthetic vault, in
   English and Chinese; the README's download table matches what releases
   carry. A macOS retake of the screenshots is still wanted.
7. **Release notes for people.** Done in
   [roobli/Noto#291](https://github.com/roobli/Noto/pull/291): a
   `CHANGELOG.md` in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
   form, written for the person updating, with engine detail linked to
   `@roobli/md`'s own changelog, and a `RELEASING.md` that turns
   [D4](./decisions#decided) into steps.
8. **Saves that stay true under the speed work.** Done after `0.0.3`. The
   sparse view depends on ProseMirror internals, so `prosemirror-view` is
   pinned to `1.42.3` and its shape is checked at startup, with ordinary
   rendering if the check fails
   ([roobli/Noto#330](https://github.com/roobli/Noto/pull/330)). A
   round-trip property test makes random edits to a 3,200-block note on the
   sparse path and requires each save to parse back to the editor's document
   ([roobli/Noto#333](https://github.com/roobli/Noto/pull/333)). It found
   three save bugs, fixed with it. Later fixes close more, each also present
   in `0.0.3`: a block edited before it finished loading saved its markup
   escaped ([#335](https://github.com/roobli/Noto/pull/335)); literal stars
   turned into italics ([#336](https://github.com/roobli/Noto/pull/336));
   `&amp;` and its kin saved as `\&amp;`
   ([#337](https://github.com/roobli/Noto/pull/337)); two lists merged when
   the paragraph between them went
   ([#339](https://github.com/roobli/Noto/pull/339)); and nested emphasis,
   and bold inside italic, saved in a form that reopened differently
   ([#340](https://github.com/roobli/Noto/pull/340),
   [#341](https://github.com/roobli/Noto/pull/341)). None of these has been
   released yet.

## Next: make it Noto's own {#next}

**Gate:** a release a stranger would recommend to a friend without caveats.

1. **Defaults for everyone.** Per-script typography, a reviewed set of
   defaults, the author's setup kept as a preset
   ([rule 3](./principles#_3-defaults-are-the-product)).
2. **Accessibility.** VoiceOver and Narrator through open, edit, save, quick
   open and Settings; keyboard reach for every control; contrast checked in
   both themes.
3. **One engine.** Done on 2026-10-17, ahead of
   [D12](./decisions#decided)'s two-release criterion: the
   `NOTO_MARKDOWN_ENGINE=micromark` switch and the old markdown pipelines are
   gone ([roobli/Noto#332](https://github.com/roobli/Noto/pull/332)).
   micromark and mdast remain only where the default engine uses them. Two
   parsers were two sets of bugs, two golden baselines and a second question
   on every review.
4. **Open time.** The last side-by-side measurement, with the previous
   parser, had Typora 2.6 times faster on a 525 KB file. Close that gap with
   the new engine, or explain it with new numbers measured on one machine.
   The 8 MB keystroke, about five frames at the end of September, is now a
   little over one.
5. **Settings audit** ([rule 6](./principles#_6-a-setting-is-a-decision-not-yet-made)).
6. **The writing loop**, in the order a writer meets it: paste, undo, input
   method composition, spell check, find, export. Each checked against
   [the Typora record](https://github.com/roobli/Noto/blob/main/docs/design/typora-gap.md),
   and only where it serves writing and reading. Paste, copy, the caret, undo
   in Source Code Mode and a caret while an input method composes are done on
   the way to the next release
   ([roobli/Noto#414](https://github.com/roobli/Noto/pull/414)); spell check,
   find and export are next.

## Later: open the doors carefully {#later}

**Gate:** none until Next is done. These are directions, not commitments.

1. **User-installed plugins**, through the isolated runtime that is already
   built: a plugins folder, a package digest, an install surface and a
   versioned API. This is when the
   [plugin template](https://github.com/roobli/noto-plugin-template) becomes
   a product. Its places in the window are being cut now, from the app's own
   features: every area is a slot the app's features register through, the
   rail page first, with Changes as its first user, then a pane beside the
   note, status items and fenced blocks
   ([the plugin guide](../guide/plugins#adding-to-the-window)).
2. **`@roobli/md` on npm** with a v1 contract, so other hosts can share
   Noto's fidelity guarantee.
3. **Noto on the web**, in the [track below](#web).
4. **Canvas documents**, only if Noto decides to host them and only through
   the sandbox. Until then `@roobli/canvas` waits.
5. **A folder of notes as memory**, shared by the person and their agents,
   in [`@roobli/vault`](https://github.com/roobli/vault). The notes stay the
   only source of truth: an index that can always be rebuilt, git history as
   the record of writes and `.noto/events/` as the record of reads, scoped
   access with notes no agent may see, recall within a budget, and changes an
   agent proposes that a person accepts. Agents reach it through MCP or the
   command line, which keeps the line drawn [below](#no): no chat pane in the
   editor. Noto already records what is opened and shows what changed since
   the last commit; a pane of related notes from the index comes next.

## Noto on the web {#web}

Proposed by the owner and adopted as [D13](./decisions#decided), with its gate
re-pointed on 2026-10-20 to the first signed release: run Noto's core
in the browser, and build this site with it. The site stops describing Noto
and starts being made of it, so every page is evidence for the claim it makes.

### Why it is within reach

Measured on `v0.0.2-alpha.113`:

- The Markdown pipeline (`src/shared/markdown/v3`) touched Node in one place:
  a `createHash` call for a sha256 in `document.ts`. That is gone since
  [roobli/Noto#293](https://github.com/roobli/Noto/pull/293).
- The editor (`src/renderer/editor/noto`, about 11,500 lines) never calls the
  desktop bridge. It imports ProseMirror, Prism, KaTeX and shared code, and two
  small renderer helpers.
- `@roobli/md` already runs in the browser on this site.
- What is desktop-only is the file layer in the main process: reading, block
  records, the save that refuses on conflict, recovery, the workspace and
  plugins.

So the work is a boundary, not a rewrite.

### One core, two hosts

```
          @roobli/md (AGPL)
          parse · split · reparse · serialize
                 │
          Noto core (AGPL)
          schema · engine IR → ProseMirror · editor
          document styles · byte-exact save assembly
                 │
      ┌──────────┴────────────┐
  Desktop host             Web host
  Electron main: files,    fetch: read-only pages
  block records,           File System Access:
  recovery, workspace,     a local folder
  plugins                  GitHub: an edit becomes
                           a pull request
```

Groundwork, which also helps the desktop app:

1. **Hashing that runs anywhere.** Done in
   [roobli/Noto#293](https://github.com/roobli/Noto/pull/293): the shared layer
   hashes with a synchronous sha256 in plain JavaScript, and the desktop
   installs Node's native one, which gives the same digests three to four times
   faster. Measuring it found a save path that was quadratic in the number of
   blocks, fixed in
   [roobli/Noto#294](https://github.com/roobli/Noto/pull/294): the groundwork
   paid for itself on the desktop first.
2. **A named host boundary.** What `App` hands the editor today becomes a
   `NotoHost` interface: read bytes, save bytes against a base hash, resolve an
   asset, resolve a wiki link, open a link. The desktop implements it with the
   preload APIs it already has.
3. **A web build of the core** from the Noto repository, a library entry
   consumed here by tag the way `@roobli/md` is. No monorepo migration until a
   second consumer needs one.

### Phases

| Phase | What ships | When |
| --- | --- | --- |
| **W0** | The engine preview on the engine Noto ships, and a check on every pull request and deploy that each page of this site comes back byte for byte from `@roobli/md`. The site's own pages become part of the engine's evidence. | Done |
| **W1** | Pages drawn by Noto. This site's Markdown is rendered by the Noto core, with the app's schema, typography and node views, inside VitePress's shell, which stays for navigation and search. Server-render what the schema can for first paint; mount the read-only editor for exact visuals. | After the first signed release |
| **W2** | Edit this page, keep the file. Every page gets *Edit in Noto*: the page becomes editable in the browser, and saving assembles the file exactly as the desktop does and opens a pull request. The diff is the edit and nothing else. This is the pitch, demonstrated on every page. | After W1 |
| **W3** | Noto for the web: a local folder through the File System Access API, or a public repository read-only. A second product surface, which needs its own case. | Decided after W2 has been used |

The groundwork may run while the gate waits on certificates. Nothing in this
track ships ahead of the first signed release (D13 as amended on 2026-10-20;
it named `0.1.0` before `0.0.3` shipped unsigned), and none of it is a cloud:
no accounts, no sync, no hosted notes.

## Not on the roadmap {#no}

Saying no is the other half of a roadmap. These are good ideas that belong to
other products.

- Accounts, sync, or a Noto cloud. Files already sync through whatever the
  reader uses.
- Real-time collaboration.
- Mobile apps.
- A writing assistant inside the editor. What Noto offers people who work with
  agents is fidelity and the local [remote control](../guide/remote-control)
  API, not a chat pane.
- Databases, block references and Notion-style pages.
- A full diagrams.net editor inside Noto.
- Deeper nesting for its own sake. Thirty-seven levels of nested emphasis is
  past anything a person writes. The cap is a decision, not a gap, and no
  release will exist only to raise it.

## How releases work {#releases}

| Track | Meaning | Cadence | Update channel |
| --- | --- | --- | --- |
| CI build | Every merge to `main`, kept as workflow artifacts | Continuous | None |
| Alpha (`…-alpha.n`) | A user-visible change worth testing | At most weekly, with notes | Testing |
| Release | Passed the current horizon's gate | Per milestone | Stable and Testing |

For context: 113 alphas were tagged between 5 and 28 September 2026, 23 of
them in the last three days. At that rate the version number carries no
information, and anyone on Testing is asked to update several times a day. A
build is not a release. The table keeps the engineering pace and gives the
version number its meaning back. Since then the table has held: one alpha,
`v0.0.2-alpha.114` on 12 October, then `0.0.3` on 17 October, the first
release outside alpha ([D2, amended](./decisions#decided)), then two alphas,
`v0.0.4-alpha.1` on 25 October and `v0.0.4-alpha.2` on 27 October, the
second early because its fixes protected files, `0.0.4` on 3 November,
`0.1.0` on 10 November, `0.1.1` on 19 November, `0.1.2` on 5 December,
`0.2.0` on 12 December and `0.2.1` on 14 December.
