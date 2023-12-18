## Feature-packed dashboard
A backend UI that allows you to easily perform bulk image uploads, tagging, search and do many other things.
![Screenshot of admin UI](https://ucarecdn.com/9ea8306e-da8f-4cc5-9feb-5be64a40f19f/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/)

## Fast and minimal
Uses [Sanity](https://sanity.io) headless CMS to handle assets which enables on-the-fly image manipulations, global distribution (CDN), client specific file formats (webp) and many other features. Pages are built with [11ty](https://11ty.dev/) static site generator and builds only take 6mins (demo site, M1 Mac Mini). Best of all, Photo Grid can be hosted totally free at static site hosts such as Netlify and Vercel. 

## Performant
Almost perfect [scores](https://pagespeed.web.dev/analysis/https-photo-grid-demo-netlify-app/l1jmucixw0?form_factor=desktop) on web vitals.

## Themes
Photo Grid will automatically switch light and dark themes based on user's system settings. This can also be overridden to use either light or dark regardless of user settings.

## Layout options
Photo Grid offers both a masonry and a grid layout (similar to Instagram) which can be further customized with different grid spacings, display orders and etc.

## Photo information
Information extracted from EXIF data as well as user provided information such as titles, descriptions and tags are available on each preview page.
![Photo information](https://ucarecdn.com/c52b6f94-6909-455b-bdd3-11b16b399d54/-/scale_crop/1600x1600/-/format/auto/-/quality/smart_retina/)

## Lazy loading of images
Images are loaded only when they come in to view in the main grid. So, have as many images as you want, without worrying about the performance.

## Download originals 
If enabled, Photo Grid will show a button to download source image.

## External links
Links can be set to any external URL, and since Photo Grid uses [Simple Icons](https://simpleicons.org/), they will also have the associated logo automatically.

## RSS
An RSS feed is available at the root as `/feed.xml`. This is automatically generated with the `src/rss.njk` file.

## Keyboard shortcuts
Several keyboard shortcuts are available in preview pages for easier navigation.

## Share cards on social media
Since Photo Grid configures Open Graph data for each preview page, photo links appear beautifully with rich information when shared on social media and messaging apps. 

## Customization options
Photo Grid allows multitude of [customizations](https://github.com/kwickramasekara/photo-grid/wiki/Customizations), and applying custom styling is also much easier due to Tailwind.