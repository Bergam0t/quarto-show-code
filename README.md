This is a small filter that adds a **View code** button to reveal.js slides. Clicking it opens an overlay showing the markdown that built the slide, with a button to copy it.

It's handy for decks that demo Quarto features - your audience can see exactly how each slide was made, and lift it into their own decks.

The code shown is the original text from your `.qmd` file, not something rebuilt from the slide, so it keeps everything exactly as you wrote it - including things that never appear on the slide, like `#| echo: false` cell options and `{{< include >}}` shortcodes.

## Installation

You can add this extension to your project by running

```
quarto add bergam0t/quarto-show-code
```

## Usage

First, you must make sure the filter is added to the list of extensions in your document header.

```yml
---
format:
  revealjs: default
filters:
  - show-code
---
```

> [!WARNING]
> Note that it is called 'show-code' when added to your document - not 'quarto-show-code'

> [!TIP]
> You could also do
>
> ```yml
> ---
> filters:
>   - bergam0t/show-code
> ---
> ```
>
> if you have another filter extension with the same name!

### Share a whole slide

Add `.show-code` to the slide's heading:

```md
## My slide {.show-code}

Everything on this slide, including the heading, will be shown.
```

`.show-code` itself is left out of the code shown, so what gets copied is ready to paste. A `#` section heading marked this way shows the whole section, up to the next `#` heading.

### Share part of a slide

Wrap the part you want to share in a `.show-code` div. This is useful when a slide explains a feature and then demonstrates it - only the demo is shown.

```md
## Two columns

This explanation won't be shown.

:::: {.show-code}
::: {.columns}
...
:::
::::
```

The div is removed when the slide is built, so it doesn't change the slide's layout. If you mark several parts of the same slide, they're combined into one button.

### Keyboard and copying

While the overlay is open, key presses don't reach the slides, so arrow keys won't change slide behind it. `Esc` closes it, and `Ctrl`/`Cmd` + `A` selects just the code.

The copy button needs the deck to be served over `https://` or from `localhost`. If you open the HTML file straight from disk, the button will ask you to select the code and copy it yourself instead.

### Other formats

The button is only added to reveal.js output (including formats built on it, such as `live-revealjs`). In any other format the `.show-code` markers are simply removed, so the same document still renders normally.

## How it works, and its limits

Pandoc doesn't record where each element of a document came from in the source file, so the filter re-reads your `.qmd` file itself, following any `{{< include >}}` shortcodes the same way Quarto does. It then pairs up the 1st, 2nd, 3rd... marked heading or div in the text with the 1st, 2nd, 3rd... in the document.

If the counts don't match, the filter prints a `show-code warning` when you render, and some buttons may show the wrong code. That can happen if `.show-code` is used somewhere the filter doesn't recognise as a heading or div - for example on a setext heading (one underlined with `===` or `---`), or inside a raw HTML block.

Include shortcodes inside code blocks are deliberately not followed, so the overlay shows the shortcode rather than the code it pulls in.

## Contributing

Please take a look at our [contributor guidance](CONTRIBUTING) and [code of conduct](CODE_OF_CONDUCT)

### Generative AI use disclosure and policy

This filter has been written with the help of Claude Opus 5.5.

All AI-generated code has been thoroughly reviewed and tested before inclusion.

We are happy to accept AI-supported contributions to the extension, but reserve the right to reject wholly AI generated pull requests which are not felt to add value to the project.

A note about AI usage from Sammi:
> I've been coding for over ten years, love the act of coding, and have significant concerns about the ethics and environmental impact of AI. However, I can't deny its utility as a solo maintainer when it comes to making all the features I want to include in my projects a reality. I hope you find these projects useful enough to help offset some of the downsides of AI, and will use them to help do some good in the world, or at least use them to claw back some of your time so you can spend more of it enjoying being human. For my part, I will continue to use AI critically and carefully, and I will try to make environmentally-conscious choices in my personal life to help balance the scales.
