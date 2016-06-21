# Changing Resources
Goes over stuff like changing the launcher icon, editing the app's name, and changing other parts of the app.

## Images
### Changing the App Icon:
- Right click on the "mipmap" folder in app/res and go into New > Image Asset. 
- An icon creation tool will appear, make sure 'Launcher Icon' is selected at the top, then use this to generate the icon files. 
- After you have changed the icons, right click on "icontwo.png" inside the mipmap folder, click "Show in Explorer", and replace it with an 800x800 resolution version of the launcher icon. All other image files can be changed using the same method.

## App Name and Description:
All of the text used within the app is located in app/res/values/strings.xml. Most of this file is self-explanatory, however the strings near the bottom of the page should not be modified as they give credit to a few libraries used in the creation of the app.

## Colors
Most of the colors used in the app can be changed in app/res/values/colors.xml. It is recommended not to use a light color for the colorPrimary attribute to preserve readability.

## Wallpaper Sources
All of the wallpapers in the app essentially come from app/java/com/[something]/[something else]/Supplier. A few sample configurations of this file are available on the next page, however it is currently configured to use arrays stored inside app/res/values/strings.xml. 

[Next Page](https://github.com/TheAndroidMaster/Wallpapers/wiki/The-Supplier)