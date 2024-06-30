# Stickers Overview
The stickers feature allows for user to place fun draggable images on their screens will persist across Virtual Dream sites. Pressing the `s` key will place a random sticker at the cursor position. Stickers can be re-positioned by clicking and dragging, and can be deleted by either double-clicking the sticker, or dragging it to the rubbish bin visible in the botton-left corner of the screen whilst dragging.

The scripts for this are located in `src/assets/scripts/stickers/`. The `stickers.php` file is loaded automatically by `setup.php` on every page.

## Toggling Stickers
When the sticker button is pressed, a random sticker will be chosen from a pool of active stickers. This pool can be edited on the `stickers` page, which provides a toggle for each individual sticker. 

![stickers page](https://i.imgur.com/PAcoL9b.png)

# Creating New Stickers
New stickers can be added by adding a new item to the `stickers` array in `configurestickers.php`. This will automatically add them to the pool on the stickers page.

```php
$stickers = [
    "$assetBaseUrlStickers/polyfox2-transparent.gif",
    "$assetBaseUrlStickers/skull-spin.gif",
    "$assetBaseUrlStickers/planet8.gif",
    "$assetBaseUrlStickers/planet3.gif",
    "$assetBaseUrlStickers/planet4.gif",
    "$assetBaseUrlStickers/planet5.gif",
    "$assetBaseUrlStickers/planet6.gif",
    "$assetBaseUrlStickers/dollar.gif",
    "$assetBaseUrlStickers/dragon.gif",
    "$assetBaseUrlStickers/bird-rotate.gif",
    "$assetBaseUrlStickers/bit.png"
];
```