**Authors:** Daniel Cieslinski, Alysha Morgan, Areeb Nabi, Emily Louk, June Troyer

# Overview
Straw Manny is a hopeful knight who needs better training. He only practices combat on fake straw men because they’re easier to hit. As a result, he isn’t a very skilled fighter. Players need to help Manny build his combat skills by attacking real opponents rather than fake ones, teaching the concept of the "straw man" fallacy.

Players will navigate through a training field with Manny where he can run into real opponents as well as find combat abilities. When players run into an opponent, the opponent will present a claim that Manny needs to counter. Players will help him pick the correct response. If the correct one is chosen, players can attack the opponent and use their collected abilities. If the player selects a response to a distorted version of the opponent’s claim (straw man response), Manny misses the opponent and attacks a nearby straw man instead. 

## Title Screen
The Title Screen offers two options: "Tutorial" and "Play". Both options start the game, but selecting "Tutorial" enables helpful popups during gameplay that are intended for first-time players. When a tutorial popup appears, player movement/interaction is disabled until the popup's checkmark button is clicked. Sound can be toggled on or off by clicking the button in the top-left corner. 

![Screenshot (3367)](https://github.com/emrlk/ReasonED/assets/112445070/c859d3c3-eba6-4813-95b1-d2618de2d030)

## Training Grounds

![Screenshot (3368)](https://github.com/emrlk/ReasonED/assets/112445070/ca2ec4b7-f3f8-4316-ae38-d8a3da30322d)

Upon entering the training grounds, Manny can be moved using the WASD keys. Pressing the ESC key opens the options menu, allowing players to adjust game volume, toggle text-to-speech (TTS) on or off, and adjust TTS volume. Pressing ESC again closes the options menu.

![Screenshot (3370)](https://github.com/emrlk/ReasonED/assets/112445070/264f556a-7ffb-4112-a8a8-9d5b1a22219c)

Players interact with the game world by picking up powerups, combat abilities, and running into enemy knights. When a powerup is picked up, its effect is immediately applied. When a combat ability is picked up, it is added to the player's inventory. Players can collect a maximum of four combat abilities each level. Colliding with a knight triggers a fallacy challenge.

![Screenshot (3382)](https://github.com/emrlk/ReasonED/assets/112445070/edef97d3-1220-4471-a360-cf5c775dc9da)

## Challenges
During a challenge, the knight will make a random claim (e.g. "Wheat is an effective crop for our farmers to grow."). Three responses will be displayed, and the player must determine which response is logically sound. Clicking on the correct response allows the player to begin attacking the knight, using any abilities they have collected. Conversely, clicking on an incorrect response (and thus making a strawman argument) causes Manny to attack a strawman, and subsequently lose a life. Players lose a level if all 3 lives are lost and must restart the level by clicking the continue arrow.

![Screenshot (3374)](https://github.com/emrlk/ReasonED/assets/112445070/be9b911f-82dd-4bb3-8b07-1bcec7722a0e)

## Combat
During combat, the player can click on the enemy knight to do a basic attack. Basic attacks deal small amounts of damage compared to abilities. At this stage in the prototype, the knight does not fight back, so the player is free to take as much time as necessary to defeat the knight. Collected abilities can be used by clicking on them - this will consume the ability and trigger its effect in combat. When the knight reaches 0 HP, it is defeated. Once defeated, the hypothetical strength increase, ability use bonus, and score increase is shown. These score attributes do not affect gameplay currently and are not fully implemented. Clicking on the continue button in the popup will return the player to the training ground to continue collecting items and finding knights to challenge. 

![Screenshot (3376)](https://github.com/emrlk/ReasonED/assets/112445070/7ae4a75f-cd3e-430d-a7b4-2e9bc9e49077)

![Screenshot (3377)](https://github.com/emrlk/ReasonED/assets/112445070/79511bc6-52f6-4dac-b2ab-a411e23e68e1)

## Strawman Attack
![image](https://github.com/emrlk/ReasonED/assets/81385165/16fed972-bad6-48a3-8f8f-3daadb10389a)

## Win & Lose

Defeat 5 Knights to move to the next level. Complete all 3 levels to win! 

![Win](https://github.com/emrlk/ReasonED/assets/101535713/3b678dc6-89bf-4975-8b5b-b3ba26c180e3)


But be careful, attack too many straw men and you will lose the game.

![GameOver](https://github.com/emrlk/ReasonED/assets/101535713/a0a4f35d-4379-47d1-98ce-de3034855884)


## Items
**Boots**

![manny_boots](https://github.com/emrlk/ReasonED/assets/113473558/6db9c7e1-04d2-4a67-803f-5617fb54762b)

Gives Manny faster movement in the training grounds. Effect activates immediately.

**Potion**

![manny_potion](https://github.com/emrlk/ReasonED/assets/113473558/61d02551-3771-456c-8661-14f41e83c20d)

Gives Manny increased attack damage against enemy knights for a short period. Must be used in combat.

**Sword**

![manny_sword](https://github.com/emrlk/ReasonED/assets/113473558/809ac5f3-59f4-4000-b78c-a0c4cde67d51)

Does a large amount of damage to enemy knights. Must be used in combat.

**Staff**

![manny_staff](https://github.com/emrlk/ReasonED/assets/113473558/968a2fa2-d413-411c-9050-1ab778c821e5)

Can be used in combat but currently has no effect.

**Extra Life**

![manny_extra_life](https://github.com/emrlk/ReasonED/assets/113473558/94b9d1bf-481c-4228-b096-7f9bd92d003d)

Can be used in combat but currently causes crashes the game when doing so.