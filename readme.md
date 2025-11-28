# Whetharapp

This project now includes a Prettier configuration and a `format` npm script to keep code style consistent across the `src/` files.

**Formatting**: Use Prettier to format source files under `src/`.

- **Install dependencies:** Run this from the project root to install dev dependencies (PowerShell):

```
npm install
```

- **Install Prettier only (optional/troubleshooting):** If `npm run format` reports that `prettier` is not found, install Prettier directly:

```
npm install --save-dev prettier
```

- **Run formatter:**

```
npm run format
```

The `format` script runs Prettier over `src/**/*.{ts,js,css,html,json,md}`. Configuration is in `.prettierrc` and files/directories excluded by `.prettierignore` (for example `video/` and `node_modules/`).

**Notes**:
- The project `package.json` includes a `format` script and a `devDependencies` entry for Prettier. If your environment cannot install the pinned Prettier version, update `package.json` or install Prettier without a version specifier (`npm install --save-dev prettier@latest`).
- Run `npm install` first when opening the project on a new machine.

If you want, I can also update `package.json` to loosen the Prettier version constraint or run the install/format commands for you.
