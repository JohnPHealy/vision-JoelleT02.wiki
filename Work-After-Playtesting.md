# Art & Lighting
Despite the playtesting session mentioning nothing about the lack of actual assets, that was the first thing I decided to work on. With the use of a multitude of assets (credited in References), I was able to give the game a more "homey" feel. I also used Unity's animation and animator functions in order to give the player character more life.

![](https://media.discordapp.net/attachments/350688069579440138/840250326854795324/unknown.png)

Around this time, I also messed around with lighting and got a simple point light and global light working with LWRPs. The player character now had a ring of light around them which would help the player see the map a slight bit while looking for the glasses.

**With Global Light on:**

![](https://media.discordapp.net/attachments/350688069579440138/839545033295921182/unknown.png)

**With Global Light off:**

![](https://media.discordapp.net/attachments/350688069579440138/839545146995114044/unknown.png)

# Textboxes & Item Collection
After the playtest session, I decided that having the player wander around aimlessly trying to find notes that would lead them to their glasses would become frustrating after a while, and as such got to work on not only making the notes collectible, but also having their dialogue boxes lead to other notes.

The aim of the game now was to find these notes in a certain order, and once all of them were found the glasses would spawn. One note would be hidden in each room, and would point to another note once found. In order to keep continuity, I used a script to make all the notes expect the first one inactive once the game began, and had them become active once a certain amount of notes were picked up.


