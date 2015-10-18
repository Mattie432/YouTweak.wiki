# Introduction
You can install a developer build of the extension from an external source (not the official store) which could be useful for debugging/testing purposes or if you wish to build the source code for yourself.

# Instructions
## Chrome
NOTE: Chrome will disable developer extensions upon restart. If you wish to keep using the developer build remember to re-enable it.
### Enable Developer Mode
1. Click the menu bar in the top right -> More tools -> Extensions (Or click this [link](chrome://extensions/) ).
2. The top right of the extension page shows a check box saying 'developer mode', enable this.
3. After enabling developer mode you will now have three extra buttons at the top of the extension list.

### Installing from source
1. If you have a source folder containing the code you can use this directly.
2. Click 'Load Unpacked Extension' button.
3. Select the folder containing the source files (the folder containing the 'manifest.json')
4. You have now loaded the extension and are able to directly edit the source code & have it take effect.
5. To update the extension to any changes you make you need to return to the extension page and click 'reload' next to the extension name (or press Ctrl + R).

### Installing packed extension (.crx)
1. Download the packed extension file (.crx)
2. Open the extensions page in chrome ([link](chrome://extensions/))
3. Drag the extension file onto the extensions page.
4. The extension will be installed.