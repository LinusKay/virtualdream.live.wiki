# Advertisement Overview
Many webmasters make use of Virtual Dream's in-built advertising system to get their sites out there. Anybody can host ads on their page, and creating ads is just as easy. Ads can come in two different formats: banners and cards. Currently, advertising content is handled by `sites/advertising/`. All logic is handled by `adverts.js`, which is automatically loaded by `setup.php` via `adverts.php`. 

# Creating Advertisements
Both formats of advertisement require images to be created. The recommended resolutions for these are `468x55` (banners) and `180x150` (cards).
1. Place the ad image in either `card/images/` or `banner/images/`. 
2. Add an entry to either `card/adverts.csv` or `banner/adverts.csv` with the below format
`URL, ad_image`, eg `https://downloadmania.virtualdream.live,downloadmania_banner.jpg`. (Specify only the image name in the CSV entry without the directory its located in).

# Hosting Advertisements
Users can easily host ads on their pages by adding a `div` element with the class relevant to the desired ad format. The handler scripts will handle the rest. Users do not have control over what ads show on their page, as advertisements are all pulled from the same pool. 
```html
<div class="advertisement-banner"></div>
<div class="advertisement-card"></div>
```