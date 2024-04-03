## Installation

1. Install [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) or [nvm-windows](https://github.com/coreybutler/nvm-windows).
2. Run `npm install` in the root directory.
3. Set **required** [environment variables](https://github.com/kwickramasekara/photo-grid/wiki/Customizations#environment-variables) in a `.env` file in the root directory.
4. Run `npm start`.
5. Open [localhost:3333](http://localhost:3333) and [localhost:3333/admin/](http://localhost:3333/admin/) in your browser.

> [!NOTE]
See [Customizations](https://github.com/kwickramasekara/photo-grid/wiki/Customizations) page for additional customization options.

## Sanity Vision

An optional [Sanity Vision](https://www.sanity.io/docs/the-vision-plugin) plugin can be installed to run GROQ queries (API calls to Sanity content database) from within the admin page. When contributing, please ensure it is not committed to git to help keep the project dependencies short.