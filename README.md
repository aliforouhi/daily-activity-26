# daily_update.py
import datetime
import random

print("Daily GitHub activity - Day 26")

today = datetime.date.today()

# Generate random sentences from word lists
subjects = ["The system", "Your code", "This program", "The algorithm", "A random function"]
verbs = ["calculates", "generates", "processes", "evaluates", "creates"]
objects = ["numbers", "data", "results", "patterns", "outputs"]

sentence = f"{random.choice(subjects)} {random.choice(verbs)} {random.choice(objects)}."

# Generate random ID
random_id = f"ID-{random.randint(1000, 9999)}"

print(f"Today's date: {today}")
print(f"Random generated sentence: {sentence}")
print(f"Generated ID: {random_id}")
