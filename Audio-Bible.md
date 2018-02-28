# Enemy list

## Kobold
![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/wiki_sources/Enemies/Kobold.png)

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
|6|5|5|4|4|7|3|2|40|

### Attacks

* Slash: Deals physical damage equal to strength.
* Quick Stab: Deals physical damage equal to strength + 10 with a 5% probability of causing bleeding.
* Jab: Deals physical damage equal to strength/2 with a 30% chance to stun.

## Goblin

![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/wiki_sources/Enemies/Goblin.png) 

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
|5|3|4|2|4|6|1|0|15|

### Attacks

* Axe Attack: Deals physical damage equal to strength.

## Alchemist Goblin:

![](http://www.arcadequartermaster.com/capcom/ddsom/enemy_goblin2.png)

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
|5|5|4|4|4|6|2|1|25|

### Attacks

* Slash: Deals physical damage equal to strength.
* Cooking Oil: Throws burning oil that deals magic damage equal to intelligence + 10 with a 25% chance to burn.

## Heavy Goblin

![](http://www.arcadequartermaster.com/capcom/ddsom/enemy_goblin3.png)

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
|6|5|5|3|4|4|4|2|30|

### Attacks

* Axe Attack: Deals physical damage equal to strength.
* Scoff: Small reduction to target strength for 2 turns.

## Gnoll

![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/wiki_sources/Enemies/Gnoll%20lancer.png)

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
|8|6|7|3|6|7|4|2|40|

### Attacks

* Axe Attack: Deals physical damage equal to strength.
* Tackle: Deals physical damage equal to strength/2. Small reduction to target agility.

## Gnoll Archer

![](https://github.com/Wilhelman/DD-Shadow-over-Mystara/blob/master/docs/wiki_sources/Enemies/Gnoll%20archer.png)

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
|7|6|6|4|6|7|2|2|60|

### Attacks

* Arrow Shot: Deals physical damage equal to strength.
* Double Shot: Shoots twice on the same target dealing physical damage equal to 3/4*strength for each arrow.

# Skeleton

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
||||||||||

### Attacks

# Enemy

|Const|Focus|Str|Int|Dex|Agi|PhysDef|MagDef|Judgement|
|:-----:|:-----:|:--------:|:--------:|:-------:|:------:|:------:|:------:|:-----:|
||||||||||

### Attacks

**Explicar que small es 25% y normal 50%
# General Music Description

The music used for this game, composed by Koda Masato, is very influenced by the arcade style. Even though it was firstly for an arcade, it had a great diversity and vast range. Its clear to the player that the music has a fantasy and adventure tone to it, always following the Dungeons and Dragons style.

The composer makes use of the strong and dominant percussion when needed like in battle themes, while using the very disctinct wind instruments that lead the melody during the game. He also uses resources like using harps or lutes, mostly on tranquil and calm scenes giving the player a medieval feel. There is in some cases an abuse of the repetition of beats which may cause some disgust to the player.


# Use of the Music and Sounds

All the audios can be found [here](https://github.com/Wilhelman/DD-Shadow-over-Mystara/tree/master/docs/wiki_sources/Audio%20bible).

The game will start with the _Welcome to The D & D world_ followed by _Fanfare_ during the main menu. If we go to About or Options, _That Which Sleeps in The Rotting Sea_ will start playing. Otherwhise, if we start a game or continue one, we will hear _Dungeons & Dragons_. Once a new game is begun, we will go into a cinematic that will play _Prologue_. Afterwards, the player will enter in the character selector, where _Moment to Decide_ will play.

Now we enter on the Gameplay. Unlike before, now we won't have a fixated music. What this means is that the music will vary depending on the moment of the run we are, the place on the map we are currently located (a cave, forest, lake...), the enemy type (usual enemies won't play the same music as elites or bosses) and more.

For the map we will have songs like: _The Journey, War Cry, Mission, Head Down Vesuvia River, Spirit Theme, In Imminent Danger, To the Dark King's Throne of Darkness_ or _Forest of Bewitchment_.

While in a fight we will have songs like: _Battle at Trintan Village, Ambush, Heavy Battle Tank Juggernaut, Shadow Elf in The Harsh Fight, Eyes Glinting in Darkness, Harsh Prison_ or _War of Spiral_.

In the random events in between maps we will have songs like: _Silence, People of Foreign Lands, Bridge of Trees, Lost Forest, Mysterios Stone_ or _Lost World_. For the merchant _Excessive Feast_.

When beating bosses we will have some relaxing victorious music like _Relief_ or _Sounds of Healing_ that make good for a background while the plot of the game develops via dialogues or cinematic.

If the game is paused, the music will keep playing but at a lower volume.

Finally, for the win condition we will hear _Epilogue_. On the other hand, when defeated _Our Divine Protection First Child Amidst Death_ will play.

All the loops inside the gameplay will be done be adding parts of the songs that keep repeating before reaching the end. For the transitions we will fade out the current song to a quick fade in of the new one.


In order to move throught the UI we will use _MenuMove_ and _MenuSelect_ when selecting an option.

In battle we will have the usual sounds for enemies and players when they move, attack, use skills, status effects, recieve damage and so on.

