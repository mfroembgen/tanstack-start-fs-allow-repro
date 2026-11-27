# TanStack Start dev route CSS is empty under Vite 8.4 `server.fs.allow: []`

This is TanStack's `examples/react/start-basic` with three changes: Vite 8.4.0, `server.fs` in `vite.config.ts`, and a route-level CSS import (`src/styles/home.css` in `src/routes/index.tsx`). Nitro is removed to isolate Start.

```sh
npm install
npx vite dev --port 3199 &
curl -s 'http://localhost:3199/@tanstack-start/styles.css?routes=__root__%2C%2F'   # .home-marker { color: rebeccapurple; }
kill %1

FS_ALLOW=empty npx vite dev --port 3199 &
curl -s 'http://localhost:3199/@tanstack-start/styles.css?routes=__root__%2C%2F'   # empty body, no error logged
```

- Default (`strict: 'extended'`, default `allow`): the endpoint returns the route CSS (69 bytes).
- `FS_ALLOW=empty` (`strict: 'extended'`, `allow: []`, Vite's allow-list mode): the page still renders, but the endpoint returns 0 bytes, so route CSS is missing in dev.
