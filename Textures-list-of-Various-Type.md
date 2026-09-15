## Intro
Here are some textures records, collected from some helpers or vanilla. (5/1/2025)

* [[jump to banana page]](https://gamebanana.com/mods/473796)
* [[jump to guide]](https://github.com/AAA1459/SkinModHelper/blob/release/docs/guide/README.md#more-miscellaneous)
>
* [[All vanilla textures of png format, aka _Graphics Dump_]](https://drive.google.com/file/d/1ITwCI2uJ7YflAG0OwBR4uOUEJBjwTCet/view)
* [[Madeline's mini textbox from everest]](https://github.com/EverestAPI/Everest/blob/dev/Celeste.Mod.mm/Content/Graphics/Atlases/Portraits/textbox/madeline_mini.png), Appears in some custom maps, such as Into The Jungle
>
* Recommended subpages to view
  * ["Special texture setting/reskin"](https://github.com/AAA1459/SkinModHelper/wiki/Special-texture-setting%5Creskin)

---
## _Maddy or Baddy Related_
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in skin's xml

* **vanilla**
  * `badeline`     ―――   # Baddy
  * `badelineBoost`
  * `badeline_Boss`     ―――   # Baddy
  * `badeline_beam`
  * `badeline_beam_start`
  * `badeline_projectile`
  * `lookout` &emsp; &emsp; &emsp;&emsp; `payphone` <br> 
![lookout](https://github.com/user-attachments/assets/67b34c95-84ef-4440-9598-279cb7d66f5d)&nbsp;
![payphone](https://github.com/user-attachments/assets/60434e0d-783c-4b61-8314-2baad1dc4b2c)
* [**CollabUtils2**](https://gamebanana.com/mods/53704)
  * `CollabUtils2_sitBench` <br> ![sitBench](https://github.com/user-attachments/assets/26804033-08a9-403e-a67c-9030b66b7691)
* [**HonlyHelper**](https://gamebanana.com/mods/53699)
  * `HonlyHelper_CatPetterh` <br> ![petter](https://github.com/user-attachments/assets/7ec29efa-cc4a-47ac-a3ca-02d9f16c81ce)
* [**WorldMapHelper**](https://gamebanana.com/mods/333375)
  * `WorldMapHelper_player` `WorldMapHelper_badeline` <br> 
![wmm](https://github.com/user-attachments/assets/8d5ad210-4681-4e13-a7f7-390659582022)&emsp;&emsp;
![wmb](https://github.com/user-attachments/assets/db2779c5-29f8-438b-a3db-3f1c1089fecf)
* [**XaphanHelper**](https://gamebanana.com/mods/53729)
  * `XaphanHelper_player_spinJump`     ―――   # Maddy
* [**MadelineCrystalHelper**](https://gamebanana.com/mods/553765)
  * `MadelineCrystal.crystal`     ―――   # Maddy  <br><img width="136" height="136" alt="madeline_c" src="https://github.com/user-attachments/assets/d43a7c68-0713-4f89-88eb-c8b70c30b3ed" />



---
### `<player>` IDs
The following should be rename as [CharacterID] in the main config, 
if you want not to reskin someone else of CelesteNet:

* **vanilla**
  * `player`     ―――   # Maddy
  * `player_no_backpack`     ―――   # Maddy
  * `player_badeline`     ―――   # Baddy
  * `player_playback`
* [**JungleHelper**](https://gamebanana.com/mods/292711)
  * `junglehelper_madeline_lantern` `junglehelper_badeline_lantern` <br> 
![ml](https://github.com/user-attachments/assets/656ab7be-4041-42fd-906e-eb6d9c98ae46) &emsp; &emsp; &emsp;&emsp;&emsp;
![bl](https://github.com/user-attachments/assets/fb3b3b6d-057b-49ea-bbd8-d5a03a7ad059)


---
### Extended player animations
Here we will introduce some extended animations keys of based on vanilla, you can add those animations to `<player>` ID.
<br> And some of them not contain a snapshot and original sprites, but you can use your imagination to add them.
* [**SkinModHelper**](https://gamebanana.com/mods/473796)
  * `swimSide` ―――>> used swimming sideways.
  * `swimDash` ―――>> used dashing in water.
  * `dashGrounded` ―――>> used when landing from a down dash.
  * `dashSlide` ―――>> used CrouchDash on ground. the animation canceling when turning backwards.
  * `swimDashCrouch` ―――>> CrouchDashing in water.
  * `dashCrouch` ―――>> CrouchDash.
  * `jumpHyper` ―――>> used when did a Hyper/wavedash.
  * `jumpSuper`  ―――>> used when did a Super.
  * `wallBounce` ―――>> used when did a WallBounce.
  * `jumpCrazy` ―――>> used when did an super/hyper/wallbounce, But only last until falls.
  * `[key]_Up`  `[key]_Down`  `[key]_Side`  `[key]_SideUp`  `[key]_SideDown` ―――>> Directional dash animations
    * <code>`[key]_Side`</code> takes precedence over <code>`[key]_SideUp`</code> <code>`[key]_SideDown`</code> if the latters do not exist.
    * <code>_the available keys: `dash` `dashCrouch` `swimDash` `swimDashCrouch` `dreamDashIn` `dreamDashOut`_</code>
  * `[key]_carry` ―――>> extended to when player carrying something, <br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; &emsp; &emsp; if you are theo smuggle enthusiast. (Not 100% stable)
* [**CommunalHelper**](https://gamebanana.com/mods/53697)
  * `anim_player_elytra_fly` ―――>> used when player deploy its elytra in some maps.
<br> ![fly](https://github.com/user-attachments/assets/714f1d19-9b45-45a6-ba6d-2e6aac8ba0e7)
* [**XaphanHelper**](https://gamebanana.com/mods/53729)
  * `XaphanHelper_ceilingIdle` `XaphanHelper_ceilingMove` ―――>> used when player grabing the ceiling.
<br> ![XaphanHelper_ceilingMove](https://github.com/user-attachments/assets/f32cca24-a664-43c9-b3f1-10c4bdf1ea98)
  * `XaphanHelper_slopeSlide` ―――>> used when player slideing on slideable slope.
<br> ![slopeSlide](https://github.com/user-attachments/assets/12ce5bd8-0687-430a-945d-6edc3a84f187)
  * `XaphanHelper_turnAround` `XaphanHelper_turnAround_reverse` `XaphanHelper_turnAround_end` 
<br>&emsp;―――>> only used for [SoCM](https://gamebanana.com/mods/150769), first appeared in Area 3
<br>![turnAround](https://github.com/user-attachments/assets/830161d3-4e7e-41e7-8acc-5d177f4eec50)
* [**Kelper**](https://gamebanana.com/mods/525058)
  * `kelper_reachDown`&nbsp;&nbsp; `kelper_reachUp` &emsp;&nbsp; `kelper_touch` ―――>> Interactive animations when interact with its entity <br> 
![kelper_reachDown](https://github.com/user-attachments/assets/d1eec3a9-6313-4fdc-9bdd-2fbea7a6ae9c)&nbsp;
![kelper_reachUp](https://github.com/user-attachments/assets/4f76f073-d5ae-4dae-bf72-220aa1b39115)&nbsp;
![kelper_touch](https://github.com/user-attachments/assets/a068e25d-24c4-4022-858d-4ab94ae5c5b2)
  * `kelper_nailDown` &nbsp; &nbsp; `kelper_nailSide` &nbsp; &nbsp; `kelper_nailUp` &emsp; &nbsp; `kelper_nailDown_ground`<br>
![nailDown](https://github.com/user-attachments/assets/7ec6efae-bc19-41f9-a402-97ea7aeef23a)&nbsp;
![nailSide](https://github.com/user-attachments/assets/c11fde3f-c936-4926-abfc-e263e2bc7492)&nbsp;
![nailUp](https://github.com/user-attachments/assets/35c1a7e2-5a99-4f42-8524-23a9da9e98e8)&nbsp;
![nailDownG](https://github.com/user-attachments/assets/8520329b-456d-41b3-8787-62ffe9afcf8f) 
<br> `kelper_nailDiagonalUp` `kelper_nailDiagonalDown`
* [**AQUA**](https://gamebanana.com/mods/563848)
  * `aqua_hookidle` `aqua_hookdown` `aqua_hookup` `aqua_hookflip`
<br>![aqua_hookidle](https://github.com/user-attachments/assets/c3c15beb-7019-4fbd-870b-6a6011367a5d)
  * `aqua_iceslide` `aqua_icestumble` <br>&emsp;―――>> when sliding on the aqua iceblock. the latter's sprite almost same as vanilla `runStumble`
<br>![aqua_iceslide](https://github.com/user-attachments/assets/4463cc84-5f1c-4f9b-b8f8-7c9ec7c5a662)
  * `fliponice` ―――>> turning animation on iceblock, same as `flip`.
  * `aqua_electricshock` ―――>> touched the lightning with the metal hook (R.I.P.)
<br>![aqua_electricshock](https://github.com/user-attachments/assets/9b861961-c141-4297-a1ee-f221f6d9f29d)
* [**Kosei Helper**](https://gamebanana.com/mods/556401)
  * `ladder_climb` `ladder_cling` `ladder_climbBlue` `ladder_clinbBlue` `ladder_climbBlue` `ladder_clinbPink`<br>
    <img width="136" height="136" alt="ladder" src="https://github.com/user-attachments/assets/071509aa-354a-4370-bd39-e9d31221ba70" />
  * `ladder_bg_climb` `ladder_bg_cling` `ladder_bg_climbBlue` `ladder_bg_clinbBlue` `ladder_bg_climbBlue` `ladder_bg_clinbPink`<br>
    <img width="136" height="136" alt="ladderB" src="https://github.com/user-attachments/assets/1d73fc29-6231-41fa-b177-d94ba3f9b5f7" />
  * `sleepy_zeroDashes` `sleepy_twoDashes` `sleepy_threeDashes` `sleepy_fourDashes` `sleepy_fiveDashes`
    * same as the vanilla anim `pretendDead` but different colors for baked hair.

---

Introduce other somethings by the way... somethings that not only works to players.
* `deathExAnim`     ―――   # [**SkinModHelper**](https://gamebanana.com/mods/473796)
  * can used when entity generating death particles. this will delay it until this anim finish.
    * if you want the another anim when entity facing left-side, so this `deathExAnim_Alt`.
  * **Note: This animation's position will to be its size center when used in game**

---
## _Refill Related_
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in the map or skin's xml
* [**SkinModHelper**](https://gamebanana.com/mods/473796)
  * `refill`
  * `refillTwo`
* [**ExtendedVariantMode**](https://gamebanana.com/mods/53650)
  * `ExtendedVariantMode_JumpRefill_Blue`
  * `ExtendedVariantMode_JumpRefill_Green`

---
## _Strawberry Related_
You can find those IDs in the corresponding helper's Sprites.xml, then to reskin them in skin's xml

* `CollabUtils2_speedBerry`     ―――   # **CollabUtils2**
* `CollabUtils2_speedBerryExplosion`     ―――   # **CollabUtils2**
* `CollabUtils2_perfectAnimation`     ―――   # **CollabUtils2**
* `CollabUtils2_rainbowBerry`     ―――   # **CollabUtils2**
* `CollabUtils2_ghostRainbowBerry`     ―――   # **CollabUtils2**, Ghost
* `CollabUtils2_holoRainbowBerry`     ―――   # **CollabUtils2**
* `CollabUtils2_desaturatedHoloRainbowBerry`     ―――   # **CollabUtils2**
* `CollabUtils2_silverBerry`     ―――   # **CollabUtils2**
* `CollabUtils2_ghostSilverBerry`     ―――   # **CollabUtils2**, Ghost
* `goldberry`     ―――   # **vanilla**
* `ghostberry`     ―――   # **vanilla**, Ghost
* `goldghostberry`     ―――   # **vanilla**, Ghost
* `ghostberrySeed`     ―――   # **vanilla**, Ghost, Seed
* `goldberrySeed`     ―――   # **vanilla** (Unused), Seed
* `goldberryFriend`     ―――   # **PetStrawberry**
* `ghostberryFriend`     ―――   # **PetStrawberry**
* `moonberry`     ―――   # **vanilla**
* `moonghostberry`     ―――   # **vanilla**, Ghost
* `moonberryFriend`     ―――   # **PetStrawberry**
* `strawberry`     ―――   # **vanilla** 
* `strawberrySeed`     ―――   # **vanilla**, Seed
* `strawberryFriend`     ―――   # **PetStrawberry**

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
3. **Restart the game to make it work or reload.**

_`This method does not come from SkinModHelper, just included as useful.`_

(It's really useful, _especially when you want bigger player hair, but don't want to modify the player's metadata for correct the offset_)