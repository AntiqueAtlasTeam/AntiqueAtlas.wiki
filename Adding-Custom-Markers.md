Here are the icons available by default as of mod version 4.2:

**"red_x_large"** ![the actual default, used when placing a marker via the GUI](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/red_x_large.png)

**"red_x_small"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/red_x_small.png)

**"google"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/google_marker.png)

**"village"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/village.png)

**"bed"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/bed.png)

**"diamond"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/diamond.png)

**"sword"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/sword.png)

**"pickaxe"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/pickaxe.png)

**"skull"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/skull.png)

**"tower"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/tower.png)

**"scroll"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/scroll.png)

**"nether_portal"** ![](https://raw.githubusercontent.com/Hunternif/AntiqueAtlas/master/src/main/resources/assets/antiqueatlas/textures/gui/markers/nether_portal.png)

You can add your own marker icons by editing the config file `marker_textures.json` located at `.minecraft/config/antiqueatlas/`. The config contains pairs `unique marker type name - texture file`. You can change the textures assigned to default marker types (icons) or add your own. The process of adding your own custom textures is similar to [Editing Textures](editing-Textures#adding-custom-textures) (only there are no texture sets and you have to modify `marker_textures.json` instead of `biome_textures.json`).

Marker textures have to be square; the center of the image will be placed directly at the specified block coordinates. The icon texture is supposed to have a lot of empty space around it (take a closer look at the images above): this way you can have icons like the "google" pin, where the icon itself is positioned above the marked spot.

If you share an Atlas with custom icons with someone who doesn't have your custom textures, they will see the default icon instead ("red_x_small")