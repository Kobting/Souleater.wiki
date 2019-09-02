# SoulMoves
These are the moves that the summoned minion soul will have. They are defined in the souls.json file. Custom moves are possible but require some code.

## Strings
|Field|Description|Optional|
|-----|-----------|--------|
|[type](https://github.com/Kobting/Souleater/wiki/Moves#types)|Type of move|false|
|amount|Damage or magic number for the move|false (unless CUSTOM for type)|
|id|Id for the move|true (unless CUSTOM for type)|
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
    }
  ]
}
```
## Types
|Type|Description|
|----|-----------|
|ATTACK|Move to deal damage equal to amount|
|DEFEND|Move to gain block equal to amount|
|HEAL|Move to self heal equal to amount|
|WEAKEN|Move to apply weaken to random enemy equal to amount|
|VULNERABLE|Move to apply vulnerability to random enemy equal to amount|
|CUSTOM|Custom move that is defined in code and looked up using id|

## Custom Moves
To create a custom move it must be done in code and added **BEFORE** the souls.json file is loaded
```java
@Override
public void receiveEditStrings() {
    //The id set for this move should match the one used in your souls.json file
    //There is also SoulMoveHelper#addCustomMoves that takes in a map<String, CustomSoulMove>
    SoulMoveHelper.addCustomMove("customId", new CustomSoulMove() {

        @Override
        public Texture onRequestMoveImage() {
            //96x96 image
            return new Texture("path/to/custom/move/image");
        }

        @Override
        public String onRequestMoveDescription() {
            return "Custom Move description";
        }

        @Override
        public Runnable onRequestMoveActions(AbstractFriendlyMonster minion) {
            return () -> {
                AbstractDungeon.actionManager.addToBottom(new GainBlockAction(minion, minion, 5));
                AbstractMonster target = AbstractDungeon.getRandomMonster();
                DamageInfo info = new DamageInfo(minion, 6, DamageInfo.DamageType.NORMAL);
                info.applyPowers(minion, target);
                AbstractDungeon.actionManager.addToBottom(new DamageAction(target, info))
            };
        }
    });
    SoulMapper.addSouls("kobting/souleatertest/souleater-souls.json");
}
```