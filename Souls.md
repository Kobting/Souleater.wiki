## Defining Souls for Monsters
Souls are used to define minions summoned from SoulCards which are received from killing a monster with the Soul Stealer card.
### Strings
|Fields|Description|Optional|
|------|-----------|--------|
|id|Id of the original monster|false|
|name|Name for the summoned minion|false|
|image|path to the image for your monster|true (if no atlas and json)|
|atlas|path to the skeleton atlas of the monster|true (if texture defined) false(if json defined)|
|json|path to the skeleton json of the monster|true(if texture defined) false(if atlas defined)|
|[moves](https://github.com/Kobting/Souleater/wiki/Moves)|array of defined moves for summoned minion|true|
```json
{
  "souls" : [
    {
      "id": "CustomMonster",
      "name": "Soul of Custom Monster",
      "image": "path/to/monster/image",
      "moves": [
        {"type": "ATTACK", "amount": 1}
      ]
    },
    {
      "id": "AcidSlime_M",
      "name": "Soul of Acid Slime (M)",
      "atlas": "images/monsters/theBottom/slimeM/skeleton.atlas",
      "json": "images/monsters/theBottom/slimeM/skeleton.json"
    },
    {
      "id": "AcidSlime_S",
      "name": "Soul of Acid Slime (S)",
      "atlas": "images/monsters/theBottom/slimeS/skeleton.atlas",
      "json": "images/monsters/theBottom/slimeS/skeleton.json"
    }
  ]
}
```
### Code
Adding souls should be done in the `receiveEditStrings` method from BaseMods `EditStringsSubscriber` which is normally done in the class marked as `@SpireInitializer`
```java
@Override
public void receiveEditStrings() {
    //Path to your souls.json file
    SoulMapper.addSouls("kobting/souleatertest/souleater-souls.json");
}
```
**NOTE:** By default the first file to load in a soul for a monster is kept over all others. If you want to change this behavior you need to pass in a `SoulMapper.SoulReplacer` as a second parameter to `SoulMapper#addSouls`

Example: 
```java
@Override
public void receiveEditStrings() {
    //Path to your souls.json file
    SoulMapper.addSouls("kobting/souleatertest/souleater-souls.json", new SoulMapper.SoulReplacer() {
        @Override
        public boolean allowReplacing(Soul soul) {
            //This would allow for only replacing a specific monster
            //PLEASE avoid always returning true from this method
            return soul.getMonsterId().equals("someId");
        }
    });
}
```