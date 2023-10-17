Intro
------------------------------------
Here are some textures records, collected from some helpers or vanilla


Maddy or Baddy Related
------------------------------------
You can find those IDs in the corresponding helper's Sprites.xml or Portraits.xml:

* badeline     ―――   # **vanilla**, Baddy
* badelineBoost     ―――   # **vanilla**
* badeline_Boss     ―――   # **vanilla**，Baddy
* badeline_beam     ―――   # **vanilla**
* badeline_beam_start     ―――   # **vanilla**
* badeline_projectile     ―――   # **vanilla**
* CollabUtils2_sitBench     ―――   # **CollabUtils2**, Maddy
* HonlyHelper_CatPetter     ―――   # **HonlyHelper**, Maddy
* lookout     ―――   # **vanilla**, Maddy, Baddy
* payphone     ―――   # **vanilla**, SpriteID, Maddy
* WorldMapHelper_player     ―――   # **WorldMapHelper**, Maddy
* WorldMapHelper_badeline     ―――   # **WorldMapHelper**, Baddy
* XaphanHelper_player_ceiling     ―――   # **XaphanHelper**, Maddy
* XaphanHelper_player_spinJump     ―――   # **XaphanHelper**, Maddy
* XaphanHelper_player_slide     ―――   # **XaphanHelper**, Maddy


The following part should be used as [CharacterID] in the main config, 
if you want not to reskin someone else of CelesteNet:

* player     ―――   # **vanilla**, Maddy
* player_no_backpack     ―――   # **vanilla**, Maddy
* player_badeline     ―――   # **vanilla**, Baddy
* player_playback     ―――   # **vanilla**
* junglehelper_madeline_lantern     ―――   # **JungleHelper**, Maddy
* junglehelper_badeline_lantern     ―――   # **JungleHelper**, Baddy

Special texture setting/reskin
------------------------------------
Here will be included some textures setting allowed by SkinModHelper,
Them can be used on your skin, or on your map. (17/10/23)

about [OtherSprite_Path], that refers to a field in SkinModHelperConfig.yaml.

* **Vanilla's death particle     ―――     "...Gameplay/[OtherSprite_Path]/death_particle.png"**
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
* **some particles when player get flyFeather     ―――     "...Gameplay/[OtherSprite_Path]/particles/feather.png"**
  * Vanilla texture from: ".../Gameplay/particles/feather.png"
* **Mountain climber mark     ―――     "...Mountain/[OtherSprite_Path]/marker/[etc]"**
  * Vanilla texture from: ".../Mountain/marker/[etc]"

Note: [OtherSprite_Path] in reskin path, can also look as [OtherSprite_ExPath] to do.


When the following content mentions IDs, you can find them in default Sprites.xml.**

* **Special ID's hair     ―――     "...Gameplay/[IDself's rootPath]/hair00.png"**
  * Vanilla texture same as death particle.
  * Suitable for All hasHair IDs.
* **Special ID's bangs     ―――     "...Gameplay/[IDself's rootPath]/bangs[number].png"**
  * Vanilla texture from: ".../Gameplay/characters/player/bangs[number].png"
  * Suitable for All hasHair IDs.
* **Special ID's death particle     ―――     "...Gameplay/[IDself's rootPath]/death_particle.png"**
  * Highest priority, Forced bound to the skins.
  * Suitable for **theo_crystal**, **player**, etc.
* **some particles when Booster Launch     ―――     "...Gameplay/[IDself's rootPath]/blob.png"**
  * Vanilla texture from: ".../Gameplay/particles/blob.png"
    * If you need color, please directly filling into the your particles.
* **Various entities's outline     ―――     "...Gameplay/[IDself's rootPath]/outline.png"**
  * Vanilla texture usually from: ".../Gameplay/[origID's rootPath]/outline.png"