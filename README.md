Number Guessing Game
A Python number guessing game built for my first-week IronHack project. The computer picks a secret number from 1 to 100, and you have 10 valid guesses to find it.
How to run it
1. Open the game notebook (.ipynb) in Jupyter Notebook, JupyterLab, or VS Code with a Python kernel.
2. Run the cell that defines the game functions.
3. Run the cell containing Lets_Play() and enter your name when prompted.
The game uses Python's built-in random module.
How to play
- Enter a whole number between 1 and 100. If it's wrong, the game tells you whether it was too high or too low and shows how many attempts remain.
- Text, blank guesses, and numbers outside the range are rejected without using an attempt.
- Guess correctly to win. If you run out of attempts, the game reveals the secret number.
- Type yes at the replay prompt to start a fresh round with the same player name and 10 attempts.
How the code works
Function	What it does
Lets_Play()	Asks for the player's name, runs each round, and handles replay.
start_game(player_name)	Creates the game_state dictionary with the player's name, a random secret number, the attempt counters, and a win flag.
play_game(game_state)	Validates guesses, updates the counters, gives hints, and handles the win or loss.


Testing
I played through winning and losing rounds and tried out-of-range guesses such as 1001 and -1. The game showed the range message and asked for another guess without using an attempt.



## Presentation

[Download my Number Guessing Game presentation](./Number_Guessing_Game_Updated.pptx)
