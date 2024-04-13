Steps below will get you up and running for free in 5 mins! If you would rather check things out locally, please see the [local development](https://github.com/kwickramasekara/photo-grid/wiki/Local-development) wiki.

## Step 1 - deploy

[![Deploy to Netlify](https://img.shields.io/badge/deploy_to_netlify-blue?style=for-the-badge&logo=netlify&logoColor=white&color=3550E4)](https://app.netlify.com/start/deploy?repository=https://github.com/kwickramasekara/photo-grid#SANITY_STUDIO_PROJECT_ID) [![Deploy to Vercel](https://img.shields.io/badge/deploy_to_vercel-black?style=for-the-badge&logo=vercel&logoColor=1a1a1a&color=fff)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fkwickramasekara%2Fphoto-grid&project-name=photo-grid&repository-name=photo-grid)

Choose either Netlify or Vercel - these services are recommendations only and Photo Grid can be hosted at any static site host.

Note that once the deployment is complete and you try to access `/admin` page, it will show an error about the Sanity project ID. This is expected and you may continue with the steps below.

## Step 2 - set up CMS

[![Setup Sanity](https://img.shields.io/badge/Setup_Sanity-orange?style=for-the-badge&logo=sanity&logoColor=fff&color=DD523F)](https://www.sanity.io/get-started)

You can set "blog" as the data structure type if Sanity prompts you for it, but this is not important. 

## Step 3 - set variables

Set the required [environment variables](https://github.com/kwickramasekara/photo-grid/wiki/Customizations#environment-variables) in your site host and redeploy the site. You can now visit `/admin` page and start adding photos! 🎉 

Once you successfully log in to the `/admin` page for the first time, Sanity will prompt you to set a CORS URL on Sanity admin - this is expected and required.

## Step 4 - customize 
You can customize the Photo Grid instance using the available [options](https://github.com/kwickramasekara/photo-grid/wiki/Customizations#properties). This can be done by either directly editing the `photo-grid.json` file or by setting up the repository [locally](https://github.com/kwickramasekara/photo-grid/wiki/Local-development).