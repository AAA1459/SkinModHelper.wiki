Trigger
------------------------------------
* Skin Swap Trigger     ―――   # **Ahorn**, **Loenn**
  * Change maps-player's "Player skin" by setting [skinId] of Trigger when they enter Trigger
    * setting [skinId] to "Default" can switch to madeline
* Entity Reskin Trigger     ―――   # **Ahorn**, **Loenn**
  * Change Specified entity's Sprite and Textures when player enter Trigger
    * For example when entering a room, Changed you carried that Strawberry modify to be like Blueberry
  * [entityFullName]     ―――    # Specify the Entity's TypeFullName to reskin them
  * [entityIndex]      ―――   # On the basis of [EntityFullName], further filter the No.X to be reskin
    * Setting to "-1" can reskin all [EntityFullName]
  * [newSpriteID]     ―――    # Give the entities a new ID from Sprites.xml to finish reskin.
    * Added extra "_" as the end to prevent that getting skin instead of vanilla

