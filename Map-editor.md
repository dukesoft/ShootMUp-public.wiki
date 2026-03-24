The idea of the map editor of Shoot 'm Up is simple: You drag and drop assets and items into the map, save it, and you're done! You can now play the map alone, or with your friends over the internet.

### Initial Setup

To start off with making a new map, you should first download a default set of assets and textures. You can download the **default asset pack** here:
https://game.shootmup.com/assets/map_assets.zip (or [.rar](https://game.shootmup.com/assets/map_assets.rar))

There's also a set with some **default textures** available here: 
https://game.shootmup.com/assets/textures.zip (or [.rar](https://game.shootmup.com/assets/textures.rar))

The texture files can be extracted anywhere, you can select them manually from the map editor lateron.

The assets have to be in a specific directory; `%LOCALAPPDATA%\ShootMUp\map_assets`

If you copy and paste that directory into the target for extraction, you will be fine. Now if you start the map editor, the assets should be visible in the game and ready to use.

### Basic controls
* **Left mouse button** (now shown as `LMB`) is generally to select, or spawn in an item.
* **Right mouse button** (now shown as `RMB`) is usually "cancel" or "back" and unselects items

#### Camera controls
* **Middle mouse button** (now shown as `MMB`) is used to pan the camera (hold down and move mouse around)
* `CTRL`+`LMB` to pan the camera
* `CTRL`+`SCROLLWHEEL` to zoom

#### Grid controls
* `J` Toggle grid visibility
* `K` Decrease grid size
* `L` Increase grid size
(grids are automatically used when placing walls)

#### Other controls
* `CTRL+D` Duplicate selected asset / texture / collider

### User interface
![Screenshot of the user interface](https://github.com/dukesoft/ShootMUp-public/raw/master/screenshot%20mapeditor%20howto.jpg)

1. **Create a new map**. Newly created custom maps will be created here: `%LOCALAPPDATA%\ShootMUp\maps\custom`
2. **Open an existing map.**
3. **Settings**. Opens up a small menu on the right for you to edit the description and title of the map.
4. **Save map** - this will pack up the map, all textures and assets into a small file, ready to be used in the game. There is no auto save, so no save means your data is gone! You should save every once in a while if you don't want to lose progress.
5. **Textures**. On the left you will see a list of current available textures, along with an add and a remove button. Since textures are quite extended, please read more about them (as well as depth levels and placement) in the information page about textures!
6. **Render map piece**. Can be useful if you want to make a fitting texture. Click the button, select an area with `LMB`, click the button again - now that part of the map will be exported as a 1:1 PNG - perfect if you want to make very small and detailed textures that should fit in the map exactly.
7. **Wall tools**. Opens up a list of wall types on the left - select them there, and drag around in the map to place them! Hold `RMB` to remove walls. 
8. **Asset tool**. On the left you will have a list of available assets (loaded from `%LOCALAPPDATA%\ShootMUp\map_assets`) which you can place in the map. Select one on the left, **and select the depth on the right**. Then you can place your assets! `SCROLL` or `Z` / `X` to change the scale, `Left Arrow` or `Right Arrow` to rotate. You can always rescale / move / rotate your assets by selecting them again. You can re-order the depth by moving them around in the right "depth map". Delete an selected asset from your map by pressing `DELETE`
9. **Spawn tool**. These spawns are needed for the game server so it knows where to spawn items. They are not visible in game, but are required! Be sure not to place spawns in unreachable areas, or outside of the map.
10. **Lighting tool**. You can select a light mask on the left, and select its properties on the right.
11. **Terrain type tool**. You'll have to cover the map in "terrain types" so the engine knows what type of sound effects / particle effects to use in that area. Can't have snow sounds on concrete right? Idea is simple - select a type on the left, and drag shapes over the areas until everything's covered. Try to prevent overlapping.
12. **Sound tool**. Select an ambient sound effect on the left, and place it in the map. You can edit the settings on the right, and preview with your mouse by selecting "PREVIEW ON MOUSE".
13. **Lined sprites**. Pretty much the same as textures, allthough this way you can draw them as a line instead of placing them statically. This is great for textures like roads / trails / rivers.
14. **Checkpoints**. Currently unused.
15. **Indoor**. Defines what parts are indoors. Lighting, sounds and visibility will be different when indoor.
16. **Special**. These currently only define 2 spots in a map: the zombie shop and the zombie target.
17. **Particles**. Currently unused.
18. **Colliders**. Manually add circle or rectangular shaped colliders to block the player from walking there. Note: You can still shoot through it!