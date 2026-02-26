import random
number=random.randint(1,100)
attempts=0
while attempts<5:
    guess_input =(input("Guess a number between 1 and 100: "))
    if not guess_input.isdigit():
        print("please enter valid number")
        continue
    guess=int(guess_input)
    attempts +=1
    if guess<number:
        print("Too low")
    elif guess>number:
        print("Too high")
    else:
        print("You guessed correctly")
        break
else:
    print('game over the number was:', number)
