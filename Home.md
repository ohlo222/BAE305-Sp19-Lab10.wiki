# Lab 10- Android Lab

# By: Olivia Lohre and Chrissy Witt

# Summary
The goal of this lab is to use MIT App Inventor to create a program that could be used on an Android device. The design process was fairly straightforward as it consisted of two parts: the screen and code. The program designed for this lab was a number guessing game app. Using a random number generator, the app allows the user to input a value from 1-10 and submitting it to be compared to the chosen number. In return, the app will either let them know if they are too high, too low or correct. If the user did not guess the right number, they are encouraged to input another value until the numbers match. Once the user has guessed correctly, they can play again with a new generated number. The target audience for this app is kids who are looking for an easy, fun game to play.

# Materials
- Laptop with MIT App Inventor program emulator downloaded (aiStarter)

# Assembly Procedures
1) Add features to the home screen of the android on the app inventor in the designer tab. The user interfaces added were four labels (the fourth box can be left blank as it will come back later), two buttons, one text box and a horizontal features allowing more than one interfaces to be on the same line. The layout of the components can be viewed in the following image.
<img width="258" alt="lab10-emulator" src="https://user-images.githubusercontent.com/46691734/55690681-b6cbfe00-5962-11e9-8fb6-487ef4947885.PNG">⋅⋅

2) Switch to the blocks tab to add the code. 
3) Initialize the program to chose a randomized integer between 1 and 10.
4) Allow the program to pick a new value when the second button ("Play again") on the screen is pressed.
5) Create an "if-then" loop that is initiated when the first button ("Enter") is pressed. The loop should compare the input value to the randomized number. If the number is too high/too low/correct, the program should provide feedback in the final text box which was left blank when creating the original display.
<img width="393" alt="lab10- code" src="https://user-images.githubusercontent.com/46691734/55690684-c0edfc80-5962-11e9-903d-73fb151a29de.PNG">

# Test Equipment
- MIT App Inventor emulator

# Test Procedures
1) Open the aiStarter application downloaded before beginning the lab.
2) On the top bar, hit the "Connect" drop down and then select "Emulator"
3) With the program up and running on the Android device simulator, follow the directions on the screen and start playing.
4) After guessing the number correctly, press "Play Again" to generate a new randomized value.
5) Repeat steps 3 and 4 to continue playing the game.

# Test Results 
When played on the emulator, the following screen should appear, allowing the user to play the game.

<img width="199" alt="Lab10-gamescreenshot" src="https://user-images.githubusercontent.com/46691734/55690640-22619b80-5962-11e9-90e5-8dafe68c2eb2.PNG">

# Discussion
We made a couple of decisions based on our guessing game Application. We decided that the user would be given the option to automatically play again after winning, and if they chose to do so a new random number would then be generated. In addition, we chose to keep the game all on one screen instead of two for user simplicity. The final design can be viewed in the image provided under "Test Results".