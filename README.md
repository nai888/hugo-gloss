# Hugo Gloss
A Hugo "theme" containing shortcodes for linguistic [interlinear glosses](https://en.wikipedia.org/wiki/Interlinear_gloss). Inspired by [leipzig.js](https://github.com/bdchauvette/leipzig.js/), adapted for Hugo static sites with zero JavaScript required. It functions very similarly to [Hugo Ref](https://github.com/nai888/hugo-ref), and can be used either jointly or independently.

## Setup

### Installation

Within your Hugo site's Git repo, run:

```bash
git submodule add https://github.com/nai888/hugo-gloss.git themes/hugo-gloss
```

Then, in your `hugo.toml` file, add the theme. Note that Hugo Gloss is *not* a full theme, merely a few shortcodes, so you'll want to pair it with another theme.

```toml
theme = ['hugo-gloss', ...]
```

To later update the theme submodule:

```bash
git submodule update --remote themes/hugo-gloss
```

### Styling

Hugo Gloss comes without any styling, because each theme handles importing of custom CSS in a different way. Wherever you are able to add custom stylings, add the following:

```css
article { /* or whatever your glosses are contained within */
  counter-reset: gloss;
}

figure.gloss {
  counter-increment: gloss;
  position: relative;
  padding-left: 3rem;
  margin: 1.5rem 0;
}

figure.gloss::before {
  content: counter(gloss) ")";
  position: absolute;
  left: 0;
  top: 0;
}

figure.gloss p {
  margin: 0;
}

figure.gloss .gl-words {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.25em;
  row-gap: 0.5em;
}

figure.gloss .gl-word {
  display: flex;
  flex-direction: column;
}

figure.gloss .gl-abbr {
  text-transform: lowercase;
  font-variant: small-caps;
}

abbr {
  text-decoration: underline dotted;
  cursor: help;
}
```

You may also want to add other line-specific stylings. For example, if you want to render the original text in bold and the itemized source text in italics, you could add something like this:

```css
figure.gloss .gl-source-free {
  font-weight: bold;
}

figure.gloss .gl-source {
  font-style: italic;
}
```

Note that the specific classes you use will depend on the line names you give to your gloss lines. See [Usage](#usage) for more information.

### Glossary

You can add a glossary of glossing terms to your `hugo.toml` params. If your gloss line includes items that match items within the glossary, they will be shown using `<abbr>` so that the viewer can hover the mouse over the item to see the definition. For example:

```toml
[[params.glossary]]
abbr = "DIM"
meaning = "diminutive"

[[params.glossary]]
abbr = "1SG"
meaning = "first person singular"
```

If a glossing term is added within the shortcode but is *not* found in the params glossary, it will be rendered with a `<span>` instead. It will still display in small caps (based on the styles added above), but won't display additional information on hover.

## Usage

To create an interlinear gloss, use a combination of the `gloss` and `gline` shortcodes. As an example (taken from the [leipzig.js examples](https://bdchauvette.net/leipzig.js/examples/)):

```go
{{< gloss name="colloquial" >}}
  {{< gline line="source-free" free=true >}}Die Umgangssprache ist ein Teil des menschlichen Organismus und nicht weniger kompliziert als dieser.{{< /gline >}}
  {{< gline line="source" >}}die umgangssprache ist ein teil des mensch -lich -en organismus und nicht wenig -er kompliziert als dies -er.{{< /gline >}}
  {{< gline line="gloss" >}}DET.NOM.F.SG colloquial_language be.3SG.PRS DET.NOM.M.SG part DET.GEN.M.SG human -ADJ -AGR.GEN.M.SG organism and NEG less -CMPR complicated CMPR DET -AGR.M.SG{{< /gline >}}
  {{< gline line="trans" free=true >}}‘Colloquial language is a part of the human organism and is not less complicated than it.’ &mdash; Wittgenstein{{< /gline >}}
{{< /gloss >}}
```

Note that you can give each `gline` any `line=` value you want, *except* the one labeled `line="gloss"`, which must have that value in order for the gloss terms to render correctly. For the other lines, make sure you are consistent in how you label them, as they determine the CSS classes used. For example, `line="source-free"` will add the class `gl-source-free`.

When the Hugo site is generated, it will turn the above code into the following HTML (abbreviated for space):

```html
<p>You can see this in example <a class="gloss-ref" href="#gloss-colloquial">1</a>, which shows it clearly.</p>
<figure class="gloss" id="gloss-colloquial">
  <p class="gl-source-free gl-free">Die Umgangssprache ist ein Teil des menschlichen Organismus und nicht weniger
    kompliziert als dieser.</p>
  <div class="gl-words">
    <div class="gl-word">
      <p class="gl-source">die</p>
      <p class="gl-gloss">
        <abbr class="gl-abbr" title="determiner">DET</abbr>.<abbr class="gl-abbr" title="nominative">NOM</abbr>.<abbr
          class="gl-abbr" title="feminine">F</abbr>.<abbr class="gl-abbr" title="singular">SG</abbr>
      </p>
    </div>
    <div class="gl-word">
      <p class="gl-source">umgangssprache</p>
      <p class="gl-gloss">colloquial language</p>
    </div>
    <div class="gl-word">
      <p class="gl-source">ist</p>
      <p class="gl-gloss">be.3<span class="gl-abbr">SG</span>.<span class="gl-abbr">PRS</span></p>
    </div>
    <div class="gl-word">
      <p class="gl-source">ein</p>
      <p class="gl-gloss"><abbr class="gl-abbr" title="determiner">DET</abbr>.<abbr class="gl-abbr"
          title="nominative">NOM</abbr>.<abbr class="gl-abbr" title="masculine">M</abbr>.<abbr class="gl-abbr"
          title="singular">SG</abbr></p>
    </div>

    ...

  <p class="gl-trans gl-free">‘Colloquial language is a part of the human organism and is not less complicated than it.’
    — Wittgenstein</p>
</figure>
```

The CSS will add autonumbering to each gloss. The glosses are then available to reference via hyperlink from anywhere else on the page using the `gref` shortcode, which will correctly insert the correct figure number even if placed prior to the referenced figure (as in the above example). **Note:** `name` on the `gloss` shortcode is optional, but must be present and unique in order to reference it.

If styled properly, the above example will output something that looks like this:

![Interlinear Gloss Example](./static/hugo-gloss-example.png)

You can also use the shortcode `ilgl` for inline glosses, either within a numbered example (like the interlinear glosses) or within body text.

```markdown
Within any paragraph of text, you can add an inline gloss, like {{< ilgl >}}INF{{< /ilgl >}} for example.

You can also use inline glossing within a numbered example like this:

{{< gloss name="inline-example" >}}
  {{< gline free=true >}}This is an example with a gloss ({{< ilgl >}}INF{{< /ilg >}}){{< /gline >}}
{{< /gloss >}}
```
