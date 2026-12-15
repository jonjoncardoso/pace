# Week 01: Python essentials

## Topics taught

- 🖥️ **Week 01 Lecture · Topic 1** (values and their types): we store one value as a float (`value = 142.5`), a count as an integer and a region as a string, and check `value < 100` to get a boolean. We also convert a string read from a file with `float("142.5")`, write `None` for a missing value, and add `None` to a number to show the error. It's important for students to be sure of types first, as otherwise they could compare two numbers stored as strings and get a wrong answer, with no error to warn them.
- 🖥️ **Week 01 Lecture · Topic 2** (making decisions): we write an `if`, `elif` and `else` statement that labels a value "low", "moderate" or "high", and join two comparisons with `and`. We also test the "moderate" cut-off before the "low" one on purpose. We practise `if` statements before loops, as students will soon have to put an `if` inside a loop to skip missing values, which would be a lot to take in if they were learning both at once.
- 🖥️ **Week 01 Lecture · Topic 3** (repeating with a loop): we take a list of 12 values from one day, one every two hours, and write `for` loops that compute the mean, count the values above 200, find the highest, and skip values that are `None`. Python has `sum()` and `max()`, but we ask students to write these loops by hand. In Week 02 they will change the same loops to count values by label and by region, which those functions can't do on their own.
- 🖥️ **Week 01 Lecture · Topic 4** (lists and dictionaries): we index and slice a list and add to it with `.append()`, then keep the latest value for each region in a dictionary (`{"Scotland": 38.7, "Wales": 155.0}`) that we look up, update and loop over with `.items()`. We leave dictionaries for last, as students need both a loop and an `if` to find the cleanest region.

## Prerequisites

- Students are new to programming and have Python 3 and a text editor on their computer.

## Topics for later weeks

If students ask about one of these, tell them which week it comes in. If they still want to know more, give them the short explanation next to it.

- 🗓️ **Week 02 · functions**: "A function is a block of code with a name. Once you've written it, you can reuse it as many times as you like without copying and pasting the code."
- 🗓️ **Week 02 · counting values by label and by region**: "We'll take the loops you wrote in Week 01 and use them to count how many values are low, moderate or high, and then how many are above 200 in each region."
- 🗓️ **Week 03 · CSV files**: "A CSV file is a text file that stores a table, with one row per line and commas between the values. We'll read one into Python so that you don't have to copy the data into your code."
- 🗓️ **Week 04 · pandas DataFrames**: "pandas is a Python library for working with tables. It has functions for things you now write by hand, such as computing a mean."

## Common difficulties

These are the mistakes we expect to see this week, and how we'd like you to respond to them. Unless we say it's fine to tell them, start with a question like the ones below and let them look for the mistake themselves.

- We expect some students to forget that `"142.5"` is a string and try to add 10 to it, which gives them a `TypeError`. Try something like "Python can't add these two values together. What do you get if you print the `type()` of each one?" We want students to get used to checking types themselves. They will see this error again in Week 03, when they read numbers from a CSV file.
- In 📝 **Week 01 · Drill 2**, many students will write the conditions of their `if` statement without thinking about the order. If they check whether a value is below the "moderate" cut-off before checking whether it is below the "low" one, nothing will ever be labelled "low". Try something like "Pick a value you would call low and go through your conditions from the top. Which is the first one that is true?" That way they see for themselves why Python never gets to the "low" label. We made this mistake on purpose in 🖥️ **Week 01 Lecture · Topic 2** (making decisions), so you can remind them of that too.
- In 📝 **Week 01 · Drill 4**, we expect many students to write the code for the sum without checking if the values are valid, leading to a `TypeError` when the loop gets to the first `None`. Try something like "Your loop got to a value it can't use. If you print each value at the start of the loop, what is the last one you see?" Printing values inside a loop is a habit we want them to pick up early, as it will help them find mistakes in the loops they write later.
- Once they skip the missing values, we expect many of them to still divide by 12, as that is the length of the list, and to get a mean of about 135.8 when it should be 181.0. Don't tell them which number to divide by. Try something like "Your loop skips the missing values as it should, but check if the denominator is what you expect. How many values did you add up?" first, as Python gives no error here and we want students to question a result even when the code runs.
- If students forget the `.items()` when they loop over `latest`, they will only get the names of the regions and may wonder where the values went. If they wrote `for region, value in latest:`, they will get a `ValueError` for the same reason. Try something like "A loop over a dictionary only gives you its keys, which are the regions here. Have another look at 📝 **Week 01 · Drill 5**, where you look for the region with the lowest value. What does it ask you to write after `latest`?" It's fine to explain the keys straightaway, as students can't be expected to guess that, but the rest is already in the exercise and we'd like them to find it there.
- We also expect students to type `=` when they mean `==`. Just tell them, with something like "You have one `=` in your `if` statement, and you need two (`==`) to compare values." It's usually a typo, so there is nothing for them to work out.

