## Favicons

Replace all the icons located in the `public/icons` directory. If the icon file names are different or there are additional icons, `src/_includes/layouts/base.njk` file will need to be updated accordingly.

### Public directory

Any file placed in the `public` directory will be copied as-is into the `dist` folder during build and they will also be served at the root during development. This can be useful for files like `robots.txt` or any other assets that need to be served as-is without any kind of processing.

To learn more, see Vite documentation on [Assets Handling](https://vitejs.dev/guide/assets#the-public-directory). 