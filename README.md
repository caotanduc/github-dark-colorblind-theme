# github-dark-colorblind-theme

An Emacs theme package for the GitHub Dark Colorblind palette.

## Preview

- Background: `#0d1117`
- Foreground: `#c9d1d9`
- Accent: `#56d364`

## Installation

Drop `github-dark-colorblind-theme.el` somewhere on your `custom-theme-load-path`, then load it:

```elisp
(load-theme 'github-dark-colorblind t)
```

Or with `use-package`:

```elisp
(use-package github-dark-colorblind-theme
  :vc (:url "https://github.com/caotanduc/github-dark-colorblind-theme"
            :rev :newest)
  :config
  (load-theme 'github-dark-colorblind t))
```

## Notes

This theme covers core Emacs faces plus a handful of modern completion and UI packages, including:

- Vertico
- Marginalia
- Orderless
- Corfu
- Which-key
- Consult
- Dired
- diff-hl

## Credits

The original GitHub dark colorblind theme design comes from the Primer team’s VS Code theme:

- <https://github.com/primer/github-vscode-theme>

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE) for details.
