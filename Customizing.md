## Properties

[`photo-grid.json`](https://github.com/kwickramasekara/photo-grid/blob/main/photo-grid.json) contains customizable properties for both the UI and Admin interfaces. See below for the description of each property.

| Key                                | Description                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------------- |
| `admin.title`                      | Title of the admin interface.                                                                     |
| `app.allowIndexing`                | Allow search engines to index and show in search results - `true` or `false`.                     |
| `app.basePathName`                 | Relative path where Photo Grid is served from (eg: `portfolio` for example.com/portfolio).        |
| `app.domain`                       | Used for open graph metadata. Avoid trailing forward slashes.                                     |
| `app.port`                         | Port to run the local dev server.                                                                 |
| `app.previewPathName`              | Path to store and serve individual images (eg: `photo`). Leave empty to use root.                 |
| `author.instagram`                 | Instagram handle of the author.                                                                   |
| `author.links`                     | Name-url pair for external links. Supports all icons from [Simple Icons](https://simpleicons.org) (ref: [brand slugs](https://github.com/simple-icons/simple-icons/blob/master/slugs.md))                                                                      |
| `author.url`                       | Bio link for the author.                                                                          |
| `metadata.description`             | Description for the Photo Grid site to help with SEO.                                             |
| `metadata.language`                | HTML language specification.                                                                      |
| `metadata.title`                   | SEO and metadata title for Photo Grid pages.                                                      |
| `ui.allowDownload`                 | Show download button - `true` or `false`.                                                         |
| `ui.colorPreference`               | Background color preference - `auto`, `dark` or `light`.                                          |
| `ui.displayOrder`                  | Ordering for the grid - `asc` or `desc`.                                                          |
| `ui.gridGap`                       | Gap between images in rems (Tailwind uses rem for spacing).                                       |
| `ui.gridLayout`                    | Grid layout - `masonry` or `square`                                                               |
| `ui.previewBgDynamicColors`        | Use prominent colors of the image as preview page background - `true` or `false`                  |
| `ui.previewImageWidth`             | Length of preview image in pixels (applies to the longest side).                                  |
| `ui.showDetails`                   | Show modal with image tags, exif data and etc. - `true` or `false`.                               |
| `ui.showDetailsExif`               | Camera and exposure info shown within the modal - `true` or `false`.                              |
| `ui.thumbnailWidth`                | Length of grid thumbnail in pixels (applies to the longest side).                                 |

> [!IMPORTANT]
Make sure to restart the app after making changes.

## Favicons

Replace all the icons located in the `public/icons` directory. If the icon file names are different or there are additional icons, `src/_includes/layouts/base.njk` file will need to be updated accordingly.

## Public directory

Any file placed in the `public` directory will be copied as-is into the `dist` folder during build and they will also be served at the root during development. This can be useful for custom fonts or any other assets that need to be served as-is without any kind of processing.

To learn more, see Vite documentation on [Assets Handling](https://vitejs.dev/guide/assets#the-public-directory). 