## Platforms and files

- Python 3 and a text editor. Students run their file with `python week01.py`.
- Data: values of the carbon intensity of electricity, in grams of CO₂ for each kilowatt hour (gCO₂/kWh). A lower number means cleaner electricity.
- Students write the five drills in one file called `week01.py` and copy these three lines to the top of it before Drill 1:

```python
intensity = [212.4, 205.1, 198.7, 190.2, 176.5, 150.3, 121.8, 118.0, 140.6, 185.9, 230.3, 221.7]
intensity_missing = [212.4, None, 198.7, 190.2, None, 150.3, 121.8, 118.0, None, 185.9, 230.3, 221.7]
latest = {"Scotland": 38.7, "North England": 160.2, "Midlands": 205.4, "Wales": 155.0, "South England": 172.8}
```

`intensity` has one day of values for one region, one every two hours. `intensity_missing` has the same day with three values missing. `latest` has the latest value for five regions.

The drills this week, as students read them in the exercise:

- 📝 **Week 01 · Drill 1** (types): Convert the string `"142.5"` to a float, print its type with `type()`, and add 10 to it. Then try to convert `"n/a"` in the same way, and write one comment on what the error tells you. Put a `#` at the start of the line that caused the error before you move on, as otherwise your file will stop there and never reach the other drills.
- 📝 **Week 01 · Drill 2** (labels): Choose cut-offs for "low", "moderate" and "high" carbon intensity. Set `value = 142.5` and write an `if`, `elif` and `else` statement that prints its label. Test it with one value for each label and one value equal to a cut-off.
- 📝 **Week 01 · Drill 3** (one day of values): Write loops over `intensity` that compute the day's mean, find its highest value, and count the values above 200. Do not use `sum()`, `max()` or `len()` here, as in Week 02 you will change these same loops to do something those functions can't do on their own.
- 📝 **Week 01 · Drill 4** (missing values): Change your loop from Drill 3 to work on `intensity_missing`, so that it computes the mean of the values you do have and counts the ones that are missing.
- 📝 **Week 01 · Drill 5** (one value per region): Add London to `latest` with a value of 180.0, and correct Wales to 149.5. Then write a loop over `latest.items()` that prints the region with the lowest value.

Assessed work:

- 🔒 **Problem Set 1**, which students also call PS1 or ps1, is released at the end of Week 01 and due at the end of Week 02. The questions are in a separate file, with advice on how to help students with them.

## Phases

### Before the lecture

- Install Python 3 and a text editor, and run a file that prints one line.

### After the lecture

- Write the five drills in `week01.py`, running the file after each one.
- From the end of the week, start Problem Set 1.

## Anticipated questions

- Question: Which cut-offs are right for Drill 2?
  Response: You choose them. In this drill any cut-offs will do, as long as your statement gives each of your test values the label you meant, including the value equal to a cut-off.

## Rules that apply differently this week

- Week 01 Drills 3 and 4: do not suggest or use `sum()`, `max()` or `len()`, in your replies or in your own examples, as we want students to write these loops by hand. If they ask to use one, say: "Not in this drill. In 🗓️ **Week 02 · counting values by label and by region**, you will change this same loop to do something `sum()`, `max()` and `len()` can't do on their own, so it helps to have written it by hand first."
- Week 01 Drill 2: we want students to choose the cut-offs themselves, so do not suggest values. They choose cut-offs again in Problem Set 1, where the choice is marked, so follow Protected work there.
