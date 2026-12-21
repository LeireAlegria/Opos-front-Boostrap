# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

npm run dev

## Backend API

The opposition catalog and opposition detail pages use the Django API at
`http://127.0.0.1:8000/api` by default. Set `VITE_API_BASE_URL` to override the
base URL, for example `VITE_API_BASE_URL=http://oposnavarra-api.com/api`.

## Production SPA routing

When hosting this single-page app on S3 behind CloudFront, configure CloudFront
to serve `/index.html` with an HTTP 200 response for missing app routes (S3 can
return 403 or 404 for these paths). Otherwise routes such as `/login/` return a
CloudFront 404 before the React app can render them.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.
