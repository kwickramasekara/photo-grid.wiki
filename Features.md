## Feature-packed dashboard
A backend UI that allows you to easily perform bulk image uploads, tagging, search and many other functions.
<details><summary>View screenshot :camera_flash:</summary><img src="https://ucarecdn.com/9ea8306e-da8f-4cc5-9feb-5be64a40f19f/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of admin UI" /></details>

## Fast and minimal
Uses [Sanity](https://sanity.io) headless CMS to handle assets which enables on-the-fly image manipulations, global distribution (CDN), client specific file formats (webp) and many other features. Pages are built with [11ty](https://11ty.dev/) static site generator and builds only take 6secs (demo site, M1 Mac Mini). Best of all, Photo Grid can be hosted totally free at static site hosts such as Netlify and Vercel. 

## Performant
Perfect [scores](https://pagespeed.web.dev/analysis/https-photo-grid-demo-netlify-app/l1jmucixw0?form_factor=desktop) on web vitals.

## Themes
Photo Grid will automatically switch light and dark themes based on user's system settings. This can also be overridden to use either light or dark regardless of user settings.

## Layout options
Photo Grid offers both a masonry and a grid layout (similar to Instagram) which can be further customized with different grid spacings, display orders and etc.
<details><summary>View screenshot :camera_flash:</summary><br/><p>Masonry layout with a 0.25rem gap and in descending order:</p><img src="https://ucarecdn.com/a84303f4-a63d-4d55-8a71-f4a10b86a136/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of masonry layout" />
<br/><br/>
<p>Square layout with a 1rem gap and in ascending order:</p><img src="https://ucarecdn.com/4623c689-b529-451c-8a3b-06091662e4d7/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of square layout" /></details>

## Photo information
Information extracted from EXIF data as well as user provided information such as titles, descriptions and tags are available on each preview page.
<details><summary>View screenshot :camera_flash:</summary><img src="https://ucarecdn.com/af2e73ec-9064-4386-9462-4cf17fcbfb09/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Photo information" /></details>

## Lazy loading of images
Photo Grid shows blurred placeholders (inlined base64 images) first, and if it comes in to view, the high-res image is faded-in elegantly.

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

## Color-matched backgrounds
If enabled, preview pages can show gradients with prominent colors found in the photo.
<details><summary>View screenshot :camera_flash:</summary><img src="https://ucarecdn.com/04f475fc-b39d-4c14-9c97-6ba8bf72339c/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of background colors" /></details>

## Easier styling
Applying custom styles is much easier thanks to Tailwind.