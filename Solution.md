# Welcome to the Date Calculator wiki!

## Possible Solution

This challenge is all about implementation of Date Calculator with out any use of in built API, I have chosen python to code in as it was my area of expertise.Implementation was done in 3 modules, Date, calculator and validate. Date is parser class which stores the information for further usage. Validate package is where all the date criteria are validated. Calculator module deals with the finding the difference between the dates.

Tests were proved with the following test condition:

TEST CASES (DD/MM/YYYY)

1. 02/06/1983 - 22/06/1983: 19 days

2. 04/07/1984 - 25/12/1984: 173 days

3. 03/01/1989 - 03/08/1983: 1979 days

In fact, I was interested in test case three where the start was later than end date, I have ignored this condition and just made the calculation. However, you can find the solution for this check as well in my ForwardDateCheck branch.

## Execution

### Prerequisite:
* Install Python 2.7
* Download this project
* Open Command Prompt
* Go to the DateCalculator location
* run "main.py"
* When prompted for date input, please provide date in (DD/MM/YYYY) format followed by return.