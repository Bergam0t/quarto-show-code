# Contributing

We welcome contributions to `quarto-show-code`. You can either:

## Reporting Issues

If you find a bug or have a feature request, please [open an issue](https://github.com/bergam0t/quarto-show-code/issues) and include:

- A minimal reproducible example (a short `.qmd` file is ideal)
- The output format you are targeting (e.g. `revealjs`)
- Your Quarto version (`quarto --version`) and operating system

## Making Changes

1. **Fork** the repository and create a branch from `main`.

2. **Make your changes** to the filter. It is split into three files: `show-code.lua` finds the code for each marked slide and adds the buttons, `show-code.js` runs the overlay in the browser, and `show-code.css` styles both.

3. **Test your changes** against a range of cases before submitting. The best way to do this is to preview the example.qmd file.
    - add any additional examples to this to demonstrate your new features.
    - if the render prints a `show-code warning`, the buttons and the code they show have got out of step - check every button still shows the right code.

4. **Update the README.md** if you have added any new parameters or features.

5. **Commit** with a short, descriptive message.

6. **Open a pull request** against `main` with a description of what you changed and why.

> [!NOTE]
> We are happy to accept AI-supported contributions to the extension, but reserve the right to reject wholly AI generated pull requests which are not felt to add value to the project.



### Code Style

- Keep the filter self-contained in its three files — avoid introducing external Lua or JavaScript dependencies.
- Prefer explicit fallbacks and `stderr` warnings over silent failures, consistent with the existing error handling pattern.
- Match the existing indentation and spacing conventions.
- Add a comment if a block of logic is non-obvious.

### Scope

This filter is intentionally lightweight. Please open an issue to discuss larger changes before investing time in a PR — it is worth aligning on whether a proposed feature fits the project's goals first.

### Licence

By submitting a contribution you agree that your changes will be made available under the same licence as the rest of this project.
