# Preprint

Notes that read like a LaTeX paper, on screen and in PDF.

![A note in Preprint](screenshots/screenshot.webp)

Preprint sets text in Computer Modern, the typeface LaTeX uses by default. Obsidian already uses the same design for equations, so text and maths finally match. It uses the heavier Book weight, because the usual one looks thin on screens.

## PDF export

Use **Export to PDF** as usual. You get a centred title, page numbers and the wide margins of a paper. You can also turn on section numbers and a two-column layout. The theme sets its own page margins, so the Margin option in the export window has no effect.

![Two pages of an exported PDF](screenshots/pdf.webp)

## Writing a paper

The title is the name of the note. Everything else is a callout:

```md
> [!authors]
> Your Name
> _Your Institution_

> [!date]
> 27 December 2026

> [!abstract]
> What the paper says, in a few sentences.
```

Theorems, with the heading run into the text:

```md
> [!theorem] Theorem 1 (Name)
> The statement, set in italics.

> [!proof]
> The argument, ending in an open square.
```

The same works for `lemma`, `proposition`, `corollary`, `definition` and `remark`. Write `[!proof]-` to fold a proof until it is clicked. You number theorems yourself.

Figures and tables with a caption. Add `|wide` for more room in PDFs:

```md
> [!figure] Figure 1: What the picture shows
> ![[picture.png]]

> [!table|wide] Table 1: What the table compares
> | Method | Error |
> | ------ | ----: |
> | First | 0.02 |
```

Footnotes appear as numbered citations, such as [1].

The `sample` folder has a complete paper to try.

## Accent color

Links, citations, tags, checkboxes and buttons are blue by default. To use your own color, go to **Settings → Appearance → Accent color**. Pick a darker color for light mode or a lighter one for dark mode, so links stay easy to read.

## Options

Install the [Style Settings](https://community.obsidian.md/plugins/obsidian-style-settings) plugin to change these for the whole vault. To change one note, add the class to its `cssclasses` property.

| Option                                  | Class                 |
| --------------------------------------- | --------------------- |
| Number headings in PDFs                 | `preprint-numbered`   |
| Two-column PDF                          | `preprint-two-column` |
| Left-align text                         | `preprint-ragged`     |
| Space between paragraphs, not an indent | `preprint-spaced`     |

Numbers count from level 1 headings. They appear only in PDFs, because Obsidian removes off-screen headings from the page while you read, which would upset the count.

## Accessibility

- With the default accent color, text has a contrast ratio of at least 4.5:1 in light and dark mode, including code and muted labels.
- Links in text are underlined, not marked by color alone.
- Keyboard focus has a clear outline.
- Zeros in code are slashed, so they are not mistaken for the letter O.
- Increased contrast, reduced motion and Windows high contrast settings are respected.
- Text is justified only in wide panes. If justified text is hard for you to read, turn on **Left-align text**.

Hyphenation depends on your device. Where Obsidian has no hyphenation dictionary, justified lines can look a little looser. It also follows the language set for Obsidian, not the language of the note.

## Install by hand

1. Create the folder `.obsidian/themes/Preprint` in your vault.
2. Copy `theme.css` and `manifest.json` into it.
3. Restart Obsidian, then choose Preprint under **Settings → Appearance → Themes**.

Requires Obsidian 1.13.4 or later.

## Editing the theme

All the styles are at the top of `theme.css`. The embedded fonts are at the end. To check your changes against the rules Obsidian uses for review:

```sh
npm install --no-save stylelint@17 stylelint-config-obsidianmd
npx stylelint theme.css
```

## License

The theme is under the MIT License.

The fonts are modified versions of New Computer Modern under the GUST Font License. See `fonts/NOTICE.md`.

Preprint makes no network requests.
