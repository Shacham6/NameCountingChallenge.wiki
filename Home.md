The Challenge:

"Write a function countUniqueNames(billFirstName,billLastName,shipFirstName,shipLastName,billNameOnCard) that counts the number of unique names in a transaction.

billFirstName - the first name in the billing address form (could include middle names)
billLastName - the last name in the billing address form
shipFirstName - the first name in the shipping address form (could include middle names)
shipLastName - the last name in the shipping address form
billNameOnCard - the full name as it appears on the credit card.

You should be able to handle middle names, nicknames and editing typos"


As we learn from the last line - the process of recognizing whether or not two names are unique or not, requires that we recognize when a name is a nickname for the other, or when a simple typo was typed in by accident.
A nickname database was downloaded under the name: "NicknamesDatabase.data".

Solving the challenge wasn't so hard. I have solved it once with one class only - but that solution is not as elegant as I would've liked. So after a bit of work I came out with a new design that I'm fairly proud of. 

So the program was primary about two things:
1. The ability to determine, when two names are compared, whether or not the two are unique or not (only one unique name).
2. The ability to count the unique names efficiently.

What do I mean by the last one?
If we have the names A, B and C.
We compared A and B and found that B is a variation of A.
Now we just have to compare either A or B to C, but not both.

So I have decided on a Tree-like design, where every name is a branch. That way we have the ability to ***merge*** branches, 
as we identify some as variations of others. After that, the amount of unique names are simply the amount of branches!
Simple yet elegant.

Examples [where A, B and C are 3 full names]:

(A, B and C are all unique)
A   B   C
|   |   |
|   |   |
We have 3 unique names.

(B is a variation of A. B ***merged*** into A)
A   B   C
|___|   |
|       |
We have 2 unique names.

(A and C are variations of B)
A   B   c
|   |   |
|___|___|
    |
    |
We have only one unique name.

On this idea the entire program was designed.

But the challenge can be inferred in different ways, so I'll clarify exactly what mine does:
1. It only counts middle names that appear in the first-name variables. The rules specifically said that billFirstName and
and shipFirstName could include middle names, yet said nothing about the last names.
So if you would compare 
first name: Deborah S
last name: Smith

to 

first name: Deborah
last name: S Smith
The result would be 2 different unique names.

2. The program will check for typos in every part of the names. 
That means that both:
"Jogn Smith" & "John Smith";
"John Dmith" & "John Smith"
are unique names.
 