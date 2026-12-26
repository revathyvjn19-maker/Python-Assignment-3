# Python-Assignment-3
While Loop, For loop and Function

# While loop & Control Statements : 

*Number Guessing Game**

Problem Statement: Create a Python program that implements a simple number 
guessing game using a while loop. The program should make use of control 
statements such as else, break, and continue. 

1. Set Up the Game: 
★ Generate a random number between 1 and 10 that the user has to guess. 
Import random and use randint function.

**import random
secret_number = random.randint(1, 10)**

2. Prompt the User: 

**attempts = 3**

3. Implement the Guessing Logic:
   
**while attempts > 0:
    guess = int(input("Guess the number (between 1 and 10): "))**

4. Control Statements:
       
    **if guess < 1 or guess > 10:
        print("Your guess is out of range. Please guess a number between 1 and 10.")
        continue
    attempts -= 1
    if guess > secret_number:
        print("Too high. Try again.")
    elif guess < secret_number:
        print("Too low. Try again.")
    else:
        print("Congratulations! You guessed the correct number.")
        break        
else:
    print("Better luck next time!")**


# For Loop: 

*Multiplication Table Generator**

Problem Statement: Create a Python program that generates and prints a 
multiplication table (from 1 to 10) for a given number using a for loop and the range 
function.

1. Prompt user for Input.
   
**number = int(input("Enter the number for which you want the multiplication table: "))**

2. Generate the Multiplication Table:
   
**for i in range(1, 11):
    result = number * i**

 3. Display the Multiplication Table:
    
    **print(f"{number} x {i} = {result}")**

# Function: 

**BMI Calculator*

Problem Statement: Create a Python program that calculates the Body Mass Index 
(BMI). 
Hint: BMI = weight (kg) / [height (m)]²  

1. Define a function calculate_bmi(weight, height) that returns the BMI.
   
**def calculate_bmi(weight, height):
    bmi = weight / (height ** 2)
    return bmi**

2. Prompt the user for their weight (in kg) and height (in meters).
    
**weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))**

3. Use the function to calculate and display the BMI
   
**result = calculate_bmi(weight, height)
print("Your BMI is:", round(result, 2))**

