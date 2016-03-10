Welcome to the WhooziJuicy wiki!


import random
import sys
import os


count = 0
while count < 10:



        alphabet = input("Please Enter the Alphabet Row: ")
        age = int(input("Please Enter your Age: "))

    if age < 18:
         print ("Person Not allowed in the Club (Young Age Restriction)")
    elif age >= 90:
        print ("Person Not allowed in the club (Old age Restriction)")
    else:
        print ("Person My Join the Queue: ",alphabet,age)

    if age > 35:
         print("YOU ARE OLDER YOU MUST BE IN FRONT!")


    count += 1

