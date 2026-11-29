<p align="center">
  <img src="assets/hero.svg" alt="A pixel grid with a heart drawn square by square and a pencil on the last empty square" width="400">
</p>

<h1 align="center">Pixel Art Editor</h1>

<p align="center"><i>Draw pixel art in the browser, square by square.</i></p>

A 30×30 pixel art editor that runs entirely in the browser. Built with Next.js, React, TypeScript
and SCSS modules.

## Features

- Pen, eraser and paint-bucket fill, with any colour
- Undo and redo
- Save as JSON and PNG; load a saved JSON to keep editing
- Example artwork in `public/assets/`

## Run locally

Needs Node 24 and pnpm.

```bash
pnpm install
pnpm dev     # http://localhost:3000
pnpm lint
pnpm build   # static export to out/
```

## Deploy

`.github/workflows/deploy.yml` lints, builds and publishes `out/` to Cloudflare on every push to
`main`. It needs the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

The build is a static export (`output: 'export'` in `next.config.ts`): plain files, no server
runtime, so traffic costs nothing. Adding server-side rendering would mean dropping the export and
paying per request.

Dependabot opens weekly update pull requests for packages and GitHub Actions.

## License

[MIT](LICENSE)
