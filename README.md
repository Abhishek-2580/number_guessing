import random, time

def play():
    print("\nChoose level:")
    print("1. Easy   (1-50, 10 tries)")
    print("2. Medium (1-100, 8 tries)")
    print("3. Hard   (1-200, 7 tries)")

    c = input("Choose level(1, 2, or 3): ")

    if c == "1":
        max_num, tries, time_limit = 50, 10, 60
    elif c == "2":
        max_num, tries, time_limit = 100, 8, 60
    elif c=="3":
        max_num, tries, time_limit = 200, 7, 60
    else:
        print("Invalid choice. Defaulting to Easy.")


    secret = random.randint(1, max_num)
    start = time.time()

    print(f"\nGuess the number (1 to {max_num})")
    print(f"You have {tries} tries and {time_limit} seconds!\n")

    for i in range(1, tries + 1):
        left = int(time_limit - (time.time() - start))
        if left <= 0:
            print("\nTime's up! Game Over!")
            print(f"The number was {secret}")
            return False

        print(f"Time left: {left}s")
        try:
            g = int(input(f"Try {i}/{tries}: "))
        except:
            print("Enter a valid number!")
            continue

        if g == secret:
            used_time = int(time.time() - start)
            print("\nYou guessed it right!")

            # Gifts
            if i <= 3 and used_time <= 20:
                gift = "Gold Medal"
            elif i <= tries // 2:
                gift = "Silver Medal"
            else:
                gift = "Chocolate"

            print(f"Gift: {gift}")
            print(f"Time used: {used_time}s, Tries used: {i}")
            return True

        d = abs(secret - g)
        if d <= 5:
            print("Hot!")
        elif d <= 15:
            print("Cold!")
        else:
            print("Very cold!")

        if g < secret:
            print("Too low!")
        else:
            print("Too high!")

    print(f"\nOut of tries! The number was {secret}")
    return False

def get_feedback():
    print("\nPlease give your feedback about this game!")
    while True:
        try:
            rating = int(input("Rate this game (1 to 5): "))
            if 1 <= rating <= 5:
                break
            else:
                print("Enter a number between 1 and 5.")
        except:
            print("Enter a valid number!") 

    comment = input("Write your feedback (optional): ")

    print("\nThank you for your feedback!")
    print(f"Your rating: {rating}/5")
    if comment.strip():
        print(f"Your comment: {comment}")

#  Main loop (Play Again feature)
while True:
    play()
    get_feedback()

    again = input("\nDo you want to play again? (yes/no): ").lower()
    if again != "yes":
        print("Thanks for playing! Have a great day!")
        break
