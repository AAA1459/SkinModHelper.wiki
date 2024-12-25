Documented some code, maybe

Don't look here if you just want to make skins and not helpers.


## PlayerAnimations
When you want to add animations to your player, you may want to be aware of a few things relative to SMH+.

For example, if you use other entities to play animations that include players and make the player invisible, them will not have color grading, silhouettes, hair, etc.

XaphanHelper or CH or SMH+ have a way to fill the animations into the player itself and avoid above. here is just a minimal version of the key parts
```cs
private static void on_PlayerSprite_CreateFramesMetadata(On.Celeste.PlayerSprite.orig_CreateFramesMetadata orig, string id) {
   orig(id);
   if (id == "player")
      PlayerSprite.CreateFramesMetadata("[yourAnimSet in Sprites.xml]");
   Dictionary<string, Sprite.Animation> existingPlayerAnim = GFX.SpriteBank.SpriteData[id].Sprite.Animations;
   foreach (KeyValuePair<string, Sprite.Animation> fillAnim in GFX.SpriteBank.SpriteData["[yourAnimSet in Sprites.xml]"].Sprite.Animations){
      string animId = fillAnim.Key;
      if (!existingPlayerAnim.ContainsKey(animId))
         existingPlayerAnim[animId] = fillAnim.Value;
   }
}
```
then when you want to use custom animation, just need `player.Sprite.Play("[someAnim from yourAnimSet]");`: