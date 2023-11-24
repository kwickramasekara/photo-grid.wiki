## Environment variables

Create a `.env` file in the root directory with the following required variables, optional variables can be set as necessary. Remember to set these variables in your CI/CD environment as well. 

| Key | Description | Default | Required |
| --- | ----------- | ------- | -------- |
| `SANITY_STUDIO_PROJECT_ID` | Sanity project ID. Create yours at [sanity.io](https://www.sanity.io/get-started/create-project). | `-` | Yes |
| `SANITY_STUDIO_DATASET` | Sanity dataset name. | `production` | No |
| `CACHE_DURATION` | Duration to cache Sanity data. Reduces API calls during development ([options](https://www.11ty.dev/docs/plugins/fetch/#change-the-cache-duration)). | `0` | No |

## Configurable properties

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
