# Number-Guessing-Game
Guessing number 1to100

import random

def number_guessing_game():
    print("🎲 Welcome to the Number Guessing Game!")
    number_to_guess = random.randint(1, 100)
    attempts = 0

    while True:12
        try:
            guess = int(input("Enter your guess (1-100): "))
            attempts += 1

            if guess < 1 or guess > 100:
                print("🚫 Please guess a number between 1 and 100.")
                continue

            if guess < number_to_guess:
                print("📉 Too low! Try again.")
            elif guess > number_to_guess:
                print("📈 Too high! Try again.")
            else:
                print(f"🎉 Congratulations! You guessed the number in {attempts} attempts.")
                break
        except ValueError:
            print("❌ Invalid input! Please enter a number.")

# Run the game
number_guessing_game()

