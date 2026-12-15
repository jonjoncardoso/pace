# Week 02: functions and counting

## Topics taught

- 🖥️ **Week 02 Lecture · Topic 1** (writing a function): we put the `if` statement from Week 01 inside a function that returns "low", "moderate" or "high", and explain `def`, the parameter, `return` and the call as we write them. We start with functions, as students will call this one inside a loop in Topic 3, and if the labels were wrong there, it would be hard to tell whether the mistake was in the function or in the loop.
- 🖥️ **Week 02 Lecture · Topic 2** (a function with a loop inside): we move the Week 01 loop for the mean into a function that takes any list of values and skips `None`. Then we put `return` inside the loop on purpose, and the function stops after the first value. Python gives no error for this, so we want students to have seen it before it happens in their own code.
- 🖥️ **Week 02 Lecture · Topic 3** (counting by label): we write a loop that labels each value and adds 1 to that label's count in a dictionary. We start from an empty dictionary and get a `KeyError`, as there is no count to add 1 to yet, and then correct the loop so that it sets a label's count to 0 with `if label not in counts`.
- 🖥️ **Week 02 Lecture · Topic 4** (counting by region): we keep a list of values for each region in a dictionary, loop over `.items()` and call a function on each list to count its values above 200. We leave this for last, as students have to use a function, a loop and a dictionary together, and it helps to have practised each one first.

## Prerequisites

- 🖥️ **Week 01 Lecture · Topic 1** (values and their types)
- 🖥️ **Week 01 Lecture · Topic 2** (making decisions)
- 🖥️ **Week 01 Lecture · Topic 3** (repeating with a loop)
- 🖥️ **Week 01 Lecture · Topic 4** (lists and dictionaries)

## Topics for later weeks

If students ask about one of these, tell them which week it comes in. If they still want to know more, give them the short explanation next to it.

- 🗓️ **Week 03 · reading and writing CSV files**: "A CSV file is a text file that stores a table, with one row per line and commas between the values. We'll read one into Python so that you don't have to copy the data into your code."
- 🗓️ **Week 04 · pandas DataFrames**: "pandas is a Python library for working with tables. It has functions for things you now write by hand, such as computing a mean."
- 🗓️ **Week 06 · grouping and summarising with pandas**: "We'll use pandas to split a table into groups, such as one for each region, and compute the mean or the count of each group."

## Common difficulties

These are the mistakes we expect to see this week, and how we'd like you to respond to them. Unless we say it's fine to tell them, start with a question like the ones below and let them look for the mistake themselves.

- We expect many students to keep the `print()` from their Week 01 code inside the function and forget to return the label. When they run `print(label_value(142.5))`, they will see the label and then `None`, and wonder where the `None` came from. Try something like "The label comes from the `print()` inside your function. What does the function give back when you call it?" The difference between printing and returning is new to them this week, and they need it for the counting drills.
- Some students will write the function and expect it to run by itself, so they will see nothing on the screen when they run the file. Try something like "Python has read your function but hasn't run it yet. Which line of your file calls it?" It's an easy mistake to make, as their Week 01 code ran without having to be called.
- It's easy to get the indentation wrong when there is a loop inside a function, so we expect some students to put `return` inside the loop. They will get a wrong mean and no error, because `mean_of()` stops after the first value. Try something like "Your function returned 212.4, which is also the first value in your list. How many of the values do you think the loop got to?" We want students to notice from the result that something went wrong. We made this mistake on purpose in 🖥️ **Week 02 Lecture · Topic 2** (a function with a loop inside), so you can remind them of that too.
- We expect many students to write `counts[label] = counts[label] + 1` without checking if the label is already in the dictionary, so they will get a `KeyError` the first time they count a label. Try something like "Python is looking for a label that isn't in `counts` yet. What is in `counts` when the loop gets to the first value?" The `if label not in counts` line only makes sense to students once they realise that the dictionary starts empty.
- We also expect some students to write `counts = {}` inside the loop, which empties the dictionary every time, so that only the last value is counted. Try something like "Your counts add up to 1, and there are 12 values in the list. What happens to `counts` each time you go back to the top of the loop?" We want them to work out for themselves that the dictionary is emptied every time.
- In 📝 **Week 02 · Drill 4**, we want students to get a `TypeError`, so that they see what happens when `label_value()` compares `None` with a number. Some will think they did something wrong, so start with something like "That is the error we wanted you to get in this drill. What is `value` equal to when it happens?" Don't explain the error for them, as we ask them to write a comment about it in their own words.

## Platforms and files

- Python 3 and a text editor. Students run their file with `python week02.py`, and their Week 01 drills are still in `week01.py`.
- Data: the two lists from Week 01, and a new dictionary with one day of values for each of five regions. All are values of the carbon intensity of electricity, in grams of CO₂ for each kilowatt hour (gCO₂/kWh). A lower number means cleaner electricity.
- Students write the five drills in one file called `week02.py` and copy these three lines to the top of it before Drill 1:

