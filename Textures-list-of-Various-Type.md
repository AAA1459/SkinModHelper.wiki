Intro
------------------------------------
Here are some textures records, collected from some helpers or vanilla.

[[back to guide]](https://github.com/AAA1459/SkinModHelper/blob/release/docs/guide/README.md#more-miscellaneous)

* [[All vanilla textures of png format]](https://drive.google.com/file/d/1ITwCI2uJ7YflAG0OwBR4uOUEJBjwTCet/view)
* [[Madeline's mini textbox from everest]](https://github.com/EverestAPI/Everest/blob/dev/Celeste.Mod.mm/Content/Graphics/Atlases/Portraits/textbox/madeline_mini.png)


Special texture setting/reskin
------------------------------------
Here will be included some textures setting allowed by SkinModHelper,
Them can be used on your skin, or on your map. (27/3/2024)

---
about [OtherSprite_Path], that refers to a field in SkinModHelperConfig.yaml. also can look as [OtherSprite_ExPath].
* **some particle when player dies    ―――     "...Gameplay/[OtherSprite_Path]/death_particle.png"**
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
* **some particles when player get flyFeather     ―――     "...Gameplay/[OtherSprite_Path]/particles/feather.png"**
  * Vanilla texture from: ".../Gameplay/particles/feather.png"
* **Mountain climber mark     ―――     "...Mountain/[OtherSprite_Path]/marker/[etc]"**
  * Vanilla texture from: ".../Mountain/marker/[etc]"
  * _Note: the reskin texture size should be 223x284, for make it look as big as vanilla in game._
    * `223x284 come from Vanilla texture after cropping redundant borders`
---
the following content mentioned IDs, you can find them in default Sprites.xml.**
* **Specify ID's bangs     ―――     "...Gameplay/[IDself's rootPath]/bangs[number].png"**
  * Vanilla texture from: ".../Gameplay/characters/player/bangs[number].png"
* **Specify ID's hair     ―――     "...Gameplay/[IDself's rootPath]/hair[number].png"**
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
  * about [number], that same as indexing mechanism of bangs.
    * if you want set different texture for each segments of hair, so using those path:
      * ".../hair[number]_[Which segments of hair].png"
      * ".../hair[number]_-[Which segments of hair, but reverse order].png"
    * _Note: ".../hair[number].png" must exist before do that._
> 
* **Various entities's outline     ―――     "...Gameplay/[IDself's rootPath]/outline.png"**
  * Vanilla texture usually from: ".../Gameplay/[origID's rootPath]/outline.png"
* **Specify ID's death particle     ―――     "...Gameplay/[IDself's rootPath]/death_particle.png"**
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
    * `Theoretically this should work for any entity if them has death effect. if not so please feedback it.`
>
* **Badeline orb's stretch sprite     ―――     "...Gameplay/[IDself's rootPath]/stretch.png"**
  * Vanilla texture from: ".../Gameplay/objects/badelineboost/stretch.png"
* **Booster's residue foam particles     ―――     "...Gameplay/[IDself's rootPath]/blob.png"**
  * Vanilla texture from: ".../Gameplay/particles/blob.png"
  * `If you need color, please directly filling into the your particles.`
* **Some particles when Clouds triggered     ―――     "...Gameplay/[IDself's rootPath]/clouds.png"**
  * Vanilla texture from: ".../Gameplay/particles/cloud.png"
  * `If you need color, please directly filling into the your particles.`

Extended player animations
------------------------------------
Here we will introduce some extended animations keys of based on vanilla, You can add those animations to the players in xml:
* swimDash     ―――   # **SkinModHelper**     ―――     used when player doing an dash in water.
* dashCrouch     ―――   # **SkinModHelper**     ―――     used when player doing an CrouchDash or DemoDash.
* swimDashCrouch     ―――   # **SkinModHelper**     ―――     You know.
* jumpHyper     ―――     # **SkinModHelper**     ―――     used when player did an Hyper/wavedash.
* jumpSuper     ―――   # **SkinModHelper**     ―――     used when player did an Super.
* wallBounce     ―――   # **SkinModHelper**     ―――     used when player did an wallbounce.
* jumpCrazy     ―――   # **SkinModHelper**     ―――     used when player did an super/hyper/wallbounce, But only last until falls.
* [key]_carry     ―――   # **SkinModHelper**
  * extended to when player carrying something, if you are theo smuggle enthusiast. (Not 100% stable)
* anim_player_elytra_fly     ―――   # **CommunalHelper**     ―――     used when player deploy its elytra in some maps.

* XaphanHelper_ceilingIdle     ―――   # **XaphanHelper**     ―――     used when player grabing the ceiling
* XaphanHelper_slopeSlide     ―――   # **XaphanHelper**     ―――     used when player slideing on slideable slope.
  * XaphanHelper's more related content could be found in its Sprites.xml, so won't dwell on it here.

