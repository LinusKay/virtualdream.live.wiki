# Page Structure
All pages should contain an `includes()` statement referencing the `setup.php` file, located at `virtualdream.live/src/setup.php`. This file enables functionality for a lot of core features, such as stickers and malware, and serving correct domain-relative links. As sites are served from the `virtualdream.live/sites/` directory, this should usually be `include('../../src/setup.php');` but can be adjusted as required.

Sites are welcome to use any method of styling the developer feels like at the time, be it inline, using <style> tags, or separate stylesheets.

Template:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to Virtual Dream!</title>
    <?php 
        include('../../src/setup.php');
    ?>
</head>
<body>
   <p>Hello World!</p>
</body>
</html>
```

# Asset Structure
Typically, pages will have their assets structured as below, with a main `src` directory, containing separate directories for grouping file types. This however is only recommended for consistency, and is not a requirement. 
```
└───site1
│	 └───src
│	       ├───img
│	       └───audio
```

Alternatively, assets can be pulled from the global assets directory, either locally or via a HTTP reference, eg: `https://assets.virtualdream.live/img/coolImage.jpg`. This directory contains many files that are references multiple times across the domain.

# Additional Special Features
Multiple additional customisation options are available to page owners. These variables **must be called before** `setup.php` is included. 

## Custom Cursor
Users can set custom cursors on their pages by specifying an image file to use with the `cursorCustom` variable.
```php
<?php
    $cursorCustom = "src/img/hand-point-export.png";
    include('../../setup.php');
?>
```

## Cursor Follower
Users can set an image to follow the cursor position using the `cursorFollow` variable. 
```php
<?php
    $cursorFollow = "src/img/3dfunk.gif";
    include('../../setup.php');
?>
```