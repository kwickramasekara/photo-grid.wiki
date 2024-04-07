## Tech stack

1. Front-end
    - [Eleventy](http://11ty.dev) - static site generator
    - [Typescript](https://www.typescriptlang.org)
    - [Tailwind CSS](http://tailwindcss.com)
2. Content Management System (CMS)
    - [Sanity](https://www.sanity.io) - headless-CMS for asset management

## Static site

**Local development**: all the files are served from the `_dev` directory.

**Build:** Eleventy runs the build and copies files to `.11ty-vite` and then Vite processes those files and outputs to `_site` directory.

## Relevant discussions

- [Don't use Netlify / sanity to host photo-grid](https://github.com/kwickramasekara/photo-grid/discussions/77)