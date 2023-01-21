Antique Atlas is a craftable item that enables a special map screen. You can navigate the map via click & drag, zoom via the scroll wheel. Additionally, on-screen buttons let you add/remove/hide markers, export the map to an image file.

 

     

    Both server and client need to have the mod installed.

    You're free to include this mod in mod packs, as long as you're not making money off of it.

     

    Known bugs: https://github.com/AntiqueAtlasTeam/AntiqueAtlas/labels/type:%20bug

Join our Discord: https://discord.gg/N2H3r9y

 

The map is generated around the player by selecting a single biome to represent each chunk of 16x16 blocks. Custom biomes added by other mods will be automatically assigned to a default texture set based on their types as registered in Forge BiomeDictionary, but you can add your own texture packs with custom textures: see [Editing Textures](https://github.com/Hunternif/AntiqueAtlas/wiki/Editing-Textures)

As of this writing (2018-06-02), when you export the image file, it will be in PNG format, and contain a map of the dimension the player is currently in.

 

This mod initially started as a spin-off from a (discontinued) mod project [Quest](http://www.minecraftforum.net/topic/1965280-quest-high-end-rpg-update-news-content-and-other-shenanigans-dec-26th-2013/), it was inspired and improved by ideas from the team. For more Quest-related stuff check out [Zelda Sword Skills](http://minecraft.curseforge.com/mc-mods/220540-zelda-sword-skills) by coolAlias! His mod also uses Atlas API to mark Boss Dungeon locations. Make sure to use the appropriate download of Antique Atlas that says it is compatible with ZSS!

 

Modders can make use of the Atlas API!
Read the manual here: https://github.com/AntiqueAtlasTeam/AntiqueAtlas/wiki/API
In order to develop with the API, grab a deobfuscated build here: https://github.com/AntiqueAtlasTeam/AntiqueAtlas/releases/latest

Crafting Recipe:
+ =
Like with Minecraft maps, right-click on empty Atlas to create a usable instance:

Cloning:
+  * N =  * (N + 1)
Crafting an Atlas with empty Atlases creates clones of the original Atlas. The map content is shared between the clones, so you can always leave a copy at home and go on adventures without ever worrying about losing your Atlas.

Combining:
#1 + #2 = #3
2 different Atlases can be crafted together and have the contents of both merged into a new one.

Right-click while holding the Atlas to open it.

 

Credits:
A huge thanks for everyone's contributions to the mod!

especially to [Kenkron](https://www.curseforge.com/members/kenkron) for updating and maintaing the mod for several years,

also especially to [tyra314](https://www.curseforge.com/members/tyra314) for updating to 1.14.4 and maintaining the Fabric version of the mod,

to [voythas](http://www.minecraftforum.net/members/voythas) and others from the Quest team for inspiring the original idea

to [coolAlias](http://www.minecraftforum.net/members/coolAlias) for integrating with ZSS, rewriting network code and providing lots of along the way

to [crafteverywhere](http://www.minecraftforum.net/members/crafteverywhere), [CapoFantasma97](http://www.minecraftforum.net/members/CapoFantasma97), [Mazdallier](https://github.com/Mazdallier), [Ruukas](http://www.minecraftforum.net/members/Ruukas) for translating texts

to [Golrith](http://www.minecraftforum.net/members/Golrith) for his work on a custom texture pack, and to temdur and barrowisp for contributing

to everyone who made suggestions in the Minecraft Forums thread. They have been really insightful, and some of the suggested features have been implemented.

 

    Golrith's colored texture pack! Supports Biomes O'Plenty and Thaumcraft!

    A gigantic thanks to [Golrith](http://www.minecraftforum.net/members/Golrith) for making this one!

    Download v1.2 (compatible with Antique Atlas v4.5.0+ and MC v1.7.10+): 

    https://drive.google.com/file/d/1ta8B_-rzQ9opKIq2olDPX5HWJ5Ct-FHJ/view?usp=sharing

    Apologies if this is an old version, you can ask Golrith for updates.

     

    Offers a revamped and colored style for the Atlas (except mesa/icy biomes) as well as custom textures for the biomes from Biomes O'Plenty and Thaumcraft.

     

    How to install:

    1. Copy the file "AntiqueAtlasExtra.zip" from the archive to the folder ".minecraft/resourcepacks"

    2. Launch Minecraft, go to Settings > Resource Packs and enable the resource pack "Golriths Anqitue Atlas".

     

    How to enable Biomes O'Plenty / Thaumcraft:

    1. Replace the file "texture_sets.json" in the folder ".minecraft/config/antiqueatlas" with the one in the archive.

    2. Similarly replace the file "biome_textures.json" or manually edit it using a text editor to copy the lines which correspond to the custom biomes from the file "biome_textures.json" in the archive file.

    3. Make sure that biome IDs in this config match the actual biome IDs in use in your BoP/Thaumcraft installations. You can use NEI to do a biome ID dump. Change the biome IDs in your "biome_textures.json" accordingly so that they match their intended textures.