**Authors:** Daniel Cieslinski, Alysha Morgan

# Overview
The gameplay loop of Straw Manny is as follows: find enemy knights in the overworld, challenge the claims that they made, and defeat them in combat using items acquired in the overworld.

## Title Screen
There are two buttons: Tutorial and Play. Both of them start the game, but the Tutorial button additionally enables one-time tutorial popups that occur during gameplay. Sound can be toggled on and off by clicking on the button in the top-left corner.

![Screenshot (3367)](https://github.com/emrlk/ReasonED/assets/112445070/c859d3c3-eba6-4813-95b1-d2618de2d030)

## Overworld
Depending on the button selected in the title screen, a tutorial popup might appear when entering the overworld for the first time. When such a popup is active, player movement is disabled. The popup can be removed by clicking on the checkmark button within it.

![Screenshot (3368)](https://github.com/emrlk/ReasonED/assets/112445070/ca2ec4b7-f3f8-4316-ae38-d8a3da30322d)

Manny can be moved through the WASD keys. Pressing the ESC key will also bring up an options menu. Currently, the available options are game volume, toggling text-to-speech (TTS) on and off, and TTS volume. The ESC key can be pressed again to close the options menu.

![Screenshot (3370)](https://github.com/emrlk/ReasonED/assets/112445070/264f556a-7ffb-4112-a8a8-9d5b1a22219c)

To interact with the game world, the player must simply collide with an entity. When colliding with an item, an effect will either be applied immediately, or the item will be added to the inventory with a maximum of four items. Colliding with a knight will trigger a challenge.

![Screenshot (3382)](https://github.com/emrlk/ReasonED/assets/112445070/edef97d3-1220-4471-a360-cf5c775dc9da)

## Challenges
During a challenge, the knight will make a random claim (e.g. "Wheat is an effective crop for our farmers to grow."). Three responses will be displayed, and the player must determine which response is logically sound. Clicking on the correct response will trigger a combat sequence. Conversely, clicking on an incorrect response (and thus making a strawman argument) will trigger a brief cutscene where Manny fights a strawman, losing a life. Losing all lives will trigger a game over screen - gameplay can be restarted by clicking on the arrow button.

![Screenshot (3374)](https://github.com/emrlk/ReasonED/assets/112445070/be9b911f-82dd-4bb3-8b07-1bcec7722a0e)

## Combat
During combat, the player can click on the enemy knight to do a small amount of damage. At this stage in the prototype, the knight does not fight back, so the player is free to take as much time as necessary to defeat the knight. Items in the inventory can be used by clicking on them - this will consume the item and trigger an effect in combat. When the knight reaches 0 HP, it is defeated, and the game displays a popup saying that strength, ability use bonus, and score has been increased. These attributes do not affect gameplay currently. Clicking on the continue button in the popup will return the player to the overworld.

![Screenshot (3376)](https://github.com/emrlk/ReasonED/assets/112445070/7ae4a75f-cd3e-430d-a7b4-2e9bc9e49077)

![Screenshot (3377)](https://github.com/emrlk/ReasonED/assets/112445070/79511bc6-52f6-4dac-b2ab-a411e23e68e1)

## Items
(TODO)