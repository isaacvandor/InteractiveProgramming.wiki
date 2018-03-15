# MP4 Project Write-up & Reflection: Lost Vegas
_Raquel Dunoff and Isaac Vandor_

### Project Overview 
_Write a short abstract describing your project._

Our project allows a user to play blackjack interactively with a computer. Using a real deck of cards, a player can deal cards, have them recognized by the computer, and play a hand of blackjack against the computer in real-time. The card detection mechanism works via OpenCV while the Blackjack game uses a class-based implementation in Python as described in the UML diagram in the _Implementation Section_ below.

### Results 

The output from this Blackjack game is a terminal-based game that works by dealing a random set of cards to the dealer, running the opencv card detection to determine what the player's cards are, and then using those cards as the base for a blackjack game dictated by the player choosing to hit or stay.

Below are some sample outputs from the program:
![](https://github.com/isaacvandor/InteractiveProgramming/blob/master/project_imgs/playingcarddetector.png)
In this image you can see the card reader finding each card and reading what type of card it thinks it is.

![](https://github.com/isaacvandor/InteractiveProgramming/blob/master/project_imgs/sometimestheplayerwins.png)
Here we see the terminal with the game play. First it displays the dealer's first card. Next it prompts the player to place the cards under the camera. After the program reads the cards, it prompts the user if they want to hit or stay and follows through with the players response. Once the player decides to stay, it runs the dealers turn and prints the results of the game.

### Implementation 
_Describe your implementation at a system architecture level. Include a UML class diagram, and talk about the major components, algorithms, data structures and how they fit together. You should also discuss at least one design decision where you had to choose between multiple alternatives, and explain why you made the choice you did._

We used a class structure similar to the poker game we made for Reading Journal 11. This structure includes Card elements that are stored in a list inside a Deck class. A Hand class inherits the Deck class to represent the player and the dealer's different hands of cards. We also added a Game class which contains the functions needed to run and print the game.

To read the cards, we are using openCV to search for contours in the camera frame that are roughly the same size and shape of a playing card. The contour matching uses the following criteria in assessing whether it is a playing card:

1) Contour has a smaller area than the maximum card size
2) Contour has a bigger area than the minimum card size
3) Contour has no parents
4) Contour has four corners

Once it has determined the contour in the frame is a playing card, the card detection program then does some pre-processing (i.e. flattening the image, finding the perimeter, etc.) and then creates a bounding rectangle around the area of the card where the number and suit show up. After zooming in specifically on this area, the program then finds the best rank and suit match by comparing the image generated from the unknown card in the frame to a training set of data in the `/card_imgs/` folder in the project directory. It then passes the best rank and suit match into the `blackjack.py` file where they are then dealt to the player.

One decision we had to make early on was which OpenCV object detection method to use. After doing a bunch of research, we ultimately settled on contour matching and comparing unknown images to a training set in a weird form of template matching. Before choosing this direction, we were considering optical character recognition, blob detection, training a Haar classifier to find cards, and more. Ultimately, we felt that contour matching was pretty easy and the relative small number of possible cards (i.e. 1-10,Jack-Ace, Spades, Clubs, Queens, Kings) meant that creating a training set of images was within the scope of the project. As a result, we developed a simple card rank and suit isolater using contour matching and then extended upon this to detect cards in real-time.

![](https://github.com/isaacvandor/InteractiveProgramming/blob/master/project_imgs/UMLCropped.png)


### Reflection 
For this project we divided the work into two branches, the game play and the card reader. We developed each element individually and then merged them together into the master. This implementation work really well as we were able to work on our own time and then come back together at the end to integrate the two parts. 

Our project was well scoped as we were able to make the program work and turned in on time. 
#### Raquel 
From this project I became more comfortable with git and learned a lot about working with a teammate on a programming project. This includes thoroughly commenting my code and making it understandable for my partner to read. 
#### Isaac
From this project, I became much more comfortable with OpenCV Python and with passing variables within functions into classes in other files in Python. I also spent a lot of time commenting my code and trying to make it readable for my partner since a lot of our work was done remotely.
#### Both Partners
No problems arose while working together, so for next time we will probably use similar practices in the following projects. Although we did not really use a task manager, that might be more helpful in the future with more teammates and complexity.
