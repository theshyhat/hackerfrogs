# URL
https://adventofcode.com/2026/day/1
# Instructions (Part 1)
```
You approach a group of Elves searching for the contraptions, gizmos, and apparatuses. They have had no luck searching through the hundreds of crates, but one of the Elves seems to recall that they used to have a lot of apparatuses and gizmos and contraptions.

Maybe there's a faster way to find what they're looking for: identify the three most common IDs in the list. For example:

57
57
55
57
76
78
57
45
43
78
43
76
43
78
57
45
57
76
43
43
76

In this list, the three most common IDs are 76, 57, and 43. Surely, these are the IDs for the gizmos, contraptions, and apparatuses! (Multiplying these IDs together gives 186276.)

Analyze your list of IDs. What do you get if you multiply together the three IDs which appear most often?
```
# Instructions (Part 2)
```
This time, you'll need to identify the three least common IDs in the list. In the example list above, the three least common IDs are 45, 78, and 55; these multiply together to produce 193050.

Analyze your list of IDs again. What do you get if you multiply together the three IDs which appear least often?
```
# Concept
* identifying frequency of numbers (Part 1 and 2)
* parse frequent numbers into a list
# Method of solve
## Python (Part 1)
```Python
import math

file_path = 'input.txt' # Replace with your file path

# Creating the number list out of the raw input
num_list = []
n = 3

with open(file_path, 'r') as file:
  for line in file:
    num_list.append(int(line))

# Creating a dictionary of number entries
num_dict = {}

for i in num_list:
  num_dict[i] = num_list.count(i)

# Retrieving the top N values in a list
top_n_dict = dict(sorted(num_dict.items(), key=lambda item: item[1], reverse=True))

top_n_keys = list(top_n_dict)[:3]

# Multiply the numbers together
the_answer = math.prod(top_n_keys)

print(the_answer)
```
## Python (Part 2)
```Python
import math

file_path = 'input.txt' # Replace with your file path

# Creating the number list out of the raw input
num_list = []
n = 3

with open(file_path, 'r') as file:
  for line in file:
    num_list.append(int(line))

# Creating a dictionary of number entries
num_dict = {}

for i in num_list:
  num_dict[i] = num_list.count(i)

# Retrieving the top N values in a list
bot_n_dict = dict(sorted(num_dict.items(), key=lambda item: item[1]))

bot_n_keys = list(bot_n_dict)[:3]

# Multiply the numbers together
the_answer = math.prod(bot_n_keys)

print(the_answer)
```
