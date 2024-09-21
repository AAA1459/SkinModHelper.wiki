## Intro
Here are some textures records, collected from some helpers or vanilla. (21/9/2024)

* [[jump to banana page]](https://gamebanana.com/mods/473796)
* [[jump to guide]](https://github.com/AAA1459/SkinModHelper/blob/release/docs/guide/README.md#more-miscellaneous)
>
* [[All vanilla textures of png format]](https://drive.google.com/file/d/1ITwCI2uJ7YflAG0OwBR4uOUEJBjwTCet/view)
* [[Madeline's mini textbox from everest]](https://github.com/EverestAPI/Everest/blob/dev/Celeste.Mod.mm/Content/Graphics/Atlases/Portraits/textbox/madeline_mini.png), Appears in some custom maps, such as Into The Jungle
>
* Recommended subpages to view
  * ["Special texture setting/reskin"](https://github.com/AAA1459/SkinModHelper/wiki/Special-texture-setting%5Creskin)

---
## _Special texture setting/reskin_
Here will be included some textures setting allowed by SkinModHelper,
Them can be used on your skin, or on your map.
##
#### Target sprites's bangs
  * Required reskin path: ".../Gameplay/[its directory]/bangs[number].png"
  * Vanilla texture from: ".../Gameplay/characters/player/bangs[number].png"
##
#### Target sprites's hair
  * Required reskin path: "...Gameplay/[its directory]/hair[number].png"
  * about [number], that same as indexing mechanism of bangs.
    * if you want set different texture for each segments of hair, so using those path:
      * ".../hair[number]_[Which segments of hair].png"
      * ".../hair[number]_-[Which segments of hair, but reverse order].png"
    * _Note: ".../hair[number].png" must exist before do that._
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
##
#### Various entities's outline
  * Required reskin path: "...Gameplay/[their sprites directory]/outline.png"
##
#### Various entities's death particle
  * Required reskin path: "...Gameplay/[its sprites directory]/death_particle.png"
    * `Theoretically this should work for any entity if them has death effect. if not so please feedback it.`
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
##
#### Badeline orb's stretch sprite
  * Required reskin path: "...Gameplay/[its sprites directory]/stretch.png"
  * Vanilla texture from: ".../Gameplay/objects/badelineboost/stretch.png"
##
#### Booster class entities's residue foam particles
  * Required reskin path: "...Gameplay/[their sprites directory]/blob.png"
  * Vanilla texture from: ".../Gameplay/particles/blob.png"
  * `If you need color, please directly filling into the your particles.`
  * No compatibility with most helpers.
##
#### Some particles when Clouds triggered 
  * Required reskin path: "...Gameplay/[their sprites directory]/clouds.png"
  * Vanilla texture from: ".../Gameplay/particles/cloud.png"
  * `If you need color, please directly filling into the your particles.`
  * No guarantee of compatibility with most helpers.

---
## Special texture of about OtherSprite_Path
about [OtherSprite_Path], that refers to a field in SkinModHelperConfig.yaml. also can look as [OtherSprite_ExPath].
##
#### Some particles when players dies
  * Required reskin path: "...Gameplay/[OtherSprite_Path]/death_particle.png"
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
##
#### Some particles when players get flyFeather
  * Required reskin path: "...Gameplay/[OtherSprite_Path]/particles/feather.png"
  * Vanilla texture from: ".../Gameplay/particles/feather.png"
##
#### Interact icons 
  * Required reskin path: ".../Gui/[OtherSprite_Path]/hover/[idle or highlight]"
  * Vanilla texture from: ".../Gui/hover/[idle or highlight]"
##
#### Mountain climber mark 
  * Required reskin path: "...Mountain/[OtherSprite_Path]/marker/[etc]"
  * Vanilla texture from: ".../Mountain/marker/[etc]"
  * _Note: the reskin texture size should be 223x284, for make it look as big as vanilla in game._
    * `223x284 come from Vanilla texture after cropping redundant borders`
##
#### The loading icon of game startup 
  * Required reskin path: ".../Overworld/[OtherSprite_Path]/loading/[etc]"
  * Vanilla texture from: ".../Overworld/loading/[etc]"
  * _Note: its skins works is randomly, doesn't matter with your currently enabled skin._
    * _Also please do not add the same reskin to two paths or more for this, it messes with randomness._
---
## _Maddy or Baddy Related_
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in skin's xml

* **vanilla**
  * badeline     ―――   # Baddy
  * badelineBoost
  * badeline_Boss     ―――   # Baddy
  * badeline_beam
  * badeline_beam_start
  * badeline_projectile
  * lookout     ―――   # Maddy, Baddy
  * payphone     ―――   # Maddy
* [**CollabUtils2**](https://gamebanana.com/mods/53704)
  * CollabUtils2_sitBench     ―――   # Maddy
* [**HonlyHelper**](https://gamebanana.com/mods/53699)
  * HonlyHelper_CatPetter     ―――   # Maddy
* [**WorldMapHelper**](https://gamebanana.com/mods/333375)
  * WorldMapHelper_player     ―――   # Maddy
  * WorldMapHelper_badeline     ―――   # Baddy
* [**XaphanHelper**](https://gamebanana.com/mods/53729)
  * XaphanHelper_player_spinJump     ―――   # Maddy

---
### `<player>` IDs
The following should be rename as [CharacterID] in the main config, 
if you want not to reskin someone else of CelesteNet:

* **vanilla**
  * player     ―――   # Maddy
  * player_no_backpack     ―――   # Maddy
  * player_badeline     ―――   # Baddy
  * player_playback
* [**JungleHelper**](https://gamebanana.com/mods/292711)
  * `junglehelper_madeline_lantern` `junglehelper_badeline_lantern`
    <br> ![ml](https://github.com/user-attachments/assets/3d3dbc12-f993-45cc-86f4-0bb798e44065) ―――― ![bl](https://github.com/user-attachments/assets/ab3d5d30-b2a4-4222-b57d-6cee5e706575)

---
### Extended player animations
Here we will introduce some extended animations keys of based on vanilla, You can add those animations to `<player>` IDs.
* [**SkinModHelper**](https://gamebanana.com/mods/473796)
  * swimSide ―――>> used swimming sideways
  * swimDash ―――>> used when player doing an dash in water.
  * dashCrouch ―――>> used when player doing an CrouchDash or DemoDash.
  * swimDashCrouch ―――>> You know.
  * jumpHyper ―――>> used when player did an Hyper/wavedash.
  * jumpSuper  ―――>> used when player did an Super.
  * wallBounce ―――>> used when player did an wallbounce.
  * jumpCrazy ―――>> used when player did an super/hyper/wallbounce, But only last until falls.
  * [key]_carry ―――>>     
    * extended to when player carrying something, if you are theo smuggle enthusiast. (Not 100% stable)
* [**CommunalHelper**](https://gamebanana.com/mods/53697)
  * anim_player_elytra_fly ―――>> used when player deploy its elytra in some maps.
* [**XaphanHelper**](https://gamebanana.com/mods/53729)
  * `XaphanHelper_ceilingIdle` ― `XaphanHelper_ceilingMove` ―――>> used when player grabing the ceiling.
  * XaphanHelper_slopeSlide ―――>> used when player slideing on slideable slope.
  * XaphanHelper_turnAround ―――>> unused for now

---
Introduce other somethings by the way... somethings that not only works to players.
* deathExAnim     ―――   # [**SkinModHelper**](https://gamebanana.com/mods/473796)
  * used when entity generating death particles. this will delay it until this anim finish.
    * if you want the another anim when entity facing left-side, so this `deathExAnim_Alt`.

---
## _Refill Related_
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in the map or skin's xml
* [**SkinModHelper**](https://gamebanana.com/mods/473796)
  * refill
  * refillTwo
* [**ExtendedVariantMode**](https://gamebanana.com/mods/53650)
  * ExtendedVariantMode_JumpRefill_Blue
  * ExtendedVariantMode_JumpRefill_Green

---
## _Strawberry Related_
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

---
## _Setting textures offset_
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

This method does not come from SkinModHelper, just included as useful.

(It's really useful, _especially when you want bigger player hair, but don't want to modify the player's metadata for correct the offset_)