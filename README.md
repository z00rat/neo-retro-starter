# Neo-Retro Starter

![Screenshot](ss.avif)

## Updating

Sync components, package versions, and the agent skill with the latest [Neo-Retro](https://github.com/z00rat/neo-retro):

```bash
bun run update:neo-retro
```

The updater overwrites registry components, so it stops if there are uncommitted changes (`--force` skips that). It trashes files the design system no longer ships, and runs `check` last. It also offers to replace itself when a newer version exists.

A project that has no updater, or an old one, needs it downloaded once. The project needs a `components.json` that points at the Neo-Retro registry.

```bash
curl -fsSL --create-dirs -o scripts/update-neo-retro.ts https://neo-retro.zurat.dev/r/update-neo-retro.ts
bun scripts/update-neo-retro.ts
```

The updater does not edit project config. If `bun run build` warns about `eval` or `exports` in video packages, copy the `vendorFixes` plugin from [vite.config.ts](vite.config.ts).
