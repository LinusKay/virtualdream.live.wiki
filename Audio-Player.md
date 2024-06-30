# Audio Player Overview
Virtual Dream comes built-in with a custom audio player which users can place on their sites. The handling scripts is located at `src/assets/scripts/audioplayer/`. The player is built to be highly customisable, whilst being simple for visitors to use. Multiple tracks can be loaded into the audioplayer, and it will automatically loop through them all.

# Using the audio player
Load the audioplayer script on the page, via the `audioplayer.php` loader file.
```php
<?php
    echo "<script src='$assetBaseUrl/scripts/audioplayer/audioplayer.php' type='module'></script>\n";
?>
```
Then call the `window.createAudioPlayer()` function, with the parameters to your liking.
```js
<script>
    window.addEventListener("load", function() {
        window.createAudioPlayer({
            playerXY: [50, 350],
            dragEnabled: true,
            backgroundColour: "black",
            borderColour: "white",
            borderWidth: "2",
            borderStyle: "outset",
            textColour: "white",
            playIcon: "/img/audioplayer/play-invert.png",
            pauseIcon: "/img/audioplayer/pause-invert.png",
            timelineBackgroundColour: "white",
            timelineColour: "black",
            timelineOpacity: 1,
            showCover: false,
            playerWrapBackground: "/img/audioplayer/skins/yellinghead.png",
            playerWrapBackgroundOffset: [-5, -110],
            songs: [
                { 
                    file: "src/tracks/He Who Holds the Zest.mp3",
                    title: "He Who Holds the Zest...",
                    artist: "Funk Tempest",
                    cover: "src/img/hewhoholdsthezest.jpg"
                },
                {
                    file: "src/tracks/Must Learn to Control the Zest.mp3",
                    title: "...Must Learn to Control the Zest",
                    artist: "Funk Tempest",
                    cover: "src/img/mustlearntocontrolthezest.jpg"
                }
            ]
        });
    });
    
</script>
```
This will create an audio player as below

![audio player custom style example](https://i.imgur.com/JtJ4jpP.png)