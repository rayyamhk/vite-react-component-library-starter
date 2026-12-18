# Vite React Component Library Starter

This is a starter template for creating React component libraries using Vite. It includes a robust set of features to help you develop, test, and build your library efficiently.

## Features

- React 19: A JavaScript library for web and native user interfaces.
- TypeScript 6.0: A strongly typed superset of JavaScript.
- Tailwind 4: A utility-first CSS framework.
- Storybook 11: A frontend workshop for building UI components and pages in isolation.
- Vite 8: A next generation frontend tooling that runs and builds your library incredibly fast.
- Vitest 5: A next generation testing framework.
- ESLint 10: A tool that finds and fixes problems in your code.
- Prettier 3: A code formatter.
- Husky 9: A pre-commit hook.
- GitHub Actions: Checks pull requests and deploys your Storybook to GitHub Pages automatically.

## Get Started

Requires Node.js 26 (see `.nvmrc`). pnpm 12 is recommended.

1. Clone this repository
2. Install dependencies using `pnpm i`

## Scripts

- `dev`: Starts the local Storybook server, use this to develop and preview your components.
- `test`: Runs all your tests with vitest.
- `test:watch`: Runs tests in watch mode.
- `build`: Builds your Storybook as a static web application.
- `build:lib`: Builds your component library with Vite.
- `lint`: Runs ESLint.
- `format`: Formats your code with Prettier.
- `format:check`: Checks formatting without changing files.

## Usage

Consumers install your package alongside `react` and `react-dom` 19, then import the CSS once (for example in the app's entry file), since the JavaScript doesn't import it:

```tsx
import 'your-library/css';
import { Button } from 'your-library';
```

## Using this template

- Rename the package: update `name`, `description` and `author` in `package.json`.
- Remove `"private": true` from `package.json` when you're ready to publish.
- Update the copyright holder in `LICENSE`.
- In your GitHub repository, go to Settings → Pages and set Source to "GitHub Actions", or the Storybook deploy fails.
- If your default branch isn't `master`, update `branches` in both workflows under `.github/workflows/`.

## Scoping class names with a prefix

If your consumers also use Tailwind, your library's classes and theme variables can clash with theirs. To avoid that, give your library's classes a [prefix](https://tailwindcss.com/docs/styling-with-utility-classes#using-the-prefix-option), for example `mylib` (use something short and unique to your library):

1. Add the prefix to the Tailwind import in `lib/global.css`:

   ```css
   @import 'tailwindcss' prefix(mylib);
   ```

2. Write every class with the prefix first, before any variant. Classes without the prefix no longer generate any CSS.

   ```tsx
   <button className="mylib:bg-indigo-500 mylib:hover:bg-indigo-500/90 mylib:disabled:opacity-50" />
   ```

3. Tell tailwind-merge about the prefix, so it can still merge classes, by replacing the `twMerge` import in your components:

   ```ts
   import { extendTailwindMerge } from 'tailwind-merge';

   const twMerge = extendTailwindMerge({ prefix: 'mylib' });
   ```

Theme variables get the prefix too (for example `--mylib-color-indigo-500`). The prefix doesn't affect Tailwind's base reset (Preflight), which still applies to the whole page.

## License

MIT
