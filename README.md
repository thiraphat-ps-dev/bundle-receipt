# Bundle Receipt

Paste a `package.json`, get the bill. Every dependency is a line item on a shop receipt, and its price is what it weighs once installed.

**Live:** https://thiraphat-ps-dev.github.io/bundle-receipt/

## What it does

- Reads `dependencies` and `devDependencies` from a pasted, dropped or opened `package.json`.
- Looks up each package on the public npm registry and prints its unpacked size as the price, with subtotals, a grand total and the priciest item.
- Orders items as listed or heaviest first, with or without devDependencies.
- Saves the receipt as a PNG, or copies it to the clipboard, ready to share.

## What the numbers mean

The price is the **unpacked size of that package alone** — what lands in `node_modules` for it. It is not your shipped bundle size, and it does not include transitive dependencies.

Versions are resolved simply: a range such as `^18.2.0` is priced at `18.2.0`, and a range without a full version (`^18`, `*`) is priced at the package's `latest`. Local, workspace and git dependencies, and old versions the registry holds no size for, show as `N/A`.

## Privacy

- Everything runs in the browser — there is no backend.
- The only data sent anywhere is each package name and version, to `registry.npmjs.org`. A Content-Security-Policy blocks requests to any other host.
- Your `package.json` is not uploaded or stored.

## Usage

Open the live link above, or download `index.html` and open it directly. It has no dependencies and no build step.

## License

MIT
