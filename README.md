import random

def play_game():
    number = random.randint(1, 100)
    attempts = 0
    max_attempts = 10

    print("\n🎮 Welcome to the Number Guessing Game!")
    print("Guess a number between 1 and 100")
    print(f"You have {max_attempts} attempts.\n")

    while attempts < max_attempts:
        try:
            guess = int(input("Enter your guess: "))
            attempts += 1

            if guess < number:
                print("📉 Too Low!")
            elif guess > number:
                print("📈 Too High!")
            else:
                print(f"🎉 Correct! You guessed it in {attempts} attempts.")
                return True

            print(f"Attempts left: {max_attempts - attempts}\n")

        except ValueError:
            print("Please enter a valid number.")

    print(f"\n❌ Game Over! The number was {number}")
    return False

score = 0

while True:
    if play_game():
        score += 1

    print(f"\n🏆 Score: {score}")

    choice = input("Play again? (yes/no): ").lower()
    if choice != "yes":
        print("Thanks for playing!")
        break
