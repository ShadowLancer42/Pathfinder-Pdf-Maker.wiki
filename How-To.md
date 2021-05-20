Welcome to the Pathfinder-Pdf-Maker wiki!

I doubt I'll be making many pages on here, so here, just take a tutorial as a landing page:

# How to use this thing

First thing you'll obviously need is to download the latest version of Python onto your computer.

Next you'll just go ahead and run the script, either with python itself or through a terminal or something. Whatever's easiest.

## Once you are in the program

Okay so first it's gonna ask you to hit enter to start, so do that. Afterwards, it gets to all of the important prompts. I'll go more into detail on that in a moment. Something to remember is that you need to be careful to make sure you typed everything correctly before hitting enter, there is no way to fix a typo without redoing the whole thing. Also keep in mind that all stats that are displayed on a stat block with a '+' or '-' in front of them need to be typed with said symbols.

## An example

For this example, I'll simply be inputting all the info for a standard <a href="https://2e.aonprd.com/Monsters.aspx?ID=415">wolf</a> from the bestiary.

okay, so here we go:

```
Welcome to Pathfinder creature maker! Press Enter to begin!

What would you like to name your Creature?
Wolf
```

```
What traits does your creature have? Please seperate each item by a space and comma.
N, Medium, Animal
```
```
Perception? Be sure to add the '+' or '-'.
+7
```
```
enter the senses
low-light vision, scent (imprecise) 30 feet
```
```
enter your creature's skills.
Acrobatics +7, Athletics +5, Stealth +7, Survival +7
```
```
enter your ability score bonuses (ex: +3). Be sure to include the '+' or '-':


Str +2
Dex +4
Con +1
Int -4
Wis +2
Cha -2
```
```
enter creature AC.
15
```
```
enter your saving throw values. Once again remember to include the '+' or '-':

Fortitude: +6
Reflex: +9
Will: +5
```
```
enter creature speed
35
```
```
would you like to enter the attacks through the terminal or through a txt document that will be created on your desktop?
(1) - terminal
(2) - txt document
1
```
(note: the txt option is still under development. I'll update this wiki once it's worked out)

```
how many attacks does the creature have?
2
```
```
enter attack 1
Melee(1): jaws +9 [+4/-1], Damage 1d6+2 piercing plus Knockdown
```
```
enter attack 2
Pack Attack The wolf's Strikes deal 1d4 extra damage to creatures within reach of at least two of the wolf's allies.
```
```
please name your pdf (don't include the .pdf at the end)
Wolf
```
(oh yeah, so that's another problem. I have it set to save things onto my desktop only. I need to fix that lol. So yeah, this thing literally doesn't work yet.)

hopefully that example is helpful to somebody. You'll notice that I somehow forgot to add HP, so you'll have to wait for me to fix that ahah.