## Environment variables

Create a `.env` file in the root directory with the following required variables, optional variables can be set as necessary. Remember to set these variables in your CI/CD environment as well. 

| Key | Description | Default | Required |
| --- | ----------- | ------- | -------- |
| `SANITY_STUDIO_PROJECT_ID` | Sanity project ID. Create yours at [sanity.io](https://www.sanity.io/get-started/create-project). | `-` | Yes |
| `SANITY_STUDIO_DATASET` | Sanity dataset name. | `production` | No |
| `CACHE_DURATION` | Duration to cache Sanity data. Reduces API calls during development ([options](https://www.11ty.dev/docs/plugins/fetch/#change-the-cache-duration)). | `0` | No |