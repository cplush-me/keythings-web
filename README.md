<p align="center">
  <img src="./packages/brand/assets/keythings-logo.png" alt="Keythings Wallet" width="200" />
</p>

# Keythings Web & Docs

Marketing site ([keythings.xyz](https://keythings.xyz)), documentation site ([docs.keythings.xyz](https://docs.keythings.xyz)), and shared brand assets for [Keythings Wallet](https://github.com/cplush-me/keythings-wallet).

## Repository structure

| Path | Description |
| --- | --- |
| `apps/web` | Marketing site (Next.js static export), deployed to [keythings.xyz](https://keythings.xyz). |
| `apps/docs` | Documentation site (Next.js static export), deployed to [docs.keythings.xyz](https://docs.keythings.xyz). |
| `packages/brand` | Brand tokens (colour, typography) and logo assets shared by the sites. |

## Development

```bash
bun install
```

```bash
bun run web:dev     # Marketing site on http://localhost:3001
bun run docs:dev    # Documentation site on http://localhost:3000
```

## Build & Lint

```bash
bun run build
bun run lint
```

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which static-exports both apps and deploys them to Cloudflare Workers static assets (`keythings-docs` and `keythings-web`). Requires `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets.

## License

[Keeta Token Network Community License](./LICENSE).
