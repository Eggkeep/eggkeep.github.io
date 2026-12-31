# eggkeep.github.io

The homepage of [Eggkeep](https://github.com/Eggkeep), served by GitHub Pages at <https://eggkeep.github.io/>.

It is one static page with no build step: `index.html`, `style.css` and `assets/`. Open `index.html` in a browser to preview it.

- Colours and font stacks follow the brand before the renaming of 30 December 2026. The new ones are in [`tokens.css`](https://github.com/Eggkeep/eggkeep-branding/blob/main/logo/tokens/tokens.css) of the branding repository and are not used here yet.
- The logo files in `assets/` are copied from the branding repository's generated files; do not edit them here, regenerate them there and copy again.
- Noto Sans and Noto Sans Mono are self-hosted (Latin subset, SIL OFL 1.1) so the page makes no requests to third-party font services. Headings use Quicksand when it is installed and fall back to the stack in the style sheets.
- Status statements on the page must match the [README of eggkeep](https://github.com/Eggkeep/eggkeep#readme). Update both together.

## Publishing

Push to `main` of `Eggkeep/eggkeep.github.io`, then in the repository's Settings, Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.

## Licence

LGPL-3.0-or-later, like the rest of the project. The fonts are under the SIL Open Font License 1.1.
