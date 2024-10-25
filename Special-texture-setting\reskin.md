[Back to parent page](https://github.com/AAA1459/SkinModHelper/wiki/Textures-list-of-Various-Type)

---
---
# _General part_
Here will be included some textures setting allowed by SkinModHelper,
Them can be used on your skin, or on your map.

##
### Target sprites's bangs
  * Required reskin path: ".../Gameplay/[its directory]/bangs[number].png"
  * Vanilla texture from: ".../Gameplay/characters/player/bangs[number].png"
##
### Target sprites's hair
  * Required reskin path: ".../Gameplay/[its directory]/hair[number].png"
    * about [number], that same as indexing mechanism of bangs.
    * if you want set different texture for each segments of hair, so using those path:
      * ".../hair[number]_[Which segments of hair].png"
      * ".../hair[number]_-[Which segments of hair, but reverse order].png"
    * _Note: ".../hair[number].png" must exist before do that._
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
##
###  Various entities's outline
  * Required reskin path: ".../Gameplay/[their sprites directory]/outline.png"
##
###  Various entities's death particle
  * Required reskin path: ".../Gameplay/[its sprites directory]/death_particle.png"
    * `Theoretically this should work for any entity if them has death effect. if not so please feedback it.`
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
##
###  Badeline orb's stretch sprite
  * Required reskin path: ".../Gameplay/[its sprites directory]/stretch.png"
  * Vanilla texture from: ".../Gameplay/objects/badelineboost/stretch.png"
##
###  Booster class entities's residue foam particles
  * Required reskin path: ".../Gameplay/[their sprites directory]/blob.png"
    * `If you need color, please directly filling into the your particles.`
  * Vanilla texture from: ".../Gameplay/particles/blob.png"
  * No compatibility with most helpers.
##
###  Some particles when Clouds triggered 
  * Required reskin path: ".../Gameplay/[their sprites directory]/clouds.png"
    * `If you need color, please directly filling into the your particles.`
  * Vanilla texture from: ".../Gameplay/particles/cloud.png"
  * No guarantee of compatibility with most helpers.

---
---
# _OtherSprite_Path part_
about [OtherSprite_Path], that refers to a field in SkinModHelperConfig.yaml. also can look as [OtherSprite_ExPath].

##
###  Some particles when players dies
  * Required reskin path: ".../Gameplay/[OtherSprite_Path]/death_particle.png"
  * Vanilla texture from: ".../Gameplay/characters/player/hair00.png"
##
###  Some particles when players get flyFeather
  * Required reskin path: ".../Gameplay/[OtherSprite_Path]/particles/feather.png"
  * Vanilla texture from: ".../Gameplay/particles/feather.png"
##
###  Interact icons 
  * Required reskin path: ".../Gui/[OtherSprite_Path]/hover/[idle or highlight]"
  * Vanilla texture from: ".../Gui/hover/[idle or highlight]"
##
###  Mountain climber mark 
  * Required reskin path: ".../Mountain/[OtherSprite_Path]/marker/[etc]"
    * _Note: the reskin texture size should be 223x284, for make it look as big as vanilla in-game._
      * `223x284 come from Vanilla texture after cropping redundant borders`
  * Vanilla texture from: ".../Mountain/marker/[etc]"
    * Although in the Graphics Dump its size are 300x300, <br> but it will be much smaller in-game if you holds the reskin one as 300x300.
##
###  The loading icon for game startup 
  * Required reskin path: ".../Overworld/[OtherSprite_Path]/loading/[etc]"
  * Vanilla texture from: ".../Overworld/loading/[etc]"
  * _Note: its skins works is randomly, doesn't matter with your currently enabled skin._
    * _Also please do not add the same image to two different paths or more for this, it messes with randomness._
---

[Back to parent page](https://github.com/AAA1459/SkinModHelper/wiki/Textures-list-of-Various-Type)