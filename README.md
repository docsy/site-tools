# @docsy/site-tools

Scripts that a Hugo site's npm scripts call.

The package is not on npm yet. Until it is, reference a commit of this repo, for
example in `devDependencies`, where _`FULL_SHA`_ is the commit's full SHA:

```json
"@docsy/site-tools": "github:docsy/site-tools#FULL_SHA"
```

Call the scripts by path: the package has no bins.

## Pinned Hugo

- `hugo/run-pinned.mjs` runs Hugo, and only a Hugo of the version pinned in
  `.hvm`: the nearest one from the working folder upward.
- `hugo/get-pinned.mjs` prints the Hugo that the runner picks, after fetching
  the pinned version if it finds none. Given a version, it fetches that one.

For example:

```json
"scripts": {
  "hugo": "node node_modules/@docsy/site-tools/hugo/run-pinned.mjs",
  "install:safe": "npm ci --ignore-scripts && node node_modules/@docsy/site-tools/hugo/get-pinned.mjs"
}
```

For where the runner looks for Hugo, and what the get fetches and where it keeps
it, see [Pinned Hugo][] in the Docsy repo, where these scripts come from.

[Pinned Hugo]: https://github.com/docsy/docsy/blob/main/docsy.dev/content/en/project/build/hugo.md
