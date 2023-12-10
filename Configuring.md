## Environment variables

Create a `.env` file in the root directory with the following required variables. Remember to set these variables in your CI/CD environment as well. 

| Key | Description | 
| --- | ----------- | 
| `SANITY_STUDIO_PROJECT_ID` | Sanity project ID. Create yours at [sanity.io](https://www.sanity.io/get-started/create-project). |
| `SANITY_STUDIO_HOST_WEBHOOK_URL` | Webhook URL to trigger the build and deploy of the site. Refer to your host's documentation ([Netlify](https://docs.netlify.com/configure-builds/build-hooks/), [Vercel](https://vercel.com/docs/deployments/deploy-hooks#creating-a-deploy-hook)) to create a webhook.| 

### Optional environment variables
Following environment variables can be used as needed to modify default behaviors.
| Key | Description | Default | 
| --- | ----------- | ------- | 
| `SANITY_STUDIO_DATASET` | Sanity dataset name. | `production` | 
| `SANITY_STUDIO_HOST_WEBHOOK_METHOD` | HTTP method to use for the webhook call. | `POST` | 
| `CACHE_DURATION` | Duration to cache Sanity data - reduces API calls during development ([see options](https://www.11ty.dev/docs/plugins/fetch/#change-the-cache-duration)). | `0` | 

## 404 Page

Most hosting platforms automatically serve a `404.html` page, but Photo Grid provides a custom 404 page that matches the rest of the site. Most platforms are able to pick it up automatically, but if not, an `.htaccess` file can be used to redirect to the custom page depending on the platform.

```apache
ErrorDocument 404 /404.html
```