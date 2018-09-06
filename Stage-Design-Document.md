[< Home](https://github.com/ravedaymond/Senior-Project/wiki)
# Stage Design Document
Here you can find the thought process and design of the setting, player goals, and the primary game loop.

## Setting
Robots from outer space have appeared in orbit around Earth. They are constructing their own planet out of other planets parts -  and apparently Plymouth State University is a perfect fit for the last space they need to fill! Luckily the CS & IT department is on the job. Together, with the help of their trusty administrator, these four heroes will bravely face the robot swarm and return the campus to it's rightful place on Earth.

The setting for this project will be based on the main campus of Plymouth State University located in Plymouth, NH - but in space! To find which portion of campus will be covered, please view the map and legend below.

![Main Campus Map](https://raw.githubusercontent.com/ravedaymond/Senior-Project/develop/wiki-resources/main_campus_map.png)

## Player Goals
Play as one of four unique characters and repel the robot plague - or team up with up to 3 others in local cooperative play and face the onslaught together. Survive wave based game-play that increases in difficulty for every wave completed. 

Defeat the final boss to free the campus of the robot invaders tyranny! Be aware that some students were trapped on campus as well. Make sure to rescue them from their captors and prevent them from being integrated into the robot swarm!

## Primary Game Loop
For those who are not familiar, a game loop is what a player will be consecutively doing. Whether this be tapping gems in a game like Bejeweled or shooting baddies in a First Person Shooter, the game loop is what actions will be repeated by the player and will most likely bring the feeling of satisfaction as well.

For the primary loop that I will be implementing, the primary loop will be eliminating waves of enemies and finally, the end boss. Thus, you can list the loop as the following:

1. Player sees baddie
2. Player eliminates baddie
3. Player sees another baddie
4. Player eliminates baddie
5. Player survives wave
6. Next wave starts
7. Go back to 1.

There will be secondary loops as well as complimenting gameplay to the primary loop. However, this is a general concept for what will be the most repeated task in the game.