# Table of Contents #
- [Controls](#controls)
- [Setting Up A Server](#setting-up-a-server)
- [Commands](#commands)

# Controls #
### Movement ###
- W / UP ARROW = Move up
- A / LEFT ARROW = Move left
- S / DOWN ARROW = Move down
- D / RIGHT ARROW = Move right

### Actions ###
- Q / Z = Previous item
- E / C = Next item
- X / SPACE = Interact

### Debug ###
- CTRL + 1 = Displays debug hud
- CTRL + 2 = Shows in-game objects
- CTRL + 4 = Copies level to clipboard
- CTRL + 9 = Console
- CTRL + 0 = Build mode (only active on title screen)
- CTRL + / = Commands (outputs to console)
- CTRL + SHIFT + Delete = Exit game
- F11 = Fullscreen

### Build Mode ###
Build mode controls override all [Movement](#movement) and [Actions](#actions) controls
- Q / Z = Previous build mode
- E / C = Next build mode
- SHIFT = Increase move/scroll speed

# Setting Up A Server #

### From In-Game ###
 
When starting the game, click "Host" and provide 
- Your username
- Server password
- Server port (default: 2413)

Upon entering the pre-game lobby, your computer's LAN IP address will display at the top of the screen. Local players can use to connect to you, so give it to 'em. If the displayed IP does not work, that means that you need to find your IPv4 address (or inet address).

### From Command Line ###

Download the JAR file version of Afro Man, and using either Command Prompt or Terminal `cd` to the JAR directory and, issue the command `java -jar AfroMan.jar -server`.

Type `stop` to stop the server. Go into the generated *options.txt* file and change the desired server variables (SERVER_PORT, SERVER_IP, SERVER_PASSWORD, etc.)

Start the server again, and you're good to go!

### Finding Your IP ###

#### LAN ####

If in Windows, press **Start + R**, type `cmd` and hit enter. Issue the command `ipconfig`, and look for your *IPv4 Address*.

If in Linux, press **CTRL + ALT + T**, and type `ifconfig`. Look for your *inet addr*.

If in MacOS... *Good luck*

#### World-Wide ####

If a player is trying to join you from outside your LAN, they need to use [your public IP address](https://www.whatismyip.com/) to connect. Make sure to [port forward the port](http://www.howtogeek.com/66214/how-to-forward-ports-on-your-router/) that you used for the server through your [router's options](http://www.computerhope.com/issues/ch001200.htm), and have them connect using that.

# Commands #

You can enter commands using the command line server, or from in-game by pressing `CTRL + /`.

Enter `help` to see which commands can be used.

Enter `help <command>` or `<command> help` to see more info and proper usage.