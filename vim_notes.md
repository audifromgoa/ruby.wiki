# Vim Notes

## Basic keys

Remember that vim commands are often mnemonic, so 'u' for 'u'ndo, etc.

- esc key is the same as control-\[ but this means you don't have to leave home row
- dd = delete line
- gg = top of file
- dgg = delete to top of file
- x = delete single character
- 5x = delete 5 characters
- X = delete character to the right (like backspace)
- k = move one line up
- j = move one line down
- l = move one character to right
- h = move one character to left
- r = replace one character
- R = replace characters as you type
- \[count]\[command] = like 5x says delete 5 characters
- A = append to the end of the line
- a = append from where you are
- i = insert
- o = open a new line
- O = open a line above where you are
- b = beginning of word
- e = end of word
- w = next word object
- control-d = down half a page
- control-u = up half a page
- zz = bring current line to center of screen
- zt = bring current line to top of screen
- zb = bring current line to bottom of screen
- p = place your clipboard to current location
- P = place your clipboard before current location
- xp = transpose characters
- V = visually select line
- v = visually select
- control-v = visual block selection
- ^ goes to the beginning of the line, to the first none-whitespace
  character
- $ goes to the end of the line
- 0 goes to the beginning of the line absolutely

## Writing and exiting vim

- q = quit
- q! = quit without check for save/changes
- :update = update our file
- :write = force a write

## Tutorial available

Use vimtutor at the command line, an interactive tutorial.
