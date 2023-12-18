Photo Grid allows customizations via environment variables and a JSON file, which contains a multitude of configurable properties. 

## Environment variables

Create a `.env` file in the root directory with the following **required** variables. 

| Key | Description | 
| --- | ----------- | 
| `SANITY_STUDIO_PROJECT_ID` | Sanity project ID. Create yours at [sanity.io](https://www.sanity.io/get-started/create-project). |
| `SANITY_STUDIO_HOST_WEBHOOK_URL` | Webhook URL to trigger the build and deploy of the site. Refer to your host's documentation ([Netlify](https://docs.netlify.com/configure-builds/build-hooks/), [Vercel](https://vercel.com/docs/deployments/deploy-hooks#creating-a-deploy-hook)) to create a webhook.| 

> [!IMPORTANT]
Remember to set these variables in your CI/CD environment as well.

### Optional
Following environment variables can be used as needed to modify default behaviors.
| Key | Description | Default | 
| --- | ----------- | ------- | 
| `SANITY_STUDIO_DATASET` | Sanity dataset name. | `production` | 
| `SANITY_STUDIO_HOST_WEBHOOK_METHOD` | HTTP method to use for the webhook call. | `POST` | 
| `CACHE_DURATION` | Duration to cache Sanity data - reduces API calls during development ([see options](https://www.11ty.dev/docs/plugins/fetch/#change-the-cache-duration)). | `0` | 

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
| `author.links`                     | Name-url pair for external links. Supports all icons from [Simple Icons](https://simpleicons.org) (ref: [brand slugs](https://github.com/simple-icons/simple-icons/blob/master/slugs.md))                                                        |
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

## 404 Page

Most hosting platforms automatically serve a `404.html` page, but Photo Grid provides a custom 404 page that matches the rest of the site. Most platforms are able to pick it up automatically, but if not, an `.htaccess` file can be used to redirect to the custom page depending on the platform.

```apache
ErrorDocument 404 /404.html
```

## Favicons

Replace all the icons located in the `public/icons` directory. If the icon file names are different or there are additional icons, `src/_includes/layouts/base.njk` file will need to be updated accordingly.

## Public directory

Any file placed in the `public` directory will be copied as-is into the `dist` folder during build and they will also be served at the root during development. This can be useful for custom fonts or any other assets that need to be served as-is without any kind of processing.

To learn more, see Vite documentation on [Assets Handling](https://vitejs.dev/guide/assets#the-public-directory). 