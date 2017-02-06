# Installation

## System requirements

* 800 MHZ Cpu (minimum)
* 128 MB ram
* 20 MB hard disc
* 3D accelerating graphic card

## Windows

At the moment there is no installer. Simply unpack the archive (with 7zip) and start the exe file. You can edit the xml files, but don't change the file names and folders! Note that the program is still unstable, no warranty is given.

## Linux

Will be ported in future...

## Menues

Simply press the start game button and choose a game mode to start a new game.

### Start Game Menu

Here you can choose wich player is human and wich player is an artifical intelligence. * AI V 0.1 simply is a random generator * AI V 1.0 is a simple alpha-beta-algorithm (not specialized for std chess at the moment) The player 3 and 4 are not implemented at the moment...

### Options Menu

Here you can set the game mode. FlexChess is not a usual chess game. Different rules are possible. * Deathmatch simply checks the rules read from figures.xml file. The goal is to eliminate all enemy figures. * Std. Chess includes the special chess rules like castling kings side, castling queens side, pawns first move, pawn at the end of the board (to queen) etc. The goal is here tocheck the enemies king!

## Gameplay

You can use the left mouse button and the mouse wheel to change the view. At this moment you can't click on the figures (TODO) but you can use the 'a' 's' 'd' 'w' keys to navigate the cursor. Press the 'e' key to select a figure and perform a move command. Respect the cursor color: Green means a possible move, red an illegal move.

With the interface 'Undo' and 'Redo' button (on lower right corner) you can undo and redo a move. Consider that these actions pause the game (otherwise the computer immediately would perform a move). To continue the game press the 'Go' button in the middle.

## Shortcuts

Q - Quit
4 - Rotate cam left
6 - Rotate cam right
2 - Rotate cam up
8 - Rotate cam down
9 - Zoom in
3 - Zoom out
Xml Files

The xml files should be stored in the /Data/Xml folder. Look for case sensitivity! At the moment three xml files are preconditioned: board, figures and formation xml file. The board xml file simply stores common informations about the game board and the path to the game board graphic an environment. The figures xml file describes all figures and their characteristics. The formation xml file describes the start disposition for the players (depending on figures xml file!).

## board.xml

Example: Data/Geometry/board.vsm Data/Geometry/environment.vsm

    <playerReferenceCoords>
    <player>
        <playerId>0</playerId> 
        <x>0</x>
        <y>0</y>
        <direction>3</direction>
    </player>
    <player>
        <playerId>1</playerId> 
        <x>7</x>
        <y>7</y>
        <direction>1</direction>
    </player>
    </playerReferenceCoords>

The 'sizeX' and 'sizeY' tags specifies the number of field for the game board. The 'environment' tag sets a path to the environment graphic. This tag is optional. If you want to turn off the background graphic you can delete this tag or comment it: Data/Geometry/environment.vsm You can add more than one environment tag (optional): Data/Geometry/table.vsm Data/Geometry/chair.vsm Data/Geometry/room.vsm ``` The 'geometry' tag with the value 'board_vsm' is a must have tag value, don't change this. The 'playerReferenceCoords' tag describes the player reference coordinates in the beginning of the game. Here you can specify the players start x and y coords and the players direction using the subtags 'playerId', 'x', 'y' and 'direction'. The code for the direction is: * 0 = to x direction (right hand) * 1 = to -y direction (down) * 2 = to -x direction (left hand) * 3 = to y direction (up) The players reference coordinates are important for the formation xml file. Make sure that there is enough space for the players figures! The x and y coordinates marks the players absolute coordinate for the figures (specified in formation xml file).

## figures.xml

Example:

	<figures>
		<figure>
			<name>rook</name>
			<id>3</id> 
			<geometry>Data/Geometry/rook.vsm</geometry>
			<weight>5.48</weight> 
			<rules>
				<move jump="false" hover="false">				
				<up>7</up>
				</move> 
				<move jump="false" hover="false">
					<down>7</down>
				</move> 
				<move jump="false" hover="false">
					<left>7</left>
				</move> 
				<move jump="false" hover="false">
					<right>7</right>
				</move> 
				<attackMove jump="false" hover="false">
					<up>7</up>
				</attackMove> 
				<attackMove jump="false" hover="false">
					<down>7</down>
				</attackMove> 
				<attackMove jump="false" hover="false">
					<left>7</left>
				</attackMove> 
				<attackMove jump="false" hover="false">
					<right>7</right>
				</attackMove> 
			</rules> 
		</figure> 	
	</figures> 

In this xml file you can change the interesting stuff. Each figure must have a 'name' (see later) and can have an 'id' (optional). The 'weight' tag is important for the artifical intelligence. Each figure has it's own abilities an therefore it's own value. In the standard chess game, the figured are measured by the pawn. The rook has a value of 5.48 pawns. See http://en.wikipedia.org/wiki/Chess_piece_point_value for further informations. Each figure is described by a set of moves (the 'move' tag) and attack moves (the 'attackMove' tag) too. These tags are populated with two parameters: 'jump' and 'hover'. Both parameters are booleans, you can set it to true or false. Within the move and attackMove tags you can specify the direction and the distance of a move using the sub tags 'up', 'down', 'left' and 'right'. Don't use converse sub tags like this: <up>5</up> <down>2</down> The rook figure for example can move and attack to vertical and horizontal directions with the distance 7 (remember that a chess board has an 8x8 dimension). No diagonally moves are possible. The figure couldn't jump over a hindrance so the 'jump' tag will be set to 'false'. Don't care about the 'hover' parameter (experimental). If you want add a diagonal move write this: <move jump="false" hover="false"> <up>7</up><left>7</left> </move> 
Here we use the 'up' and 'left' tag in combination. Use the same value in both tag. Don't combine two converse directions.

## formation.xml

Example:

	<formation>
		<place>
			<name>rook</name> <x>0</x> <y>0</y>
		</place>
		<place>
			<name>knight</name> <x>1</x> <y>0</y>
		</place>
		<place>
			<name>bishop</name> <x>2</x> <y>0</y>
		</place>
		<place>
			<name>queen</name>
			<playerId>1</playerId> <x>3</x> <y>0</y>
		</place>
		<place>
			<name>king</name>
			<playerId>1</playerId> <x>4</x> <y>0</y>
		</place>
	</formation> 

This file describes the figures disposition. You can place a figure to a defined position. Important: The referenced figure must already described by the figures xml file. To place a figure use the 'place' tag. Following sub tags are a must have: <name>bishop</name> <x>2</x><y>0</y> In this case the bishop figure is described in the figures.xml (in std chess game mode). The position is relative to the players start coordinate! The players start coordinate is lower left for each figure. The absolute position for each figure on the board depends on the players reference point and the players direction, specified in the board xml file. The following sub tag is optional in the 'place' tag: <playerId>1</playerId> If this tag is given the figure will only set to a specific player (in this example player 1). If this tag is missing, all players will have the figure.

## Credits

This project is the result of a student lesson on the "HTWG-Konstanz" school in germany (www.htwg-konstanz.de) under survey of F. Götze (academic of artifical intelligences).

* Developer sizilium
* Graphic winters
* Testing calle cool

Many thanks to calle cool for testing the game and for the issues in google code! Thanks a lot to winters too, for modelling the nice std chess figures with Blender (www.blender.org).