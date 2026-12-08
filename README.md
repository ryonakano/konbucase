# KonbuCase
![App window in the light mode](data/screenshots/gnome/screenshot-light.png#gh-light-mode-only)

![App window in the dark mode](data/screenshots/gnome/screenshot-dark.png#gh-dark-mode-only)

KonbuCase is a small text tool app that allows you convert case in your text.

Features include:

* Click "Copy to Clipboard" button to copy the all texts in the text view without selecting them
* Click "Quick Swap" button to swap case and text of input and output
* Convert your text between camelCase, PascalCase, Sentence case, snake_case, kebab-case, and space-separated

## Installation
### From Flathub or AppCenter (Recommended)
You can install KonbuCase from Flathub:

[![Get it on Flathub](https://flathub.org/api/badge?locale=en)](https://flathub.org/apps/com.github.ryonakano.konbucase)

You should install KonbuCase from AppCenter if you're on elementary OS. This build is optimized for elementary OS:

[![Get it on AppCenter](https://appcenter.elementary.io/badge.svg)](https://appcenter.elementary.io/com.github.ryonakano.konbucase)

### From Community Packages
Community packages maintained by volunteers are also available on some distributions:

[![Packaging status](https://repology.org/badge/vertical-allrepos/konbucase.svg)](https://repology.org/project/konbucase/versions)

### From Source Code (Flatpak)
You'll need `flatpak` and `flatpak-builder` commands installed on your system.

Run `flatpak remote-add` to add Flathub remote for dependencies:

```
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

To build and install, use `flatpak-builder`, then execute with `flatpak run`:

```
flatpak-builder builddir --user --install --force-clean --install-deps-from=flathub build-aux/flathub/com.github.ryonakano.konbucase.Devel.yml
flatpak run com.github.ryonakano.konbucase.Devel
```

### From Source Code (Native)
You'll need the following dependencies:

* blueprint-compiler
* gcc or its compatible C compiler
* [libchcase](https://github.com/ryonakano/chcase) (>= 3.0.0)
* libadwaita-1-dev (>= 1.8)
* libglib2.0-dev (>= 2.74)
* libgranite-7-dev (>= 7.2.0, required only when you build with `granite` feature enabled)
* libgtk4-dev (>= 4.20)
* libgtksourceview-5-dev
* meson (>= 0.58.0)

Run `meson setup` to configure the build environment and run `meson compile` to build:

```bash
meson setup builddir --prefix=/usr
meson compile -C builddir
```

To install, use `meson install`, then execute with `com.github.ryonakano.konbucase`:

```bash
meson install -C builddir
com.github.ryonakano.konbucase
```

## Contributing
### Submit Bug Reports or Feature Requests
1. [Search for existing issues](https://github.com/ryonakano/konbucase/issues) to check if it's a known issue.
2. [Create a new issue](https://github.com/ryonakano/konbucase/issues/new) if it's not reported yet.

> [!TIP]
> If you are not used to do, [this section](https://docs.elementary.io/contributor-guide/feedback/reporting-issues#creating-a-new-issue-report) is for you.

### Translate the Project
We accept translations through [Weblate](https://hosted.weblate.org/projects/rosp/konbucase/).

Alternatively, you can fork this repository, edit the `*.po` files directly, and submit changes through pull requests.

[![Translation status](https://hosted.weblate.org/widget/rosp/konbucase/multi-auto.svg)](https://hosted.weblate.org/engage/rosp/)

### Propose Code Changes
We accept changes to the source code through pull requests. Even a small typo fix is welcome.

We follow [the coding style by elementary](https://docs.elementary.io/develop/writing-apps/code-style). Try to respect them.

> [!TIP]
> Again, [the guideline by elementary](https://docs.elementary.io/contributor-guide/development/prepare-code-for-review) would be helpful here too.

Refer to [docs/README.md](docs/README.md) about documentation.

## Get Support
Need help in use of the app? Refer to [the discussions page](https://github.com/ryonakano/konbucase/discussions) to search for existing discussions or [start a new discussion](https://github.com/ryonakano/konbucase/discussions/new/choose) if none is relevant.

## The Story of the App Name
![Drawing of Konbu](data/Konbu.png)

I always feel the pronunciations "Konbu" and "Conv" (Convert) sound similar (you may not feel though…). This app is a **case conv**erter, so I named this app "KonbuCase".
