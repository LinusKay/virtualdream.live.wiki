# Webring Overview
Virtual Dream has a number of official webrings that feature sites grouped by site type/category. Webring management resides in the `sites/webrings` directory. 

# Creating Webrings
To create a new webring, edit the `webRingPresets` array. Webrings must have a `name`, `image`, `directory` and `description`. The webring will not be active until `webringsetup.php` is run. This is currently automatically called when a user visits a webring directory page. 

```php
$webRingPresets = [
    ["exampleWebring", "$assetBaseUrl/img/webrings/webring-banner-example.png", "$webringBaseUrl/example", "A placeholder webring for the Wiki!"],
];
```

# Adding Sites to Webrings
To add a site to a webring, edit the `siteToWebrings` array. Simply reference the name of the site, and place the desired webrings in the right-hand side brackets. Whenever a site is visited, a request is done to `/getwebring.php?site=` from `setup.php`. 

```php
$siteToWebrings = [
    "coolexamplesite" => ["exampleWebring", "exampleWebring2"],
];
```