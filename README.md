# GitHub Focus Top Repositories Search

A userscript that opens the "Top repositories" search on the GitHub dashboard
automatically and focuses it, so you can type a repository name right away
instead of clicking the magnifier icon first.

## Install

1. Install a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/).
2. Open [github-focus-top-repositories-search.user.js](https://raw.githubusercontent.com/oooooooo/github-focus-top-repositories-search.user.js/main/github-focus-top-repositories-search.user.js)
   and confirm the installation.

If you installed this script as "GitHub Auto Open Repo Search", delete that
version and install it again from the link above.

## How it works

On `https://github.com/`, the script finds
the search button next to "Top repositories" and clicks it once per visit,
then moves the keyboard focus to the "Search for repositories" field.
If the page moves the focus elsewhere, as the Copilot field does when it
loads, the script takes it back until you click elsewhere, press Tab or use
a keyboard shortcut.
If you close the search, it stays closed until you navigate back to the
dashboard.

The script starts only when `https://github.com/` is loaded, so it does not
run when you reach the dashboard through an in-page link from another page.

## Development

```sh
pnpm install
pnpm test
pnpm lint
```

## License

[MIT](LICENSE)
