## Feature-packed dashboard
A backend UI that allows you to easily perform bulk image uploads, tagging, search and many other functions.
<details><summary>View screenshots :camera_flash:</summary><img src="https://ucarecdn.com/9ea8306e-da8f-4cc5-9feb-5be64a40f19f/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of admin UI" /></details>

## Fast and minimal
Uses [Sanity](https://sanity.io) headless CMS to handle assets which enables on-the-fly image manipulations, global distribution (CDN), client specific file formats (webp) and many other features. Pages are built with [11ty](https://11ty.dev/) static site generator and builds only take 6secs (demo site, M1 Mac Mini). Best of all, Photo Grid can be hosted totally for free at static site hosts such as Netlify and Vercel. 

## Performant
Perfect Lighthouse [scores](https://app.netlify.com/sites/photo-grid-demo/deploys/660ce479e17d9200082520e9) on web vitals. 

Note that the SEO score is skewed due to Lighthouse being run on a Netlify subdomain which has search engine crawlers [disabled](https://answers.netlify.com/t/lighthouse-report-crawling-and-indexing-page-is-blocked-from-indexing/109744).

## Themes
Photo Grid will automatically switch light and dark themes based on user's system settings. This can also be overridden to use either light or dark regardless of user settings.
<details><summary>View screenshots :camera_flash:</summary><br/><p>Light theme:</p><img src="https://ucarecdn.com/4fbca9b7-e01a-4c34-838e-862b15afe37d/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Light theme" />
<br/><br/>
<p>Dark theme:</p><img src="https://ucarecdn.com/a1202014-a28b-4516-bde8-468fbb39f4b3/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Dark theme" /></details>

## Layout options
Photo Grid offers both a masonry and a grid layout (similar to Instagram) which can be further customized with different grid spacings, display orders and etc.
<details><summary>View screenshots :camera_flash:</summary><br/><p>Masonry layout with a <code>0.25rem</code> gap and in descending order:</p><img src="https://ucarecdn.com/a84303f4-a63d-4d55-8a71-f4a10b86a136/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of masonry layout" />
<br/><br/>
<p>Square layout with a <code>1rem</code> gap and in ascending order:</p><img src="https://ucarecdn.com/4623c689-b529-451c-8a3b-06091662e4d7/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of square layout" /></details>

## Photo information
Information extracted from EXIF data as well as user provided information such as titles, descriptions and tags are available on each preview page.
<details><summary>View screenshots :camera_flash:</summary><img src="https://ucarecdn.com/af2e73ec-9064-4386-9462-4cf17fcbfb09/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Photo information" /></details>

## Lazy loading of images
Photo Grid shows blurred placeholders (inlined base64 images) first, and if it comes in to view, the high-res image is faded-in elegantly.
<details><summary>View screenshots :camera_flash:</summary><img src="https://ucarecdn.com/000adeaa-e75d-4092-8952-472d2b111745/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of blurred placeholders" /></details>

## Download originals 
If enabled, Photo Grid will show a button to download source image.

## External links
Links can be set to **any** external URL, and since Photo Grid uses [Simple Icons](https://simpleicons.org/), they will also have the associated logo automatically.
<details><summary>View screenshots :camera_flash:</summary><img src="https://ucarecdn.com/bbf48f8a-ea7e-40f4-ab97-bd2f5428a40b/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="External links" /></details>

## RSS
An RSS feed is available at the root as `/feed.xml`. This is automatically generated with the `src/rss.njk` file.

## Keyboard shortcuts
Several keyboard shortcuts are available in preview pages for easier navigation.

## Share cards on social media
Since Photo Grid configures Open Graph data for each preview page, photo links appear beautifully with rich information when shared on social media and messaging apps. 
<details><summary>View screenshots :camera_flash:</summary><img src="https://ucarecdn.com/19bf0b82-9032-4711-b643-e93c471f3885/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Share cards" /></details>

## Color-matched backgrounds
If enabled, preview pages can show gradients with prominent colors found in the photo.
<details><summary>View screenshots :camera_flash:</summary><img src="https://ucarecdn.com/04f475fc-b39d-4c14-9c97-6ba8bf72339c/-/preview/1600x1600/-/format/auto/-/quality/smart_retina/" alt="Screenshot of background colors" /></details>

## Easier styling
Applying custom styles is much easier thanks to Tailwind.