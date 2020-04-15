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
add more comments

# **Snake Project Process**
Incomplete