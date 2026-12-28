# The tree as data

| File | What it is | Open it with |
|---|---|---|
| `family-tree.ged` | The whole tree in GEDCOM 5.5.1, the format every family tree program can read. 3,158 people, 1,758 families, 1,953 sources | Ancestry, FamilySearch, MyHeritage, Gramps, RootsMagic, Family Tree Maker |
| `people.csv` | One line per place in the tree, with dates, places, relationship and evidence | Excel, Google Sheets, Numbers |
| `sources.csv` | Every source with its link | Excel, Google Sheets, Numbers |

## Putting the tree into Ancestry or another program

1. Download `family-tree.ged`.
2. On Ancestry choose Trees, then Create and manage trees, then Upload a GEDCOM file. Other programs call it Import.
3. **Make the new tree private at first.** Look it over before you let others see it.
4. Read the note on each person. It says how sure the link to the next generation is. Most programs lose that label when they show only names and dates.

Please don't merge it into the shared tree at FamilySearch or WikiTree as it is. Links marked "From a family tree or book" often came from there in the first place, and links marked "Open question" should not become facts.

## How the numbers work

D1 is David and L1 is Leah. Somebody's father has twice their number, and their mother twice plus one. So the father of D10 is D20 and the mother of D20 is D41. Even numbers are men and odd numbers are women, apart from David.

When cousins married, the same ancestor has two numbers. In `people.csv` the column `same_person_as` points from the second one to the first. In the GEDCOM file there is only one record for that person.

## Dates and places

- Dates are written as the records allow: "about 1829" is worked out, usually from an age. "Before" and "after" are limits, not guesses.
- Until 1752 the year began on 25 March in England and its colonies. A date in January to March can be a year apart in different books.
- Places have the names they had for the family, such as Galicia. Tarnów was in Austria until 1918 and is in Poland now.
