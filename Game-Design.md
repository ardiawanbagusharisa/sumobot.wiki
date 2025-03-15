## About the game
* Title: Sumobot
* Genre: 2D arcade
* View: Top-down
* Platform: Web
* Age: 13+ 

## Game Summary 
In Sumobot, a player control a robot, compete another opponent by pushing the other oppoent's robot out from the arena. The arena is circle-shaped, and there is limited timer of 60 seconds for each round. The game will be played as best-of-5 rounds. There are 3 player modes: PvP, PvAI, and AIvAI. There are 2 action turn modes: real-time and simultaneous turn-based (STB). There are three control modes: UI buttons, live code, and AI script. All winning converts to XP or coins, and can be used in the in-game market. The items can be mixed to produce new items (fusion). 

## Unique Points 
* Easy to play 
* Various turns, player, and control modes  
* In-game market and evolvable inventory feature
* Robot Customisation feature 
* Level editor feature 
* Learning course and template provided 
* Open source, community-based, competitive 

## Game Mechanics 
* Game flow  
  The main flow of the game: `Splash` -> `Main Menu` -> `Game Mode` -> `Turn Mode` -> `Control Mode` -> `Gameplay`.  
![Scene flow](https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/sumobot.png) 

  * Splash  
    Show the logo of the game team. Use simple built-in fade-in and out.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/1%20splash.png" width="500" title="Splash" alt="Splash"/> 

  * Main Menu  
    For now, show 3 buttons: `Exit`, `Settings`, and `Play`. `Settings` button lets the player changes the volume, Exit button lets the player exits the game app, while `Play` will take the player to the `Game Mode` scene.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/2%20main%20menu.png" width="500" title="Splash" alt="Splash"/>

  * Game Mode  
    There are two game modes: Campaign and Multiplayer. There is a back button to  direct the player to the previous menu.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/3%20game%20mode.png" width="500" title="Splash" alt="Splash"/> 

  * Campaign  
    For now, there are 1 tutorial campaign + 2 actual campaigns (maps). The 2 actual campaign maps are still locked. First campaign will be unlocked only after player finishes the tutorial, and second campaign after the first campaign is completed. For now, for each campaign map will have 3 campaign battles. There is a back button to  direct the player to the previous menu.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/4%20campaign.png" width="500" title="Splash" alt="Splash"/> 

    * Campaign map  
      As we mention, each campaign map contains 3 independent battles. Let's say Campaign 1.1 <subtitle>, 1-2 <subtitle>, and 1-3 <subtitle>. Each campaign also introduce the modes of the game: turn mode, control mode, and player mode. The idea is to introduce the player with the game feature smoothly. Only after all campaigns are played, the multiplayer mode will be unlocked. There is a back button to  direct the player to the previous menu.  
      <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/6%20campaign%20map.png" width="500" title="Splash" alt="Splash"/> 

  * Turn Mode  
    There are 2 types of turn mode: Fast (real-time) and Strategic (simultaneous turn-based). In Fast mode, the live command control mode is blocked. Otherwise, it will be chaotic. Initially, only UI Buttons control mode is unlocked. While the other modes will be unloack according to the required campaigns played. There is a back button to  direct the player to the previous menu.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/7%20turn%20mode.png" width="500" title="Splash" alt="Splash"/> 

  * Player Mode (Multiplayer)  
    There are two types of player mode, one is single player (campaign) and another is multiplayer (player vs player (PVP), player vs AI (PVAI), and AI vs AI (AIVAI)). In AIVAI, player are facilitated with an AI submission system. So they can create their own AI and watch the game instead of play it manually. There is a back button to  direct the player to the previous menu.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/5%20player%20mode.png" width="500" title="Splash" alt="Splash"/> 

  * Control Mode  
    There are 3 control options: 1. UI Button: where player simply just press the buttons (either in-screen, joystick, or keyboard buttons) to do the actions like most games, 2. Live Code: player do the actions by writing live command to move the robot, and 3. AI script: instead of playing it, player create AI by submit their AI script in our AI submission system. The second and third mode reflects our noble purpose to motivate player to learn to write a code. There is a back button to  direct the player to the previous menu.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/8%20control%20mode.png" width="500" title="Splash" alt="Splash"/> 

  * Gameplay  
    * Pre-Battle  
    This scene shows the robot's stats and player's stats with an overlayed background.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/9%20pre-battle%20screen.png" width="500" title="Splash" alt="Splash"/> 

    * Battle  
    This is the main scene of the game. There are several main UI: robots, scores, timer, robots' skill, and live command field (for further development). There is also one option buttons on the corner, and one of the sub-buttons direct player to the main menu. In that case, confirmation window popped-up, then player considered abanddon the game. There should also be a UI near the timer or score board to show the rounds.  
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/10%20battle.png" width="500" title="Splash" alt="Splash"/> 

    * Post-Battle  
    This scene shows the after battle stats. Put the winner highlighted and the defeated robot slightly on the side. There is a back button to  direct the player to the previous menu/ main menu. 
    <img src="https://github.com/ardiawanbagusharisa/sumobot/blob/main/Wiki/Figure/11%20post-battle.png" width="500" title="Splash" alt="Splash"/> 

* Rules  
  * Battle Rules  
    * Rounds: 
    * Timer: 
    * Win-lose Condition: 
    * 
  * Item Fusion Rules: TBD 
* Actions 
* Game State 
* Market 
* Game features 
* Other mechanics 

## Visual & Sound 
* Screens 
* Visual styles
* SFX

## Tools 
* Engine: Unity & VS Studio  
* Visual: Aseprite, Inkscape
* Sound: Bfxr 