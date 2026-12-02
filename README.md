# Campus Meal Picker

My app helps busy college students find five meals they can make in 30 minutes or less, using total time to rank the options and prep time to break ties.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem

College students trying to stick to a budget may want to cook at home, but they often have limited time between classes, work, and studying. Comparing recipes one by one makes it harder to tell what fits their schedule and how much prep each meal requires.

## What it does

My app answers three questions:

1. **Total time:** Which recipes take 30 minutes or less from start to finish?
2. **Prep time:** Of those recipes, which require 10 minutes or less of prep?
3. **Top picks:** Which five qualifying recipes have the shortest total time, using shorter prep time to break ties, and what are their prep, cook, and total times?

## Data

This project uses `recipes.csv` from the [Food.com Recipes and Reviews dataset](https://www.kaggle.com/datasets/irkaal/foodcom-recipes-and-reviews) on Kaggle. The app uses the `Name`, `PrepTime`, `CookTime`, and `TotalTime` columns. The project focuses on time because the dataset does not provide grocery prices.

## Built with

- Python and pandas in Google Colab
- Gemini API for follow-up questions about the five recommended recipes

## How to run it


1. [Open the project notebook in Colab](https://colab.research.google.com/github/MehakVidhani/campus-meal-tracker/blob/main/Project_Campus_meal_tracker_Notebook.ipynb).
2. Run the setup cell to load `campus_meals.csv` from GitHub.
3. Run the recipe analysis cell to see how many recipes meet each time limit and which five rank highest for speed.
4. To try the chat, save your Gemini API key in Colab Secrets as `API` and enable notebook access. Run the Gemini cell, enter a question, and type `quit` when finished. You can run the recipe analysis without an API key.

## Example output

- **215,114 recipes** had a recorded total time greater than zero and no more than 30 minutes.
- **149,753 of those recipes** had a recorded prep time of 10 minutes or less.
- The notebook displays the five quickest qualifying recipes with their prep, cook, and total times. In the saved run, all five were tied at a reported total time of one minute. Best Hamburger Diane was one of those five.

Example question for Gemini: “Which of the five recipes has the shortest total time, and are any tied?”

## AI Use Disclosure

I used ChatGPT to help draft and troubleshoot the Python code and help a little to write the README. The notebook uses the Gemini API to answer questions about the five recipes selected by the Python code.

## Author

Mehak Vidhani
