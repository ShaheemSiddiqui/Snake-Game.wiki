# **Introduction to the Snake Project Game**

Snake game is a common game ever since 1997 where the designer Taneli Armento was inspired by the concept of arcade game 'Blockade' from the year 1976. The snake in this game will move left,right, up and down as instructed by the user as input to catch or eat the food symbol '@' and prevent the blocks' symbol '='. The snake will receive points every time it eats the food symbol '@' but will finish if the snake bit it's tail or hit a block, and shows the the result "Game Over!" with the points shown to the user. The snake can go through the terminal whether its, left, right, below or above sides of the terminal.

# **Functional Issues/ Logical Error Discovered**

1. Horizontal movement is slower than vertical because of the snake positions.

![issue_speed_horizontal_snake](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue5_horizontal_speedAffect.jpeg)

![issue_speed_vertical_snake](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue5_vertical_speedAffect.jpeg)

2. Score points remains unchanged even after catching/ eating the food symbol '@' but if the snake catch/ eats the first food symbol '@' within a short time period, the score points will increase without any issue.

![Issue_longtime_score_0](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue2_scorepoint_long_time.jpeg)

![Isse_shorttime_score_num](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue2_scorepoints_short_time.jpeg)

3. Glitches happen rarely in the middle of the game.

![Issue_Glitches](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue1_glitch.jpeg)

4. Game will stop after eating certain amount of food symbol '@' or in the middle of the game.

![Program_Crash1](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue3_stops_program.jpeg)

![Program_Crash2](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue3_stops_program2.jpeg)

5. The block '=' and food symbol '@' is on the same line every time the snake eats the food symbol '@'.

![issue_sameLinePosition_food1](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue4_block_line_with_food1.jpeg)

![issue_block_sameLinePosition_food2](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue4_block_line_with_food2.jpeg)

![issue_sameLinePosition_food3](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue4_block_line_with_food3.jpeg)

6. The results will show only after the game ends.

![issue_output_gameOver](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue7_results_after_game_over.jpeg)

7. There will always be an unknown logical error shown with the results even though there are no issues from the debugging Visual Studio.

![issue_logicalError_output](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Issues-Screenshots/issue6_logical_error.jpeg)

# **Changes to the Code**
1. More comments are added to the project as reminder, brief and understandable codes.

2. Variable score for Score Board (int userPoints)

![changes_scoreAdd_SnakeFood](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/userPoints_main.jpeg)

3. Reduce a bit of speed from Snake speed (sleepTime). The higher the variable sleepTime, the slower the Snake moves.

![changes_control_SnakeSpeed](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/controlSnake_speed.jpeg)

4. Enable obstacles to randomly position anywhere in between 3 to the console window width and height.

![changes_randObstacles](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/randomBlue_obstacles.jpeg)

5. Position of the Snake when program or terminal starts.

![changes_Snake_StartTerminal](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/positionSnake_startTerminal.jpeg) 

6. Enable random position for the food locate anywhere within 3 to the console window width and height. The food symbol '@' is also changed to the colour green for the user or the Snake character spot the food easily.

![changes_randFood_Position](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/randFood_Position.jpeg)

7. The variable negativePoints is not needed in this part of the code as Snake movements does not need to add into the variable negativePoints but only when the Snake eats the food symbol '@'. This will only ruin the whole scoring point system.

![changes_negPoints_notNeeded](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/negPoints_notNeeded.jpeg)

8. Score board will be presented on terminal when game starts, during and end of the game. The points will remain as what the user gets the points depending on how many food the Snake eats.

![changes_Score_onTerminal](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/ScoreBoard_OntTerminal.jpeg)

9. Points will be added by 1 to know how many food symbol '@' the Snake ate in the game.

![changes_PointsAdd1](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/pointAdd_afterSnakeEat.jpeg)

10. The condition in while loop changes to prevent obstacles from having it located the same line as the food, every time the Snake eats the food symbol '@'.

![changes_preventObstacles_SameAsFood](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/preventSameBlock_fromLine.jpeg)

11.  Points are not needed for food traces as it will only ruin the whole scoring point system.

![changes_PointsNotNeeded_FoodTrace](https://github.com/ShaheemSiddiqui/Snake-Game/blob/master/Snake-Game-Changes-Screenshots/pointsNotNeeded_foodTraces.jpeg)

# **Snake Project Process**
Incomplete:
1. Score Board needs to be undisturbed. Z-Order is needed (if there's a method for Z-Order) in this situation for score board to be in front of the program running.

2. Snake moving horizontally should have the same speed as the snake moving vertically.