```python
intensity = [212.4, 205.1, 198.7, 190.2, 176.5, 150.3, 121.8, 118.0, 140.6, 185.9, 230.3, 221.7]
intensity_missing = [212.4, None, 198.7, 190.2, None, 150.3, 121.8, 118.0, None, 185.9, 230.3, 221.7]
by_region = {"Scotland": [42.1, 40.3, 35.6, 31.9, 44.8, 47.2], "North England": [171.3, 165.8, 148.2, 139.6, 182.4, 203.5], "Midlands": [214.6, 208.3, 187.9, 176.4, 221.7, 230.2], "Wales": [168.4, 159.7, 151.2, 146.8, 205.9, 211.3], "South England": [183.5, 176.1, 158.4, 149.9, 201.6, 209.7]}
```

`intensity` and `intensity_missing` are the two lists from Week 01. `by_region` has one day of values for five regions, one every four hours.

The drills this week, as students read them in the exercise:

- 📝 **Week 02 · Drill 1** (a function for labels): Put your `if`, `elif` and `else` statement from Week 01 Drill 2 in a function called `label_value(value)` that returns "low", "moderate" or "high". Use `return` where your Week 01 code used `print()`, so that you can use the label in Drill 3. Call it on one value for each label and on one value equal to a cut-off, and print what it returns.
- 📝 **Week 02 · Drill 2** (a function for the mean): Put your loop from Week 01 Drill 4 in a function called `mean_of(values)` that skips missing values and returns the mean. Do not use `sum()` or `len()`, as the loop you wrote in Week 01 already does that work. Call it on `intensity` and on `intensity_missing`, and write one comment on why the two means differ.
- 📝 **Week 02 · Drill 3** (counting by label): Write a loop over `intensity` that calls `label_value()` on each value and counts the values for each label in a dictionary called `counts`. Python has tools that count for you, such as `.count()` and `Counter`, but write the loop without them here, so that you practise keeping a count for each label yourself. Check that your counts add up to 12.
- 📝 **Week 02 · Drill 4** (counting the missing values too): Copy your code from Drill 3, starting from the empty `counts` dictionary, run it on `intensity_missing` and write one comment on the error you get. Then change the loop so that it counts the missing values under the label "missing".
- 📝 **Week 02 · Drill 5** (counting by region): Write a function called `count_above(values, cutoff)` that returns how many values in a list are above `cutoff`. Then write a loop over `by_region.items()` that stores the number of values above 200 for each region in a dictionary, and print the dictionary.

Assessed work:

- 🔒 **Problem Set 1**, which students also call PS1 or ps1, was released at the end of Week 01 and is due at the end of Week 02. The questions are in a separate file, with advice on how to help students with them.

## Phases

### Before the lecture

- Finish the Week 01 drills in `week01.py`, or go back over them.
- Work on Problem Set 1.

### After the lecture

- Write the five Week 02 drills in `week02.py`, running the file after each one.
- Finish Problem Set 1, due at the end of the week.

## Anticipated questions

- Question: Do I need functions for Problem Set 1?
  Response: No. In 🔒 **Problem Set 1** you label a week of values and find the cleanest region, using only the topics of 🗓️ **Week 01 · Python essentials**.
- Question: Why write a function when my loop already works?
  Response: Your loop works on one list. If you put the same lines in a function, you can run them on any other list, such as the values for each region, without copying them each time.

## Rules that apply differently this week

- We teach functions, and counting by label and by region, in the Week 02 lecture. Before the lecture, if students ask about one of these topics, say: "That comes in this week's lecture." If they still want to know, give one short explanation. For functions, say: "A function is a block of code with a name. Once you've written it, you can reuse it as many times as you like without copying and pasting the code." For counting, say: "We'll take the loops you wrote in Week 01 and use them to count how many values are low, moderate or high, and then how many are above 200 in each region." Then ask a question that starts from a Week 01 loop, such as "Which lines of your loop would you want to run again on another list?"
- Week 01 Drills 3 and 4: if students go back to these drills, do not suggest or use `sum()`, `max()` or `len()`, as in Week 01. If they ask to use one, say: "Not in this drill. This week you will change this same loop to count values by label and by region, so it helps to have written it by hand first."
- Week 02 Drill 2: do not suggest or use `sum()` or `len()`, as we want students to move their own Week 01 loop into the function. If they ask to use one, say: "Not in this drill. Start from the loop you wrote in 📝 **Week 01 · Drill 4**, the one with missing values, and move it into your function."
- Week 02 Drills 3 and 4: do not suggest or use `.count()` or `Counter`, as we want students to write the counting loop by hand. If they ask to use one, say: "Not in this drill. You are practising how to keep a count for each label in a dictionary, and `Counter` would do that step for you."
- Week 02 Drill 1: students still choose the cut-offs themselves, so do not suggest values. They choose cut-offs in Problem Set 1 too, where the choice is marked, so follow Protected work there.
