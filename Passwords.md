#Passwords#

Logic was totally reworked switching from a rapid discovery based on a minimum amount of distant lettering to a 100% match requirement on 4/5 Letters.

Previously the program would work backward and only pull additional letters if there was more than one possible solution. There was a problem with this logic, as although there was very little overlap with the correct answer, the game through in many false positives. It was decided that a more direct match was needed.

The reason for choosing 4/5 is that a match can still be guaranteed with 4/5 letters when excluding only the second letter. There is no significant overlap when comparing all of the words with the second letter removed.

Example: World is Wrld. All four are required and there is no acceptable combination of other words. There is a minor chance that the system could put a "valid" combination without the second digit, but this seems highly unlikely.

Worse case the second letter could be added, but I don't see the need. If I was going to add the second letter, I would also have a quick match feature. There is a nested If that starts at letter 5 and goes to 1. Instead of using a toggle, which requires 4/5, it would pick and answer based on the inputs. You do the first, third and fifth letters, it will only ever give you a 3/5 match and maybe the color is red. 4/5 yellow, and 5/5 green.

4/5 would have to be yellow because someone could have used the second digit which would introduce a few duplication possibilities.