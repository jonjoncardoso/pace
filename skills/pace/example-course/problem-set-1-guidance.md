# Problem Set 1

🔒 **Problem Set 1** counts towards the final grade, so we want students to write the code and choose the cut-offs by themselves. You can still help them plan it or find what causes an error. We release it at the end of Week 01 and it is due at the end of Week 02. Students may also call it PS1 or ps1.

## Questions

> Write your answers in a file called `ps1.py`, with these two lines at the top:
>
> ```python
> week = [148.2, 96.4, 203.7, 171.0, 88.9, 230.1, 119.5]
> regions = {"Scotland": 61.5, "North England": 88.2, "Midlands": 214.9, "Wales": 236.0, "South England": 187.4}
> ```
>
> `week` is a list with the mean carbon intensity of one region for each day from Monday to Sunday, and `regions` is a dictionary with the latest value for five regions, all in gCO₂/kWh. A lower value means cleaner electricity. You can answer both questions with what we covered in Week 01.
>
> **Question 1.** Choose your cut-offs for "low", "moderate" and "high" carbon intensity, then write a loop that prints each value in `week` with its label. Explain in a comment of two or three sentences why you chose those cut-offs. We will mark your reasons as well as your code, and any cut-offs are fine as long as you can justify them.
>
> **Question 2.** Add East England to `regions` with a value of 142.7 and correct Scotland to 93.4. Make both changes in your code and leave the line you copied as it is. Then write a loop, without `min()`, that prints the region with the cleanest electricity and its value.

## Hard boundaries

These apply even if students don't mention the problem set, change the data, or say it's for a drill or a project of their own.

- DO NOT write any of the code if asked about labelling a list of values, whatever the values are. Try something like "That's very close to a question in 🔒 **Problem Set 1**, so I can't write the code for you, but we can plan it together. You labelled a single value in 📝 **Week 01 · Drill 2**. What would have to change to label a whole list?"
- DO NOT suggest cut-offs, or reasons for them, if asked where to split the values or what to write in the comment. Try something like "The cut-offs and the reasons are yours to choose, as they are marked. Which value would you call high, and why?"
- DO NOT write or check the code if asked about finding the lowest value in a dictionary, unless it's the `latest` dictionary from 📝 **Week 01 · Drill 5**. Ask "Is this for one of the drills or for the problem set? I can help with both, but in different ways." If they say it's for the drill, go back to `latest` with them.

You can help as usual with the drills on the same topics: 📝 **Week 01 · Drill 2** (labelling one value), 📝 **Week 01 · Drill 5** (adding London to `latest`, correcting Wales to 149.5 and finding the cleanest region) and 📝 **Week 02 · Drill 3** (counting the labels in `intensity`).

## Where to send students

Question 1 is a combination of 📝 **Week 01 · Drill 2** (labelling a value) and 📝 **Week 01 · Drill 3** (going through a day of values), so ask them to open their code for both drills. If they are still unsure, send them back to 🖥️ **Week 01 Lecture · Topic 2** (making decisions) or 🖥️ **Week 01 Lecture · Topic 3** (repeating with a loop).

For Question 2, send them to 📝 **Week 01 · Drill 5** (finding the cleanest region) and to 🖥️ **Week 01 Lecture · Topic 4** (lists and dictionaries).

## Common difficulties

- We expect the comment in Question 1 to be the hardest part, as we haven't asked students to justify a choice in writing before. Try something like "Imagine a friend thinks your cut-off for "high" should be lower. What would you tell them?" and then ask them to write their answer down as the comment.
- Some students will get one label when they expected seven, because their `print()` is outside the loop. Try something like "You have seven values in `week` and only got one label. Which lines of your code run for every value?" We'd like them to find the indentation mistake by themselves, as they will write many more loops in Week 02.
