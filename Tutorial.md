This tutorial will teach you how to rip N64 models from an emulator by using a special video plugin, and then import those rips into Blender.

## What You'll Need

* [Blender 3.6](https://www.blender.org/download/releases/3-6/)
* [RMG v0.2.4](https://github.com/Rosalie241/RMG/releases/v0.2.4): Download `RMG-Portable-Windows64-v0.2.4.zip`
* [Latest GLideN64-SceneRipper plugin](https://github.com/scurest/GLideN64-SceneRipper/releases/tag/github-actions): Download `GLideN64-xxxxxxx-Windows-Mupen64Plus-Qt-x64.zip`
* [Latest GLR Importer addon](https://github.com/scurest/blender-import-glr/releases/tag/latest): Download `io_import_glr-latest.zip`
* ROM of your favorite game

The plugin has been tested with RMG v0.2.4. **Please use RMG version 0.2.4 _exactly_.** Newer versions will not work because of incompatible Qt versions.

The import addon has been tested with Blender versions 3.5, 3.6, 4.0, and 4.1. Feel free to use whichever you like. This tutorial uses 3.6. Versions below 3.5 will not work.

## Setup Emulator

1. Unzip `RMG-Portable-Windows64-v0.2.4.zip` into a folder.

   ![](tut/setup-RMG-unzip.png)

2. Open `GLideN64-xxxxxxx-Windows-Mupen64Plus-Qt-x64.zip` and extract the .dll and .ini file inside it into the `Plugins/GFX` folder located inside your RMG folder.

   ![](tut/setup-RMG-unzip-plugin.png)

3. Run `RMG.exe` located in your RMG folder. Open the settings from the menu bar by selecting **Options** ‣ **Settings**.

   ![](tut/setup-RMG-options-settings.png)

4. Under the **Plugins** tab, change the Video Plugin to "GLideN64 SceneRipper". Then press **OK**.

   ![](tut/setup-RMG-change-plugin.png)

5. Open the graphics settings from the menu bar by selecting **Options** ‣ **Graphics Settings**.

   ![](tut/setup-RMG-options-graphics-settings.png)

6. Under the **Texture enhancement** tab, enable the **Use texture pack** and **Generate scene rip textures** options.

   Also take note of the **Texture dump path**. This is where scene rip files will go. By default this is `Cache/texture_dump` inside of your RMG folder.

   ![](tut/setup-RMG-texture-enhancement-tab.png)

7. Under the **Scene Ripping** tab, enable the **Enable Scene Ripping** option.

   ![](tut/setup-RMG-scene-ripping-tab.png)

8. Under the **Hotkey** tab, enable and assign keys to _both_ the **Toggle textures dump** and **Perform scene rip** actions. I'm using <kbd>T</kbd> to toggle texture dumping and <kbd>F</kbd> for ripping.

   ![](tut/setup-RMG-hotkey-tab.png)

9.  Finally, press the **Save and Close** button.
10. Do any other normal setup you would when using an emulator, eg. configure your controller from **Options** ‣ **Input Settings**, etc.

## Rip Scene

1. Open your ROM file with **File** ‣ **Open ROM**.
2. Play the game to where you want to rip.
3. Press <kbd>T</kbd> (or your chosen hotkey) to enable texture dumping. Scenes can only be ripped when texture dumping is on. You should see the message "Texture dump - ON".
4. Press <kbd>F</kbd> (or your chosen hotkey) to rip the current scene. You should see the message "Scene Ripped!".

    ![](tut/rip-scene-scene-ripped.jpg)

## Setup Blender

1. Install Blender if you don't have it. You can get a portable version or use an installer. See Blender's [installation instructions](https://docs.blender.org/manual/en/3.6/getting_started/installing/index.html) if you need help.
2. Open Blender, then open the Preferences window from the menu bar by selecting **Edit** ‣ **Preferences**.

    ![](tut/setup-blender-edit-preferences.png)

3. Under the **Add-ons**, tab, click on the **Install** button.

    ![](tut/setup-blender-addons-install.png)

4. Select the location where you saved `io_import_glr-latest.zip`. Press **Install Add-on**.

    ![](tut/setup-blender-filepick-addon.png)

5. The addon "Import-Export: GLideN64 Rip (GLR) Importer" should be shown in the addon list. Click the checkbox next to it's name to enable it.

    ![](tut/setup-blender-enable-addon.png)

## Import Rip

1. Within Blender, call the importer by selecting **File** ‣ **Import** ‣ **GLideN64 Rip (.glr)**.

    ![](tut/import-scene-file-import.png)

2. The rip files are located inside your RMG folder at `(RMG FOLDER)/Cache/texture_dump/(GAME NAME)/GLideNHQ/scene_rips`. Look for the name of the game you ripped in `(RMG FOLDER)/Cache/texture_dump`.

    ![](tut/import-scene-filepick-game.png)

3. The rip files are named sequentially as `n64_scene.glr`, `n64_scene.0.glr`, `n64_scene.1.glr`, etc. Select one or more files you want to import, and press **Import GLR**.

    ![](tut/import-scene-filepick-glr.png)

4. Ｓｈａｒｅ　ａｎｄ　ｅｎｊｏｙ

    ![](tut/import-scene-done.jpg)

## Centering the Model

If you can't see the scene after import, you may need to move the camera around to find it. To frame everything in view, pick **View** ‣ **Frame All** from the menu in the 3D view (or move your mouse over the 3D View and press <kbd>Home</kbd>).

![](tut/center-model-frame-all.png)

If the view zooms way out, but the model still doesn't appear, the model is probably too big. In that case you can scale the model down by changing the object scale in the Properties editor (0.01 is a good place to start). Then do **Frame All** again to refit the view.

![](tut/center-model-scale.png)

## Disabling Fog

Scenes with fog import with the fog effect _baked in_.

![](tut/fog-baked-fog.jpg)

The fog level at each vertex is controlled by a "Fog Level" mesh attribute. To remove the fog, go to the **Mesh** ‣ **Attributes** panel in the Properties editor, and delete the "Fog Level" attribute.

![](tut/fog-delete-fog-level.png)

You can also disable fog at import time by turning off the **Enable Fog** import option.

![](tut/fog-option.png)

## Exporting to other formats

Shaders will not export to OBJ/DAE/FBX/glTF by default, since the shaders are designed to be N64-accurate, instead of export-compatible. You can run [this script](https://gist.github.com/scurest/2d4d61c4b0de1e585a23f86ca7e385ee) after import to convert the shaders to an exportable form. Paste the script into the text editor, ensure the objects you want to change are selected, and hit the Run Script button.

It works by simply picking one texture to become the diffuse texture and ignoring everything else, which is highly lossy. How much it damages the appearance will depend on the game.

![](tut/export-before-after.jpg)