---
Introduce other somethings by the way... somethings that not only works to players.
* deathExAnim     ―――   # **SkinModHelper**
  * used when entity generating death particles. this will delay it until this anim finish.
    * if you want the another anim when entity facing left-side, so this `deathExAnim_Alt`.


Maddy or Baddy Related
------------------------------------
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in skin's xml

* badeline     ―――   # **vanilla**, Baddy
* badelineBoost     ―――   # **vanilla**
* badeline_Boss     ―――   # **vanilla**，Baddy
* badeline_beam     ―――   # **vanilla**
* badeline_beam_start     ―――   # **vanilla**
* badeline_projectile     ―――   # **vanilla**
* CollabUtils2_sitBench     ―――   # **CollabUtils2**, Maddy
* HonlyHelper_CatPetter     ―――   # **HonlyHelper**, Maddy
* lookout     ―――   # **vanilla**, Maddy, Baddy
* payphone     ―――   # **vanilla**, Maddy
* WorldMapHelper_player     ―――   # **WorldMapHelper**, Maddy
* WorldMapHelper_badeline     ―――   # **WorldMapHelper**, Baddy
* XaphanHelper_player_ceiling     ―――   # **XaphanHelper**, Maddy
* XaphanHelper_player_spinJump     ―――   # **XaphanHelper**, Maddy
* XaphanHelper_player_slide     ―――   # **XaphanHelper**, Maddy

---
The following should be rename as [CharacterID] in the main config, 
if you want not to reskin someone else of CelesteNet:

* player     ―――   # **vanilla**, Maddy
* player_no_backpack     ―――   # **vanilla**, Maddy
* player_badeline     ―――   # **vanilla**, Baddy
* player_playback     ―――   # **vanilla**
* junglehelper_madeline_lantern     ―――   # **JungleHelper**, Maddy
* junglehelper_badeline_lantern     ―――   # **JungleHelper**, Baddy


Refill Related
------------------------------------
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in the map or skin's xml
* refill     ―――   # **SkinModHelper**
* refillTwo     ―――   # **SkinModHelper**
* ExtendedVariantMode_JumpRefill_Blue     ―――   # **ExtendedVariantMode**
* ExtendedVariantMode_JumpRefill_Green     ―――   # **ExtendedVariantMode**

Strawberry Related
------------------------------------
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in skin's xml

* CollabUtils2_speedBerry     ―――   # **CollabUtils2**
* CollabUtils2_speedBerryExplosion     ―――   # **CollabUtils2**
* CollabUtils2_perfectAnimation     ―――   # **CollabUtils2**
* CollabUtils2_rainbowBerry     ―――   # **CollabUtils2**
* CollabUtils2_ghostRainbowBerry     ―――   # **CollabUtils2**, Ghost
* CollabUtils2_holoRainbowBerry     ―――   # **CollabUtils2**
* CollabUtils2_desaturatedHoloRainbowBerry     ―――   # **CollabUtils2**
* CollabUtils2_silverBerry     ―――   # **CollabUtils2**
* CollabUtils2_ghostSilverBerry     ―――   # **CollabUtils2**, Ghost
* goldberry     ―――   # **vanilla**
* ghostberry     ―――   # **vanilla**, Ghost
* goldghostberry     ―――   # **vanilla**, Ghost
* ghostberrySeed     ―――   # **vanilla**, Ghost, Seed
* goldberrySeed     ―――   # **vanilla** (Unused), Seed
* goldberryFriend     ―――   # **PetStrawberry**
* ghostberryFriend     ―――   # **PetStrawberry**
* moonberry     ―――   # **vanilla**
* moonghostberry     ―――   # **vanilla**, Ghost
* moonberryFriend     ―――   # **PetStrawberry**
* strawberry     ―――   # **vanilla** 
* strawberrySeed     ―――   # **vanilla**, Seed
* strawberryFriend     ―――   # **PetStrawberry**


Setting textures offset
------------------------------------
Here we will introduce a method that can modify texture's in-game location, it is universal and not depends on xmls.

1. In the same folder as that texture, create a .meta.yaml file with the name of that texture.
   * If the texture is "madeline.png", So create "madeline.meta.yaml" flie.
2. Write that texture information to the .meta.yaml file you create.
```
X: [X pixel offset value]
Y: [Y pixel offset value]
Width: [pixel Width of texture]     # maybe, game need get its center point
Height: [pixel Height of texture]
Premultiplied: [true/false]    # about this i don't know.
```
3. Restart the game to make it work or reload.

This method does not come from SkinModHelper, introduced it just for let more people know.

(It's really useful, _especially when you want bigger player hair, but don't want to modify the player's metadata for correct the offset_)
