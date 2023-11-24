## Properties

[`photo-grid.json`](https://github.com/kwickramasekara/photo-grid/blob/main/photo-grid.json) contains customizable properties for both the UI and Admin interfaces. See below for the description of each property.

| Key                                | Description                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------------- |
| `admin.title`                      | Title of the admin interface.                                                                     |
| `author.instagram`                 | Instagram handle of the author.                                                                   |
| `author.name`                      | Name of the author.                                                                               |
| `author.url`                       | Bio link for the author.                                                                          |
| `allowIndexing`                    | Allow search engines to index and show in search results - `true` or `false`.                     |
| `basePathName`                     | Relative path where Photo Grid is served from (eg: `portfolio` for example.com/portfolio).        |
| `colorPreference`                  | Background color preference - `auto`, `dark` or `light`.                                          |
| `description`                      | Description for the Photo Grid site to help with SEO.                                             |
| `displayOrder`                     | Ordering for the grid - `asc` or `desc`.                                                          |
| `gridGap`                          | Gap between images in rems (Tailwind uses rem for spacing).                                       |
| `language`                         | HTML language specification.                                                                      |
| `previewImageWidth`                | Length of preview image in pixels (applies to the longest side).                                  |
| `previewPathName`                  | Path to store and serve individual images (eg: `photo`). Leave empty to use root.                 |
| `port`                             | Port to run the local dev server.                                                                 |
| `showDetails`                      | Show modal with image tags, exif data and etc. - `true` or `false`.                               |
| `showDetailsExif`                  | Camera and exposure info shown within the modal - `true` or `false`.                              |
| `siteUrl`                          | Used for open graph metadata. Avoid trailing forward slashes.                                     |
| `thumbnailWidth`                   | Length of grid thumbnail in pixels (applies to the longest side).                                 |
| `title`                            | SEO and metadata title for Photo Grid pages.                                                      |

> [!IMPORTANT]
Make sure to restart the app after making config changes.

## Favicons

Replace all the icons located in the `public/icons` directory. If the icon file names are different or there are additional icons, `src/_includes/layouts/base.njk` file will need to be updated accordingly.

## Public directory

Any file placed in the `public` directory will be copied as-is into the `dist` folder during build and they will also be served at the root during development. This can be useful for files like `robots.txt` or any other assets that need to be served as-is without any kind of processing.

To learn more, see Vite documentation on [Assets Handling](https://vitejs.dev/guide/assets#the-public-directory). 