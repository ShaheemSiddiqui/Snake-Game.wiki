# List of Code Changes made to the file
**1. Adding More food with different Score Points**

Instead of one option for food the player now has four different option. Each type of food has different score points it gives the player. The food is changed from “@” to “1”, “2”, ”3”, “4”. Each food symbol is now a number the number represents the score the player will get from eating the food. All the new food will still change locations on the board if the snake has not eaten any food for some seconds. The food that has been eaten from the four foods will reappear on a new location on the screen right away

Creation of food list can be seen here:
[[https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/CreatingFoodList.JPG|alt=Creating Food List]]

The following code shows how the snake receives points, How the Food is set to a new location and How a new Obstacle is created.
[[https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/FeedingSnake.JPG|alt=Obstacles Created]]

**The following code shows how old food locations are removed**

[[https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/RemovingFoodTraces.JPG|alt=Removing Food Traces]]

The following game screen shows the different foods added
[[https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Game-Start-Screen.JPG|alt=Game Start Screen]]

**2. Adding health points or lives**

**New variable**

A new variable health for the Snake in the game.

![Wk5_var_health](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/new_var_health.jpeg)

**Health deduction points every time the Snake hits an obstacle or bit it's own tail**

Health points will decrease by 1 and clears the screen when the snake hits an obstacle or bit it’s on tail. The game will then clear the screen and end the game with the points shown on the terminal below the line ‘Game Over!’ when the lives or points of the health reached ‘0'.

![Health_Deduction_Points](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/health_points.jpeg)

**Screenshot of Points reduced from 3 to 2**

![HealthPoints](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Game-Boundary-Screen.JPG)

**3. Enter to Exit Feature**

Player will press the 'Enter' key to exit the game.
![enter_to_exit_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/exitkey_wk5.jpeg)

Following screenshot of the game shows how this is displayed:
![enter_to_exit_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Game-Over-Screen.JPG)

**4. Sound Effect for Game**

To make the game more appealing the team had to add sound queues for when the snake eats food, hits an obstacle, the game ends and background music. This was done using “System.Media”. A few relevant sound files (.wav format) were downloaded and added to the sound folder under debug. Variables were created to load the sound files and an if function was used to keep the background music playing every time it is interrupted by a sound. The background sound was set to “PlayLooping” so it would play as long as the game is running and the other sounds were set to “Play” so the sound plays once every time there is a collision with the obstacle or a food is eaten or the game ends.

**Variable sound check**

![variable_soundeffect_w5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/soundeffect_wk5.jpeg)

**Variables sound effect for each features**

![diff_var_soundeffect_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/soundeffect2_wk5.jpeg)

![soundcheck_soundeffect_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/soundeffect3_wk5.jpeg)

**Damage Sound Effect**

![damage_soundeffect_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/soundeffect4_wk5.jpeg)

**Game Over Sound Effect**

![gamveover_soundeffect_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/soundeffect5_wk5.jpeg)

**Background Sound Effect Loop**

![background_soundeffect_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/soundeffect6_wk5.jpeg)

**5. Snake Length**

The default body length of the snake is too long and reduced to 3 units of '*'

![snakelength_reduced_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/snakelength_wk5.jpeg)

**6. Implementing Winning Requirement**

The player wins the game if they reached 150 points, else 'Game Over!'. The output will be shown during and after the game. [The output screenshot in this section is an example set on 50 points as it is difficult to a achieve the 150 points winning requirement.]

This is the variable for the score the game expected the player to reach.

![var_win_wke5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/win1_wk5.jpeg)

Code showing if player reach the expected winning score, the output will appear at the top left of the screen.

![output_win_if_win_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/win2_wk5.jpeg)

**Output during game:**

![win_during_game_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Game-Win-Indication.JPG)

**Output after game:**

![win_after_health_0_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Game-Win-Screen.JPG)

**7. Record Score in the Text File**

This method will read the score after the game ends and record score and name into a text file in the directory 'Snake-Game/Snake-Game-Update-ver1.4/bin/debug/Records/Records.txt'.

![method_record_score_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/record_score_wk5.jpeg)
 
![textfile_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/recordscore_wk5.jpeg)

![record_score&name_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/exitkey_wk5.jpeg)

**8. Name on Screen before Game Starts**

This method will show an output asking for the player's name or username.

![namescreen_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/namescreen_wk5.jpeg)

**Output as shown:**

![output_namescreen_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Name-Screen.JPG)

**9. Snake Game Boundaries**

The game had many bugs because there were no clear set boundaries. The snake would move over the score information or would extend the game area if moved towards the bottom left of the console. Boundaries were created to avoid any related bugs. These boundaries would contain the food, obstacles and the snake inside and the bugs would be avoided. To make this possible two new variables were added that saved the max and minimum height of the console. The console height and width were also pre-set so the console opens on all computers with the same resolution. A lot of code was also modified and added to make these boundaries possible. The cursor visibility was also disabled to make the game look cleaner. The boundaries were set by consecutive “=” sign in the colour red.

![var_boundaries_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/boundaries1_wk5.jpeg)

![snakehead_boundaries_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/boundaries3_wk5.jpeg)

**The following screenshot shows how snake moves from one boundary to another without moving outside the boundary:**

![snakehead_boundaries_wk5](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Game-Screens/Game-Boundary-Screen.JPG)

**10. Simpler codes for drawing obstacles and snake**

**Create new obstacles in the program**

![changes_method_obstacles](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/method_draw_obstacles.jpeg)

**Draws the snake character in the program**

![changes_method_draw_snake](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/method_draw_snake.jpeg)

**Draws Food onto the console screen**

[[https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/DrawFoodMethod.JPG|alt=Draw Food Method]]

**Changes Direction of Snake**

[[https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/DirectionCheckMethod.JPG|alt=Direction Check Method]] 