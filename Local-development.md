## Installation

1. Run `npm install` in the root directory.
2. Run `npm start`.
3. Open [localhost:3333](http://localhost:3333) and [localhost:3333/admin/](http://localhost:3333/admin/) in your browser.

> [!NOTE]
Please refer to the [`.nvmrc`](https://github.com/kwickramasekara/photo-grid/blob/main/.nvmrc) file for the recommended Node version prior to installation. If you do not have Node installed, please refer to the official [documentation](https://nodejs.org/).

## Configuration

[`photo-grid.json`](https://github.com/kwickramasekara/photo-grid/blob/main/photo-grid.json) contains customizable properties for both the UI and Admin interfaces. See below for the description of each property.

| Key                                | Description                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------------- |
| `admin.sanity.dataset`             | Sanity dataset name (default: `production`). :warning:                                            |
| `admin.sanity.projectId`           | Sanity project ID. Create yours at [sanity.io](https://www.sanity.io/get-started/create-project). :warning: |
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

> [!WARNING]
It is highly [recommended](https://www.sanity.io/docs/environment-variables) to use environment variables to store these values to avoid checking them into version control. To do so, create a `.env` file in the root directory with `SANITY_STUDIO_PROJECT_ID` and `SANITY_STUDIO_DATASET` variables. Remember to set these variables in your CI/CD environment as well. However, do note that these values get bundled with client-side Javascript during the build process.

> [!IMPORTANT]
Make sure to restart the app after making config changes.

## Cache

When developing locally, Sanity API responses are cached for **1 day** by default to avoid excessive API calls. To purge the cache, delete  the directory below and restart the app. 

`node_modules/.cache/photo-grid/data/sanity`

Alternatively, `CACHE_DIR` and `CACHE_DURATION` environment variables can also be used to change these default behaviors. Refer to 11ty documentation for available duration [options](https://www.11ty.dev/docs/plugins/fetch/#change-the-cache-duration).