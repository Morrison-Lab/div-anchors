# div-anchors

<!-- badges: start -->

<!-- badges: end -->

A [Quarto](https://quarto.org/) extension that adds visual URL anchor links to
theorem and proof divs, figures and callouts for HTML output, similarly to the built-in
`anchor-sections` option for section headings.

## Demo

See [`example.qmd`](example.qmd) for a live demonstration.

## Installation

```bash
quarto add Morrison-Lab/div-anchors
```

This will install the extension in the `_extensions/Morrison-Lab/div-anchors/`
directory of your Quarto project.

## Usage

After installation, the extension is available as `Morrison-Lab/div-anchors`
(the command `quarto add` creates `_extensions/Morrison-Lab/div-anchors/`).

To apply the extension to a **single document**, add it to the document's
front matter:

```yaml
filters:
  - Morrison-Lab/div-anchors
```

To apply it to **every document in a project**, add it to `_quarto.yml`:

```yaml
filters:
  - Morrison-Lab/div-anchors
```

### Supported div types

The extension adds anchor links to all Quarto theorem div environments that
have a cross-reference identifier. Hover over any theorem block in the
rendered HTML to see the anchor link (§) appear. Click it to get a direct URL
to that block.

The supported theorem environments are:

| Identifier prefix | Environment |
|-------------------|-------------|
| `thm-`            | Theorem     |
| `lem-`            | Lemma       |
| `cor-`            | Corollary   |
| `prp-`            | Proposition |
| `cnj-`            | Conjecture  |
| `def-`            | Definition  |
| `exm-`            | Example     |
| `exr-`            | Exercise    |
| `alg-`            | Algorithm   |

### Example

````markdown
---
title: "My Document"
filters:
  - Morrison-Lab/div-anchors
format:
  html: default
---

::: {#thm-pythagorean}
For a right triangle with legs $a$ and $b$ and hypotenuse $c$:
$$a^2 + b^2 = c^2.$$
:::

::: {#def-prime}
A natural number $p > 1$ is *prime* if it has no positive divisors other
than $1$ and itself.
:::
````

## How it works

Quarto renders theorem divs (`::: {#thm-label}`) as HTML `<div>` elements
with a `theorem` class and a `<span class="theorem-title">` containing the
auto-numbered label (e.g., "Theorem 1"). This extension injects a small
JavaScript file that:

1. Finds all `.theorem[id]`, `.proof[id]`, `.remark[id]`, and
   `.solution[id]` elements on the page.
2. Locates the `.theorem-title` or `.proof-title` span within each element.
3. Inserts a styled anchor link (§) immediately after the title span.

The anchor is invisible by default and fades in when the user hovers over
the theorem block, matching the behavior of Quarto's `anchor-sections` option
for headings.

Figures get an anchor too.
It follows the figure's own caption:
for a single figure, for each subfigure that has an id,
and for the parent of a subfigure group,
which Quarto's `anchor-sections` skips.
In revealjs, a figure alone on a slide gets one after its caption too.
On a figure with a caption anchor, Quarto's own corner link is hidden
until it has keyboard focus, so each figure shows one link.
Where Quarto adds that corner link, the caption anchor is hidden from screen readers,
because the figure's description is read from its caption,
and the corner link stays the accessible permalink.
A subfigure group or a revealjs figure has no corner link,
so its caption anchor stays reachable.
A labelled figure with no caption text still gets one,
after its "Figure N" label.

With Quarto 1.4 or later, tables, listings and custom float kinds
(such as a `vid-` video float declared under `crossref: custom:`)
get the same caption anchor,
because Quarto renders every cross-reference float the same way.
Quarto 1.3 renders a table or listing without that markup,
so there they get no caption anchor.

A callout gets an anchor at the end of its title.
The anchor uses the callout's own id.
A callout that has a title but no id gets an id made from the title,
as Pandoc makes one for a heading:
`## Check the units` in a callout gives `#callout-check-the-units`,
and a repeated title gets `-1`, `-2` and so on.
Give the callout its own id (`::: {#my-id .callout-note}`)
when its link must survive a change of title.
These callouts get no anchor:

- a callout with neither a title nor an id
- a callout that only frames a theorem, a proof or a float, whose own link is already there
- a callout in revealjs slides

Level-1 section headings get Quarto's own link icon.
Quarto's `anchor-sections` marks only level 2 to 6,
so a page whose sections are level 1 has no link to copy without this.
Turning `anchor-sections` off turns these off too.

## Acknowledgements

This extension was inspired by Quarto's built-in `anchor-sections` feature.
