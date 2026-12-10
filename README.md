# homebrew-craft (archived)

This tap is archived and no longer updated. Use Homebrew's own packages instead:

```sh
brew install --cask photocraft      # the apps: every Craft app has a cask in homebrew/cask
brew install photocraft-cli         # the CLIs that homebrew/core has: built from source, with bottles
```

homebrew/core has `designcraft-cli`, `filmcraft-cli`, `gridcraft-cli`, `lightcraft-cli`,
`pdfcraft-cli`, `photocraft-cli`, `vectorcraft-cli` and `wordcraft-cli`. The other CLIs are being
proposed there.

If you installed a cask from this tap, switch to the core formula and remove the tap:

```sh
brew uninstall --cask photocraft-cli
brew install photocraft-cli
brew untap cattz/craft
```

`scripts/update.py` and the casks stay here for reference.
