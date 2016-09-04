# Question-/Answer- Format
Your questions and answers should be in a specific format, so "QuestionWinner" is able to understand its source.

Example:

> Do you know "Brainfuck"?

> * 1) Yes! Rofl
> * 2) No.
> * 3) 72++++++++++[  >  72+++++++  <  -]>72++.[-]
> 69++++++++++[  >  69++++++  <  -]>69+++++++++.[-]
> 76++++++++++[  >  76+++++++  <  -]>76++++++.[-]
> 80++++++++++[  >  80++++++++  <  -]>80.[-]
> 33++++++++++[  >  33+++  <  -]>33+++.[-]


We all should know, that the third answer is valid, so I'll go through step for step, how you'll get the correct format for your success!

## Step 1:

Delete all false answers:

> Do you know "Brainfuck"?

> * 3) 72++++++++++[  >  72+++++++  <  -]>72++.[-]69++++++++++[  >  69++++++  <  -]>69+++++++++.[-]76++++++++++[  >  76+++++++  <  -]>76++++++.[-]80++++++++++[  >  80++++++++  <  -]>80.[-]33++++++++++[  >  33+++  <  -]>33+++.[-]

## Step 2:

Delete all unnecessary symbols and add "[Q] " in front of questions and "[A] " in front of answers:

> [Q] Do you know "Brainfuck"?

> [A] 72++++++++++[  >  72+++++++  <  -]>72++.[-]69++++++++++[  >  69++++++  <  -]>69+++++++++.[-]76++++++++++[  >  76+++++++  <  -]>76++++++.[-]80++++++++++[  >  80++++++++  <  -]>80.[-]33++++++++++[  >  33+++  <  -]>33+++.[-]

## Step 3:

Between connecting questions and answers, delete blank lines and connect them with "\n":

> [Q] Do you know "Brainfuck"?\n[A] 72++++++++++[  >  72+++++++  <  -]>72++.[-]69++++++++++[  >  69++++++  <  -]>69+++++++++.[-]76++++++++++[  >  76+++++++  <  -]>76++++++.[-]80++++++++++[  >  80++++++++  <  -]>80.[-]33++++++++++[  >  33+++  <  -]>33+++.[-]

## (Step 4:)

If you have multiple questions, which shouldn't be connected, you'll just append them with a double "\n":

> [Q] Yes or no?\n[A] Yes!**\n\n**[Q] You see?\n[A] Oh wow great!\n[A] Ez