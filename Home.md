# Welcome to the TPMapEditor wiki!

If you want to learn more about map editing in Treasure Planet: Battle at Procyon, you've come to the right place.

This wiki's goal is to provide a full documentation about the values from the map file, and the values from the editor. You will also find useful informations about the editor like default keyboard shortcuts.

## How does it work ?

It uses your TPGame folder as a database. This means almost everything is loaded from your game files.

The app uses the file `AppSettings.ini`, where the game lists your directory. Here is the list of what is loaded from this file :
- GUI TEXTURES
- MESH DATA
- EFFECTS DIRECTORY
- FLAG TEXTURES
- SOUND DIRECTORY
- WORLD FILES
- WORLD OBJECT FILES DIRECTORY

The app also uses `String.ini` to load the strings (txt and headers).

## Custom world objects

It is very common for a mod to add new world objects, and the map editor totally support this. By default, the editor comes with vanilla objects images, but it loads world objects from your WorldObject folder, so you can technically just change your TPGame folder in the app settings and use your new objects. However you might want to have a nice 1:1 image to use on the editor. To do so, I included a Python script to use with Blender.

