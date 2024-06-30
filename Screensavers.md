# Screensavers Overview
When the user leaves a page idle for some time they will be shown a screensaver. This is handled by the scripts at `src/assets/scripts/screensaver/`. 

# Managing/Creating Screensavers
The `screensaver.js` file contains all the relevant logic. The screensaver idle time can be set in milliseconds using the `idleTime` variable. 
Creating screensavers works similarly to infections and is built to easily allow slotting in of more content. 

The `availableScreensavers` array contains a pool of screensavers to be chosen from randomly. Simply create a function with your screensaver logic and reference it in this array with a given name.

```js
const availableScreensavers = {
    "bounceRandom": screensaverBounceRandom,
    ...
    "myCoolScreensaver": screensaverMyCoolScreensaver
};

function screensaverMyCoolScreensaver() {
    ...
}
```