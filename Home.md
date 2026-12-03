# Welcome to the TPMapEditor wiki

If you want to learn more about map editing in Treasure Planet: Battle at Procyon, you've come to the right place.

This wiki's goal is to provide a full documentation about the values from the map file, and the values from the editor. You will also find useful informations about the editor like default keyboard shortcuts.

## How does it work ?

The editor uses your TPGame folder as a database. This means almost everything is loaded from your game files.

It uses the file `AppSettings.ini`, where the game lists your directory. Here is the list of what is loaded from this file :
- GUI TEXTURES
- MESH DATA
- EFFECTS DIRECTORY
- FLAG TEXTURES
- SOUND DIRECTORY
- WORLD FILES
- WORLD OBJECT FILES DIRECTORY

The app also uses `String.ini` to load the strings (txt and headers).

## Custom world objects

It is very common for a mod to add new world objects, and the map editor totally support this. By default, the editor comes with vanilla objects images, but it loads world objects from your WorldObject folder, so you can technically just change your TPGame folder in the app settings and use your new objects. However you might want to have a nice image with the correct scale to use on the editor. To do so, I included a Python script to use with Blender.

### Step 1 : Download Blender
I use Blender 4.5.5 for this tutorial, but it works for older version (down to 2.93). I don't know about other versions.  
Go to https://www.blender.org/download/lts/4-5/, download the installer (or the zip version), and install the thing.

### Step 2 : Download TPToolkitUI
TPToolkitUI is available here : https://github.com/Randhomme/TPToolkitUI/releases/latest

This tool will allow you to export the meshes used by your world object into a 3d file (glb or obj), usable by Blender. To do so, open the tool, go to the Mesh tab, uncheck `Export lods`, click on `X MDB to 1 3D file`. Then select your meshes, and export to an obj file wherever you want (make sure to select the obj format when exporting the file).

### Step 3 : Using the Python script
Now for the fun part, we use a Python script to run Blender. Basically anything you do in Blender can be reproduced in a script. The script will create a "top down" render view of your object. You should find the script alongside the map editor, it's named `render_topdown.py`.

You could run the script manually by opening a terminal in the Blender folder and typing the correct command, but I made a script for that. It's named `render_topdown_1_1.bat`. Open this file with your favorite text editor. Set the 3 variables `BLENDER_DIR`, `INPUT_DIR` and `OUTPUT_DIR` with the correct folder. `BLENDER_DIR` is where Blender.exe is located on your machine, `INPUT_DIR` is the folder where your obj files are located, and `OUTPUT_DIR` is the folder you want your new world object image to be exported to.
What the script does is fairly simple : it loops through all the obj files of `INPUT_DIR` and run the Python script to create images in `OUTPUT_DIR`.

### Step 4 : Make it work in the editor
Finally, in `OUTPUT_DIR`, you will find an image of your object, and an XML file. The XML file is used to make 2D rotation accurate compared to 3D rotation around Z axis (3D rotation in game is around center of object, but it's different from center of image). Drag and drop the files in `ImageData/WorldObjects`, where you can already find all the world object images and the XML files.

Final step : reload the world objects in the editor (`Settings>Reload>World object types`)