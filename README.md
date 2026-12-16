# [Astro](https://astro.build) GitHub Pages Template

## Local development

Use **Node.js 24** and **pnpm 11.28.13**. Run these commands from the project root.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:4321](http://localhost:4321) or the URL printed by Astro.

## 🤖 Automatic Deployment to GitHub Pages

This minimal Astro project template comes with a [GitHub Action](https://github.com/features/actions) that automatically deploys your site to [GitHub Pages](https://pages.github.com/).

For more information, please see our complete deployment guide—[Deploy your Astro Site to GitHub Pages](https://docs.astro.build/en/guides/deploy/github/).

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

Run these commands from the project root.

| Command                          | Action                                          |
| :------------------------------- | :---------------------------------------------- |
| `pnpm install --frozen-lockfile` | Install the versions recorded in `pnpm-lock.yaml` |
| `pnpm dev`                       | Start the local development server              |
| `pnpm check`                     | Check Astro and TypeScript files                |
| `pnpm build`                     | Build the production site in `dist/`             |
| `pnpm preview`                   | Preview the production build locally            |
| `pnpm astro --help`              | Show Astro CLI commands and options             |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).


