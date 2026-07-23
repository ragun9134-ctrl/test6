# ==========================================
# HAIRSTYLE SUGGESTION SYSTEM
# Pure Python Project
# ==========================================

# STEP 1: IMPORT LIBRARIES

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Hairstyle data
hairstyles = {
    "Oval": [
        "Layer Cut",
        "Pompadour",
        "Buzz Cut",
        "Long Waves"
    ],
    "Round": [
        "Side Part",
        "Quiff",
        "Long Layers",
        "Undercut"
    ],
    "Square": [
        "Textured Crop",
        "Crew Cut",
        "Side Swept",
        "Shoulder Length"
    ],
    "Heart": [
        "Curtain Bangs",
        "Pixie Cut",
        "Bob Cut",
        "Long Layers"
    ],
    "Oblong": [
        "Fringe",
        "Side Part",
        "Wavy Hair",
        "Medium Length"
    ]
}


# Function to display face shapes
def show_face_shapes():
    print("\nAvailable Face Shapes")
    print("---------------------")

    for shape in hairstyles:
        print("-", shape)


# Function to suggest hairstyles
def suggest_hairstyle():
    show_face_shapes()

    face_shape = input("\nEnter your face shape: ")

    # Convert first letter to uppercase
    face_shape = face_shape.capitalize()

    if face_shape in hairstyles:

        print("\nYour Face Shape:", face_shape)
        print("\nRecommended Hairstyles:")

        for i, style in enumerate(hairstyles[face_shape], 1):
            print(i, ".", style)

    else:
        print("\nInvalid face shape!")
        print("Please select a valid face shape.")


# Function to show hairstyle details
def hairstyle_details():
    print("\nHairstyle Details")
    print("-----------------")

    print("1. Layer Cut")
    print("   Suitable for: Oval, Heart")

    print("2. Pompadour")
    print("   Suitable for: Oval")

    print("3. Side Part")
    print("   Suitable for: Round, Oblong")

    print("4. Pixie Cut")
    print("   Suitable for: Heart")

    print("5. Textured Crop")
    print("   Suitable for: Square")


# Function to display menu
def menu():

    while True:

        print("\n================================")
        print("   HAIRSTYLE SUGGESTION SYSTEM")
        print("================================")

        print("1. Suggest Hairstyle")
        print("2. Show Hairstyle Details")
        print("3. Show Face Shapes")
        print("4. Exit")

        choice = input("\nEnter your choice: ")

        if choice == "1":
            suggest_hairstyle()

        elif choice == "2":
            hairstyle_details()

        elif choice == "3":
            show_face_shapes()

        elif choice == "4":
            print("\nThank you for using Hairstyle System!")
            break

        else:
            print("\nInvalid choice!")
            print("Please enter 1 to 4.")


# Start program
menu()



