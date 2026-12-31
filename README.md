# landingpage

The page at <https://octocompose.dev/>, for octoctl and octohost.

It is plain HTML and CSS with no build step. Serve the contents of `public/` at
the root of the domain. Only `/` changes: `/octoctl/`, `/octohost/` and the
`?octo-get=1` answers under `/v1` have to stay as they are.

The colors are those of `docs/stylesheets/extra.css` in octoctl and octohost, and
the page follows the system's light or dark setting. The fonts in `public/fonts/`
are Gabarito, Roboto and Roboto Mono, all under the SIL Open Font License.

## License

[MIT](LICENSE), except for the fonts in `public/fonts/`.
