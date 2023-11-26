## Environment variables

Create a `.env` file in the root directory with the following required variables, optional variables can be set as necessary. Remember to set these variables in your CI/CD environment as well. 

| Key | Description | Default | Required |
| --- | ----------- | ------- | -------- |
| `SANITY_STUDIO_PROJECT_ID` | Sanity project ID. Create yours at [sanity.io](https://www.sanity.io/get-started/create-project). | `-` | Yes |
| `SANITY_STUDIO_DATASET` | Sanity dataset name. | `production` | No |
| `CACHE_DURATION` | Duration to cache Sanity data. Reduces API calls during development ([options](https://www.11ty.dev/docs/plugins/fetch/#change-the-cache-duration)). | `0` | No |

## 404 Page

Most hosting platforms automatically serve a `404.html` page, but Photo Grid provides a custom 404 page that matches the rest of the site. Most platforms are able to pick it up automatically, but if not, an `.htaccess` file can be used to redirect to the custom page depending on the platform.

```apache
ErrorDocument 404 /404.html
```